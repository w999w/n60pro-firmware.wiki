# 刷机与首启

> 镜像默认设置与已运行设备的私人配置不同。当前设备快照见 [Network-and-Wireless](Network-and-Wireless)。

## 刷入前提

本项目使用官方 N60 Pro FIT/UBI 的 sysupgrade.itb。旧 237 体系的 sysupgrade.bin 与它不能仅按扩展名互换。必须核对引导、分区、设备型号和恢复方式；2GiB DTS 声明只修改内存大小，不替代 BL2 的 DDR 初始化。

构建成功不代表任意 U-Boot 都能刷入。迁移引导或分区需要另行制定恢复方案，不在普通升级步骤中混做。

## 刷写方式

1. 私下备份配置、订阅、认证、静态租约及必要数据，备份不要上传公开仓库。
2. 下载实际完成 Compile / Collect 的 Actions 产物或 nightly Release；核对 SHA256、型号和 manifest。
3. 在已确认兼容的系统中先执行：
   `sysupgrade -T /tmp/firmware.itb`
4. LuCI 使用系统刷写页面。需要干净首启时不保留配置；SSH 对应 `sysupgrade -n /tmp/firmware.itb`，执行后原配置会清除。
5. 重新获取 192.168.6.x 地址，再访问 https://192.168.6.1。

上面的命令是操作说明，不代表已经执行刷机。不要使用强制参数绕过镜像检查。

## 首启默认值

以下来自 scripts/prepare.py，而非已恢复私人配置的设备：

| 项目 | 默认值 |
| --- | --- |
| 主机名 / 时区 | N60Pro / Asia/Shanghai |
| LAN | 192.168.6.1/24 |
| Dropbear | DirectInterface=lan |
| HTTPS | px5g 生成自签证书，有证书时监听双栈 443 并跳转；生成失败时保留 HTTP |
| OpenClash | enable=0，core_type=Smart，核心位于闪存 |
| Bandix | netlink 后端；目录选择脚本优先挂载盘，否则 /tmp/bandix |
| 启用 | Bandix、collectd、hd-idle |
| 停用 | OpenClash、TaskPlan；未集成的服务不会因此被安装 |
| 私人配置 | 不包含机场订阅、NAS 租约、无线密码或个人设备命名 |

DHCP 池、无线 SSID/160MHz、IPv6 relay 等属于设备侧设置，不能把当前设备值直接当作构建脚本承诺。

## 存储与软链

当前正确方向：

```text
/etc/openclash/                  真实目录
/etc/openclash/core/             闪存真实目录
/etc/openclash/proxy_provider -> /tmp/openclash/providers
/etc/openclash/rule_provider  -> /tmp/openclash/rules
```

不再把 /etc/openclash 整体链接到硬盘。内存盘重启清空，需要启动钩子重建目录并下载/恢复规则与节点缓存。

**验证边界**：当前设备已有 openclash-datadir init 与 rc.local 调用；仓库 prepare.py 生成助手、首启调用和 Bandix block hotplug，但没有写入同一套周期启动钩子。不得把当前设备的拔盘/重启验证直接视为所有新镜像都已验证。

## 首启检查

| 检查 | 期望 |
| --- | --- |
| 系统 / 内核 | 25.12.2 / 6.12.103 |
| 内存 | 识别约 2GB |
| LAN / HTTPS | 192.168.6.1，可登录；HTTP 跳转与证书生成结果一致 |
| WAN | 接中兴后获得 DHCP 地址和默认路由 |
| 监控 | Bandix / collectd 运行，8686 无重复绑定 |
| OpenClash | 首启默认关闭；导入私人配置并校验后按需开启 |
| 存储 | 不插盘可管理；插盘后核对挂载点、读写及数据目录 |
| 无线 | 实际选择 DFS 信道时等待 CAC，不能仅凭短暂不广播判断损坏 |

首次启动目录中的 uci-defaults 脚本成功后通常被删除；目录为空本身不足以证明所有功能端到端正常。
