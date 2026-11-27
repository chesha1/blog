---
title: 用 Ansible 管理 VPS：告别手动配置服务器
date: 2026-02-12 00:00
excerpt: 用 Ansible 自动完成 VPS 的系统初始化和 Docker 服务部署，换机器时一条命令就能把整套环境拉起来
tags:
  - Ansible
  - Docker
  - VPS
---

前段时间手头的 Cloudcone VPS 突然崩了，上面跑着好几个服务，没办法只能重买一台，再从头把环境和服务一点点搭回来：更新系统、装 Docker、配 fail2ban、起各种容器……一通折腾下来，繁琐不说，还很容易漏掉细节。

既然服务器随时可能挂掉，干脆想办法把环境重建做成自动化的——最好换台新机器，跑一条命令就能把所有服务拉起来。

最后我用 Ansible 把 VPS 的初始化和服务部署串了起来。整套配置的结构很简单，但应付个人服务器的日常需求已经足够了，这里顺手记录一下。

# 技术选型

整套方案用到的工具不多：

- **Ansible**：负责远程配置管理，直接走 SSH 连上机器执行任务
- **uv**：管理本地的 Python 环境。Ansible 本身是 Python 写的，我不想用 `brew install ansible` 或 `pip install ansible` 弄乱本机环境，所以用 `uv` 建了个项目级虚拟环境来装依赖
- **Docker Compose**：VPS 上的应用服务统一用容器部署

定下 Ansible 之前，我还在它和 Salt 之间纠结了一下——之前看 Cloudflare 的博客，印象里他们用的就是 Salt。不过 Salt 得在目标机器上装 minion agent，架构偏重，更适合管大规模集群。我手头就一台 VPS，Ansible 这种无 agent、直接连 SSH 就干活的方式明显轻巧得多，也不用多维护一个常驻组件。

# 项目结构

```text
my-servers/
├── ansible.cfg          # Ansible 配置（SSH 连接复用、pipelining 等）
├── inventory.yml        # 主机清单
├── setup.yml            # 主 playbook：系统初始化 + 服务部署
├── xxx.yml              # 各服务的 Docker Compose 文件
├── pyproject.toml       # Python 项目配置（声明 ansible 依赖）
└── uv.lock              # 依赖锁定文件
```

目录结构很扁平：各个服务的 Docker Compose 文件直接放在根目录，唯一的 playbook `setup.yml` 负责从头跑完系统初始化和服务部署。

# 环境搭建

本地用 `uv` 管理 Python 环境，在 `pyproject.toml` 里声明 Ansible 依赖：

```toml
# pyproject.toml
[project]
name = "my-servers"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = [
    "ansible>=13.3.0",
]
```

装好依赖之后，所有 Ansible 命令都通过 `uv run` 执行：

```bash
# 安装依赖
uv sync

# 运行 playbook
uv run ansible-playbook setup.yml
```

以后换台电脑，把仓库 clone 下来跑一次 `uv sync` 就能接着用，不用再重新折腾本机环境。

# 主机配置

要管理的机器定义在 `inventory.yml` 里：

```yaml
all:
  hosts:
    cloudcone:
      ansible_host: 72.18.xx.xx
      ansible_user: root
      ansible_port: 22
      ansible_ssh_private_key_file: ~/.ssh/cloudcone
```

连接 VPS 走的是 SSH 密钥认证。如果本地还没有密钥对，先生成一份，再把公钥传到机器上：

```bash
ssh-keygen -t ed25519 -f ~/.ssh/cloudcone -C "cloudcone"
ssh-copy-id -i ~/.ssh/cloudcone.pub root@72.18.xx.xx
```

配好之后就能免密登录了。以后要是再加机器，往 `inventory.yml` 的 `hosts` 下面添一组配置就行。

另外，`ansible.cfg` 里顺手开了两项 SSH 优化：

```ini
[ssh_connection]
# 复用 SSH 连接，避免每个 task 重新握手
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
# 用管道传输模块，减少一次 SFTP 往返
pipelining = true
```

Ansible 默认每跑一个 task 都要重新握手、传模块，task 一多就会显得很拖沓；把连接复用和 `pipelining` 打开之后，playbook 跑起来会快不少。

# Playbook 拆解

`setup.yml` 里主要干两件事：先把裸机环境收拾妥当，再把各个容器服务拉起来。

## 系统初始化

