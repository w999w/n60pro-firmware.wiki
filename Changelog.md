# 变更记录

> 按时间倒序。详细方案见各专题页：[Requirements](Requirements)、[Build-and-Release](Build-and-Release)、[Flash-and-First-Boot](Flash-and-First-Boot)、[OpenClash](OpenClash)、[Network-and-Wireless](Network-and-Wireless)、[Operations](Operations)、[Troubleshooting](Troubleshooting)。

## 2026-11-14

| 范围 | 变更与验证 |
| --- | --- |
| 设备 | 用户确认当前设置减少 LOL 延迟卡顿，保留 Meta、redir-host 与游戏直连 |
| AI | 恢复三级美区回退；运行 API 当时显示 Combined 美区 20 节点，优先第一档 |
| DeepSeek | 接入在线规则集，补 deepseeksvc.com，三个相关后缀使用国内直连 DNS |
| 验证 | 配置 -t 通过；运行配置、AI 组、DeepSeek/NAS HTTP 200；未模拟全部出口故障 |
| 文档 | 按原专题格式重整 README/Wiki；区分镜像默认与设备现状；移除正文私人标识 |

## 2026-11-11 至 11-13（交接记录）

- #38 完整编译及 nightly 发布成功；#39–#41 实际跳过 Compile/Collect。
- 仓库新增 HTTPS、数据目录助手、hd-idle 自启；核心恢复闪存真实目录，去掉种子副本。
- 设备补充命名、LED 与无盘启动钩子，详情见交接报告摘要和对应专题；不保证全部写入镜像。
- 排查网页慢曾改 Smart 为 url-test 并回滚 mux；普通 Meta 替换原因未确认。

## 2026-11-10

| 时间（CST） | 变更 |
| --- | --- |
| 15:43 | <code>cb77d82</code>：默认 LAN 改为 <code>192.168.6.1</code>；Bandix 固定 <code>tc_backend=netlink</code>；Dropbear 改 <code>DirectInterface=lan</code> |
| 15:51 | 预检 #16 通过：392 包、零重复定义、零缺失依赖 |
| 15:52 | 自动触发编译 #17 |
| 16:05 | <code>fa0295</code>：行尾归一化为 LF；新增 <code>.gitattributes</code> |
| 16:08 | <code>01a666d</code>：README 补「首启默认值」与「变更记录」 |
| 17:46 | #17 编译成功（1:54:28），产物 SHA256 <code>7a575e8f…</code> |
| 18:23 | 设备刷入 #17 产物；OpenClash 内核换回 Smart 构建（<code>gbc76c13 → alpha-smart-gdaf3ad0</code>） |
| 18:27 | 插件升级 <code>0.47.156 → 0.48.002</code>（本机下载 apk 后安装） |
| 18:28 | 恢复 OpenClash UCI 与配置；7 端口监听；透明代理验证通过 |
| 18:30 | 无线改为 <code>WIFI-2.4G</code> / <code>WIFI-5G</code>（sae-mixed）；IPv6 relay 生效；NAS 固定 <code>192.168.6.100</code> |
| 19:05 | dnsmasq 增加 <code>nas.q88p.cc</code> 静态记录；DHCP 池改 110–249 |
| 19:15 | OpenClash <code>policy-priority</code> 改为 <code>DMIT:3</code>；删除 AI 空壳组与 provider |
| 19:25 | 删除 3 个未使用 geodata 文件、关闭 5 个 geodata 开关、cron 精简至 4 条 |
| 19:30 | 卸载 AdGuardHome（设备 ＋ 构建配置） |
| 19:35 | 日志归档系统上线（每天 04:00，保留 365 天） |
| 19:40 | fstab 改 UUID 固定挂载；补 <code>/etc/n60-direct-dns.conf</code> |
| 19:43 | 重启验证：挂载 12 秒完成、OpenClash 28 秒启动，功能全绿 |
| 19:50 | 关闭硬件流量卸载，保留软件卸载；Bandix 统计恢复准确 |
| 19:52 | 开启 <code>packet_steering</code>（rps_cpus=f）；socket 缓冲提至 4 MB |
| 19:56 | DNS <code>min_cache_ttl</code>/<code>use_stale_cache</code> 改为 300（核实 dnsmasq 不缓存，实际无作用） |
| 20:05 | 5G 试切 149 段，实测更拥塞，回滚至 36 |
| 20:10 | 5G 改为 HE160（36 段，含 DFS 52–64）；启用 mu_beamformer / noscan / disassoc_low_ack |
| 20:14 | 配置备份由 /tmp 转存到外置盘 |
| 20:20 | wiki 拆分为 8 个专题页 ＋ Home 索引 |

## 2026-11-09

| 时间 | 变更 |
| --- | --- |
| 10:04 | 推送预检 #14 成功 |
| 11:13 | 完整构建 #15 成功（<code>bf21eada</code>），产物 <code>n60pro-25.12-2gb-15</code> |

## 2026-11-08

| 时间 | 变更 |
| --- | --- |
| 15:12 | 整机备份 <code>N60Pro-20261108-151125</code>（mtd、overlay、system-config） |
| 20:28 | 预检 #10 失败 |
| 21:02 | 预检 #11 失败（虚拟包误报） |
| 21:08 | 预检 #12 成功 |
| 21:18 | 完整构建 #13 失败（AdGuard 路径冲突），随后 <code>bf21ead</code> 修复 |
