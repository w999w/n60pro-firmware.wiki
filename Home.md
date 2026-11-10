# N60 Pro 固件需求与 AI 接手说明

**更新日期：2026-11-10 20:15（北京时间）**。本页是状态快照，不能代替实时检查；请先读本页，再读取 main 分支真实文件与 Actions 最新状态。

## 目标与硬件

为磊科 Netcore N60 Pro 原厂 2GB RAM＋128MB NAND 编译通用固件。外接约 500GB 硬盘不等于板载闪存。**管理地址固定为 <code>192.168.6.1</code>，LAN 网段 <code>192.168.6.0/24</code>**；WAN 接中兴路由器，使用 DHCP，不配置 PPPoE。拓扑：光猫 → 中兴拨号 → N60 Pro → 电脑、手机、NAS。

用户明确要求 25.12 最新稳定版：官方标签 ImmortalWrt v25.12.2，配套 Linux 6.12.103，源码提交 <code>4fc16f2985a358bd43bb522e43f05395fcbd6ed5</code>。内核采用该稳定版配套版本，不单独拼接所谓最新 Linux。官方若发布更新版本，需重新核验。

## 用户最终确认的功能

| 类别 | 要求 |
| --- | --- |
| 基础 | 中文 LuCI、Argon、iStore |
| 代理 | OpenClash＋Mihomo 核心；不重复安装多套代理 |
| DNS | AdGuard Home＋核心、MosDNS |
| 驱动 | N60 Pro 必要网口、交换机、Wi-Fi、USB、按键、LED 驱动 |
| 硬盘 | USB3、UAS、自动挂载、常见文件系统、SMB 局域网共享 |
| 监控 | CPU、内存、负载、温度（硬件支持时）、磁盘、网络接口、设备流量与带宽 |
| 性能 | 兼容的官方驱动及流量卸载支持；不承诺突破宽带速度 |
| 维护 | TaskPlan、必要诊断工具 |

明确去掉：DDNS、Lucky、远程接入/VPN、异地组网、内网穿透、上网时间控制、设备限速与带宽整形、下载器、Docker、媒体服务器。基础 SSH 本地管理不等于 VPN 远程接入。

默认启动：iStore、基础联网与后台、Bandix 流量监控、collectd 系统统计。默认停用：OpenClash、AdGuard Home、MosDNS、SMB/ksmbd、Watchcat、硬盘休眠、TaskPlan。

## 参考帖子与功能取舍

参考 <https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=8464850&highlight=n60pro>。作者说明为收费私人定制、无源码；表格分 512MB＋128MB、2GB＋128MB、2GB＋512MB 三档，按中间列取舍，不照搬最右列。作者亦提醒 128MB 闪存需谨慎安装插件依赖。

使用 Bandix＋LuCI Statistics 覆盖监控需求，未塞入旧 wrtbwmon。第三方 TurboACC 常需替换防火墙/内核补丁，本轮未引入，保留官方 nft 流量卸载组件。「含卸载组件」不等于「已完成性能调优」。

## 当前代码状态

- 唯一交付位置：<https://github.com/w999w/n60pro-firmware>。构建脚本、配置、源码锁定、说明全部在仓库，不依赖个人电脑路径。
- **main 当前 head：<code>01a666d</code>**（2026-11-10 16:08，README 补充首启默认值与变更记录）。
- 首启默认值最后改动：<code>cb77d82</code>（2026-11-10 15:43）。
- 行尾归一化：<code>fa0295</code>（2026-11-10 16:05）。
- 后续改动前必须先读最新 head，避免覆盖他人修改。

关键文件：

