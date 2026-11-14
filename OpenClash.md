# OpenClash 配置

> 当前设备基线：2026-11-14。构建预装 Smart 核心与当前运行的普通 Meta 要分别看待。

## 版本与模式

| 项 | 当前设备 |
| --- | --- |
| 插件 / 核心 | OpenClash 0.48.002 / Mihomo Meta alpha-gbc76c13 ARM64 |
| 模式 | redir-host，Rule；core_type=Meta，smart_enable=0 |
| 源 / 运行配置 | /etc/openclash/config/home.yaml → /etc/openclash/home.yaml |
| DNS / API | 7874 / 9090；API 需要认证 |
| 其他端口 | HTTP 7890、SOCKS 7891、redir 7892、mixed 7893、TProxy 7895 |
| 默认与现状 | 新镜像 OpenClash 默认关闭；当前设备已开启 |

用户确认现有配置改善 LOL 延迟卡顿，保留。普通 Meta 不支持 smart 组；不单独打开 Smart 开关而忘记核对核心和分组。核心被替换的具体原因未确认，不将“自动回退”当作已证实事实。

## 日常与流媒体

Daily-Auto 使用 url-test，同时从 Combined 与 DMIT 选择。Telegram、Streaming、TikTok、Foreign 和常见流媒体组保留既有选择结构与缓存选择；不承诺仅靠低延迟探测就能解锁全部平台。

不再沿用旧文档“所有流量实际都走 DMIT”或 Smart 权重效果的断言。节点数量、地区和质量随订阅变化。

## AI 链路（三档）

OpenAI / Claude / Gemini → AI-US-Priority（fallback）：

1. **AI-US-Preferred**：DMIT 美区，名称含 AI **或** 家宽。
2. **AI-US-DMIT-Backup**：DMIT 其他美区。
3. **AI-US-Combined-Backup**：Combined 组合订阅美区。

第三档使用独立的 AI-Combined-US HTTP provider，继承 Combined 来源、小时更新周期，并增加美区过滤。公开文档不保存来源 URL。2026-11-14 运行 API 显示第三档 20 个节点，优先出口仍为第一档；节点数不是长期保证。

探测为 OpenAI models 接口、期望 HTTP 401、间隔 60 秒。它只能反映探测时该接口的响应，不能证明 Claude/Gemini 全业务可用。全部不可用时 REJECT，不回退直连或非美区。

此前因组合订阅临时无美区节点而删除兜底，已按用户长期要求恢复。

## 分流规则

| 流量 | 当前处理 |
| --- | --- |
| 游戏（国内及国际） | 在线游戏规则集，优先 DIRECT |
| Apple | 在线规则集 DIRECT |
| DeepSeek | 在线 DeepSeek 规则集与保留的 deepseek.ai 后缀 DIRECT |
| linux.do 及子域 | Daily-Auto |
| nas.q88p.cc / 私网 | DIRECT |
| OpenAI / Claude / Gemini / AI | 各服务组 → AI-US-Priority |
| 国内域名 / IP | 在线 cn / ip-cn 规则 DIRECT |
| 其他国外 / 最终匹配 | 对应国外组 / Foreign |

DeepSeek 来源：[MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/classical/deepseek.yaml)，当前上游包含 deepseek.com 与 deepseeksvc.com。DOMAIN-SUFFIX 自动覆盖 chat/api/www 等子域，不必逐个列举；不添加可能变化或共享的固定服务器 IP。

自定义优先规则与 provider 定义需要一起保留。规则源文件与生成物不同，不能只改运行配置。

## DNS

| 层 | 当前配置 |
| --- | --- |
| 客户端 | 路由器 dnsmasq |
| dnsmasq 上游 | 127.0.0.1:7874，noresolv=1 |
| 国内 / 直连解析 | 腾讯 DoH、阿里 DoH，DIRECT |
| 国外解析 | Google / Cloudflare DoH，经 Foreign |
| AI 解析 | AI-US-Priority |
| DeepSeek 三个域名后缀 | 国内直连 DoH，避免通用 AI DNS 策略绕美区 |
| 内网域名 | NAS hosts 与 .lan 解析按设备私有配置 |

2026-11-14 核对未发现 GEOIP/GEOSITE 分流规则或 DNS 中的相应匹配依赖。配置中的 geox 下载 URL 本身不代表规则实际使用数据库。

## 更新机制

| 对象 | 机制 |
| --- | --- |
| Combined / DMIT / AI-Combined-US 节点 | HTTP provider interval=3600，核心热刷新 |
| 在线规则 | MRS 为主；DeepSeek classical YAML，interval=86400 |
| AI-DMIT-US | 本地 file provider；生成来源与同步机制需要另行核查，不能只凭 interval 认定会跟随 DMIT 更新 |
| 配置订阅页面 auto_update | 关闭，不自动重新生成整个主配置 |
| GEO 数据库 | 当前未依赖，保持自动更新关闭 |
| 插件 / 核心 | 每天 03:00 检查，不自动升级 |
| 重启 | 周三 02:00 服务重启；每月 1 日 02:30 整机重启 |

节点与规则热刷新不需要等待周三。订阅提供者改变节点和重新生成整份配置是不同机制；当前自定义分流不会从机场配置自动合并。

## 文件与验证

核心为 /etc/openclash/core/clash_meta 真实文件；providers/rules 链接到 /tmp/openclash。当前设备已有启动重建调用，新镜像的启动覆盖程度见 [Flash-and-First-Boot](Flash-and-First-Boot)。

修改前备份：设备 /mnt/sda1/router-backups/review-20261114，不公开内容。2026-11-14 校验通过、运行态包含三级回退及 DeepSeek DNS/规则，DeepSeek 官网与 NAS 返回 200。没有执行真实对局或逐平台解锁测试，也未模拟全部节点故障。
