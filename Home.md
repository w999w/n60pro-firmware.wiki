# N60 Pro 固件 · 交接索引

磊科 Netcore N60 Pro（2GB RAM＋128MB NAND）定制固件，基于 ImmortalWrt 25.12.2 / Linux 6.12.103。

更新日期：2026-12-09（北京时间）。本页为索引；构建默认与设备现状分别记录。

## 快速状态

| 项 | 值 | 说明 |
| --- | --- | --- |
| 系统 / 内核 | 25.12.2 / 6.12.103 | ImmortalWrt r38135-0c4cd0f9920a |
| 管理入口 | https://192.168.6.1 | HTTP 自动跳转；自签证书首次需信任 |
| WAN | DHCP | 接上级路由器 |
| 代理 | OpenClash **0.48.002**（内置），默认关闭 | 首次需在 LuCI 手动启用一次 |
| 代理内核 | 官方 meta 包（内置，约 13.4 MB） | /etc/openclash/core/clash_meta |
| 控制面板 | Metacubexd v1.278.1、Zashboard v3.30.0（内置） | 刷机即为最新 |
| 监控 | Bandix、collectd 默认启用 | Bandix 数据优先写外盘 |
| 存储 | 支持 USB/UAS 与多文件系统 | 典型挂载 /mnt/sda1 |
| NAS | 不预置私人租约与域名 | 运行时另行配置 |
| 自动构建 | 每天 01:00 触发，指纹命中跳过 | 指纹额外包含解析出的内核版本 |

## 关键约束：overlay 只有 56.7 MiB

除了只读的 squashfs，唯一的可写分区就是 overlay。历史上在运行期安装 OpenClash 插件（约 20 MiB）、更新内核（约 13 MiB）、下载面板（约 5 MiB），会写满 overlay；UBIFS 空间耗尽后写入失败，表现为重启后配置丢失、甚至无法启动。

现在把四个大件直接编进 squashfs：

| 组件 | 运行期安装代价 | 现状 |
| --- | --- | --- |
| OpenClash 插件 | 约 20 MiB | 编入固件，占用 0 |
| Mihomo 内核 | 约 13 MiB | 编入固件，占用 0 |
| Metacubexd | 约 2.4 MiB | 编入固件，占用 0 |
| Zashboard | 约 2.8 MiB | 编入固件，占用 0 |

注意：内置不等于永久免疫。运行期再次在线升级，仍会 copy-up 回 overlay。维持"零占用"只能靠重新刷固件。

## 专题页

| 页面 | 内容 |
| --- | --- |
| Requirements | 硬件、保留/移除功能、默认启停、分流意图 |
| Build-and-Release | 源码锁定、指纹、内核来源、下载与验证边界 |
| Flash-and-First-Boot | FIT/UBI 兼容、首启默认、不保留配置的理由 |
| OpenClash | 插件与内核版本、规则与 DNS、分组策略、更新机制 |
| Network-and-Wireless | 上级路由、IPv6 relay、无线与 160MHz/DFS |
| Operations | 计划任务、日志、私有备份与回退 |
| Troubleshooting | 排障决策树、overlay 写满、历史编译错误 |
| Changelog | 按日期倒序的变更记录 |

## 最近确认

- OpenClash 0.48.002、Mihomo 官方 meta 内核、Metacubexd v1.278.1、Zashboard v3.30.0 均编入固件，运行时不再占用 overlay。
- 构建指纹现在额外解析当前内核版本，避免"指纹命中但内核已变"的静默偏差。
- 刷机建议不保留配置：rootfs_data 会重建，顺带清除历史写入中断残留的坏页。
- Bandix 数据目录优先使用已挂载硬盘，无盘时回退内存盘。

## 边界

公开仓库与 Wiki 不保存密码、订阅完整链接、控制器密钥、设备 MAC、硬盘 UUID、私人分流配置或备份。

本项目为个人定制构建工程，不是 ImmortalWrt 官方发布镜像。文档整理不等于修改固件、触发编译或刷机。
