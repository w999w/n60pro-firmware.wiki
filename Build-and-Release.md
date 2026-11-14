# 构建与发布

> 构建在 GitHub Actions 完成，不依赖个人电脑。所有可复现脚本与配置在主仓库；Wiki 保存说明，不保存私人数据。

## 关键文件

| 文件 | 作用 |
| --- | --- |
| source-lock.json | 固件/插件提交；Smart 核心使用滚动 release 与文件名模式 |
| feeds-lock.json | 配套 feeds 提交 |
| config/extra.config | 包选择、CCache、驱动与工具 |
| scripts/prepare.py | 源码、2GiB DTS、核心下载、首启助手、依赖预检 |
| scripts/collect.py | 单一型号镜像、FIT 头、体积、manifest、暂存核心与校验值 |
| .github/workflows/build.yml | Ubuntu 22.04、nproc 编译、下载缓存及 2GB CCache、发布 |
| .gitattributes | LF 行尾约束 |

当前目标为 ImmortalWrt 25.12.2 / Linux 6.12.103。它是选定基线，不代表持续追踪最新系统或内核；源码/包更新需独立审核。

## 触发规则

| 触发 | 实际行为 |
| --- | --- |
| 每天 01:00 北京时间 | 定时运行；指纹命中会跳过 Compile / Collect |
| main 构建相关文件变更 | 预检与源码下载，不完整编译 |
| 手动 full_build | 未命中成功指纹时完整编译 |
| 手动 full_build＋force_rebuild | 忽略指纹，强制完整编译 |
| README / Wiki 文档修改 | 不在构建 push 路径内，不主动编译 |

cron 0 17 * * * 为 UTC，对应北京时间次日 01:00；运行可能延迟。

## 缓存与验证

缓存 openwrt/dl 与 /home/runner/.ccache；不缓存整个 build_dir/staging_dir。正常编译 make -j nproc，失败单线程详细重试可能增加耗时。缓存主要改善重复构建，不能保证冷构建时长。

预检检查显式包是否被 defconfig 丢弃、重复定义、直接依赖与 Provides。预检通过不证明完整编译或实际启动成功。Collect 对核心检查基于暂存目录，也不等于已从最终 rootfs 解包核验。

## 成功运行与发布

- 完整构建：[运行 #38](https://github.com/w999w/n60pro-firmware/actions/runs/43009760323)，对应提交 6e792b1b。
- #39 / #40 / #41 已逐项核对：绿色成功但 Compile、Collect、Publish 均 skipped，不是三次新固件构建。
- [nightly Release](https://github.com/w999w/n60pro-firmware/releases/tag/nightly) 是预发布；2026-11-11 的镜像 47,071,508 字节，附 manifest、SHA256SUMS。
- Actions 附件保留 14 天；先确认包含实际镜像，不能把诊断附件当固件。
- nightly 为 prerelease，latest-release API 返回 404 不代表无 Release。

## 已知缺口（文档记录，尚未修改工作流）

1. 指纹只包含仓库输入，不包含滚动 Smart 核心的实际版本/资产哈希。核心更新而仓库未改时可能跳过编译。当前 prepare/download 仍运行，不能写成所有下载都被跳过。
2. 核心未固定哈希时脚本只记录 SHA256，不等同预先受信任的校验值，也不能承诺完全可复现。
3. Release 发布 continue-on-error；发布失败可能仍写成功构建标记，下次跳过编译。Artifact 成功与 Release 成功分别核对。
4. 已有 nightly tag 仅编辑说明、上传资产，没有显式移动标签；资产说明与 tag 指向提交应分别核对。
5. SHA256SUMS 包含 output 中多个文件，但 Release 只上传镜像、manifest 和校验清单；完整目录校验应使用 Actions 附件。
6. 当前设备的 rc.local / datadir init 与构建脚本并不完全相同，刷机后需要单独验证重启、无盘与缓存重建。

## 接手顺序

先读最新 main、锁定文件、Wiki 与真实运行步骤；再审查包依赖、预检日志。只有必要时触发完整构建，成功后核对镜像、manifest、校验值、引导兼容与实际启动。未经单独授权不刷机，也不以文档提交修复上述工程缺口。

历史错误见 [Troubleshooting](Troubleshooting)，刷写见 [Flash-and-First-Boot](Flash-and-First-Boot)。
