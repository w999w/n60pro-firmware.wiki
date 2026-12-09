# 构建与发布

> 构建在 GitHub Actions 完成，不依赖个人电脑。所有可复现脚本与配置在主仓库；Wiki 保存说明，不保存私人数据。

## 关键文件

| 文件 | 作用 |
| --- | --- |
| source-lock.json | 固件/插件提交；OpenClash 锁定 v0.48.002（e553e82） |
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

## 镜像内置组件

以下四项在构建期下载并放入 `files/`，随 squashfs 一起打进镜像，运行期不占 overlay：

| 组件 | 来源 | 落点 |
| --- | --- | --- |
| OpenClash 0.48.002 | `source-lock.json` 锁定的 vernesong/OpenClash | `package/custom/openclash-src`，并屏蔽 feeds 同名包 |
| Mihomo 内核 | `OpenClash/core/master/meta/clash-linux-arm64.tar.gz` | `files/etc/openclash/core/clash_meta` |
| Metacubexd v1.278.1 | GitHub release `compressed-dist.tgz` | `files/usr/share/openclash/ui/metacubexd` |
| Zashboard v3.30.0 | GitHub release `dist-cdn-fonts.zip` | `files/usr/share/openclash/ui/zashboard` |

`files/` 层在镜像组装时优先级高于包安装内容，因此会覆盖插件自带的旧面板。解压时拒绝绝对路径与 `..`，并断言两个 `index.html` 存在，缺一即构建失败。

## 已知缺口

1. 内核走 OpenClash 官方 `core/master/meta` 滚动路径，没有固定资产哈希。构建前会解析 `core_version` 并入指纹，因此**内核变化会触发重新编译**，但"同一指纹完全复现同一二进制"仍不成立。
2. 指纹只覆盖仓库输入与内核版本，不覆盖 Actions runner 环境差异；编译器版本漂移不在记录范围内。
3. `nightly` 为 prerelease，latest-release API 返回 404 不代表没有 Release。
