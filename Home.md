# N60 Pro 固件 · 交接索引

**磊科 Netcore N60 Pro（2GB RAM＋128MB NAND）定制固件**，基于 **ImmortalWrt 25.12.2 / Linux 6.12.103**。

**更新日期：2026-11-14（北京时间）**。本页为索引；构建默认与设备现状分别记录，历史日志不代表当前配置。

## 快速状态

| 项 | 镜像 / 仓库 | 当前设备 |
| --- | --- | --- |
| 系统 / 内核 | 25.12.2 / 6.12.103 | 同版本系列，实机 r38135-0c4cd0f9920a |
| 管理入口 | https://192.168.6.1；证书失败时保留 HTTP | HTTPS 可访问 |
| WAN | 接上级路由器使用 DHCP | 中兴拨号，N60 Pro DHCP |
| 代理 | OpenClash＋滚动 Smart 构建核心，默认关闭 | 普通 Meta alpha-gbc76c13、redir-host，运行中 |
| 监控 | Bandix、collectd 默认启用 | 运行中 |
| 存储 | 支持 USB/UAS 与多文件系统 | 约 457GiB ext4，/mnt/sda1 |
| NAS | 不预置私人租约 | 192.168.6.100，nas.q88p.cc |
| 自动构建 | 每天 01:00 触发；指纹命中会跳过编译 | 云构建不自动刷入设备 |

## 专题页

| 页面 | 内容 |
| --- | --- |
| **[Requirements](Requirements)** | 硬件、保留/移除功能、默认启停、分流意图 |
| **[Build-and-Release](Build-and-Release)** | 源码、缓存、指纹、下载、验证边界与已知缺口 |
| **[Flash-and-First-Boot](Flash-and-First-Boot)** | FIT/UBI 兼容、首启默认、目录重建与验证 |
| **[OpenClash](OpenClash)** | 普通 Meta 现状、三级 AI 兜底、DeepSeek、DNS、自动更新 |
| **[Network-and-Wireless](Network-and-Wireless)** | 中兴上级、IPv6、无线、硬盘与游戏 |
| **[Operations](Operations)** | 计划任务、日志、私有备份和回退 |
| **[Troubleshooting](Troubleshooting)** | 排障、历史编译错误、证据与风险 |
| **[Changelog](Changelog)** | 按日期倒序的变更记录 |

## 最近确认

- 用户确认当前配置减少 LOL 延迟与卡顿，保留游戏直连与现有核心模式。
- AI 恢复 DMIT 美区 AI/家宽 → DMIT 其他美区 → Combined 美区三级兜底。
- DeepSeek 使用在线规则集直连，相关域名使用国内直连 DNS。
- 当前规则独立更新，不使用的 GEO 数据库自动更新保持关闭。
- 核心在闪存真实目录，providers/rules 在内存盘；不再把整个 OpenClash 目录链接到硬盘。
- Wiki 实际存在，GitHub API 的某次 404 不能证明 Wiki 不存在。

## 边界

公开仓库与 Wiki 不放密码、订阅完整链接、控制器密钥、设备 MAC、硬盘 UUID、私人配置或备份。旧文档曾包含 MAC/UUID，本次从当前正文移除；普通提交不擦除 Git 历史。私人备份仍只在用户设备保存。

本项目为个人定制构建工程，不是 ImmortalWrt 官方发布镜像。文档整理不等于修改固件、触发编译或刷机。
