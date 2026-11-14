# OpenClash 配置

> 设备侧代理的全部要点。网络与挂载见 [Network-and-Wireless](Network-and-Wireless)，日常维护见 [Operations](Operations)。

## 版本与运行模式

| 项 | 值 |
| --- | --- |
| 插件 | <code>luci-app-openclash 0.48.002</code> |
| 内核 | <code>Mihomo Meta alpha-gbc76c13</code>（arm64，当前实际运行版本） |
| 配置文件 | <code>/etc/openclash/config/home.yaml</code>（源）→ <code>/etc/openclash/home.yaml</code>（运行态） |
| 模式 | <code>en_mode=redir-host</code>、<code>proxy_mode=rule</code>、<code>core_type=Meta</code> |
| 端口 | 7890 HTTP / 7891 SOCKS / 7892 redir / 7893 mixed / 7895 TProxy / 7874 DNS / 9090 面板 |
| 面板认证 | 用户名 <code>Clash</code>，密码见私有凭据；代理端口同样需要认证，否则返回 407 |

## 代理组

日常出口为 `Daily-Auto`（url-test），同时使用 Combined 和 DMIT。保留当前游戏直连、redir-host 和普通 Meta 配置；用户确认该配置已减少 LOL 延迟与卡顿，不据此单独推断某一参数是改善原因。

## AI 链路（三档，2026-11-14恢复）

OpenAI / Claude / Gemini → AI-US-Priority（fallback），依次选择：

1. AI-US-Preferred：DMIT 美区，名称包含 AI **或** 家宽。
2. AI-US-DMIT-Backup：DMIT 其他美区节点。
3. AI-US-Combined-Backup：组合订阅中的美区节点。

第三档复制 Combined 的 HTTP provider 来源和小时更新周期，另加美区过滤；不写入任何订阅地址。AI 探测使用 OpenAI models 接口、期望 401，此探测不保证 Claude/Gemini 的完整业务可用性。全部不可用时 REJECT，不回退直连或非美区。

此前因组合订阅暂时没有美区节点而删除第三档，不符合用户的长期兜底要求；2026-11-14 已恢复，运行 API 当时显示筛出 20 个节点，优先出口仍为 AI-US-Preferred。订阅随时变化，节点数仅为该次快照。

## 规则

<code>RULE-SET 21 条 ＋ DOMAIN 2 条 ＋ MATCH,Foreign</code>，无任何 <code>GEOIP</code>/<code>GEOSITE</code> 规则。

顺序要点：<code>linux.do → Daily-Auto</code>、<code>nas.q88p.cc → DIRECT</code> 置于最前；随后 AI（openai/anthropic/google-gemini/category-ai-!cn/category-ai-cn）→ 地区与服务组 → <code>cn</code>/<code>ip-cn</code> 直连 → <code>geolocation-!cn</code> → <code>MATCH,Foreign</code>。

## DNS

| 项 | 配置 |
| --- | --- |
| 模式 | <code>redir-host</code>，监听 <code>0.0.0.0:7874</code> |
| nameserver | <code>dns.google</code>（#Foreign）、<code>dns.cloudflare.com</code>（#Foreign，冗余） |
| 直连解析 | <code>doh.pub</code>、<code>dns.alidns.com</code> |
| 策略 | AI 规则集走 AI-US-Priority；cn/private/games 走国内 DoH；<code>+.lan</code> 与 <code>nas.q88p.cc</code> 走 192.168.6.1 |
| hosts | <code>nas.q88p.cc = 192.168.6.100</code> |

## 更新机制（重要）

| 层 | 机制 | 是否重启 |
| --- | --- | --- |
| 节点列表 | provider <code>interval: 3600</code>，内核进程内热刷新 | ❌ |
| 规则集（21 个 mrs） | <code>interval: 86400</code>，热刷新 | ❌ |
| 订阅配置层 | <code>auto_update=0</code>，已关闭自动重生成 | — |
| 计划重启 | 每周三 02:00 cron | ✅ 唯一计划内重启 |

订阅内容变化**不会**触发重启——节点与规则都靠热刷新，分流规则的改动留到每周三那次统一生效。

## 2026-11-10 的优化记录

| 项 | 改动 | 依据 |
| --- | --- | --- |
| 出口权重 | <code>DMIT:1.2 → DMIT:3</code> | 实测坏订阅台湾节点更快，1.2 倍压不住 |
| AI 空壳 | 删除组与 provider | 恒为 REJECT，无意义 |
| geodata | 删除 GeoIP.dat/GeoSite.dat/ASN.mmdb（35.3 MB），关闭 5 个更新开关 | 配置中 0 条 GEOIP/GEOSITE 规则，数据从未被查询 |
| 规则集 | <code>global-media</code>(classical yaml 953 条) → <code>category-media</code>(mrs 1580 条) | 降低解析开销 |
| DNS | 增加 Cloudflare DoH 冗余 | Foreign 组异常时不至于 DNS 全断 |

> 曾尝试给 dnsmasq 加 <code>223.5.5.5</code> 备用上游并撤回：dnsmasq 多 server 是并发择优而非故障转移，会让部分国外域名拿到被污染结果，破坏 redir-host 分流。

## 常见现象

| 现象 | 原因 |
| --- | --- |
| 代理端口返回 <code>407</code> | 启用了代理认证，客户端需带用户名密码（透明代理不需要） |
| <code>unsupported type: smart</code> | 内核被换成标准构建；需用 Smart 内核 |
| 面板显示只有 3 个节点 | <code>exclude-filter</code> 过滤了"到期/流量/剩余"类条目 |

## 2026-11-14 复核与变更

- 保留用户已确认改善 LOL 体验的配置，不切换 Smart、不调整游戏分流。
- 恢复上述三级 AI 回退；源配置和自定义规则修改前已在设备外接盘私下备份。
- DeepSeek 接入 MetaCubeX/meta-rules-dat 的在线 classical 规则集，每日刷新。上游当前列出 deepseek.com、deepseeksvc.com；保留既有 deepseek.ai 后缀直连。DOMAIN-SUFFIX 同时覆盖子域名，无需逐个枚举 chat/api/www。
- 三个 DeepSeek 域名后缀使用国内直连 DoH，避免被通用 AI DNS 策略送往美区。未添加固定 IP 直连。
- 当前规则使用独立 MRS/YAML providers，未发现 GEOIP/GEOSITE 规则或 DNS geoip/geosite 依赖；保留 GEO 数据库自动更新关闭，规则 providers 自行每日更新。以后添加数据库依赖时应重新评估。
- 核心在闪存真实目录；proxy_provider/rule_provider 指向 /tmp/openclash，当前设备有 init/rc.local 重建调用。设备现状与下次构建首启逻辑应分别验证。
- 本次不改固件构建、不触发 Actions。运行配置校验通过；不把已有 TLS 测速差异视作 Smart/url-test 的因果证明。

在线 DeepSeek 规则来源：https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/classical/deepseek.yaml