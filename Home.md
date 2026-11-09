# N60 Pro 固件需求与 AI 接手说明

更新日期：2026-11-08（北京时间）。请先读本页，再读取 main 分支真实文件和 Actions 状态；本页状态是快照，不能代替实时检查。

## 目标与硬件

为磊科 Netcore N60 Pro 原厂 2GB RAM＋128MB NAND 编译新版通用固件。外接约500GB硬盘不等于板载闪存。管理地址固定为192.168.100.1，LAN网段192.168.100.0/24；WAN接中兴路由器，使用DHCP，不配置PPPoE。拓扑：光猫→中兴拨号→N60 Pro→电脑、手机、NAS。

用户明确要求25.12最新稳定版，已查官方最新发布标签为ImmortalWrt v25.12.2，配套Linux 6.12.103，源码提交4fc16f2985a358bd43bb522e43f05395fcbd6ed5。内核采用该稳定版配套版本，不单独拼接所谓最新Linux。后续若官方发布更新版本，应重新核验。

## 用户最终确认的功能

| 类别 | 要求 |
|---|---|
| 基础 | 中文LuCI、Argon、iStore |
| 代理 | OpenClash＋Mihomo核心；无需重复安装多套代理 |
| DNS | AdGuard Home＋核心、MosDNS |
| 驱动 | N60 Pro必要网口、交换机、Wi-Fi、USB、按键、LED驱动 |
| 硬盘 | USB3、UAS、自动挂载、磁盘及常见文件系统支持、SMB局域网共享 |
| 监控 | CPU、内存、负载、温度（硬件支持时）、磁盘、网络接口、设备流量及带宽监控 |
| 性能 | 兼容的官方驱动及硬件/软件流量卸载支持；不可承诺突破宽带速度 |
| 维护 | TaskPlan、必要诊断工具 |

明确去掉：DDNS、Lucky、远程接入/VPN、异地组网、内网穿透、上网时间控制、设备限速和带宽整形、下载器（Aria2/qBittorrent/yt-dlp/aMule等）、Docker、媒体服务器。基础SSH本地管理不等于VPN远程接入。

默认启动：iStore、基础联网与后台、Bandix流量监控、collectd系统统计。默认停用：OpenClash、AdGuard Home、MosDNS、SMB/ksmbd、Watchcat、硬盘休眠服务、TaskPlan等附加服务；之后按需配置。Bandix traffic.enabled=1，data_dir=/tmp/bandix，持久化流量存储关闭，重启丢失历史，避免频繁写NAND。

## 参考帖子与功能取舍

参考：https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=8464850&highlight=n60pro 。已通过用户浏览器实际读到正文：作者说明收费私人定制，无源码链接；表格分512MB＋128MB、2GB＋128MB、2GB＋512MB。按中间列取舍，不直接照搬最右列。作者也提醒128MB闪存需谨慎安装插件依赖。

已找到Bandix上游界面与核心打包仓库，使用Bandix＋LuCI Statistics覆盖监控需求，没有同时塞入旧wrtbwmon。第三方TurboACC常需要替换防火墙/内核补丁，本轮未引入；保留官方nft流量卸载组件。不能把“含卸载组件”写成“已完成性能调优”，实际启用及与代理/统计兼容性需设备验证。

## 当前代码状态

工程唯一交付位置：https://github.com/w999w/n60pro-firmware 。所有构建脚本、配置、源码锁定、说明均在仓库；不依赖任何个人电脑路径或本地文件。更换电脑或AI后，直接读取/克隆仓库与Wiki，在GitHub Actions执行。缓存可丢弃重建，不是必需数据。后续修改直接提交仓库，不创建仅存于本机的交接资料。GitHub main当前最后一次核对提交：c3a0728e3abc202e7ab07eeeded9afb31b66bfcc。后续必须先读取最新head，避免覆盖别人修改。

关键文件：
- source-lock.json：官方25.12.2及OpenClash、AdGuard LuCI、Argon、MosDNS、TaskPlan、Bandix等固定提交，两个ARM64核心下载地址与SHA256。
- feeds-lock.json：官方v25.12.2配套packages/luci/routing/telephony/video固定提交，额外iStore feed。
- config/extra.config：最终包选择、CCache、官方mt76驱动、nft-offload。
- scripts/prepare.py：准备源码、移除旧Argon/MosDNS同名feed入口、2GiB设备树声明、核心校验、首次启动设置、所选包及元数据预检。
- scripts/collect.py：FIT头、镜像大小、必需包manifest与核心暂存文件检查、SHA256。
- .github/workflows/build.yml：Ubuntu22.04、全部CPU并行、下载-j8、失败单线程详细日志、下载及2GB CCache缓存、附件14天。
- README.md：中文说明。docs/upstream-build-review.md是旧24.10历史报告，不得当作25.12已验证结论。

工作流已改成：push或默认手动运行只预检（准备＋下载）；只有workflow_dispatch并勾选full_build才完整编译。正式编译必须在预检成功后启动。缓存目前actions/cache默认仅成功任务保存，失败预检不能假定已保存缓存。未缓存整个build_dir或staging_dir。

## Actions状态快照

- 42460778880：旧24.10失败；最终Argon中文翻译包依赖luci-app-argon-config缺失。根因是新版主题与旧feed配置包产生同名翻译定义冲突。已删除旧theme/config feed入口，尚不能仅据静态修改宣称完整修复成功。
- 42475021038：旧24.10第4轮，用户要求后已取消；不是25.12成品。
- 42479064844：25.12首次预检，最后检查仍运行中。
- 42479147442：中间默认停用服务提交，已取消。
- 42479217889：最新监控默认启动提交的预检，最后检查pending，head为c3a0728e3abc202e7ab07eeeded9afb31b66bfcc。