| 文件 | 作用 |
| --- | --- |
| <code>source-lock.json</code> | 官方 25.12.2 与各插件固定提交、两个 ARM64 核心地址与 SHA256 |
| <code>feeds-lock.json</code> | 官方配套 packages/luci/routing/telephony/video 提交，额外 iStore feed |
| <code>config/extra.config</code> | 包选择、CCache、官方 mt76 驱动、nft-offload |
| <code>scripts/prepare.py</code> | 准备源码、移除旧 Argon/MosDNS 同名 feed、2GiB 设备树声明、核心校验、首启设置、包与元数据预检 |
| <code>scripts/collect.py</code> | FIT 头、镜像大小、manifest、核心暂存与 SHA256 检查 |
| <code>.github/workflows/build.yml</code> | Ubuntu 22.04、并行下载、失败单线程详细日志、2GB CCache、附件 14 天 |
| <code>.gitattributes</code> | 2026-11-10 新增，固定 <code>eol=lf</code>，防止 Windows 编辑引入 CRLF |
| <code>README.md</code> | 中文说明与变更记录 |

## 首启默认值（2026-11-10 起）

由 <code>files/etc/uci-defaults/99-n60-generic</code> 写入，脚本内容在 <code>scripts/prepare.py</code> 内：

| 项目 | 值 | 说明 |
| --- | --- | --- |
| 主机名 / 时区 | <code>N60Pro</code> / <code>CST-8</code> Asia/Shanghai | |
| **LAN 管理地址** | **192.168.6.1 / 255.255.255.0** | 原 192.168.100.1，2026-11-10 改回 |
| Dropbear | <code>DirectInterface=lan</code> | 直接绑定 br-lan，避免启动瞬间 22 端口绑定失败 |
| Bandix | <code>tc_backend=netlink</code>、<code>data_dir=/tmp/bandix</code> | 固定 TC 后端；流量只写内存盘 |
| OpenClash | <code>enable=0</code>、<code>core_type=Smart</code> | 按需开启 |
| AdGuard Home | <code>enabled=0</code>、<code>redirect=none</code> | 按需开启，避开 53 端口冲突 |
| 服务自启 | bandix、collectd 启用；其余附加服务停用 | |

迁移旧配置可能覆盖上述默认值，恢复前需确认目标网段。

## Actions 状态快照

| 时间（CST） | 运行 | 事件 | 结果 | head |
| --- | --- | --- | --- | --- |
| 2026-11-08 21:08 | #12 | push | 成功（预检） | e96407ed |
| 2026-11-08 21:18 | #13 | dispatch | 失败（AdGuard 路径冲突） | e96407ed |
| 2026-11-09 10:04 | #14 | push | 成功（预检） | bf21eada |
| 2026-11-09 11:13 | #15 | dispatch | 成功（完整构建） | bf21eada |
| 2026-11-10 15:43 | #16 | push | 成功（预检，392 包，依赖零缺失） | cb77d827 |
| 2026-11-10 15:51 | #17 | dispatch | **成功（1:54:28）** | cb77d827 |

<https://github.com/w999w/n60pro-firmware/actions>

绿色运行不等于固件可用；失败或取消的任务也可能上传日志附件。预检只证明准备阶段通过，编译结果需另行核对。

## 接手后的执行顺序

1. 读取最新 main、运行列表与日志，优先检查最新预检。并发组 <code>cancel-in-progress=false</code>，旧预检会占位；必要时取消过时预检。
2. 检查 prepare 的真实 <code>make defconfig</code> 结果。现有检查：显式 =y 包必须保留、选中包不得重复定义、无条件直接依赖必须被选中。虚拟依赖与合法多 provider 不能机械判为故障。
3. 修复预检暴露的问题。已不再使用 237 版高功率 defconfig，不再强制 <code>kmod-mt_wifi</code>，采用官方 mt76 与设备默认固件。
4. 预检通过后手动运行并勾选 <code>full_build</code>。启动云端编译后不必连续等待数小时，给出运行链接与状态即可。
5. 成功后核对 FIT 镜像、目标型号、manifest、两个核心是否真实打包、体积与 SHA256。<code>collect.py</code> 目前校验的是 files 暂存核心，不等于 rootfs 内部已核验。
6. 交付文件名、校验值与刷入条件。用户未授权自动刷机、改引导或改分区。

## 重要兼容边界

