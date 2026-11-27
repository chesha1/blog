---
title: 用 Traefik 固定对外出口：VPS 迁移只改一条 DNS
date: 2026-02-18 00:00
excerpt: 用 Traefik 反代替代 IP + 端口直连，配合 Cloudflare Full (Strict) 模式把所有服务挂到子域名下，以后换 VPS 只需改一条 DNS 记录
tags:
  - Traefik
  - Docker
  - Cloudflare
  - VPS
mermaid: true
---

在[上一篇文章](/posts/ansible-vps/)里，我用 Ansible 把 VPS 的初始化和服务部署做成了一条命令。平时用着没什么问题，不过最近还是动手把网络入口改了一下：

一方面是想借机试试现代一点的反向代理。之前所有服务都是 `IP:端口` 直接暴露在外面的，虽然能用，但总觉得差点意思。

另一方面还是为了换机器省事。之前 Cloudcone 的服务器一连挂了好几天，以后真要再碰上这种情况急着搬家，所有写死了 `IP:端口` 的地方（像 New-API 的客户端配置、RSSHub 的订阅地址、Open WebUI 的书签）全得挨个去改，漏改一个就断了。

解决思路很简单：**统一套一层域名**。所有服务都改走各自的子域名，让 VPS 的真实 IP 只留在 DNS 记录里。以后不管怎么换机器，去 Cloudflare 改一条 A 记录就行，各个客户端和订阅地址都不用跟着动。

# 整体架构

```mermaid
graph TD
    User[用户] -->|HTTPS| CF["Cloudflare CDN<br/>*.example.com"]
    CF -->|"Full (Strict) HTTPS"| Traefik

    subgraph VPS ["VPS · Docker Network: traefik"]
        Traefik["Traefik (:80→:443)<br/>Origin CA 证书"]
        Traefik -->|api.example.com| NewAPI["New-API :3000"]
        Traefik -->|claude.example.com| C2A["Claude2API :8080"]
        Traefik -->|rsshub.example.com| RSS["RSSHub :1200"]
        Traefik -->|chat.example.com| WebUI["Open WebUI :8080"]
    end
```

顺着图从上往下看：最前面由 Cloudflare 提供 CDN 和 DDoS 防护，回源开启 Full (Strict) 模式，保证全链路都是 HTTPS；VPS 上只留 Traefik 监听宿主机的 80 和 443 端口，按请求域名把流量分发给对应的容器。其他业务服务不再往宿主机映射端口，统一走 Docker 内部网络跟 Traefik 通信。

# 为什么选 Traefik

在 Docker 环境里配反向代理，常见的无非是 Nginx、Caddy 和 Traefik。

Nginx 最传统，但每加一个服务都得手写一段 `server` 配置再手动 reload；Caddy 主打的自动 HTTPS 确实省心，不过我前面已经套了 Cloudflare 代理，源站直接装一张 Cloudflare Origin CA 证书就行，用不上自动签 Let's Encrypt 这个特性。

相比之下，Traefik 最对胃口的一点是**能自动发现 Docker 容器**。路由规则直接写在各个服务自己的 Compose `labels` 里，容器一启动，路由就自动生效，既不用回头改 Traefik 自身的配置，也不用 reload。以后新加服务，往 Compose 文件里塞几行 label 就完事了。

# Cloudflare Full (Strict) 模式

Cloudflare 的 SSL/TLS 加密分四档：

- **Off**：全程明文 HTTP
- **Flexible**：用户到 Cloudflare 走 HTTPS，但 Cloudflare 回源还是 HTTP
- **Full**：全程 HTTPS，不过 Cloudflare 不校验源站证书（自签证书也能用）
- **Full (Strict)**：全程 HTTPS，且 Cloudflare 会校验源站证书是否由可信 CA 签发

Flexible 虽然最省事，但回源那一段依然是明文传输；既然要配，干脆直接上最稳妥的 Full (Strict)，前提是要给源站准备一张受信任的证书。

