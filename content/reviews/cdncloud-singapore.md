---
title: CDNCloud 新加坡 1核1G 5M 测评：IP 质量好，但 $12/月不便宜
short: CDNCloud · 新加坡
description: CDNCloud 新加坡 1核/1G/30G/5M 实测：原生 IP 低风险、流媒体与 AI 全解锁、三网晚高峰延迟与回程、双工具硬件交叉验证。样本 1 台。
date: 2026-12-30
score: 6.5
verdict: 谨慎
tags: ["新加坡", "CDNCloud", "原生IP"]
categories: ["建站外贸"]
facts: 原生新加坡 IP 低风险 · 流媒体/AI 全解锁 · 电信上海 68ms 0% 丢包 · 带宽实测约 5Mbps
fit: 需要新加坡原生 IP 解锁的用户
plan: CDNCloud · 新加坡（套餐名未提供）
specs: 1 核 / 1G / 30G / 5M 带宽 / 1 IPv4
price: $12/月
price_full: $12/月（商家提供价格，核对日期 2026-12-30；续费价未核实）
cpu: 289（FeatherProbe 单核分，配额受限）
loss: 主力方向 0%，移动北京 15%
route: 电信 163/CN2 · 联通 4837 · 移动 CMIN2/CMI
iprisk: 低（ScoreIP 30 分 Excellent）
source: 商家提供测试机
samples: 1 台，结论只对本样本负责
images: ["/images/cdncloud-singapore/benchmark.jpg"]
faq:
  - q: "CDNCloud 新加坡这台适合谁？"
    a: "适合冲着新加坡原生 IP、流媒体与 AI 解锁来的人。实测 ChatGPT、Netflix、YouTube、Disney+、TikTok 均可用，原生 IP 风险低。"
  - q: "$12/月值不值？"
    a: "只看硬件和带宽不值：1核1G、5M 带宽，CPU 配额受限。值的是 IP 质量，只为解锁可以考虑，为性能别买。总分 6.5，结论谨慎。"
  - q: "晚高峰到国内延迟怎么样？"
    a: "2026-12-30 晚高峰实测：电信上海 67.9ms、广州 44.6ms，联通广州 50.7ms，移动上海 72.2ms、广州 48.9ms，均 0% 丢包；移动北京 119.2ms 且 15% 丢包，北方移动方向明显弱。"
  - q: "IP 地区到底是新加坡还是香港？"
    a: "口径分裂：部分服务认香港（Netflix 跳港区、YouTube 显示 HK），ChatGPT 出口定位新加坡。解锁是真的，地区标签不统一。ScoreIP 复查 30 分 Excellent。"
  - q: "能建站吗？"
    a: "不推荐。5M 带宽小、CPU 单核配额约 20% 受限、4K 随机 IOPS 不到 900，跑数据库会难受。"
---

> 机器来源：商家提供测试机，非自购。测试日期 2026-12-30 晚（22:15–23:08，含晚高峰）。样本 1 台，不外推商家普遍水平。评分按[已公开公式](/methodology/)：网络 30% · 硬件 25% · IP 质量 20% · 稳定性 15% · 性价比 10%。

## 30 秒结论

- 总分 **6.5 / 10**：网络 7.0 · 硬件 5.5 · IP 质量 8.5 · 稳定性 6.0（暂定，见下）· 性价比 4.5
- 适合：冲着新加坡原生 IP、流媒体与 AI 解锁来的人
- 不适合：建站跑服务、需要大带宽或强 CPU 的人——5M 带宽和受限的单核配额是硬伤
- 值不值：$12/月买 1核1G 5M，硬件和带宽都不值这个价；值的是 IP 质量。只为解锁可以考虑，为性能别买

## 开箱核对

| 项目 | 标称 | 实测 |
|---|---|---|
| CPU | 1 核 | 1 核 Common KVM @2.0GHz，AES-NI 关闭；benchmark 提示可见 CPU 配额约为单核的 20%、组内共享 |
| 内存 | 1G | 973 MiB，无 Swap |
| 硬盘 | 未提供 | 30G（可用 29G） |
| 带宽 | 5M | 下载 4.88 Mbps / 上传 6.43 Mbps（FeatherProbe）；独立测速下载约 4.9 Mbps、上传约 6.2 Mbps，与标称对得上 |
| IP | 1 IPv4 | 1 个 IPv4，无 IPv6 |
| 系统 | Debian 12 | Debian 12，内核 6.1.0-59-cloud-amd64，KVM |

## 硬件实测（双工具交叉验证）

| 项目 | FeatherProbe benchmark | YABS / 独立命令 |
|---|---|---|
| CPU 单核 | 289 分（受限），运算 28.9M ops/s | OpenSSL AES-256-GCM 约 50.6 MB/s（16K 块） |
| 内存拷贝 | 1,219 MiB/s | dd 内存拷贝约 12.6 GB/s（口径不同，并列不合并） |
| 磁盘顺序 | 读 274 MiB/s · 写 66 MiB/s | dd 顺序写 110 MB/s |
| 磁盘 4K 随机混合 | — | 读 3.52 MB/s（860 IOPS）· 写 3.55 MB/s（868 IOPS） |
| 磁盘 1M 混合 | — | 总计约 908 MB/s |