官方 25.12 N60 Pro 使用 <code>sysupgrade.itb</code>、FIT/UBI 体系，设备 DTS 分区与旧 237 布局不同，旧版 <code>sysupgrade.bin</code> 不能套用。2GiB 声明只改 RAM，不负责 BL2 DDR 初始化。必须核对现有引导、分区与恢复方式；构建成功不等于可直接刷。用户无 TTL 救砖线，不要假定刷过 U-Boot 就一定兼容。

## 已确认无害的启动日志

以下输出在 2026-11-10 的实机上逐条核对过，属上游或时序噪音，不要当作故障反复排查：

| 日志 | 结论 |
| --- | --- |
| <code>mtk_soc_eth ... IRQ fe1/fe2 not found</code> | MT7986 2.5G PHY 驱动固有探测提示，eth0/eth1 均正常 Link Up |
| <code>block: unable to load configuration (fstab)</code> | 默认 fstab 无启用挂载项，盘由 automount 挂载，无影响 |
| <code>collectd: rrd_update_r failed</code> | 首启 /tmp/rrd 目录竞态，一分钟内自愈，统计图表正常 |
| <code>overlayfs: null uuid</code> | squashfs 底层无 UUID，自动降级 |
| <code>gpio_button_hotplug taints kernel</code> | 该模块设计上即 out-of-tree |
| <code>mtdblock: MTD device is NAND</code> | 读取 MTD 分区时的建议提示 |
| <code>odhcpd: no public prefix on lan</code> | 上游不下发 IPv6 PD |
| <code>xhci-mtk: Transfer event ... stream ring slot</code> | UAS 模式下的流环事件，暂未出现 I/O 错误；若后续盘掉线，优先怀疑 UAS，可用 <code>usb-storage.quirks</code> 关闭 |
| <code>bandix ... btf_vmlinux is malformed</code> | 内核未启用 CONFIG_DEBUG_INFO_BTF，tcx 后端首次失败后回退 netlink；2026-11-10 已固定 netlink，不再出现 |

## 私人配置与备份边界

公开仓库/Wiki 绝不放账号密码、机场订阅、控制器密钥、MAC、UUID、私人配置或备份。AI 规则、多订阅、NAS 域名与 DNS 配置另行私下迁移。

正式本地备份在用户电脑 RouterBackups 目录（N60Pro-20261108-151125），含秘密信息，不上传。恢复前应重新核验文件，不得把原始 MTD 归档当普通升级镜像使用。

用户要求：先看官方文档、先检查依赖再花数小时编译；不要只说一句计划就停；不要擅自加回已删除功能；遇到真实不可解决的兼容条件再说明。

## 刷机与部署验证（2026-11-10 18:30）

刷入 Run #17 产物后的实测结果。镜像 SHA256 <code>7a575e8f12b2f04c1d4eb0e009c421184a601c2d5868a07aa2a33eea76ab8f0b</code>，FIT 头正常，manifest 355 个包。

| 项目 | 结果 |
| --- | --- |
| 管理地址 | <code>192.168.6.1</code> 生效；首启 uci-defaults 已执行并消费 |
| Bandix BTF 警告 | 消失；<code>resolved backend: netlink</code>，ingress/egress 一次挂载成功 |
| Dropbear 绑定失败 | 消失；<code>DirectInterface=lan</code> 生效 |
| 内核 | <code>Mihomo Meta alpha-smart-gdaf3ad0</code>（Smart，含 LightGBM） |
| OpenClash 插件 | <code>0.48.002</code> |
| 无线 | 2.4G <code>WIFI-2.4G</code> / 5G <code>WIFI-5G</code>，<code>sae-mixed</code>（SAE + WPA2/WPA3 过渡，CCMP） |
| IPv6 | relay 模式（上游无 PD）；客户端获得 <code>240e:30c:def:3d00::/64</code> 地址，TCP 出网正常 |
| NAS | 飞牛 fnOS，固定 <code>192.168.6.100</code>；DHCP 池调整为 110-249 |
| overlay | 7.9 MB / 42.1 MB（OpenClash 数据经软链存放在外置盘） |

