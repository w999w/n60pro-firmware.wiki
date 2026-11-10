# OpenClash 配置

> 设备侧代理的全部要点。网络与挂载见 [Network-and-Wireless](Network-and-Wireless)，日常维护见 [Operations](Operations)。

## 版本与运行模式

| 项 | 值 |
| --- | --- |
| 插件 | <code>luci-app-openclash 0.48.002</code> |
| 内核 | <code>Mihomo Meta alpha-smart-gdaf3ad0</code>（arm64，含 LightGBM） |
| 配置文件 | <code>/etc/openclash/config/home.yaml</code>（源）→ <code>/etc/openclash/home.yaml</code>（运行态） |
| 模式 | <code>en_mode=redir-host</code>、<code>proxy_mode=rule</code>、<code>core_type=Smart</code> |
| 端口 | 7890 HTTP / 7891 SOCKS / 7892 redir / 7893 mixed / 7895 TProxy / 7874 DNS / 9090 面板 |
| 面板认证 | 用户名 <code>Clash</code>，密码见私有凭据；代理端口同样需要认证，否则返回 407 |

## 代理组

共 16 个组。主出口是 Smart 组，权重偏向好订阅：

<code>policy-priority: DMIT:3</code> —— 评分按 <code>延迟 ÷ 3</code> 计算。实测把台湾垃圾节点（98ms）压过美国好节点（167–189ms）的问题解决，实际连接全部走 DMIT。

## AI 链路（两档）

<code>OpenAI / Claude / Gemini → AI-US-Priority (fallback)</code>
<code>  ├─ AI-US-Preferred       use AI-DMIT-US, filter (?i)AI|家宽   → 4 个家宽</code>
<code>  └─ AI-US-DMIT-Backup     use AI-DMIT-US, exclude-filter 同上 → 3 个美国普通节点</code>

探测 URL <code>https://api.openai.com/v1/models</code>，期望状态码 <code>401</code>，间隔 60s。

- 原第三档 <code>AI-US-Combined-Backup</code> 已删除：坏订阅只有台湾节点，按"美国"过滤后为 0，该组恒为 REJECT
- 设计意图：**先 AI/家宽，家宽都没有才用美国普通节点**，两者都不可用则 REJECT（不用机房 IP 污染风控）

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
