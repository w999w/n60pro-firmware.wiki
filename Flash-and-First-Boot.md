# 刷机与首启

> 只讲"怎么刷、首启后是什么样、怎么验"。网络细节见 [Network-and-Wireless](Network-and-Wireless)。

## 刷入前提

**25.12 使用官方 FIT/UBI 镜像体系，不能沿用旧 237 版 24.10 的刷入方法。**

| 项 | 现状 |
| --- | --- |
| 分区 | <code>mtd0 bl2</code> / <code>mtd1 u-boot-env</code> / <code>mtd2 factory</code> / <code>mtd3 fip</code> / <code>mtd4 ubi</code> |
| UBI 卷 | 卷 0 <code>fit</code>（内核+DTB+rootfs 打包）、卷 1 overlay |
| 启动参数 | <code>root=/dev/fit0 rootwait</code> |
| 镜像 | <code>immortalwrt-mediatek-filogic-netcore_n60-pro-squashfs-sysupgrade.itb</code> |

镜像体积约 60.5 MB，fit 卷 60.5 MiB——**余量仅约 20 KB**，镜像再大一圈就可能写不进去。

## 刷写方式

LuCI：系统 → 备份/刷写固件 → 选 <code>.itb</code> → **不勾"保留配置"** → 刷写。

SSH：

<code>scp -O xxx.itb root@192.168.6.1:/tmp/</code>
<code>ssh root@192.168.6.1 "sysupgrade -n /tmp/xxx.itb"</code>

<code>-n</code> 表示不保留配置，首启脚本才会生效。

## 首启默认值

由 <code>files/etc/uci-defaults/99-n60-generic</code> 写入（内容在 <code>scripts/prepare.py</code>）：

| 项目 | 值 | 说明 |
| --- | --- | --- |
| 主机名 / 时区 | <code>N60Pro</code> / <code>CST-8</code> Asia/Shanghai | |
| **LAN 管理地址** | **192.168.6.1 / 255.255.255.0** | 静态；DHCP 池 110–249 |
| Dropbear | <code>DirectInterface=lan</code> | 直接绑定 br-lan，避免启动瞬间 22 端口绑定失败 |
| Bandix | <code>tc_backend=netlink</code>、<code>data_dir=/tmp/bandix</code> | 内核无 BTF，跳过 tcx 后端；流量只写内存盘 |
| OpenClash | <code>enable=0</code>、<code>core_type=Smart</code> | 按需开启 |
| 服务自启 | bandix、collectd 启用；其余附加服务停用 | |

首启脚本执行后会从 <code>/etc/uci-defaults/</code> 消失——目录为空即代表已生效。

## 刷机后验证清单

| 检查项 | 期望 |
| --- | --- |
| <code>uci get network.lan.ipaddr</code> | <code>192.168.6.1</code> |
| <code>uci get network.lan.ipaddr</code> 旁路 | 电脑拿到 <code>192.168.6.x</code> |
| <code>uci get dropbear.@dropbear[0].DirectInterface</code> | <code>lan</code> |
| <code>uci get bandix.general.tc_backend</code> | <code>netlink</code> |
| Bandix 日志 | 出现 <code>resolved backend: netlink</code>，无 <code>btf_vmlinux is malformed</code> |
| Dropbear 日志 | 无 <code>Failed listening on '22'</code> |
| UBI 健康 | <code>bad PEBs: 0</code> |
| 内核 | <code>6.12.103</code>，无 panic/oops |

## 挂载与软链拓扑（刷机后必须重建）

<code>/etc/openclash</code> 是指向外置盘的软链，盘没挂上时整个 OpenClash 会"消失"：

<code>/etc/openclash → /mnt/sda1/openclash/home</code>
<code>/etc/openclash/core → /mnt/sda1/openclash/core</code>
<code>/etc/openclash/proxy_provider → /mnt/sda1/openclash/providers</code>
<code>/etc/openclash/rule_provider → /mnt/sda1/openclash/rules</code>

挂载已改为 **fstab 按 UUID** 固定到 <code>/mnt/sda1</code>（<code>options=noatime</code>），在 <code>S11fstab</code> 阶段完成，早于 <code>S99openclash</code>。

## 刷机后 5G 会晚约 60 秒出现

因为 5G 使用 160MHz（含 DFS 信道 52–64），hostapd 每次开机要先做雷达检测（CAC）。这段时间 2.4G 正常可用，**不是故障**。详见 [Network-and-Wireless](Network-and-Wireless)。
