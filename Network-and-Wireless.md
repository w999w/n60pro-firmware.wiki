# 网络与无线

> 设备侧组网事实与调优结果。代理配置见 [OpenClash](OpenClash)，日常维护见 [Operations](Operations)。

## 接口与地址

| 项 | 值 |
| --- | --- |
| LAN | <code>br-lan 192.168.6.1/24</code>，DHCP 池 **110–249** |
| WAN | <code>eth1</code> DHCP，上级中兴路由器分配（如 192.168.5.3） |
| IPv6 | WAN 获得 <code>240e:…::/64</code>；LAN 用 ULA <code>fd68:…::/60</code> 加中继的全局地址 |
| 静态租约 | NAS <code>[PRIVATE_DEVICE_MAC] → 192.168.6.100</code> |
| 本地域名 | <code>nas.q88p.cc → 192.168.6.100</code>（dnsmasq 静态记录） |

## IPv6：relay 模式

上游（中兴）**不下发 DHCPv6-PD 前缀**，所以 LAN 无法通过常规前缀委派获得公网 IPv6。按官方文档改用中继：

<code>dhcp.lan: ra=relay dhcpv6=relay ndp=relay</code>
<code>dhcp.wan6: ra=relay dhcpv6=relay ndp=relay master=1 interface=wan6</code>

效果：客户端从中继获得 <code>240e:30c:def:3d00::/64</code> 地址，TCP 出网正常。**ping6 不通属正常**——ICMPv6 被上游过滤，不影响实际使用。

## 无线

| 频段 | SSID | 加密 | 频宽 | 信道 | 功率 |
| --- | --- | --- | --- | --- | --- |
| 2.4G | <code>WIFI-2.4G</code> | <code>sae-mixed</code> | HE20 | 1 | 默认 |
| 5G | <code>WIFI-5G</code> | <code>sae-mixed</code> | **HE160** | 36 | 28 dBm |

- <code>sae-mixed</code> = SAE 加 WPA2/WPA3 过渡，新旧设备都能连
- 5G 附加：<code>mu_beamformer=1</code>、<code>noscan=1</code>、<code>disassoc_low_ack=0</code>

### 为什么 160MHz 只能落在 36 段

国行 regdb：

<code>(5150 - 5350 @160)</code> 允许 160MHz，覆盖信道 36–64
<code>(5725 - 5850 @80)</code> 5.8G（149 段）锁死 80MHz

36–48 只有 80MHz 宽，凑不出 160，所以 **160MHz 必然包含 DFS 信道 52–64**（UNII-2A，与气象/机场雷达共用）。hostapd 已启用 <code>ieee80211h=1</code>。

**代价与现象**：

| 现象 | 说明 |
| --- | --- |
| 重启后 5G 晚约 60 秒出现 | CAC 雷达检测；2.4G 正常，不是故障 |
| 5G 偶发消失 30–60 秒 | 检测到雷达后按法规静默让出信道，会自动恢复 |
| 老设备连不上 5G | 部分设备不支持 DFS 信道 |

**换国家不能规避**：非 DFS 的 UNII-1 仅 100 MHz、UNII-3 仅 125 MHz，都不足 160 MHz。

**实测收益**（6 台 5G 客户端）：

| 设备 | 频宽 | 协商速率 |
| --- | --- | --- |
| 小米 14 Pro | 160MHz | 1921 Mbps |
| iPhone 15 Pro Max | 160MHz | 1729 / 1633 Mbps |
| iPad | 80MHz | 1200 / 1200 Mbps |
| 小爱音箱（WiFi 5） | 80MHz | 390 / 433 Mbps |
| 中兴摄像头 | 40MHz | 287 / 219 Mbps |
| Apple Watch | 20MHz | 65 / 72 Mbps |

退出 160MHz 的命令：<code>uci set wireless.radio1.htmode='HE80' && uci commit wireless && wifi reload</code>

## 挂载

| 项 | 值 |
| --- | --- |
| 方式 | fstab 按 **UUID** <code>[PRIVATE_DISK_UUID]</code> → <code>/mnt/sda1</code>，<code>options=noatime</code> |
| 时机 | <code>S11fstab</code>（约 12 秒），早于 <code>S99openclash</code> |
| 磁盘 | 457 GB ext4，机械，UAS 驱动 |

这样即使设备名从 <code>sda</code> 漂移到 <code>sdb</code>，软链也不会断。

## 转发性能参数

| 项 | 值 | 理由 |
| --- | --- | --- |
| <code>flow_offloading_hw</code> | **0** | 硬件卸载绕过协议栈，Bandix/collectd 统计不到（实测 8 条流被卸载）；WAN 仅 1 Gbps，软件转发足够 |
| <code>flow_offloading</code> | 1 | 直连转发仍省 CPU |
| <code>packet_steering</code> | 1 | <code>rps_cpus</code> 由 <code>4</code>/<code>2</code> 变为 <code>f</code>，四核都参与软中断 |
| socket 缓冲 | 4 MB | <code>rmem_max</code>/<code>wmem_max</code>/<code>tcp_rmem</code>/<code>tcp_wmem</code> 提升，跨境长肥管道受益 |
| TCP 拥塞控制 | cubic | 内核未编 BBR 模块，只有 reno/cubic |

## 相关文件

| 文件 | 作用 |
| --- | --- |
| <code>/etc/n60-direct-dns.conf</code> | OpenClash 的 <code>dnsmasq_resolvfile</code> 引用；缺失会影响停用 OpenClash 后的 DNS 恢复 |
| <code>/etc/sysctl.conf</code> | socket 缓冲与 conntrack 相关参数 |