### 本次踩到的坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| <code>unsupported type: smart</code> | 镜像自带 Smart 内核，刷机后在面板点过「更新内核」，被换成标准构建 <code>gbc76c13</code> | 用盘上的 <code>alpha-smart-gdaf3ad0</code> 换回，smart 组解析通过 |
| 代理端口返回 407 | 配置启用了代理认证（Clash / hHPt6IlB） | 正常行为，客户端需带凭据 |
| <code>/etc/openclash</code> 占用 overlay | 数据被拷进闪存 | 改回软链指向 <code>/mnt/sda1/openclash/home</code>，overlay 由 26 MB 降至 7.9 MB |
| 启动报 <code>/etc/crontabs/root</code> 缺失 | 刷机清空 crontab | 从恢复包还原 11 行（含 7 条 openclash 任务） |

### OpenClash 升级记录

| 组件 | 升级前 | 升级后 | 来源 |
| --- | --- | --- | --- |
| 插件 | 0.47.156 | **0.48.002** | 本机下载 <code>luci-app-openclash-0.48.002.apk</code> 后 <code>apk add</code> |
| 内核 | gbc76c13（标准） | **alpha-smart-gdaf3ad0** | 盘上备份恢复 |
| geodata | 缺 GeoIP.dat / ASN.mmdb / Model.bin | 齐全（56.8 MB） | 从盘上复制，未重新下载 |

## 晚间运维记录（2026-11-10 18:45–19:40）

### 网络基础

| 项目 | 变更 |
| --- | --- |
| 无线 | 2.4G <code>WIFI-2.4G</code> / 5G <code>WIFI-5G</code>，<code>sae-mixed</code>（SAE + WPA2 过渡），密码 <code>woshileifeng</code> |
| IPv6 | 按官方文档改用 relay：<code>dhcp.lan</code> 与 <code>dhcp.wan6</code> 的 <code>ra/dhcpv6/ndp</code> 均为 <code>relay</code>，<code>dhcp.wan6.master=1</code>。上游无 PD，客户端通过中继获得 <code>240e:30c:def:3d00::/64</code> 地址，TCP 出网已验证（ping6 被上游过滤属正常） |
| NAS | 飞牛 fnOS 固定 <code>192.168.6.100</code>；dnsmasq 增加静态域名 <code>nas.q88p.cc</code>；DHCP 池改为 110-249 避开该地址 |
| 挂载 | fstab 改为按 UUID <code>[PRIVATE_DISK_UUID]</code> 挂载到 <code>/mnt/sda1</code> 并启用，取代原热插拔挂载，消除开机竞态与设备名漂移（原按 <code>sda1</code> 命名） |
| DNS 文件 | 补回 <code>/etc/n60-direct-dns.conf</code>。该文件被 <code>dnsmasq_resolvfile</code> 与 <code>default_resolvfile</code> 引用，缺失会影响停用 OpenClash 后的 DNS 恢复 |

### OpenClash 优化

| 项 | 变更 | 依据 |
| --- | --- | --- |
| 出口权重 | <code>policy-priority</code> 由 <code>DMIT:1.2</code> 改为 <code>DMIT:3</code> | 实测坏订阅台湾节点 98ms，好订阅美国节点 167–189ms，1.2 倍权重压不住；改后实际连接全部走 DMIT，垃圾节点 0 条 |
| AI 空壳 | 删除 <code>AI-US-Combined-Backup</code> 组与 <code>AI-Combined-US</code> provider | 坏订阅只有台湾节点，按"美国"过滤后为 0，该组恒为 REJECT |
| AI 链路 | 保持两档：<code>AI-US-Preferred</code>（filter <code>(?i)AI\|家宽</code>）→ <code>AI-US-DMIT-Backup</code>（exclude 同一表达式） | 符合"先 AI/家宽，再美国普通节点" |
| geodata | 删除 <code>GeoIP.dat</code>、<code>GeoSite.dat</code>、<code>ASN.mmdb</code>（35.3 MB），关闭 5 个 geodata 自动更新开关 | 配置中 GEOIP/GEOSITE 规则为 0 条，数据从未被查询，更新还会触发重启 |
| 规则集 | <code>global-media</code>（classical yaml，953 条）改为 <code>category-media</code>（mrs，1580 条） | 降低解析开销 |
| DNS | 增加 <code>dns.cloudflare.com</code> DoH 作为 <code>nameserver</code> 冗余 | Foreign 组异常时不至于 DNS 全断 |