好在 Cloudflare 提供了专门给源站用的免费 Origin CA 证书。去控制台的 `SSL/TLS` → `Origin Server` 里点几下就能签出一张，有效期最长能选 15 年，配好一次基本就可以忘掉续期这回事了。

把签出来的证书和私钥存好，后面直接挂载给 Traefik 用就行：

```text
certs/
├── origin.pem       # 证书
└── origin-key.pem   # 私钥
```

# Traefik 配置

先看 Traefik 自己的 Compose 文件 `traefik.yml`：

```yaml
services:
    traefik:
        image: traefik:v3
        restart: always
        command:
            - --api.dashboard=true
            - --providers.docker=true
            - --providers.docker.exposedbydefault=false
            - --entrypoints.web.address=:80
            - --entrypoints.websecure.address=:443
            - --entrypoints.web.http.redirections.entrypoint.to=websecure
            - --entrypoints.web.http.redirections.entrypoint.scheme=https
            - --providers.file.filename=/etc/traefik/dynamic.yml
        ports:
            - '80:80'
            - '443:443'
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock:ro
            - /opt/traefik/certs:/etc/traefik/certs:ro
            - /opt/traefik/dynamic.yml:/etc/traefik/dynamic.yml:ro
        labels:
            - traefik.enable=true
            - traefik.http.routers.dashboard.rule=Host(`traefik.example.com`)
            - traefik.http.routers.dashboard.entrypoints=websecure
            - traefik.http.routers.dashboard.tls=true
            - traefik.http.routers.dashboard.service=api@internal
            - traefik.http.routers.dashboard.middlewares=dashboard-auth
            - traefik.http.middlewares.dashboard-auth.basicauth.users=user:$$apr1$$...
        networks:
            - traefik

networks:
    traefik:
        name: traefik
```

挑几处关键配置说一下：

- `--providers.docker=true`：开启 Docker 自动发现，通过挂载进去的 `docker.sock` 实时感知容器启停
- `--providers.docker.exposedbydefault=false`：默认不暴露任何容器，只有显式加了 `traefik.enable=true` 的服务才会接进路由
- `--entrypoints.web.http.redirections`：把 80 端口的 HTTP 请求自动跳到 HTTPS
- `--providers.file.filename`：加载外部动态配置文件，这里主要用来指定 TLS 证书
- `labels` 部分把 Traefik 自带的 Dashboard 挂到了 `traefik.example.com`，并套了一层 BasicAuth 鉴权

上面引用的动态配置文件（本地叫 `traefik-dynamic.yml`，部署到机器上映射为 `/etc/traefik/dynamic.yml`）内容很短，就是把刚才签出来的 Origin CA 证书设成默认证书，后面所有走 HTTPS 的请求都会直接用它：

```yaml
tls:
    stores:
        default:
            defaultCertificate:
                certFile: /etc/traefik/certs/origin.pem
                keyFile: /etc/traefik/certs/origin-key.pem
```

# 服务改造

拿 RSSHub 举例，以前每个服务都是直接把端口映射到宿主机：

```yaml
services:
  rsshub:
    image: diygod/rsshub
    ports:
      - '1200:1200'
```

接进 Traefik 之后，删掉 `ports`，换上路由相关的 `labels`，再把容器挂进 `traefik` 网络就行：

```yaml
services:
  rsshub:
    image: diygod/rsshub
    labels:
      - traefik.enable=true
      - traefik.http.routers.rsshub.rule=Host(`rsshub.example.com`)
      - traefik.http.routers.rsshub.entrypoints=websecure
      - traefik.http.routers.rsshub.tls=true
      - traefik.http.services.rsshub.loadbalancer.server.port=1200
      - traefik.docker.network=traefik
    networks:
      - default
      - traefik

networks:
  traefik:
    external: true
```

这几行 label 各自的作用：