![FeatherProbe 硬件测评报告截图：下载 4.88 Mbps、上传 6.43 Mbps、延迟 32.8ms、环境分 260.16，提示 CPU 配额为单核 20%](/images/cdncloud-singapore/benchmark.jpg)

两套工具口径不同，分歧并列不取好看的。共同结论：4K 随机 IOPS 不到 900，跑数据库会难受；CPU 配额受限，单核性能只有同价位独享单核的一部分。探针 Agent 本机常驻内存约 420KB，对 1G 机器无负担。

## 网络实测（晚高峰 22:15）

服务器到大陆方向 ping（各 20 包）：

| 方向 | 延迟 | 丢包 |
|---|---|---|
| 电信上海 | 67.9 ms | 0% |
| 电信广州 | 44.6 ms | 0% |
| 联通广州 | 50.7 ms | 0% |
| 移动上海 | 72.2 ms | 0% |
| 移动广州 | 48.9 ms | 0% |
| 移动北京 | 119.2 ms | **15%** |

电信北京、联通北京/上海的测试 IP 不回 ICMP，记为未测到，不写成丢包。

回程线路（FeatherProbe 回程插件，13 个目标全返回）：电信走 163（广州方向 CN2 GIA），联通走 4837，移动走 CMIN2/CMI。独立 traceroute 佐证：电信上海经 59.43 段、联通经 219.158 段、移动经 223.120 段。不是三网全程高端线路，晚高峰主力方向延迟和丢包尚可，北方移动方向明显弱。

![FeatherProbe 回程线路报告截图：已到达 13/13，北京电信 75.55ms、上海电信 68.07ms、广州电信 44.81ms、北京联通 4837 84.63ms](/images/cdncloud-singapore/route.jpg)

平峰数据未测，不拿晚高峰数据冒充全天。

## 流媒体与 AI 解锁

FeatherProbe 流媒体与 AI 插件判定（出口地区新加坡）：ChatGPT、Netflix、YouTube、Disney+、TikTok 均可用。独立请求佐证：Netflix 跳转港区页面、YouTube 地区显示 HK、ChatGPT 出口定位 SG——**地区口径分裂**：部分服务认这 IP 是香港，部分认新加坡。解锁是真的，地区标签不统一，介意地区一致性的自己权衡。无 IPv6，IPv6 解锁未测（不适用）。

![FeatherProbe 流媒体与 AI 检测报告截图：页面可达 9、访问受限 0，Netflix 公开页可达、请求国家香港](/images/cdncloud-singapore/streaming.jpg)

## IP 质量（多源并列）

| 来源 | 判定 |
|---|---|
| ScoreIP | 首查 39 分 Standard；2026-12-30 23:36 公开查询复查 30 分 Excellent，ASN AS153656，Operator/Usage 均 Unknown，代理检测结论需 credits 未公开 |
| FeatherProbe ipquality | 原生 IP，风险低，地区新加坡 |
| ipinfo | 新加坡，AS153656 OWGELS |
| ip-api | 香港，hosting=true，proxy=false |
| proxycheck.io | 香港，Business，proxy=no |

![FeatherProbe IP 质量报告截图：新加坡 SG、AS153656，ScoreIP 风险分 39、FFraud 35，分类有分歧](/images/cdncloud-singapore/ipquality.jpg)

分歧如实写：地理定位新加坡/香港两派，机房属性多源一致（hosting/Business），代理判定一致为否。ScoreIP 首查 39 分、复查 30 分 Excellent，两个数都照发不修饰。

## 稳定性

长期稳定性未测。测试当晚探针持续在线，机器 uptime 约 1.5 小时（新开机器）。稳定性分 6.0 为暂定中性分，连续监控满 7 天后更新本篇并留记录。

## 优缺点

优点：原生 IP 风险低、解锁全、三网晚高峰主力方向 0 丢包、带宽标称与实测一致。
缺点：$12/月价格偏高；5M 带宽小；CPU 配额受限、AES-NI 关闭；4K 随机 IOPS 低；无 IPv6；IP 地区口径分裂；移动北方方向丢包。

## 常见问题

**CDNCloud 新加坡这台适合谁？**

适合冲着新加坡原生 IP、流媒体与 AI 解锁来的人。实测 ChatGPT、Netflix、YouTube、Disney+、TikTok 均可用，原生 IP 风险低。

**$12/月值不值？**

只看硬件和带宽不值：1核1G、5M 带宽，CPU 配额受限。值的是 IP 质量，只为解锁可以考虑，为性能别买。总分 6.5，结论谨慎。

**晚高峰到国内延迟怎么样？**

2026-12-30 晚高峰实测：电信上海 67.9ms、广州 44.6ms，联通广州 50.7ms，移动上海 72.2ms、广州 48.9ms，均 0% 丢包；移动北京 119.2ms 且 15% 丢包，北方移动方向明显弱。

**IP 地区到底是新加坡还是香港？**

口径分裂：部分服务认香港（Netflix 跳港区、YouTube 显示 HK），ChatGPT 出口定位新加坡。解锁是真的，地区标签不统一。ScoreIP 复查 30 分 Excellent。

**能建站吗？**

不推荐。5M 带宽小、CPU 单核配额约 20% 受限、4K 随机 IOPS 不到 900，跑数据库会难受。
