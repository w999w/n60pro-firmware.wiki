# 需求与范围

> 本页记录"要做什么、不要做什么"。构建与发布流程见 [Build-and-Release](Build-and-Release)，刷机见 [Flash-and-First-Boot](Flash-and-First-Boot)。

## 目标与硬件

为磊科 **Netcore N60 Pro 原厂 2GB RAM ＋ 128MB NAND** 编译通用固件。外接约 500GB 硬盘不等于板载闪存。

| 项目 | 值 |
| --- | --- |
| 平台 / 架构 | MediaTek Filogic / ARM64 |
| 系统版本 | ImmortalWrt 25.12.2（官方稳定标签） |
| 内核 | 6.12.103（与系统版本配套） |
| 源码提交 | <code>4fc16f2985a358bd43bb522e43f05395fcbd6ed5</code> |
| 管理地址 | <code>192.168.6.1</code>，LAN <code>192.168.6.0/24</code> |
| WAN | DHCP，接上级中兴路由器，由中兴拨号，不配置 PPPoE |
| 时区 | Asia/Shanghai |
| 无线方案 | 官方 mt76 驱动及设备配套无线固件 |
| 镜像格式 | 官方 FIT / UBI：<code>sysupgrade.itb</code> |

拓扑：光猫 → 中兴拨号 → N60 Pro → 电脑、手机、NAS。

## 功能清单

| 类别 | 要求 |
| --- | --- |
| 基础 | 中文 LuCI、Argon、iStore |
| 代理 | OpenClash＋Mihomo 核心；不重复安装多套代理 |
| DNS | AdGuard Home＋核心、MosDNS（注：AdGuardHome 已于 2026-11-10 移除） |
| 驱动 | 必要网口、交换机、Wi-Fi、USB、按键、LED 驱动 |
| 硬盘 | USB3、UAS、自动挂载、常见文件系统、SMB 局域网共享 |
| 监控 | CPU、内存、负载、温度、磁盘、网络接口、设备流量与带宽（Bandix） |
| 性能 | 兼容的官方驱动及流量卸载支持；不承诺突破宽带速度 |
| 维护 | TaskPlan、必要诊断工具 |

## 明确不做

DDNS、Lucky、远程接入/VPN、异地组网、内网穿透、上网时间控制、设备限速与带宽整形、下载器（Aria2/qBittorrent/yt-dlp 等）、Docker、媒体服务器、Watchcat（2026-11-10 卸载）。

基础 SSH 本地管理不等于 VPN 远程接入。

## 默认启停

| 状态 | 服务 |
| --- | --- |
| 默认启用 | 基础联网、路由器后台、iStore、Bandix 流量监控、collectd 系统统计 |
| 默认停用 | OpenClash、MosDNS、SMB/ksmbd、硬盘休眠、TaskPlan（OpenClash 现由设备侧手动启用） |

## 订阅结构（设备侧现状）

| 订阅 | 内容 | 节点数 |
| --- | --- | --- |
| <code>Combined</code> | 自建云服务器整合（"垃圾节点"） | 2（台湾家宽） |
| <code>DMIT</code> | 付费好订阅 | 8（香港专线 1、LAX 3、AI家宽 3、ATT家宽 1） |

- 高峰时段（18:00–24:00）关闭美日韩的策略**只作用于坏订阅**，好订阅不受影响，故 AI 链晚间不会失效
- 分流意图：AI/家宽优先 → 美国普通节点兜底；国内直连；国外走代理
- 详细实现见 [OpenClash](OpenClash)

## 参考与取舍

参考 <https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=8464850&highlight=n60pro>。作者为收费私人定制、无源码；表格分 512MB＋128MB、2GB＋128MB、2GB＋512MB 三档，按中间列取舍。

使用 Bandix ＋ LuCI Statistics 覆盖监控，未集成旧 wrtbwmon。第三方 TurboACC 常需替换防火墙/内核补丁，未引入，保留官方 nft 流量卸载组件。