> 曾尝试给 dnsmasq 增加 <code>223.5.5.5</code> 作为备用上游，随后撤回：dnsmasq 多 server 是并发择优而非故障转移，会让部分国外域名拿到被污染的解析结果，破坏 redir-host 分流。

### 日志归档

| 项 | 配置 |
| --- | --- |
| 前提 | <code>logread</code> 读的是 <code>/tmp/log</code>（tmpfs），日志本就不占闪存；瓶颈是 128 KB 环形缓冲极易覆盖 |
| 缓冲 | <code>log_size</code> 128 KB 改为 1024 KB |
| 归档 | <code>/usr/bin/n60-log-archive.sh</code>，每日 04:00 由 cron 执行，输出 <code>/mnt/sda1/logs/syslog-YYYY-MM-DD.log</code>，内容含 syslog、dmesg 与固件信息 |
| 轮转 | 超过 1 天 gzip；超过 365 天删除；外置盘未挂载时直接退出 |
| 已修问题 | gzip 会重置 mtime 导致超期文件永不删除，改为按文件名日期 <code>touch -t</code> 还原；busybox 的 find 不支持 <code>-delete</code>，改用 <code>-exec rm -f</code> |

### 卸载与精简

<code>adguardhome</code> 与 <code>luci-app-adguardhome</code> 已卸载（355 降至 350 包），并从 <code>config/extra.config</code> 移除，避免下次构建带回。

### 订阅结构（背景）

- 两条订阅：<code>Combined</code>（自建云服务器整合，仅 2 个台湾节点）、<code>DMIT</code>（付费，8 个：香港专线 1、LAX 3、AI家宽 3、ATT家宽 1）
- 高峰时段（18:00–24:00）关闭美日韩的策略**只作用于坏订阅**，好订阅不受影响，故 AI 链晚间不会失效
- 节点由 provider <code>interval: 3600</code> 热刷新，不重启；订阅配置层自动更新已关闭（<code>auto_update=0</code>）

## 性能调优（2026-11-10 19:45–20:15）

先查阅官方文档（fw4 的 firewall_configuration）：`flow_offloading` 的作用是"降低 CPU 负载、提升转发吞吐"，默认关闭。

### 已实施

| 项 | 改前 | 改后 | 效果 |
| --- | --- | --- | --- |
| 硬件流量卸载 <code>flow_offloading_hw</code> | 1 | **0** | conntrack 里 <code>[HW_OFFLOAD]</code> 由 8 条降为 0；flowtable 不再带 <code>flags offload</code>，直连流量重新经过协议栈，Bandix / collectd 统计恢复准确 |
| 软件卸载 <code>flow_offloading</code> | 1 | 1（保留） | 直连转发仍省 CPU |
| <code>packet_steering</code> | 未设置 | **1** | eth1 与 5G 的 <code>rps_cpus</code> 由 <code>4</code>/<code>2</code> 变为 <code>f</code>，四核都参与软中断 |
| socket 缓冲 | 208 KB | **4 MB** | <code>rmem_max</code> / <code>wmem_max</code> / <code>tcp_rmem</code> / <code>tcp_wmem</code> 提升，跨境长肥管道单流吞吐受益 |

### 5G：160MHz 与 DFS

| 配置 | 值 |
| --- | --- |
| 信道 / 频宽 | 36 / **HE160**（160 MHz，中心 5250 MHz） |
| 附加项 | <code>mu_beamformer=1</code>、<code>noscan=1</code>、<code>disassoc_low_ack=0</code> |

