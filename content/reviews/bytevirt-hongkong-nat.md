---
title: ByteVirt 香港 NAT 512MB ¥51/年测评：便宜是真便宜，性能也是真弱
short: ByteVirt · 香港 NAT
description: ByteVirt 香港 NAT 1核/512MB ¥51/年实测：测速峰值不低，但磁盘顺序写仅 2 MiB/s、回程 ICMP 受限、流媒体多项网络异常。样本 1 台。
date: 2026-12-30
score: 5.0
verdict: 谨慎
tags: ["香港", "ByteVirt", "NAT"]
categories: ["玩鸡"]
facts: ¥51/年 · 测速下载 39 Mbps · 磁盘写 2 MiB/s · 回程 ICMP 受限 · 流媒体多项异常
fit: 预算极低、只挂轻量服务的玩具机
plan: ByteVirt · 香港 NAT（套餐名未提供）
specs: 1 核 / 512MB / NAT 共享 IPv4
price: ¥51/年
price_full: ¥51/年（面板记录价格，核对日期 2026-12-31；续费价未核实）
cpu: 279（FeatherProbe 单核分，配额受限）
loss: 未测到（ICMP 受限）
route: 未识别（ICMP 受限，0/13）
iprisk: 中（ScoreIP 39 分）
source: 自有机器
samples: 1 台，结论只对本样本负责
images: ["/images/bytevirt-hongkong/streaming.jpg"]
faq:
  - q: "ByteVirt 香港 NAT ¥51/年适合谁？"
    a: "适合预算极低、只挂探针、机器人、轻量转发的玩具机需求，坏了不心疼。总分 5.0，结论谨慎。"
  - q: "性能怎么样？"
    a: "很弱。CPU 单核 279 分（配额约单核 20%），磁盘顺序写仅 2.1 MiB/s，装软件、写日志都会慢。只适合极轻量服务。"
  - q: "能解锁流媒体吗？"
    a: "基本不行。实测 Netflix、Disney+、Prime Video 网络异常，ChatGPT 返回 403；只有 YouTube、HBO Max、Spotify、TikTok 公开页可达。"
  - q: "回程线路怎么样？"
    a: "未测到。回程插件 13 个目标全部 ICMP 受限、已到达 0/13，不写成线路差，也不写成线路好。"
  - q: "IP 质量怎么样？"
    a: "分类四源四样：ScoreIP 39 分无分类，IP99 判机房云，FFraud 判住宅宽带，Ipto 判企业网络。代理判定一致未命中。"
---

> 机器来源：自有机器。测试日期 2026-12-31 00:07–00:10。样本 1 台，不外推商家普遍水平。评分按[已公开公式](/methodology/)：网络 30% · 硬件 25% · IP 质量 20% · 稳定性 15% · 性价比 10%。

## 30 秒结论

- 总分 **5.0 / 10**：网络 4.0 · 硬件 3.5 · IP 质量 6.0 · 稳定性 6.0（暂定）· 性价比 8.5
- 适合：一年 51 块挂个探针、机器人、轻量转发，坏了不心疼
- 不适合：建站、跑数据库、指望流媒体解锁——磁盘和网络判定都不支持
- 值不值：价格无可挑剔，性能对得起价格。推荐给玩具需求，不推荐给正经业务

## 开箱核对

面板显示：1 核 / 512MB / Rocky Linux 10.3 / 香港 / NAT 分组。硬盘容量与流量额度未核实，不编。无 IPv6 出口（插件检测连接失败）。

## 硬件实测

FeatherProbe benchmark（2026-12-31 00:07）：

| 项目 | 实测 |
|---|---|
| CPU 单核 | 279 分（受限，配额约单核 20%），运算 27.9M ops/s |
| 内存拷贝 | 15.9 MiB/s |
| 磁盘顺序读 / 写 | 7.0 MiB/s / **2.1 MiB/s** |
| 环境分 | 142.3 |

磁盘顺序写 2 MiB/s 是全篇最难看的数字，装软件、写日志都会慢。上一轮 benchmark 还出现过磁盘读取超时、部分完成。512MB 内存加这个磁盘，只适合极轻量服务。

## 网络实测

测速（Cloudflare 就近）：下载 39.4 Mbps（峰值 110）、上传 78.7 Mbps（峰值 229），延迟 60.4ms，抖动 23.0ms。分段速度波动大（下载 18–110 Mbps），共享带宽特征明显。

回程线路插件 13 个目标全部 ICMP 受限未返回，已到达 0/13——回程延迟与骨干网**未测到**，不写成线路差，也不写成线路好。

![FeatherProbe 回程线路报告截图：已识别 0/13、已到达 0/13，ICMP 探测受限](/images/bytevirt-hongkong/route.jpg)

## 流媒体与 AI 解锁

页面可达 5、访问受限 0、网络异常 13。Netflix、Disney+、Prime Video 为网络异常（DNS 非公网解析）；YouTube、HBO Max、Spotify、TikTok 公开页可达；ChatGPT 页面未知（HTTP 403）。IPv6 全部连接失败。指望它解锁流媒体的，结论是不行。

![FeatherProbe 流媒体与 AI 检测截图：Netflix/Disney+ 网络异常，YouTube/Spotify 公开页可达，ChatGPT 403](/images/bytevirt-hongkong/streaming.jpg)

## IP 质量（多源并列）

| 来源 | 判定 |
|---|---|
| ScoreIP | 39 分，无分类 |
| IP99 | 机房云 |
| FFraud | 住宅宽带，风险分 35，代理/VPN/Tor 未命中 |
| Ipto | 企业网络，代理/VPN/Tor 未命中 |
| IPInfo | 香港 HK，AS401443 |

分类四源四样，分歧如实写。代理判定一致未命中。

![FeatherProbe IP 质量报告截图：香港 HK、AS401443，分类有分歧，IP 已打码](/images/bytevirt-hongkong/ipquality.jpg)

## 稳定性

长期稳定性未测，暂定中性分。机器在面板持续在线，监控满 7 天后更新评分。

## 优缺点

优点：¥51/年极便宜；测速峰值不低；代理判定未命中。
缺点：磁盘写 2 MiB/s；内存拷贝低；回程测不到；流媒体多项异常；无 IPv6 出口；NAT 共享 IP 端口受限。

## 常见问题

**ByteVirt 香港 NAT ¥51/年适合谁？**

适合预算极低、只挂探针、机器人、轻量转发的玩具机需求，坏了不心疼。总分 5.0，结论谨慎。

**性能怎么样？**

很弱。CPU 单核 279 分（配额约单核 20%），磁盘顺序写仅 2.1 MiB/s，装软件、写日志都会慢。只适合极轻量服务。

**能解锁流媒体吗？**

基本不行。实测 Netflix、Disney+、Prime Video 网络异常，ChatGPT 返回 403；只有 YouTube、HBO Max、Spotify、TikTok 公开页可达。

**回程线路怎么样？**

未测到。回程插件 13 个目标全部 ICMP 受限、已到达 0/13，不写成线路差，也不写成线路好。

**IP 质量怎么样？**

分类四源四样：ScoreIP 39 分无分类，IP99 判机房云，FFraud 判住宅宽带，Ipto 判企业网络。代理判定一致未命中。