链接：https://github.com/w999w/n60pro-firmware/actions 。当前没有已验证成功的25.12镜像！绿色下载诊断任务不等于固件成功，失败附件也可能仅是日志。

## 接手后的执行顺序

1. 读取最新main、运行列表和相应日志，优先检查最新预检。并发组cancel-in-progress=false，旧预检可能占用位置；必要时取消过时预检，仅保留最新，避免浪费。
2. 检查prepare真实make defconfig结果。当前新增了所有显式=y软件包必须保留、选中包重复定义、无条件直接依赖预检。这些检查尚未完成云端验证，解析器自身也需核实，不能机械把虚拟依赖/合法多provider当故障。
3. 修复预检暴露的实际问题。新源码不再使用237高功率defconfig，也不再强制kmod-mt_wifi；采用官方mt76及设备默认固件。
4. 预检成功后手动运行full_build=true。用户要求启动云端编译后即可停止等待，不必连续监控数小时；给出实际运行链接与状态。
5. 成功后检查真实FIT镜像、目标型号、manifest、两个核心实际打包情况、体积及SHA256。collect.py目前检查的是files暂存核心，不等于已检查rootfs内部，需补最终验证。
6. 交付具体镜像文件名、校验值及明确刷入条件。用户没有授权自动刷机/改引导/改分区。

## 重要兼容边界

官方25.12 N60 Pro使用sysupgrade.itb、FIT/UBI体系，设备DTS分区也与旧237布局不同。旧版sysupgrade.bin不能简单套用。新源码设备树声明2GiB只修改RAM声明，不负责BL2 DDR初始化。必须核对现有引导、分区和恢复方式，构建成功不等于可以直接刷。用户无TTL救砖线，不要假定刷过U-Boot就一定兼容。

## 已阅读的官方资料

- ImmortalWrt v25.12.2 README及其配套feeds、N60 Pro DTS和filogic.mk：Linux大小写敏感文件系统、非root构建、AMD64、至少4GB RAM/25GB空间，源码固定提交。
- OpenClash官方luci-app-openclash/Makefile：dnsmasq-full、bash/curl/CA、ip-full、Ruby/YAML、TUN、unzip及fw4依赖。
- iStore官方README：arm64支持、luci-compat、feed集成；商店插件仍需逐项兼容，不保证全部可装。
- GitHub缓存文档：https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching
- AdGuard最新入门：https://adguard-dns.io/kb/adguard-home/getting-started/ （旧GitHub Wiki标为过期，不能只读旧页）。注意53端口冲突及3000初始化界面。
- OpenWrt Wiki本次访问被Anubis拦截，未声称读到全文；设备实现以官方源码核对。

## 私人配置与备份边界

公开仓库/Wiki绝不放账号密码、机场订阅、控制器密钥、MAC、UUID、私人配置或备份。后续AI规则、多订阅、NAS域名和DNS配置需另行私下迁移，不从本页取凭据。

正式本地备份保存在用户电脑RouterBackups目录（N60Pro-20261108-151125），包含秘密信息，不上传。之前已验证31文件哈希及归档；包含实际外置OpenClash软链接目标。若需恢复应重新核验文件，不能用原始MTD归档当普通升级镜像。

用户要求：先看官方文档、先检查依赖再花几小时编译；不要反复仅说一句计划就停；不要擅自加回已删功能；正常实现步骤继续做，遇到真实不可解决的兼容条件再说明。

## 构建故障记录与防复发

| 运行 | 故障与原因 | 修复与复验 |
|---|---|---|
| [#1](https://github.com/w999w/n60pro-firmware/actions/runs/42459858842) | AdGuard 归档成员带 ./ 前缀，精确路径匹配失败 | 匹配前规范化前缀，保持哈希校验和唯一成员检查。 |
| [#3](https://github.com/w999w/n60pro-firmware/actions/runs/42460778880) | Argon 中文翻译与旧配置插件出现同名包，最终封装依赖指向缺失的旧插件 | 移除旧 feed 入口。预检检查重复定义，成品检查 manifest。 |
| [#7](https://github.com/w999w/n60pro-firmware/actions/runs/42479217889) | tar 启用 XZ 支持但未选中 xz-utils，Kconfig 丢弃 iStore | 显式选中 tar 和 xz-utils。以后比对 defconfig 前后包选择，失败时保留配置及包元数据。 |
| [#8](https://github.com/w999w/n60pro-firmware/actions/runs/42480174998) | 新增诊断代码的字符串转义破坏 Python 语法 | 重建诊断代码。提交前对实际待提交内容执行 Python AST 检查。 |
| [#11](https://github.com/w999w/n60pro-firmware/actions/runs/42483026908) | 依赖预检把 wget-any 等虚拟包误报为缺失 | 根据已选包的 Provides 解析别名。配置及源码下载已通过 [#12 预检](https://github.com/w999w/n60pro-firmware/actions/runs/42483539184)。 |
| [#13](https://github.com/w999w/n60pro-firmware/actions/runs/42484362143) | package/install 合成根文件系统时，软件包在 /usr/bin/AdGuardHome 安装可执行文件，files 覆盖层又在同名路径创建目录 | [修复 bf21ead](https://github.com/w999w/n60pro-firmware/commit/bf21eada7183da900f090ab097262a0c1d210a81) 改用软件包核心，同步首次启动路径及 manifest 校验。语法检查已通过，完整构建待复验。 |

开始完整编译前，核对软件包安装路径与 files 覆盖层的文件类型，尤其是跨版本迁移时。最终验收以实际 FIT 镜像、manifest 和校验值为准。日志里的 Node.js 20 弃用提示和标记 ignored 的 Make 错误应与真正导致退出的错误分开记录。