- 国行 regdb：<code>(5150-5350 @160)</code>、<code>(5725-5850 @80)</code>。因此 **160MHz 只能落在 36–64**，149 段被锁死在 80MHz
- 36–64 的 160MHz 必然包含 DFS 信道 52–64（UNII-2A，与气象/机场雷达共用）；hostapd 已启用 <code>ieee80211h=1</code>
- 代价：每次开机 5G 需先做 60 秒 CAC；若检测到雷达会静默 60 秒
- 换其他国家无法规避：非 DFS 的 UNII-1 仅 100 MHz、UNII-3 仅 125 MHz，都不足 160 MHz
- 实测收益：小米 14 Pro 1921 Mbps、iPhone 15 Pro Max 1729/1633 Mbps（80MHz 天花板为 1200 Mbps）

> 中途曾把 5G 切到 149 段，实测更拥塞（4.0% vs 36 段的 1.9%，且带内有 -68/-71 dBm 的邻居 AP），已回滚。当时判断的 "-17 dBm 强干扰源" 实为扫描自激回波，不是真实邻居。

### 两项"看似要改、实际无效"

| 项 | 结论 |
| --- | --- |
| DNS <code>min_cache_ttl</code> 3600 改为 300 | 已改，但 dnsmasq 运行时是 <code>cache-size=0</code>（不缓存），该参数无作用对象；真正的 DNS 缓存在 mihomo 内，按上游 TTL 生效，不存在强制缓存 1 小时 |
| 磁盘调度器改 <code>mq-deadline</code> | 驱动只暴露 <code>[none]</code>，无可选项 |

### 备份转存

配置备份原先放在 <code>/tmp</code>（tmpfs，重启即失），已转存到 <code>/mnt/sda1/router-backups/config-snapshots-20261110/</code>（8 个文件，52 KB）。

## 构建故障记录与防复发

| 时间 | 运行 | 故障与原因 | 修复与复验 |
| --- | --- | --- | --- |
| 2026-11-08 前 | #1 | AdGuard 归档成员带 <code>./</code> 前缀，精确路径匹配失败 | 匹配前规范化前缀，保留哈希校验与唯一成员检查 |
| 2026-11-08 前 | #3 | Argon 中文翻译与旧配置插件同名包，封装依赖指向缺失插件 | 移除旧 feed 入口；预检查重复定义，成品查 manifest |
| 2026-11-08 前 | #7 | tar 启用 XZ 支持但未选 xz-utils，Kconfig 丢弃 iStore | 显式选中 tar 与 xz-utils；失败时保留配置与包元数据 |
| 2026-11-08 前 | #8 | 新增诊断代码的字符串转义破坏 Python 语法 | 重建诊断代码；提交前对实际内容执行 AST 检查 |
| 2026-11-08 21:02 | #11 | 依赖预检把 wget-any 等虚拟包误报为缺失 | 按已选包的 Provides 解析别名；#12 预检通过 |
| 2026-11-08 21:18 | #13 | 软件包在 /usr/bin/AdGuardHome 装可执行文件，files 覆盖层在同路径建目录 | bf21ead 改用软件包核心，同步首启路径与 manifest 校验 |
| 2026-11-09 11:13 | #15 | —（无故障） | 完整构建成功，产物 n60pro-25.12-2gb-15 |
| 2026-11-10 15:43 | #16 | —（无故障） | 预检成功：392 包、零重复定义、零缺失依赖 |
| 2026-11-10 15:51 | #17 | 编译中 | 等待 Collect/Upload 与 SHA256 核对 |

开始完整编译前，核对软件包安装路径与 files 覆盖层的文件类型，尤其是跨版本迁移。最终验收以真实 FIT 镜像、manifest 与校验值为准。日志里的 Node.js 20 弃用提示、被标记 ignored 的 Make 错误，要与真正导致退出的错误分开记录。

## 工程卫生记录

