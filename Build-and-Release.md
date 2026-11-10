# 构建与发布

> 构建在 GitHub Actions 上跑，不依赖个人电脑。刷入与首启设置见 [Flash-and-First-Boot](Flash-and-First-Boot)。

## 代码状态

- 唯一交付位置：<https://github.com/w999w/n60pro-firmware>
- 全部构建脚本、配置、源码锁定、说明都在仓库内
- 改动前必须先读最新 head，避免覆盖他人修改

关键文件：

| 文件 | 作用 |
| --- | --- |
| <code>source-lock.json</code> | 官方 25.12.2 与各插件固定提交、ARM64 核心地址与 SHA256 |
| <code>feeds-lock.json</code> | 官方配套 packages/luci/routing/telephony/video 提交，额外 iStore feed |
| <code>config/extra.config</code> | 包选择、CCache、官方 mt76 驱动、nft-offload（已移除 AdGuardHome 与 Watchcat） |
| <code>scripts/prepare.py</code> | 准备源码、2GiB 设备树声明、核心校验、首启设置、包与元数据预检 |
| <code>scripts/collect.py</code> | FIT 头、镜像大小、manifest、核心暂存与 SHA256 检查 |
| <code>.github/workflows/build.yml</code> | Ubuntu 22.04、并行下载、2GB CCache、定时与手动触发、指纹跳过 |
| <code>.gitattributes</code> | 固定 <code>eol=lf</code>，防止 Windows 编辑引入 CRLF |

## 触发规则

| 触发方式 | 执行内容 |
| --- | --- |
| <code>push</code> 到 main（改动 <code>scripts/**</code>、<code>config/**</code>、<code>*.yml</code>、<code>*-lock.json</code>） | 预检 ＋ 下载源码，**不编译** |
| 手动 <code>workflow_dispatch</code>（勾选 <code>full_build</code>） | 完整编译 |
| **定时 <code>schedule</code>：每天 01:00（CST）** | 完整编译，无需人工 |
| 定时任务中输入未变化 | 指纹命中则跳过编译（见下） |

> GitHub 的 cron 一律按 UTC：<code>0 17 * * *</code> = 北京时间次日 01:00。定时任务在高峰期可能延迟数十分钟。

## 指纹跳过机制

对 <code>source-lock.json</code>、<code>feeds-lock.json</code>、<code>config/**</code>、<code>scripts/**</code>、<code>build.yml</code> 计算内容指纹：

- 用 <code>actions/cache/restore</code> 的 <code>lookup-only</code> 查询该指纹是否已成功构建过
- 命中则跳过 <code>Compile</code>/<code>Collect</code>，只跑预检与上传诊断
- 只有整套流程（含 artifact 上传）成功后才写入标记；上传失败会自动重试
- <code>push</code> 触发的预检**不写标记**，避免误跳过
- 需要强制重编时，手动触发并勾选 <code>force_rebuild</code>

## Actions 快照（2026-11-10）

| 时间（CST） | 运行 | 事件 | 结果 |
| --- | --- | --- | --- |
| 11-09 11:13 | #15 | dispatch | 成功（完整构建） |
| 11-10 15:43 | #16 | push | 成功（预检，392 包） |
| 11-10 15:51 | #17 | dispatch | 成功（1:54:28，产物 SHA256 <code>7a575e8f…</code>） |
| 11-10 19:28 | #19 | dispatch | 成功（验证新工作流） |

## 接手后的执行顺序

1. 读最新 main、运行列表与日志，优先检查最新预检。并发组 <code>cancel-in-progress=false</code>，旧预检会占位
2. 检查 <code>make defconfig</code> 结果：显式 =y 包必须保留、选中包不得重复定义、无条件直接依赖必须被选中（虚拟依赖与合法多 provider 不能机械判为故障）
3. 修复预检暴露的问题
4. 预检通过后触发完整编译
5. 成功后核对 FIT 镜像、目标型号、manifest、核心是否真实打包、体积与 SHA256
6. 交付文件名、校验值与刷入条件；**未授权不要自动刷机**

## 兼容边界

官方 25.12 N60 Pro 使用 <code>sysupgrade.itb</code>、FIT/UBI 体系，设备 DTS 分区与旧 237 布局不同，旧版 <code>sysupgrade.bin</code> 不能套用。2GiB 声明只改 RAM，不负责 BL2 DDR 初始化。

必须核对现有引导、分区与恢复方式；**构建成功不等于可以直接刷**。用户无 TTL 救砖线，不要假定刷过 U-Boot 就一定兼容。

刷写步骤见 [Flash-and-First-Boot](Flash-and-First-Boot)。