跑 playbook 之前有个前置步骤：先把目标机器重装成 Debian 13（Trixie）。Cloudcone 的后台面板目前还没有提供 Debian 13 镜像，我是直接用 [reinstall](https://github.com/bin456789/reinstall) 脚本重装的，它支持在任意 Linux 发行版上一键重装到指定版本的 Debian，挺省事的。

系统就绪后，剩下的初始化步骤就交给 playbook 自动完成了：

**1. 安装 Python3**

Ansible 的常规模块都依赖目标机器上的 Python，但有些精简版系统镜像默认没装，所以在 `pre_tasks` 里先用 `raw` 模块把 `python3` 补上：

```yaml
pre_tasks:
  - name: 安装 Python3（Ansible 依赖）
    ansible.builtin.raw: apt-get update && apt-get install -y python3
    changed_when: false
```

`raw` 模块不依赖远端 Python，直接通过 SSH 在远程 shell 里执行命令，刚好用来解决这个“鸡生蛋”的问题。

**2. 系统更新 + 基础软件包**

```yaml
- name: 更新 apt 缓存并升级所有包
  ansible.builtin.apt:
    update_cache: true
    upgrade: dist

- name: 安装基础包
  ansible.builtin.apt:
    name:
      - fail2ban
      - ca-certificates
      - curl
      - gnupg
    state: present
```

**3. 配置 fail2ban 防 SSH 爆破**

```yaml
- name: 配置 fail2ban SSH 防爆破
  ansible.builtin.copy:
    dest: /etc/fail2ban/jail.local
    content: |
      [sshd]
      enabled = true
      port = ssh
      backend = systemd
      maxretry = 3
      findtime = 600
      bantime = 3600
    owner: root
    group: root
    mode: "0644"
  notify: 重启 fail2ban
```

10 分钟内失败 3 次就封禁 1 小时，算是公网机器最基础的一道防护。

**4. 安装 Docker**

按 Docker 官方文档的方式配置软件源。Debian 13 已经没法再用旧的 `apt_key` 模块了，这里直接把 GPG 公钥下载到 `/etc/apt/keyrings/` 目录：

```yaml
- name: 添加 Docker 官方 GPG 密钥
  ansible.builtin.get_url:
    url: https://download.docker.com/linux/debian/gpg
    dest: /etc/apt/keyrings/docker.asc
    mode: "0644"

- name: 添加 Docker apt 仓库
  ansible.builtin.apt_repository:
    repo: >-
      deb [signed-by=/etc/apt/keyrings/docker.asc]
      https://download.docker.com/linux/debian
      {{ ansible_facts['distribution_release'] }} stable
    state: present
    filename: docker
```

软件源里用 `ansible_facts['distribution_release']` 自动读取系统代号，省得手动写死 `trixie`。

## 服务部署

各个服务的部署步骤完全一致，都是建目录、传 Compose 文件、拉起容器这三步：

```yaml
# 1. 创建部署目录
- name: 创建 XXX 部署目录
  ansible.builtin.file:
    path: /opt/xxx
    state: directory
    mode: "0755"

# 2. 复制 Docker Compose 文件
- name: 复制 Docker Compose 文件到远程
  ansible.builtin.copy:
    src: xxx.yml
    dest: /opt/xxx/docker-compose.yml
    mode: "0644"

# 3. 启动服务
- name: 启动 XXX 服务
  community.docker.docker_compose_v2:
    project_src: /opt/xxx
    state: present
    pull: always
```

这里加了 `pull: always`，每次执行都会顺手拉取最新镜像；启动容器则用了 Ansible 的 `community.docker.docker_compose_v2` 模块，比直接调 `shell: docker compose up -d` 更稳妥，模块本身做好了幂等处理，反复执行也不会有副作用。

以后要加新服务也是同一个套路：在项目根目录放好 `<service>.yml`，再往 `setup.yml` 里照抄这三步、改个名字就行。

## 目前部署的服务

| 服务 | 用途 | 端口 |
|---|---|---|
| New-API | LLM API 网关，聚合多家大模型 API | 3000 |
| Claude2API | Claude 代理 | 8080 |
| RSSHub | RSS 订阅源生成 | 1200 |

# 日常使用

平时常用的命令就这几条：

```bash
# 从零初始化新 VPS，或全量同步配置与服务
uv run ansible-playbook setup.yml

# 只部署某个服务（从指定 task 开始往下跑）
uv run ansible-playbook setup.yml --start-at-task="创建 RSSHub 部署目录"

# 预检模式，只看变更不实际执行
uv run ansible-playbook setup.yml --check

# 测试主机连通性
uv run ansible all -m ping
```

如果只是改了某个服务的 Compose 文件，加个 `--start-at-task` 跳过去跑会快不少，不用从头把整个 playbook 跑一遍。

# 一条命令走天下

实际用下来，最省心的地方在于绝大多数操作最后都归到了同一条命令上：

```bash
uv run ansible-playbook setup.yml
```

不管是哪种场景，基本都是跑这一条：

- **换新 VPS**：买好机器、传上 SSH 公钥，把 `inventory.yml` 里的 IP 改掉，跑一遍就能从裸机直接拉起所有服务
- **加新服务**：写好 Compose 文件、在 `setup.yml` 里补上对应的 task，跑一遍就上线了
- **更新现有服务**：镜像用的都是 `latest` tag，连配置文件都不用动，直接跑一遍，`pull: always` 就会自动拉下新镜像并重建有更新的容器

因为 Ansible 的模块大多具备幂等性，已经就绪的步骤会自动跳过，真正执行的只有发生变化的部分。平时既不用担心重复跑会搞乱环境，也不用记着“上次改到哪一步了”，随手跑一遍就行。

# 总结

说到底，这套方案的核心思路就是**把服务器配置当代码来管**：所有配置改动都有 Git 记录可查，平时改完提交、跑一下 playbook 就生效；真碰上 VPS 挂了，换台新机器跑同一条命令就能把所有服务原样拉起来。

对于手头只有一两台 VPS 的个人用户来说，完全没必要去折腾 Kubernetes 那套复杂的东西，Ansible 配上 Docker Compose 就足够好用了。
