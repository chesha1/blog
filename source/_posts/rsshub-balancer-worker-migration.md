---
title: 把 rsshub-balancer 搬回 VPS，保留 Workers 作为备用
date: 2026-09-25 00:00
excerpt: 接着《Cloudflare 的温柔陷阱》，记录把 rsshub-balancer 搬回 VPS 的改造：日常请求交给 VPS 上的 Node.js 处理，Cloudflare 留作入口、缓存与故障兜底
category: 云服务
tags:
  - Cloudflare
  - Workers
  - Node.js
  - RSSHub
  - Docker
mermaid: true
---

[rsshub-balancer](https://github.com/chesha1/rsshub-balancer) 是我写的一个 RSSHub 多实例转发小工具：请求进来后，优先挑已经有对应路由缓存的上游，失败了再自动换下一个。

之前它完全跑在 Cloudflare Workers 上，最近我把它搬回了 Oracle VPS，改成了 **VPS 为主、Workers 兜底** 的结构。日常请求由 VPS 上的 Node.js 常驻进程处理，用 Docker Compose 配合 Traefik 部署；Cloudflare 则留在最前面负责入口、缓存和静态资源，等 VPS 真挂了再由 Worker 临时顶上。

# 为什么还要留着 Worker

在 [Cloudflare 的温柔陷阱](/posts/cloudflare-gentle-trap/) 里，我聊过把后端全塞进 Cloudflare 之后遇到的账单问题和运行时限制。把日常计算挪回手头本来就空着的 VPS，最直接的好处是省下了 Workers CPU Time 和超额费用；而且有了一个真正的常驻进程，维护 Redis 长连接、内存缓存和后台定时任务也顺手得多。

没把 Worker 彻底拆掉，是因为这套代码本来就能在 Workers 上跑，留着做故障备用的维护成本几乎为零。再加上首页的静态资源和 Analytics Engine 的指标写入，继续放在边缘本来就很省事。

下面两张图是平时和故障切流后的请求走向。图里的 `Edge` 包含 Worker 和 Static Assets，`Origin` 是 VPS 上的 Node 服务；实线代表业务流量（平时为绿色，切流后为橙色），蓝色虚线是指标读写，紫色虚线是 Watchdog 启用后的健康探测与切流操作。

**正常状态：Origin 处理日常业务，Edge 托管首页与静态资源，并接收监控指标。**

```mermaid
flowchart TB
    User["RSS 阅读器 / 浏览器"] --> Entry["主域名<br/>Cloudflare 入口 / Routes"]

    subgraph Edge["Edge"]
        Assets["首页和静态资源<br/>Static Assets"]
        Ingest["指标接收接口<br/>POST /_internal/metrics/ingest"]
    end

    Cache["Zone Cache<br/>缓存符合条件的 Feed"]
    subgraph VPS["Origin · Oracle VPS"]
        Origin["Traefik → Node.js / Hono<br/>RSS / API<br/>健康检查 / 桑基图查询"]
    end
    Upstream["RSSHub 上游实例"]
    Analytics[("Analytics Engine<br/>国家 → 上游的请求指标")]
    Watchdog["Watchdog<br/>独立 Worker · 待部署<br/>每 3 分钟探测"]

    Entry -->|首页和静态资源| Assets
    Entry -->|RSS 与状态 / 统计接口| Cache
    Cache -->|未命中的 Feed / 实时接口| Origin
    Origin -->|转发 RSS 请求| Upstream
    Origin -.->|异步批量上传请求指标| Ingest
    Ingest -.->|通过 binding 写入| Analytics
    Origin -.->|SQL 查询桑基图统计| Analytics
    Watchdog -.->|检查主域名：健康 + RSS<br/>连续两次失败：切到 Edge| Entry

    classDef normal fill:#ecfdf5,stroke:#16a34a,color:#14532d
    classDef edge fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    classDef metrics fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    classDef control fill:#faf5ff,stroke:#9333ea,color:#581c87
    classDef common fill:#f8fafc,stroke:#64748b,color:#334155
    class Cache,Origin normal
    class Assets,Ingest edge
    class Analytics metrics
    class Watchdog control
    class User,Entry,Upstream common
    style Edge fill:#f8fbff,stroke:#93c5fd,color:#1e3a8a
    style VPS fill:#f0fdf4,stroke:#86efac,color:#14532d
    linkStyle 2,3,4 stroke:#16a34a,stroke-width:2.5px
    linkStyle 5,6,7 stroke:#2563eb,stroke-width:1.5px
    linkStyle 8 stroke:#9333ea,stroke-width:1.5px
```

健康检查、上游列表、缓存状态和首页桑基图的查询，都由当前负责业务的后端直接返回；只有指标写入始终要经过 Edge，因为得靠 Worker 的 binding 才能写进 Analytics Engine。

**故障切换后：业务请求改由 Edge 上的备用 Worker 接管，Watchdog 在后台持续探测 Origin 是否恢复。**

```mermaid
flowchart TB
    User["RSS 阅读器 / 浏览器"] --> Entry["同一个主域名<br/>catch-all Route 指向 Edge"]

    subgraph Edge["Edge"]
        Assets["同一份首页和静态资源<br/>Static Assets"]
        Cache["Workers Cache<br/>缓存符合条件的 Feed"]
        Backend["备用 Worker 后端（已接管）<br/>RSS / API<br/>健康检查 / 桑基图查询"]
        Ingest["指标接收接口仍保留<br/>POST /_internal/metrics/ingest"]
    end

    Upstream["RSSHub 上游实例"]
    Analytics[("Analytics Engine<br/>同一个指标数据集")]
    Watchdog["Watchdog<br/>独立 Worker · 待部署<br/>每 3 分钟探测"]
    Origin["Origin · 等待恢复<br/>固定源站入口<br/>Traefik → Node.js"]

    Entry -->|首页和静态资源| Assets
    Entry -->|RSS 与状态 / 统计接口| Cache
    Cache -->|未命中的 Feed / 实时接口| Backend
    Backend -->|转发 RSS 请求| Upstream
    Backend -.->|直接写入请求指标| Analytics
    Backend -.->|SQL 查询桑基图统计| Analytics
    Origin -.->|恢复后仍可批量上传指标| Ingest
    Ingest -.->|通过 binding 写入| Analytics
    Watchdog -.->|通过固定源站入口<br/>探测健康接口 + RSS| Origin
    Watchdog -.->|连续两次健康<br/>删除 catch-all Route<br/>业务切回 Origin| Entry

    classDef fallback fill:#fff7ed,stroke:#ea580c,color:#9a3412
    classDef edge fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    classDef metrics fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    classDef control fill:#faf5ff,stroke:#9333ea,color:#581c87
    classDef common fill:#f8fafc,stroke:#64748b,color:#334155
    classDef waiting fill:#f8fafc,stroke:#94a3b8,color:#475569,stroke-dasharray:5 5
    class Cache,Backend fallback
    class Assets,Ingest edge
    class Analytics metrics
    class Watchdog control
    class User,Entry,Upstream common
    class Origin waiting
    style Edge fill:#f8fbff,stroke:#93c5fd,color:#1e3a8a
    linkStyle 2,3,4 stroke:#ea580c,stroke-width:2.5px
    linkStyle 5,6,7,8 stroke:#2563eb,stroke-width:1.5px
    linkStyle 9,10 stroke:#9333ea,stroke-width:1.5px
```

因为前端页面一直托管在 Edge，调的又是同域名接口，切流时前端不需要改任何配置。就算 VPS 彻底失联，首页依然能正常打开；等备用 Worker 接管流量后，页面上的动态数据也会跟着恢复。

# 一份业务代码，两种运行时

做主备切换的前提是两边行为一致，我也不想为了兼容两个平台去维护两套差不多的代码。

好在后端本来就是用 Hono 写的，跨运行时很方便。我在仓库里拆了 `apps/origin` 和 `apps/edge` 两个入口，把路由、选路和上游刷新这些核心逻辑全收进共享的 `packages/server-core`。HTTP 转发统一用 [Hono Proxy Helper](https://hono.dev/docs/helpers/proxy)，Node 端只要套一层 `@hono/node-server` 把请求交给 `app.fetch` 就能跑。

两个入口只在启动时各自传入对应的 Redis 客户端和指标上报模块，其余代码完全共用。真正需要分开处理的，只有下面这几处运行时差异：连接管理、状态隔离和后台任务。

# Redis：连接可以复用，状态需要分开

## 连接管理

Workers 的 TCP socket [不能在全局创建并跨请求共享](https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/#considerations)，所以 Worker 这边只能每次查 Redis 时现建连接，用完即关；Node 这边就简单多了，进程内直接复用同一个 client，日常请求和后台定时刷新走的都是同一条长连接。

用长连接就得自己管断线重连。遇到连接超时时，Node 端会等正在执行的操作收尾后再重建连接；至于超时那一下不确定有没有写成功的命令，直接放弃、不自动重试，避免重复写入。

## 同一个 Redis，两套健康判断

主备后端连的是同一个 Redis / Valkey 实例，但 key 分别加了 `node:` 和 `worker:` 前缀，把状态隔离开。

这么做是因为 Oracle VPS 和 Cloudflare 边缘节点到各个 RSSHub 上游的网络环境不一样：VPS 连得上的实例，Worker 未必连得上，反过来也一样。如果两边共用一套健康状态，很容易互相误导。

加上前缀之后，两端平时各自探活、刷新列表、记录失败，互不干扰。切流时也不用迁移或清理 Redis 数据，切过去就能直接用；首页展示的候选列表，自然也是当前后端实际在用的那一份。

# 切流只动一条 Route

流量入口沿用了之前的 [Traefik + Cloudflare](/posts/traefik-cloudflare/) 方案：DNS 开橙云指向服务器，SSL 设为 Full (strict) 回源，再由 Traefik 转发给 Node 容器。主域名不变，RSS 阅读器里现有的订阅地址也不用改。

平时 Cloudflare 上只留三条指向 Worker 的 Route，专门接首页、静态资源和指标上报：

```text
rsshub-balancer.virworks.moe/
rsshub-balancer.virworks.moe/_assets/*
rsshub-balancer.virworks.moe/_internal/metrics/ingest
```

其他路径默认回源到 VPS 上的 Node。需要切到 Worker 兜底时，只要加一条覆盖全路径的 catch-all Route：

```text
rsshub-balancer.virworks.moe/* -> rsshub-balancer
```

等 Node 恢复正常，把这条规则删掉就切回去了，DNS、证书和 Redis 状态全都不用动。

# 计算搬走，缓存留在边缘

虽然计算挪回了 VPS，缓存还是继续放在 Cloudflare 边缘。平时回源走 Zone Cache，切到 Worker 后则走 Workers Cache。[这两套缓存本来就是互相独立的](https://developers.cloudflare.com/workers/cache/)，切流后直接各自重新预热就行。

普通的 RSS 请求通过 Cache Rule 开启边缘缓存，TTL 跟着源站返回的缓存头走；由于 query 参数会直接影响 RSSHub 输出的内容，Cache Key 里完整保留了查询参数。健康检查和前端的实时状态查询，则统一返回响应头禁止缓存：

```http
Cache-Control: no-store
Cloudflare-CDN-Cache-Control: no-store
```

# 指标还是留在 Analytics Engine

首页用来看流量走向的桑基图，底层数据继续存在 Analytics Engine 里。Node 没有 Worker 的指标 binding，没法直接写，所以会先把事件塞进内存队列，后台攒够一批再发往 Edge 的 ingest 接口，交给 Worker 代写（批量上传只是为了减少 HTTP 请求次数，落到库里依然是一条事件对应一个 data point）；等切到 Worker 自己处理业务时，就直接调 binding 写进同一个数据集。

指标上报的原则是不拖累正常的 RSS 转发，尽力而为就行。内存队列设了上限，写满了就丢掉旧数据；批量上传失败也不重试，整批直接丢弃，省得重试造成重复计数。反正桑基图只是看个大概的流量分布，丢一点数据完全无所谓。

上报内容也尽量克制：每条记录只存请求来源国家和最终落到的上游实例，够画图就行，payload 里不带用户 IP、Cookie 或完整请求头；Edge 上的 ingest 接口也用 WAF 限制了只放行 VPS 的出口 IP。另外，桑基图统计的只是没命中边缘缓存、真正走进后端选路的 RSS 请求，查询时会按 [`sum(_sample_interval)`](https://developers.cloudflare.com/analytics/analytics-engine/sampling/) 做采样修正。

# 故障切换得看业务真的能不能用

自动切流由一个独立的 `watchdog` Worker 负责。启用后每 3 分钟跑一次，它本身不连业务的 Redis，只负责探测服务状态和调 API 改 Route。

如果只查一个轻量的健康接口，很容易碰上“进程还活着，但转发已经坏了”的误判。所以探测分成了两层：先查 `/healthz`，要求至少有一个上游返回 2xx 且正文严格为 `ok`，同时核对响应里的应用来源标识；通过之后，再去实际请求 `/openai/news` 和 `/github/issue/DIYgod/RSSHub` 这两条路由。

这两次 RSS 请求都会绕过边缘缓存，不仅要返回 200 和正确的 XML 类型，正文也必须完整合法，并且至少能解析出一篇标题和链接非空的文章——碰到 HTML 错误页、空 Feed 或截断的 XML 都会直接判为失败。

探测地址也会跟着当前所处的状态变：

- **平时跑在 VPS 上时**：直接测用户访问的主域名，同一轮里连续两次失败，就加上 `/*` 的 catch-all 规则切到 Worker。
- **切到 Worker 之后**：如果继续测主域名，测到的其实是备用 Worker 自己。所以这时会改测一个不走 Worker、直通 VPS 源站的固定入口，只有连续两次探测恢复健康，才会删掉 catch-all 规则把流量切回 Node。

每次通过 Routes API 增删规则后，Watchdog 都会再读回配置确认一次；同时限制每轮最多切换一次，等下一轮再重新评估，避免状态来回抖动。

不过话说回来，主备两端连的还是同一个 Redis 和部分共同的 RSSHub 上游，所以这套方案主要兜底的是 balancer 自身运行环境（比如 VPS 掉线、容器异常）的故障。更多细节可以翻仓库里的[架构文档](https://github.com/chesha1/rsshub-balancer/tree/eb152db63c37318f10f3fd5b0145bbe87f9b0ad1/docs/worker-migration)。

# 实际效果

促使我动手搬家的直接原因，还是请求量涨上来了。用的人变多之后，近 30 天里 Worker 累计被调用了约 **603 万次**，日均约 **20 万次**。当时账单周期才过了大半个月，Workers Paid 套餐里包含的 CPU Time 额度就已经见底了。

![Cloudflare Workers 近 30 天调用量统计](/img/rsshub-balancer-worker-migration.png)

搬回 VPS 之后，同样的流量跑在常驻进程里，CPU 占用连 0.1 核都不到，内存也一直稳在 **100 MiB** 左右（下图橙色曲线）。对于一台本来就有空余资源的服务器来说，这点开销几乎没感觉。

![Oracle VPS 上的容器资源监控](/img/rsshub-balancer-worker-migration-vps.png)

我以前一直觉得 Cloudflare 的付费套餐很有性价比，实际跑下来才发现，像这种单次计算量不大、但全天持续有流量的小服务，全放在 Workers 上其实并不便宜。既然手头有现成的机器能轻松扛住，把日常流量搬回 VPS，对我来说还是划算多了。