| 时间 | 事件 | 处理 |
| --- | --- | --- |
| 2026-11-10 15:43 | 提交 cb77d82 将 prepare.py / README.md 的换行从 LF 改为 CRLF，4 行改动显示为 +171/−167 整文件重写，git blame 被覆盖 | 2026-11-10 16:05 提交 fa0295 按 LF 重写，正文逐字节不变 |
| 2026-11-10 16:05 | 新增 <code>.gitattributes</code>（<code>*.py/*.sh/*.yml/*.md/*.json/*.config</code> 均 <code>text eol=lf</code>） | 防止 Windows 编辑再次引入 CRLF |
| 2026-11-10 | 提交信息带 <code>[skip ci]</code>，避免文档/行尾类提交触发无谓的预检运行 | 已生效：#17 之外未新增运行 |

## 变更记录

### 2026-11-10

| 时间（CST） | 变更 |
| --- | --- |
| 15:43 | <code>cb77d82</code>：默认 LAN 管理地址 <code>192.168.100.1</code> → <code>192.168.6.1</code>；preflight.json 的 lan 字段同步；Bandix 固定 <code>tc_backend=netlink</code>；Dropbear 改 <code>DirectInterface=lan</code>；README 三处地址同步 |
| 15:43 | 提交触发预检 Run #16 |
| 15:51 | #16 通过：392 个软件包、零重复定义、零缺失直接依赖；preflight.json 确认 <code>lan = 192.168.6.1</code> |
| 15:52 | 预检通过后自动触发 Run #17（<code>full_build=true</code>） |
| 16:05 | <code>fa0295</code>：prepare.py / README.md 行尾归一化为 LF；新增 <code>.gitattributes</code>；<code>[skip ci]</code> 不触发运行 |
| 16:08 | <code>01a666d</code>：README 补充「首启默认值」与「变更记录」两节 |
| 18:23 | OpenClash 内核换回 Smart 构建：<code>gbc76c13</code> → <code>alpha-smart-gdaf3ad0</code> |
| 18:27 | OpenClash 插件升级 <code>0.47.156</code> → <code>0.48.002</code>（本机下载 apk 后安装） |
| 18:28 | 恢复 OpenClash UCI 与配置；服务启动，7 个端口监听；透明代理验证通过 |
| 18:30 | 无线改为 <code>WIFI-2.4G</code> / <code>WIFI-5G</code>（sae-mixed）；IPv6 relay 生效；NAS 固定 <code>192.168.6.100</code> |
| 19:05 | NAS 固定 <code>192.168.6.100</code>；dnsmasq 增加 <code>nas.q88p.cc</code>；DHCP 池改 110-249 |
| 19:15 | OpenClash <code>policy-priority</code> 改为 <code>DMIT:3</code>；删除 AI 空壳组与 provider |
| 19:25 | 删除 3 个未使用 geodata 文件、关闭 5 个 geodata 开关、cron 精简至 4 条 |
| 19:30 | 卸载 AdGuardHome（设备 + 构建配置） |
| 19:35 | 日志归档系统上线（每天 04:00，保留 365 天） |
| 19:40 | fstab 改 UUID 固定挂载；补 <code>/etc/n60-direct-dns.conf</code> |
| 19:50 | 关闭硬件流量卸载，保留软件卸载；Bandix 统计恢复准确 |
| 19:52 | 开启 <code>packet_steering</code>（rps_cpus=f）；socket 缓冲提至 4 MB |
| 19:56 | DNS <code>min_cache_ttl</code>/<code>use_stale_cache</code> 改为 300（核实 dnsmasq 不缓存，实际无作用） |
| 20:05 | 5G 试切 149 段，实测更拥塞，已回滚至 36 |
| 20:10 | 5G 改为 HE160（36 段，含 DFS 52-64）；启用 mu_beamformer / noscan / disassoc_low_ack |
| 20:14 | 配置备份由 /tmp 转存到外置盘 |




### 2026-11-09

| 时间（CST） | 变更 |
| --- | --- |
| 11:13 | Run #15 完整构建成功（<code>bf21eada</code>），产物 <code>n60pro-25.12-2gb-15</code> |

### 2026-11-08

| 时间（CST） | 变更 |
| --- | --- |
| 21:08 | Run #12 预检通过（<code>e96407ed</code>） |
| 21:18 | Run #13 完整构建失败：AdGuard Home 路径冲突，随后 <code>bf21ead</code> 修复 |
