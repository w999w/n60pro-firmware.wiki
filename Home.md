# N60 Pro 固件 · 交接索引

**磊科 Netcore N60 Pro（2GB RAM）定制固件**。基于 ImmortalWrt 25.12.2 / Linux 6.12.103，GitHub Actions 每天 01:00 自动构建。

**更新日期：2026-11-14（北京时间）**。本页是索引，具体内容按专题分页。

---

## 快速状态

| 项 | 值 |
| --- | --- |
| 固件 | ImmortalWrt 25.12.2 <code>r38135-0c4cd0f9920a</code>，内核 6.12.103 |
| 管理地址 | <code>192.168.6.1</code>（LAN <code>192.168.6.0/24</code>） |
| 无线 | 2.4G <code>WIFI-2.4G</code> / 5G <code>WIFI-5G</code>，sae-mixed；5G 为 160MHz |
| 代理 | OpenClash 0.48.002 ＋ Meta alpha-gbc76c13，redir-host 规则模式，开机自启 |
| NAS | 飞牛 fnOS，<code>192.168.6.100</code>，内网域名 <code>nas.q88p.cc</code> |
| 存储 | 外置 457GB 机械盘，fstab 按 UUID 挂载到 <code>/mnt/sda1</code> |
| 日志 | 每天 04:00 归档到 <code>/mnt/sda1/logs/</code>，保留 365 天 |

---

## 专题页

| 页面 | 内容 |
| --- | --- |
| **[Requirements](Requirements)** | 需求与范围：目标硬件、功能清单、明确不做的、两条订阅的结构与分流意图 |
| **[Build-and-Release](Build-and-Release)** | 构建与发布：关键文件、触发规则、指纹跳过机制、Actions 快照、接手顺序、兼容边界 |
| **[Flash-and-First-Boot](Flash-and-First-Boot)** | 刷机与首启：FIT/UBI 前提、刷写命令、首启默认值、刷机后验证清单、软链拓扑 |
| **[OpenClash](OpenClash)** | 代理配置：版本与模式、代理组、AI 链路、规则与 DNS、更新机制、优化记录、常见现象 |
| **[Network-and-Wireless](Network-and-Wireless)** | 网络与无线：接口地址、IPv6 relay、无线设置与 160MHz/DFS、挂载、转发性能参数 |
| **[Operations](Operations)** | 运维手册：4 条定时任务、日志归档、备份与回滚点、常用命令、日常检查清单 |
| **[Troubleshooting](Troubleshooting)** | 故障与排查：排障决策树、构建故障记录、工程卫生、已知无害日志、健康基线 |
| **[Changelog](Changelog)** | 变更记录：按日期倒序的完整时间线 |

---

## 三条容易误判的"正常现象"

1. **重启后 5G 晚约 60 秒出现** —— 160MHz 覆盖了 DFS 信道 52–64，hostapd 需先做雷达检测（CAC）。2.4G 正常可用。
2. **5G 偶尔消失 30–60 秒** —— 检测到雷达后按法规静默让出信道，会自动恢复。
3. **日志里的 <code>mtk_soc_eth IRQ</code> / <code>collectd rrd</code> / <code>block fstab</code> 报错** —— 上游噪音，逐条说明见 [Troubleshooting](Troubleshooting)。

---

## 边界

公开仓库与 Wiki **不放**账号密码、机场订阅、控制器密钥、MAC、UUID、私人配置或备份。私人订阅与 NAS 设置另行私下迁移。

本 Wiki 为个人定制构建工程的交接文档，不是 ImmortalWrt 官方发布说明。
