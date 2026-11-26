---
title: Singtel 预付卡在中国大陆无服务，如何恢复网络和接收短信
date: 2026-07-18 00:00
excerpt: 手头的 Singtel Prepaid 到中国大陆后直接显示“无服务”、收不到短信？记录靠购买漫游流量恢复信号的操作步骤，顺便聊聊背后的 3G 退网原因
category: 生活
tags:
  - Singtel
  - 漫游
  - 预付卡
---

手头有一张新加坡 Singtel Prepaid 手机卡，平时还要留着收短信和验证码。结果到了中国大陆之后，明明卡还在有效期内，手机却直接显示“无服务”，短信自然也全断了。

后来试着在 `hi!App` 里买了个覆盖中国大陆的 `5G+ Ultimate Plan`，套餐一生效，手机很快重新搜到了信号，流量和短信也跟着恢复了。

按理说收短信本来不需要买流量包，为什么没开数据漫游的时候，这张卡连移动网络都注册不上？

# 先说解决办法

如果你的 Singtel 预付卡在中国大陆也显示“无服务”，直接按下面几步操作就行：

1. 打开 `hi!App`，**先不要点登录**——卡还在“无服务”状态，收不到验证码，走登录流程只会卡进死循环
2. 直接点主界面左下角的 `Top up services`
3. 选一个包含中国大陆漫游流量的套餐买下即可

买的时候注意避开几个容易踩的坑：

- **只往主账户充话费没用**：充进去的只是账户余额，不买漫游套餐照样没信号
- **别把 IDD 当成数据漫游**：IDD 是国际长途通话服务，不含漫游流量，单买它解决不了无服务的问题
- **买 Data Roam 前看清适用地区**：有些漫游包的覆盖范围比较窄，下单前记得点开目的地列表，确认里面有 `China`

目前最便宜的选项就是前面提到的 S$15 `5G+ Ultimate Plan`，它自带的 `APAC data (20 destinations)` 覆盖了中国大陆。

# 为什么买了流量套餐，短信也跟着恢复了

翻了一下 Singtel 的[预付卡官方支持页面](https://www.singtel.com/personal/support/prepaid-cards)，里面的规则写得挺明白：

- 在海外使用 Singtel Prepaid（包括漫游收发消息），需要先购买并激活 `hi!DataRoam` 漫游套餐
- 海外收短信免费，目前暂不支持在海外直接发普通短信
- 漫游时能不能收到短信，取决于当地还有没有可用的 3G 网络

其中关于 3G 的说明藏在页面折叠的 FAQ 里，点开 **“How can I send an SMS from my prepaid card while I am overseas?”** 这一条就能看到原话（[原文定位](https://www.singtel.com/personal/support/prepaid-cards#:~:text=Availability%20of%20incoming%20SMS%20while%20roaming%20is%20dependent%20on%203G%20network%20availability%20in%20the%20roaming%20country.)，2026 年 7 月 18 日核对）：

> Availability of incoming SMS while roaming is dependent on 3G network availability in the roaming country.

结合这次的经历，原因基本就串起来了：没开数据漫游套餐时，Singtel Prepaid 在海外只能靠当地的 3G 网络驻网收短信；一旦所在地区 3G 已经退网或信号太弱，手机就会直接“无服务”。买完覆盖中国大陆的漫游流量包后，这张卡获准接入当地的 4G/5G 漫游网络，信号、流量和短信也就一并回来了。

# 为什么现在越来越难收到 3G 信号

国内的 2G/3G 退网由各家运营商分省份、分批次推进（见[工信部 2023 年对 2G/3G 退网的公开回应](https://www.xinhuanet.com/2023-12/05/c_1130010291.htm)）。用工信部历年通信业统计公报里的基站总数减去 4G 和 5G 基站数，就能看出老基站退得有多快：

| 年份 | 移动电话基站总数 | 4G 基站 | 5G 基站 | 其余基站（2G/3G） |
| --- | ---: | ---: | ---: | ---: |
| [2020](https://www.miit.gov.cn/jgsj/yxj/xxfb/art/2021/art_f2e9a4844b964586bfea3977c2e1baf2.html) | 931 万 | 575 万 | 71.8 万 | 约 284.2 万 |
| [2024](https://www.miit.gov.cn/gxsj/tjfx/txy/art/2025/art_641c048c5d4f4e308098bf6c4e3dcb4a.html) | 1265 万 | 711.2 万 | 425.1 万 | 约 128.7 万 |
| [2025](https://www.miit.gov.cn/jgsj/yxj/xxfb/art/2026/art_bea806f4dd20457cb0158795cc210aa7.html) | 1287 万 | 719.2 万 | 483.8 万 | 约 84 万 |

从 2020 年底的近 285 万座降到 2025 年底的约 84 万座，五年缩水超过七成（70.4%），光 2025 一年就少了三分之一（34.7%）。而且这 84 万座里还包含不少留给物联网和老旧终端兜底的 2G 基站，真正还在跑的 3G 基站只会更少。

运营商急着关停老网络，算的主要是成本账和频谱账。绝大部分用户和流量早就转到了 4G/5G，继续同时维护四代网络，机房、设备、电费和人工都是不小的负担；再加上 2G/3G 占着穿透力强、覆盖广的低频段资源，把这些频段腾出来重耕给 4G/5G 划算得多（[GSMA 的 2G/3G 退网指南](https://www.gsma.com/newsroom/wp-content/uploads/NG.121-v3.0.pdf)总结的核心动因也是降低运维成本与频谱重耕）。

具体到三大运营商当年的 [3G 制式和频段](https://wap.miit.gov.cn/jgsj/wgj/kpzs/art/2021/art_9105abf8095d49bd9065c1b6ebb06d2a.html)，留给境外漫游卡的余地其实更小：

- **中国移动（TD-SCDMA）**：早年独家的国产制式，境外手机卡本来就用不上，移动在 2019 至 2020 年前后也基本把这套 3G 基站清退了
- **中国电信（cdma2000）**：和主流的 GSM/WCDMA 境外漫游卡制式不通；[2023 年工信部批准电信将 800MHz 频段重耕用于 5G](https://gxt.fujian.gov.cn/zwgk/ztjq/wxgl/pjtz/202308/t20230822_6234791.htm) 后，各地也陆续关停了这套老网络
- **中国联通（WCDMA）**：国际通用的 3G 制式，也是境外手机卡在国内唯一能指望的 3G 网络。不过随着[工信部在 2022 年底批准联通将 900MHz 频段重耕用于 5G](https://www.miit.gov.cn/jgsj/wgj/gzdt/art/2022/art_b3a8add59949469180d0045b0c2f2867.html)，加上 2100MHz 频段持续向 4G/5G 迁移，各地联通近几年也在分批减频、停掉 3G 服务

所以现在拿一张没开漫游包的 Singtel 预付卡回国，能不能收到短信基本全看当地联通的 3G 清退进度：有的城市室外还残存一点信号，换个区县、进个地铁或者回到室内就彻底断联了。既然国内唯一对口的联通 WCDMA 已经走到退网尾声，再遇到手机一直挂着“无服务”，反复开关飞行模式或折腾手动选网都没什么意义——直接在 `hi!App` 里买个覆盖中国大陆的漫游流量包，让手机切上 4G/5G 网络，信号和验证码马上就回来了。
