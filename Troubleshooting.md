# 故障与排查

> 历史故障、已知无害日志、排障顺序。运维操作见 [Operations](Operations)。

## 排障决策树

| 现象 | 先查 | 常见原因 |
| --- | --- | --- |
| 网页全打不开、ping IP 通 | DNS 链 | clash 挂了导致 7874 不可用（dnsmasq 唯一上游） |
| 代理端口 407 | 认证 | 客户端未带用户名/密码 |
| 5G 找不到 | 时间 | 160MHz 的 CAC 雷达检测，约 60 秒 |
| 5G 消失一会儿又回来 | 雷达 | 检测到雷达后法规静默 60 秒 |
| 重启后 OpenClash 起不来 | 核心与目录 | 核对真实核心、内存盘缓存重建和启动钩子；不再依赖整个目录挂硬盘 |
| 节点数变少 | 过滤 | <code>exclude-filter</code> 剔除"到期/流量/剩余"条目 |
| <code>unsupported type: smart</code> | 内核 | 被换成标准 mihomo，需 Smart 构建 |
| 刷机后配置全丢 | 恢复范围 | 干净刷机不会保留私人配置；从私有备份按需恢复 |
| 重启后配置/插件全丢 | overlay 空间 | 写入期把可写分区写满，UBIFS 提交失败。`df -h /overlay` 看占用 |
| OpenClash 面板打不开 | 核心是否在跑 | `enable` 被重置成 0 或核心启动失败，9090 不监听；先查 `uci get openclash.config.enable` 与 `pgrep -f /etc/openclash/clash` |
| 开机后面板文件变旧 | 插件覆盖 | 在线升级插件会用自带面板覆盖镜像内置版本，重刷固件恢复 |

## 构建故障记录

| 时间 | 运行 | 故障与原因 | 修复 |
| --- | --- | --- | --- |
| 12-09 | #48231189412 | 提交里直接覆盖了本地残留的 `prepare.py`，其中仍引用已删除的 `scripts/assets/openclash-tune.rb`，Preflight 报 `FileNotFoundError`（prepare.py 引用未入库文件） | 以干净版本为基线重建，只保留必要改动并校验无残留引用 |
| 11-08 前 | #1 | AdGuard 归档成员带 <code>./</code> 前缀，精确路径匹配失败 | 匹配前规范化前缀，保留哈希校验 |
| 11-08 前 | #3 | Argon 中文翻译与旧配置插件同名，封装依赖指向缺失插件 | 移除旧 feed 入口；预检查重复定义 |
| 11-08 前 | #7 | tar 启用 XZ 支持但未选 xz-utils，Kconfig 丢弃 iStore | 显式选中 tar 与 xz-utils |
| 11-08 前 | #8 | 诊断代码字符串转义破坏 Python 语法 | 重建代码；提交前执行 AST 检查 |
| 11-08 21:02 | #11 | 依赖预检把 wget-any 等虚拟包误报为缺失 | 按 Provides 解析别名 |
| 11-08 21:18 | #13 | 软件包在 <code>/usr/bin/AdGuardHome</code> 装可执行文件，files 覆盖层在同路径建目录 | 改用软件包核心，同步首启路径与 manifest 校验 |
| 11-09 11:13 | #15 | 无故障 | 完整构建成功 |
| 11-10 15:43 | #16 | 无故障 | 预检成功：392 包、零重复定义、零缺失依赖 |
| 11-10 15:51 | #17 | 无故障 | 完整编译成功，耗时 1:54:28 |

## 工程卫生记录

| 时间 | 事件 | 处理 |
| --- | --- | --- |
| 11-10 15:43 | 提交把 prepare.py / README.md 的换行从 LF 改成 CRLF，4 行改动显示为 +171/−167 整文件重写，git blame 被覆盖 | 16:05 按 LF 重写，正文逐字节不变 |
| 11-10 16:05 | 新增 <code>.gitattributes</code>（<code>text eol=lf</code>） | 防止 Windows 编辑再次引入 CRLF |
| 11-10 | 文档/行尾类提交带 <code>[skip ci]</code> | 避免触发无谓的预检运行 |

## 历史曾观察到的启动日志

以下是历史环境的判断，不能无条件套用当前故障。持续出现、伴随掉线或 I/O 错误时应重新排查。

| 日志 | 结论 |
| --- | --- |
| <code>mtk_soc_eth ... IRQ fe1/fe2 not found</code> | MT7986 2.5G PHY 驱动固有提示，eth0/eth1 均正常 Link Up |
| <code>block: unable to load configuration (fstab)</code> | 默认 fstab 无启用挂载项时的提示，盘由 block 挂载，无影响 |
| <code>collectd: rrd_update_r failed</code> | 首启 <code>/tmp/rrd</code> 目录竞态，一分钟内自愈 |
| <code>overlayfs: null uuid</code> | squashfs 底层无 UUID，自动降级 |
| <code>gpio_button_hotplug taints kernel</code> | 该模块设计上即 out-of-tree |
| <code>mtdblock: MTD device is NAND</code> | 读取 MTD 分区时的建议提示 |
| <code>odhcpd: no public prefix on lan</code> | 上游不下发 IPv6 PD（当前用 relay 模式） |
| <code>xhci-mtk: Transfer event ... stream ring slot</code> | UAS 模式下的流环事件，未出现 I/O 错误 |
| <code>bandix ... btf_vmlinux is malformed</code> | 内核未启用 BTF；已固定 <code>tc_backend=netlink</code>，不再出现 |
| <code>procd: Got unexpected signal 1</code> | SIGHUP，随后服务正常重载 |
| <code>uhttpd: write error: Broken pipe</code> | LuCI 页面请求中断 |

## 内核与硬件体检基线

| 项 | 健康值 |
| --- | --- |
| UBI | <code>bad PEBs: 0, corrupted PEBs: 0</code> |
| 磁盘 | <code>EXT4-fs (sda1): recovery complete</code>，无 I/O 超时 |
| panic / oops / BUG / Call Trace | 0 |
| 温度 | 46–49 °C |
| overlay | 历史约 8MB；2026-11-14 已用 26.4MiB / 42.1MiB |
| load | 0.03–0.30 |

## 2026-11-14 复核

- 普通 Meta + url-test 是当前设备状态，用户确认 LOL 体验改善；Smart 回退的原因未知，不能只凭下载失败日志认定自动切换。
- Wiki 存在，某个 REST API 返回 404 不能证明 Wiki 不存在。nightly 是预发布，latest-release API 同理。
- #39–#41 成功但 Compile/Collect 跳过；判断产物要读步骤，不只看绿色标识。
- AI 第三级 Combined 美区兜底已恢复，DeepSeek 在线规则与直连 DNS 已生效。OpenAI 401 探测不保证其他 AI 平台解锁。
- 不把不同时段网页测速当作核心模式的因果证据，不固定 DeepSeek 共享或变化的服务器 IP。
- 构建工程已知缺口见 Build-and-Release；本轮文档整理未修工作流。
