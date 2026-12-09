# OpenClash

更新日期：2026-12-09（北京时间）。本文记录固件内置的版本、分组与 DNS 策略，以及运行期的已知约束。

## 版本与来源

| 对象 | 版本 / 位置 | 说明 |
| --- | --- | --- |
| 插件 | **OpenClash 0.48.002** | 由 `source-lock.json` 锁定后从源码编译，屏蔽 feeds 自带旧版 |
| 内核 | **官方 meta 包**，约 13.4 MB | `OpenClash/core/master/meta/clash-linux-arm64.tar.gz` |
| 内核路径 | `/etc/openclash/core/clash_meta` | 闪存真实文件，不软链到内存盘 |
| 控制面板 | Metacubexd v1.278.1、Zashboard v3.30.0 | 均编入镜像，覆盖插件自带版本 |
| 默认状态 | **关闭** | 首次需在 LuCI 手动启用一次 |

插件与内核都编进 squashfs 只读层，运行期不再占用 overlay。原因见首页「关键约束」。**内置不等于永久免疫**：运行期再次在线升级会 copy-up 回 overlay。

## 分组策略（三级降级）

`Daily-Auto` 是 fallback 组，按顺序检查两个子组：

| 层级 | 组 | 内容 |
| --- | --- | --- |
| 1 | `Daily-Good` | url-test，排除标记为 🔴 的低质量共享节点 |
| 2 | `Daily-Any` | url-test，全量节点兜底 |

只要优质池里还有可用节点就一直用它，全部不可用时才降级到全量池。节点名里的 🟢/🟡/🔴 是节点质量评级，不是延迟。

`Daily-Auto` 的 tolerance 设为 30、`max-failed-times` 为 2，以便更快切到明显更快的节点、更快剔除坏节点。

DMIT 自有节点**不参与日常分组**：专线流量有限，仅服务 AI 与指定服务。

## AI 链路

OpenAI / Claude / Gemini → `AI-US-Priority`（fallback），三档次第回退：

1. DMIT 美区，名称含 AI 或 家宽
2. DMIT 其他美区
3. Combined 组合订阅美区

探测使用 OpenAI models 接口、期望 HTTP 401、间隔 60 秒。它只反映探测时该接口的响应，不能证明 Claude/Gemini 全业务可用。

## 分流规则

| 流量 | 处理 |
| --- | --- |
| 游戏（国内及国际） | 在线游戏规则集，优先 DIRECT |
| Apple | 在线规则集 DIRECT |
| DeepSeek | 在线 DeepSeek 规则集 DIRECT |
| linux.do 及子域 | Daily-Auto |
| GitHub / GitHub-Download | 仅走订阅节点，测速用 github.com/robots.txt |
| 微软商店 | `mp.microsoft.com` 等四条 DOMAIN-SUFFIX 直连，置于 microsoft-combined 之前 |
| OpenAI / Claude / Gemini / AI | 各服务组 → AI-US-Priority |
| 国内域名 / IP | 在线 cn / ip-cn 规则 DIRECT |
| 其他国外 / 最终匹配 | 对应国外组 / Foreign |

各专用组的测速地址使用该服务自己的端点（如 `linux.do/robots.txt`、`claude.ai/robots.txt`）。**改动测速地址时必须同步核对 `expected-status`**：若设为 204 而端点返回 200，整组健康检查会全部失败、选不出节点。

## DNS

| 层 | 配置 |
| --- | --- |
| 客户端 | 路由器 dnsmasq |
| dnsmasq 上游 | `127.0.0.1:7874`，`noresolv=1` |
| 国内 / 直连解析 | 腾讯 DoH、阿里 DoH，DIRECT |
| 国外解析 | Google / Cloudflare DoH，经 Foreign |
| 内网域名 | NAS hosts 与本地 domain 记录，按设备私有配置 |

**已知单点**：`noresolv=1` 会让 dnsmasq 忽略 `resolv.conf.auto` 里的备用 DNS，全部查询只走内核。内核的国外解析又依赖 Foreign 组，因此**节点全部不可用时会出现全网络域名解析超时**。排查顺序：先确认 `enable=1` 且核心在跑，再确认 `/tmp/openclash/providers` 有订阅文件。

## 更新机制

| 对象 | 机制 |
| --- | --- |
| Combined / DMIT 节点 | HTTP provider，interval=3600，核心热刷新 |
| 在线规则 | MRS 为主，interval=86400 |
| 配置订阅 auto_update | 关闭，不自动重新生成主配置 |
| GEO 数据库 | 当前不依赖，保持自动更新关闭 |
| 插件 / 内核 / 面板 | **随固件更新**，运行期不做在线升级 |

定时重启**不再加入 cron**：历史上重启时若恰逢写入未落盘，曾造成 UBIFS 只读、配置丢失。需要重启时手动执行。

## 文件与验证

核心是 `/etc/openclash/core/clash_meta` 真实文件；`providers` 与 `rules` 在 `/tmp/openclash`（内存盘，重启重建）。

修改配置前建议先复制 `/etc/openclash/config/home.yaml` 到外盘。私人订阅、密钥与分组偏好不写入本仓库或 Wiki。
