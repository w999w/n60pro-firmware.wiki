# 运维手册

> 定时任务、日志、备份与常见操作。排障细节见 [Troubleshooting](Troubleshooting)。

## 定时任务（cron，共 4 条）

| 时间（CST） | 任务 | 作用 |
| --- | --- | --- |
| **周三 02:00** | <code>/etc/init.d/openclash restart</code> | 唯一计划内的服务重启；同时让积攒的订阅分流规则生效 |
| **1 日 02:30** | <code>/sbin/reboot</code> | 整机重启 |
| 每天 03:00 | <code>openclash_version.lua</code> | 检查插件与内核是否有新版 |
| **每天 04:00** | <code>n60-log-archive.sh</code> | 日志归档 |

已删除的项：geodata 更新 5 条（ipdb/geosite/geoip/geoasn/chnroute，配置里没有 GEOIP/GEOSITE 规则，且更新会触发重启）、nginx-util 校验（未装 nginx）、AdGuard 过滤列表更新（已卸载 AdGuard）。

> 注意：OpenClash 的"订阅每小时更新"**不在 cron 里**，由 watchdog 驱动（见 [OpenClash](OpenClash)）。

## 日志归档

前提认知：<code>logread</code> 读的是 <code>/tmp/log</code>（tmpfs），日志**本来就不占闪存**；真正的问题是 128 KB 环形缓冲极易被覆盖。

| 项 | 配置 |
| --- | --- |
| 内存缓冲 | <code>log_size</code> 已从 128 KB 提到 **1024 KB** |
| 脚本 | <code>/usr/bin/n60-log-archive.sh</code>，每日 04:00 |
| 输出 | <code>/mnt/sda1/logs/syslog-YYYY-MM-DD.log</code>，含 syslog ＋ dmesg ＋ 固件信息 |
| 轮转 | 超过 1 天 gzip；超过 **365 天**删除；外置盘未挂载则直接退出 |
| 记录 | 每次执行追加一行到 <code>/mnt/sda1/logs/archive.log</code> |

**两个已修的坑**（busybox 环境）：

1. <code>gzip</code> 会把文件 mtime 重置为当前时间，导致超期归档永远删不掉 → 压缩后按文件名里的日期用 <code>touch -t</code> 还原
2. busybox 的 <code>find</code> 不支持 <code>-delete</code> → 改用 <code>-exec rm -f {} \;</code>

## 备份与回滚点

| 位置 | 内容 |
| --- | --- |
| <code>/mnt/sda1/router-backups/config-snapshots-20261110/</code> | 本次调优的配置备份（firewall / sysctl / wireless / dhcp / openclash 配置源 / crontab） |
| <code>/mnt/sda1/router-backups/restore-kit-20261110/</code> | 刷机用恢复包（37 MB，含 OpenClash 全量数据） |
| <code>/mnt/sda1/router-backups/N60Pro-20261108-151125/</code> | 11-08 整机备份（含 mtd0/mtd1 引导分区、overlay） |
| <code>/tmp/geo-backup/</code> | 已停用的 GeoIP/GeoSite/ASN 数据文件（tmpfs，重启即失） |

> <code>/tmp</code> 是内存盘，**重要备份一律放 <code>/mnt/sda1</code>**。

## 常用操作

| 目的 | 命令 |
| --- | --- |
| 重启 OpenClash | <code>/etc/init.d/openclash restart</code> |
| 只重载配置（会重启核心） | <code>/usr/share/openclash/openclash.sh</code> |
| 查看代理状态 | <code>curl -H "Authorization: Bearer &lt;secret&gt;" http://127.0.0.1:9090/version</code> |
| 热刷新某节点订阅 | <code>curl -X PUT -H "Authorization: Bearer &lt;secret&gt;" http://127.0.0.1:9090/providers/proxies/DMIT</code> |
| 热刷新某规则集 | <code>curl -X PUT -H "Authorization: Bearer &lt;secret&gt;" http://127.0.0.1:9090/providers/rules/cn</code> |
| 看系统日志 | <code>logread -e openclash | tail -40</code> |
| 手动归档日志 | <code>/usr/bin/n60-log-archive.sh</code> |
| 查归档记录 | <code>cat /mnt/sda1/logs/archive.log</code> |

## 日常检查清单

| 周期 | 检查 |
| --- | --- |
| 每天 | <code>/mnt/sda1/logs/archive.log</code> 是否有新记录 |
| 每周 | OpenClash 端口（7890/7893/9090/7874）是否在听；代理是否 204 |
| 每月 | overlay 占用（42 MB 容量，当前约 8 MB）；日志目录体积 |
| 每年 | 归档体积（365 天后自动清理） |