| Label | 作用 |
|---|---|
| `traefik.enable=true` | 让 Traefik 接管这个容器 |
| `traefik.http.routers.rsshub.rule=Host(...)` | 按域名匹配请求 |
| `traefik.http.routers.rsshub.entrypoints=websecure` | 走 443（HTTPS）入口 |
| `traefik.http.routers.rsshub.tls=true` | 启用 TLS |
| `traefik.http.services.rsshub.loadbalancer.server.port=1200` | 容器内部实际监听的端口 |
| `traefik.docker.network=traefik` | 指定 Traefik 走哪个网络连过来 |

网络配置上有个细节要注意：业务容器得同时加入 `default` 和 `traefik` 两个网络。`default` 留给当前 Compose 项目内部通信（比如 RSSHub 连它自己的 Redis），`traefik` 则是跨项目的共享网络，用来让 Traefik 转发流量。因为 `traefik` 网络已经在前面 Traefik 自己的 Compose 文件里建好了，其他服务引用时声明 `external: true` 就行。

其余服务的改法完全一样，照着换一下路由名、域名和容器端口就够了。

# Ansible 部署

回到 Ansible 的 `setup.yml`，部署 Traefik 比普通服务多几步，除了传 Compose 文件，还得把证书和动态配置一并拷过去：

```yaml
- name: 创建 Traefik 部署目录
  ansible.builtin.file:
    path: /opt/traefik
    state: directory
    mode: "0755"

- name: 创建 Traefik 证书目录
  ansible.builtin.file:
    path: /opt/traefik/certs
    state: directory
    mode: "0700"

- name: 复制 Cloudflare Origin 证书
  ansible.builtin.copy:
    src: certs/origin.pem
    dest: /opt/traefik/certs/origin.pem
    mode: "0600"

- name: 复制 Cloudflare Origin 私钥
  ansible.builtin.copy:
    src: certs/origin-key.pem
    dest: /opt/traefik/certs/origin-key.pem
    mode: "0600"

- name: 复制 Traefik 动态配置文件到远程
  ansible.builtin.copy:
    src: traefik-dynamic.yml
    dest: /opt/traefik/dynamic.yml
    mode: "0644"

- name: 复制 Traefik Docker Compose 文件到远程
  ansible.builtin.copy:
    src: traefik.yml
    dest: /opt/traefik/docker-compose.yml
    mode: "0644"

- name: 启动 Traefik 服务
  community.docker.docker_compose_v2:
    project_src: /opt/traefik
    state: present
    pull: always
```

证书目录和文件的权限分别收紧到了 `0700` 和 `0600`，只允许 root 读取。另外在 playbook 的执行顺序上，Traefik 必须排在其他业务服务前面：共享的 `traefik` 网络要靠它先建出来，后面的容器才挂得上去。

# 改造前后对比

| | 改造前 | 改造后 |
|---|---|---|
| 访问方式 | `72.18.xx.xx:3000` | `api.example.com` |
| 换 IP 影响 | 所有调用方都要挨个改 | 只改 Cloudflare 上的 DNS 记录 |
| HTTPS | 无（或得每个服务单独配证书） | Traefik 统一处理 |
| 端口管理 | 每个服务占一个端口，还得记端口号 | 统一走 443，按域名分流 |
| 新增服务 | 先挑一个不冲突的宿主机端口 | Compose 里加几行 label |

# 总结

折腾这一圈，核心目的其实就一个：**别再让 VPS 的 IP 地址出现在任何调用方的配置里**。

现在所有服务都挂到了各自的子域名下，以后真碰上 VPS 到期、IP 被墙或者换服务商，整个搬家流程就只剩两步：

1. 在新机器上跑一遍 `uv run ansible-playbook setup.yml`
2. 去 Cloudflare 把 A 记录切到新 IP

等 DNS 生效，流量自然就切过去了，用着这些服务的地方完全不用管。
