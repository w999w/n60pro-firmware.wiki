# 需求与范围

> 当前需求基线：2026-11-14。构建见 [Build-and-Release](Build-and-Release)，设备代理见 [OpenClash](OpenClash)。

## 目标与硬件

| 项目 | 值 |
| --- | --- |
| 机型 | Netcore N60 Pro，2GB RAM＋128MB NAND |
| 平台 | MediaTek Filogic / ARM64，官方 mt76 无线方案 |
| 系统 / 内核 | ImmortalWrt 25.12.2 / Linux 6.12.103 |
| 管理地址 | https://192.168.6.1，自签证书；证书生成失败时不强制跳转 |
| 镜像 | squashfs-sysupgrade.itb，FIT/UBI |
| WAN | DHCP，上级中兴拨号；不配置 N60 Pro PPPoE |
| 时区 | Asia/Shanghai |

拓扑：入户光纤 → 光猫 → 中兴路由器 → N60 Pro → 电脑、手机、NAS。外接约 500GB 硬盘不等于板载闪存。

## 功能清单

| 类别 | 当前构建保留 |
| --- | --- |
| 管理 | 中文 LuCI、Argon、iStore、uhttpd HTTPS |
| 代理 / DNS | OpenClash、ARM64 Mihomo Smart 构建核心、dnsmasq-full |
| 驱动 | 网口、交换机、Wi-Fi、USB3、UAS、按键与 LED 配套驱动 |
| 存储 | block-mount、automount、ext4/exFAT/VFAT/NTFS3/Btrfs、hd-idle |
| 监控 | Bandix、LuCI Statistics、collectd CPU/内存/接口/负载/磁盘模块 |
| 性能 | 官方驱动及 nft 流量卸载组件，不承诺额外增加运营商带宽 |
| 维护 | TaskPlan、nano、htop、tcpdump、curl、必要归档工具 |

## 明确不集成

AdGuard Home、MosDNS、SMB/ksmbd、Watchcat、DDNS、远程接入/VPN/异地组网/内网穿透、设备限速与上网时间控制、下载器、Docker、媒体服务器。不因源码锁定文件仍有某插件条目，就认为它已选入镜像；以配置与产物 manifest 为准。

## 镜像默认与设备现状

| 项目 | 镜像首启设计 | 当前设备 |
| --- | --- | --- |
| OpenClash | 安装核心，enable=0，core_type=Smart | enable=1，普通 Meta alpha-gbc76c13，redir-host |
| Bandix / collectd | 开机启用 | 运行中 |
| hd-idle | 开机启用，sda 空闲 10 分钟 | 已启用；周期写入会唤醒硬盘 |
| TaskPlan | 安装但默认停用 | 已安装，运行状态需单独核对 |
| 私人订阅 / NAS租约 / 设备命名 | 不写入 | 仅设备私有配置 |

## 设备侧分流意图

- 日常国外流量共同使用 Combined 与 DMIT；节点数量和地区随订阅变化。
- AI：DMIT 美区名称含 AI **或** 家宽 → DMIT 其他美区 → Combined 美区；全不可用时 REJECT。
- 国内、游戏（国内及国际）、Apple、DeepSeek 直连；linux.do 走 Daily-Auto。
- 保留当前改善 LOL 延迟卡顿的设置，不因历史测速差异盲目切换核心。
- 节点每小时更新，在线规则每日更新；不使用的 GEO 数据库不重复更新。
- 详见 [OpenClash](OpenClash)。

## 参考与取舍

功能取舍参考 [N60 Pro 定制帖](https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=8464850&highlight=n60pro)，实际交付以本仓库包配置和 manifest 为准，不等同于帖子整套功能。监控采用 Bandix 与 Statistics；未引入需要额外内核或防火墙改造的 TurboACC 方案。
