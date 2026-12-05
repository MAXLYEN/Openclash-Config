# 更新记录

本模板引用的规则碎片来自 [Openclash-Rule](https://github.com/MAXLYEN/Openclash-Rule)，规则内容的更新与本模板的更新没有直接关系。

设计约定与架构说明不在本文件，见 [docs/design-notes.md](docs/design-notes.md) 与 [docs/architecture.md](docs/architecture.md)。

---

## 2026-12-05 — v2.33

- 按用户要求（「把几个冷门节点加到UnpopularNet」）自定义组 `UnpopularNet` 由 `Proxy, Auto-Test` 改为 `Proxy, BRNet, NGNet, PHNet, Auto-Test`：默认仍为 `Proxy`，`Tur_Domain` 出口不变；只加锚点组，不直接引用节点池。属于规则 4「自定义组不改候选」的用户指定例外，原行以 `;【冷门节点 v2.33】` 前缀注释保留

---

## 2026-12-05 — v2.32

- 按用户要求接入菲律宾住宅 SOCKS5 落地节点 `PH-SOCKS-1`：新增 `🇵🇭 PH Node` 池（正则只写 `PH-SOCKS`，备用区注释掉的通用 PH 池不启用）与 `PHNet` 锚点，结构同 `BRNet` / `NGNet`
- 引用 Openclash-Rule `191b780` 新增的 `PH_Domain`（11 条：coins.ph 系、Maya、OwnBank、GCash / Mynt、Globe，原在 `JP_Domain`），归 `PHNet`，放在 ⑨ 地区区 `US_Domain` 之前：`m-gcash-com.s3.ap-southeast-1.amazonaws.com` 放后面会被 `US_Domain` 的 `amazonaws.com` 截走。平台专属区之后的位置不变，不抢平台组。`PH_IP` 目前是空占位，暂不引用
- `Auto-Test` 排除正则补上 `PH-SOCKS`（Go `regexp` 实测：BR/NG/PH 三个住宅节点不匹配，机场节点、`US-ATT-*`、`RackNerd-*` 照常匹配）；原行以 `;【菲律宾住宅 v2.32】` 前缀注释保留
- 头部与 docs 中「JPNet 挂靠菲律宾」的说明改为菲律宾走 `PHNet`；平台组不加 `PHNet`；`validate_ini.py` 的 `PAIRED_EXEMPT` 补上 `PHNet`

---

## 2026-12-05 — v2.31

- 住宅 SOCKS5 按流量计费，按用户要求不让测速自动选中：`Auto-Test` 正则由 `.*` 改为排除 `BR-SOCKS` / `NG-SOCKS` 开头节点的展开式（只用 RE2 支持的语法，已用 Go `regexp` 实测：两个住宅节点不匹配，机场节点、`US-ATT-*`、`RackNerd-*` 照常匹配）。其他自动选择组（各节点池、`🇺🇸 US Alt`）本就不收这两个节点。住宅节点只在面板手选 `BRNet` / `NGNet` 或锚点末尾 `.*` 时使用
- `Spotify`、`YouTube` 去掉 v2.30 新加的 `BRNet` 候选，只保留 `NGNet`，默认仍为 `USNet`；`BRNet` 锚点与 `BR_Domain → BRNet` 规则不变
- 原 `Auto-Test` 行以 `;【住宅排除 v2.31】` 前缀注释保留

---

## 2026-12-05 — v2.30

- 按用户要求接入两个在 Xboard 自建的住宅 SOCKS5 落地节点：`BR-SOCKS-1`（巴西）、`NG-SOCKS-1`（尼日利亚）
- 恢复 v2.28 停用的 `BRNet` 锚点与 `🇧🇷 BR Node` 池，池正则改为只匹配 `BR-SOCKS`，不收机场的巴西节点；`BR_Domain` 由 `USNet` 改回 `BRNet`（规则位置不变）
- 新增 `NGNet` 锚点与 `🇳🇬 NG Node` 池（正则 `NG-SOCKS`），结构与其他地区锚点一致
- `Spotify`、`YouTube` 组增加 `BRNet` / `NGNet` 候选，默认仍为 `USNet`
- v2.28 并入 `USNet` 的其他平台组巴西候选（Netflix、Steam、Bybit Global 等）不恢复。改动前的原行以 `;【住宅落地 v2.30】` 前缀注释保留；`validate_ini.py` 的 `PAIRED_EXEMPT` 补上 `NGNet`

---

## 2026-11-27 — v2.29

- 按用户要求将 AWS 全部改走美国出口：IP 规则区的 `Amazon_IP` 由 `Proxy` 改挂 `USNet`（位置保持在 `Game_IP` / `Supercell_IP` / `Blizzard_IP` / `GlobalMedia_IP` 之后不变）
- 配合 Openclash-Rule 在 `US_Domain` 补齐 AWS 全球官方域名（含 `.aws`、`amazonaws.com`、`awsapps.com`、`cloudfront.net` 等，不含中国区）

---

## 2026-11-18 — v2.28

- 按用户要求注释停用 `BRNet` 锚点和 `🇧🇷 BR Node` 节点池，`BR_Domain` 改归 `USNet`，规则位置保持不变
- 11 个平台组将 `BRNet` 候选迁到 `USNet`，已有美国候选的合并重复项，保留 `USNet` / `USAlt` 配对。包含用户指定的自定义组 `Custom-Made`、`Bybit Global`；后者默认仍为 `AUNet`，美国属于其受限地区，新增美国候选是本轮用户指定的例外
- 所有改动原行以 `;【BR 并入 US v2.28】` 注释保留，README、架构与设计说明同步更新

---

## 2026-11-13 — v2.27

- IP 规则区在 `Lan_IP` 之后引用 Openclash-Rule `0e7ca9c` 发布的 `Custom-Made_IP`，归现有 `Custom-Made` 组。14 条单地址规则覆盖 115 访问入口、µTorrent 更新、迅雷登录与公共 BT DHT 引导节点；优先于其他公网平台和地区 IP 规则，内网直连保持优先

---

## 2026-11-02 — v2.26

- 巴哈姆特动画疯（`Bahamut_Domain` 与 `[]GEOSITE,bahamut`）由临时合并组 `Global TV` 改归香港本地锚点 `HKNet`（用户 2026-11-02 指定「把动画疯的平台相关域名加到HK」）：`Bahamut_Domain`（`bahamut.com.tw`、`gamer.com.tw`、`bahamut.akamaized.net`、`hinet.net`、`viblast.com`）及 `GEOSITE,bahamut` 在 ⑧ 平台专属区直挂 `HKNet`，既保留先于 `GlobalMedia_Domain` 的首命中优先级，又固定走香港出口
- 配合 Openclash-Rule 停用 `Custom_Proxy_Domain`（③ 区 `Proxy` 组，默认香港）中的 `google-analytics.com`、`googleanalytics.com`、`ssl-google-analytics.l.google.com`、`app-measurement.com`、`crashlyticsreports-pa.googleapis.com`、`recaptcha.net` 共 6 条规则，使其落入 ⑧ 区 `Google_Domain`（默认 `USNet`），堵死 `www.google-analytics.com` 等仍走香港的漏口
- `docs/architecture.md`、`docs/design-notes.md` 同步更新

---

## 2026-11-02 — v2.25

全面封堵 Google 账号向国内直连或香港暴露位置信号（用户 2026-11-02 指定，解决 Google 账号关联地区被判为 China 导致 Antigravity 报 `UNSUPPORTED_LOCATION`）：

- ⑤ 精确直连区注释停用 `GoogleCN_Domain` 与 `[]GEOSITE,google-cn`（连同 v1 里的同名行一并注释），配合 Openclash-Rule 停用 `Direct_Domain` 中的 `clientservices.googleapis.com` / `update.googleapis.com` 及 `GoogleCN_Domain` 全部 16 条条目，使 Google 客户端状态同步、更新、静态资源与遥测全部落入 ⑧ 区 `Google_Domain` / `[]GEOSITE,google` 走代理，不再有任何 Google 流量直连暴露中国大陆 IP
- `Google` 与 `YouTube` 策略组第一候选统一改为 `USNet`（紧跟 `USAlt`），并移除 `Proxy`（香港）候选，与 `AI` 组（Gemini / Antigravity）保持同一美国出口
- `docs/architecture.md`、`docs/design-notes.md` 同步更新

---

## 2026-11-01 — v2.24

- IP 规则区新增引用 `Claude_IP`（Openclash-Rule `84a62d1` 将其由空占位转为正式规则集，收录 Anthropic 官方 IP 段 `160.79.104.0/21`、`2607:6bc0::/32` 与 `IP-ASN,399358` 共 3 条），排在平台专属段（`GoogleFCM_IP` 之后、`Telegram_IP` 之前，已注释的 `Copilot_IP` / `OpenAI_IP` 紧下方）。按 v2.20 临时合并约定挂 `AI` 组（默认 `USNet`），原组名 `Claude` 以 `;【临时合并 v2.20】` 注释行保留

---

## 2026-10-25 — v2.23

EU 并入 UK（用户 2026-10-25 指定）：欧洲规则默认走英国，策略组 55 → 54。改动以注释形式保留：cfg 原行以 `;【EU 并入 UK v2.23】` 前缀注释，紧随其后是新行，改回时删新行、去掉前缀即可。

- `EUNet` 锚点第一候选由 🇩🇪 DE Node 改为 🇬🇧 UK Node：`EUNet_Domain`、`EUNet_IP`、`BybitEU_Domain` 默认走英国。规则区不动，仍指向 `EUNet`；要走欧洲时在面板里从 `EUNet` 末尾的 `.*` 选具体节点。**这是本版唯一的出口变化**
- 🇩🇪 DE Node 节点池注释停用；家宽方案（本来就未启用）里的 🏠 DE Home 同样注释，`Residential` 候选去掉它
- 16 个平台组去掉 `EUNet` 候选（与 `UKNet` 重复）：Netflix、Disney+、HBO、Global TV、Spotify、PrimeVideo、YouTube、AI、Cryptocurrency、Paypal、Meta、Snapchat、Speedtest、Shopping Platform、Steam、Custom-Made。`Custom-Made` 是用户自定义组，按用户指定作为规则 4 的例外一并修改
- Bybit EU App 用英国 IP 可以登录（用户实测）
- README、`architecture.md`、`design-notes.md` 同步

---

## 2026-10-11 — v2.22

按用户澄清修正 v2.21：只有 `USNet` 与 `USAlt` 成对，节点池与地区锚点组不动，自定义组也适用；Meta 默认出口改为 `USAlt`。

- 撤回 `HKNet` 与 `Proxy` 的成对（从 26 个平台组移除 `HKNet` 候选）
- 撤回 `USNet` 锚点里加的 🇺🇸 US Alt 池（锚点组不动）
- 自定义组 `Self-Hosted`、`Custom-Made` 补上 `USAlt`（紧跟 `USNet`）；`PT`、`UnpopularNet`、`Bybit Global` 本来没有 `USNet`，不变
- `Meta` 组候选改为 `USAlt` 在首位、`USNet` 第二：Facebook / Instagram / WhatsApp 等默认走美国备用出口（🇺🇸 US Alt 池，RackNerd 优先）。**这是本版唯一的出口变化**
- `validate_ini.py` 的 `PAIRED_GROUPS` 只剩 `{'USNet': 'USAlt'}`，豁免名单只剩地区锚点组
- design-notes 第二节规则 6 改写，`architecture.md`、`troubleshooting.md` 同步

---

## 2026-10-11 — v2.21

新规则：因特殊需求拆出的同地区代理组必须与原组一起出现（用户 2026-10-11 指定，design-notes 第二节规则 6）。默认出口不变，只是多了候选。

- 所有非自定义平台组：候选有 `USNet` 的紧跟着加 `USAlt`，有 `Proxy` 的紧跟着加 `HKNet`（共 53 处）
- `USNet` 锚点第二候选加 🇺🇸 US Alt 池，与 `USAlt` 锚点的「US Alt + US Node」对称
- `validate_ini.py` 新增检查 4a：`PAIRED_GROUPS = {'USNet': 'USAlt', 'Proxy': 'HKNet'}`，平台组缺拆出组即报 ERROR；锚点组与用户自定义组（Self-Hosted / Custom-Made / UnpopularNet / Bybit Global / PT）豁免
- 自定义组按规则 4 未改候选

---

## 2026-10-11 — v2.20

为减少代理组做临时合并（策略组 66 → 55）。规则 1b 不改，合并以注释形式临时生效：cfg 原行以 `;【临时合并 v2.20】` 前缀注释保留，紧随其后是临时行，改回时删临时行、去掉前缀即可。默认出口全部不变。

- ChatGPT / Copilot / Claude / Gemini / Apple AI / AI Coding 六组合为一个 `AI` 组（默认 `USNet`，候选同原各组）
- 撤回 v2.19 的拆分：Crypto.com / OKX / Binance（含 `Binance_IP`）并回 `Cryptocurrency`，Nvidia 回到直挂 `USNet`
- Bahamut、Apple TV+ 并入 `Global TV`（均默认香港）
- 用户决定：`PT` 列入自定义组（不拆、不并、不改候选）；`Game Platform` 不按商店拆；`Ozon` 留在 `Shopping Platform`
- `design-notes.md` 第二节新增「临时例外」清单，`architecture.md`、`troubleshooting.md` 同步更新

---

## 2026-10-11 — v2.19

代理组拆分 / 合并规则定稿（用户 2026-10-11），写入 `docs/design-notes.md` 第二节作为唯一完整版本；按定稿规则重新过一遍全部代理组。策略组 62 → 66，默认出口全部不变。

- 按规则 1b（多地区可用、各地区可用性不同 → 独立组）：
  - `Crypto.com`、`OKX`、`Binance` 由 `Cryptocurrency` 拆出各自成组（各交易所按 IP 限制的地区不同，同 `Bybit Global` 先例）。默认仍是 `SGNet`，候选沿用 `Cryptocurrency`；`Binance_IP` 随之改指 `Binance`。`Cryptocurrency` 组只剩 ⑩ 区 `GEOSITE,category-cryptocurrency` 兜底
  - `Nvidia_Domain` 由直挂 `USNet` 改为独立的 `Nvidia` 组（默认 `USNet`）
- 规则 4 列出的用户自定义组（Self-Hosted、Custom-Made、UnpopularNet、USAlt、Bybit Global）未动；按规则 3，本版没有合并
- `architecture.md`、`design-notes.md`、`troubleshooting.md` 同步更新

---

## 2026-10-11 — v2.18

- `Meta` 组在 `GEOSITE,meta` 之前引用规则库新拆出的 `Meta_Domain`（Openclash-Rule `dcfc117`，59 条 Meta 一方域名，从 `US_Domain` 移出），GEOSITE 退为兜底；`Meta_IP` 为空占位，按 `Bybit_IP` 惯例不引用。`meta.ai` / `muse.ai` / `llama.com` 留在 `US_Domain`，Meta AI 主域仍先由 ③ `USAlt_Domain` 命中。默认出口不变（Meta 组默认 `USNet`）

---

## 2026-10-11 — v2.17

继续按「每个平台保留自己的地区开关」拆分，补齐按地区比价的候选，注释掉空占位引用。策略组 60 → 62。

- 新增平台组 `Meta`（默认 `USNet`，候选 US / HK / JP / SG / UK / EU / Auto-Test）。`GEOSITE,meta` 由 ⑩ 前移到 ⑧ 社交与通讯，先于 ⑨ `US_Domain`；`GEOIP,facebook` 同样改指 `Meta`。Meta AI 仍由 ③ `USAlt_Domain` 先命中走 `USAlt`。规则库拆出 `Meta_Domain` 后再在 `GEOSITE,meta` 之前引用
- 新增平台组 `AI Coding`（候选同其他 AI 组，默认 `USNet`），`AI_Coding_US_Domain`（GitHub Copilot 等）由直挂 `USNet` 改指该组
- `Steam` 候选补齐 `UKNet` / `EUNet` / `AUNet` / `BRNet`（各区定价不同）；`Spotify` 补上 `UKNet` / `EUNet` / `BRNet`
- `Copilot_IP`、`OpenAI_IP`、`AppleAI_IP`、`IPCheck_IP` 是空占位，按 `Bybit_IP` 惯例注释掉引用（位置保留，有内容后取消注释）；冻结的 v1 仍引用，`INTENTIONALLY_EMPTY` 登记保留。`SelfHosted_Domain`、`USAlt_IP` 保持引用
- 默认出口全部不变（Meta、AI Coding 仍默认美国），只是多了独立开关
- `architecture.md`、`design-notes.md`、`troubleshooting.md` 同步更新；troubleshooting 里 `api.meta.ai` 的期望命中改为 `USAlt_Domain`（v2.14 起已如此）

---

## 2026-10-11 — v2.16

代理组拆分与合并：拆出香港本地、各 AI 平台与 Shopee 的独立开关；合并切地区没有意义的组。规则集引用与顺序不变，只改指向的组。策略组 61 → 60。

拆分：

- 新增锚点 `HKNet`（第一候选 🇭🇰 HK Node），`HK_Domain`、`HK-wifi-call_Domain`、`HK_IP` 由 `Proxy` 改指 `HKNet`。`Proxy` 只做通用代理（GFW 兜底、强制代理、`User_Domain`、`Amazon_IP`、FINAL 默认），切换 `Proxy` 出口时香港银行、券商等本地服务仍走香港。平台组里的「香港」候选仍写 `Proxy`
- 新增平台组 `Claude`、`Gemini`、`Apple AI`（候选同 ChatGPT：US / JP / SG / UK / EU / Auto-Test，默认 `USNet`）。`Claude_Domain`、`Gemini_Domain`、`AppleAI_Domain`、`AppleAI_IP` 由直挂 `USNet` 改指各自的组，AI 平台不再只能跟着整个 USNet 切换
- 新增平台组 `Shopee`（默认 `SGNet`，候选另含 `BRNet`），`Shopee_Domain` 由 `Shopping Platform`（默认美国）改指 `Shopee`

合并：

- `Netease`、`Xiaomi`、`Domestic TV` 合并为 `Domestic`（默认直连，候选 Direct / Proxy / JPNet / Auto-Test）
- 删除 `Hulu` 组，`Hulu_Domain` 直接归 `USNet`（Hulu 只在美国可用，其他地区候选都打不开；与 `HuluJP_Domain` → `JPNet` 同模式）。`Hulu_Domain` 仍排在 `Disney_Domain` / `GEOSITE,disney` 之前
- 删除 `Talkatone` 组，`GEOSITE,talkatone` 直接归 `USNet`（美国号码 VoIP）
- `Google FCM` 并入 `Google`（`GoogleFCM_Domain`、`GEOSITE,googlefcm`、`GoogleFCM_IP`，位置不变）
- `Telegram` 并入 `Social Media`（`Telegram_Domain`、`Telegram_IP`、`GEOIP,telegram`，位置不变，仍先于 ⑩ `category-communication`）

其他：

- `UnpopularNet` 加注释说明它是给以后添加冷门地区节点预留的组；`Steam` 等平台组按「不同地区获取的内容不同」原则保留独立
- 更新过时的 Copilot 注释：`Copilot_Domain` 已清理为 15 条微软 / Bing 域名，与 `OpenAI_Domain` 交集为 0，顺序保持不变
- 被删除或改名的组，面板选择记录会丢失、回到第一候选；更新订阅后请检查 `Domestic`、`Social Media`、`Google` 的选择
- `architecture.md`、`design-notes.md`、`troubleshooting.md`、`README.md` 同步更新

---

## 2026-10-10 — v2.15

Bybit Global 与 Bybit EU 分到不同出口（配合 Openclash-Rule `58fed7d`）。

- 新增策略组 `Bybit Global`，候选只有 `AUNet`（默认）、`BRNet`。Bybit Global 限制美国、加拿大、中国大陆、香港、新加坡，日本逐步限制，欧洲（EEA）用户归 Bybit EU；现有锚点里只有 AU / BR 不在名单上。不放 `Auto-Test`（可能选到受限地区节点）和 `Global Direct`（直连即中国大陆 IP）
- `Bybit_Domain`（规则库已改为 Global 专用）由 `EUNet` 改指 `Bybit Global`，位置不变
- 在它之前新增 `BybitEU_Domain` → `EUNet`（`bybit.eu`、EU App 的 AppsFlyer 编号、`t1.bycsi.com`）。必须排在前面：`Bybit_Domain` 含 `DOMAIN-KEYWORD,bybit`，也会命中 `bybit.eu`
- `BybitEU_IP` 是空占位，按 `Bybit_IP` 的惯例不引用
- `architecture.md` 平台默认锚点表与地区意图、`design-notes.md` 硬性顺序依赖同步更新

---

## 2026-10-06 — v2.14

新增「美国备用出口」USAlt，Meta AI（Muse）改走能正常使用的美国节点；家宽方案写入配置但保持注释。

- 起因：常用美国节点（AS2914 NTT 段）被 Meta 降级。同一个 Key 调 `api.meta.ai/v1/models` 只返回 `muse-image-1.0` 一个模型，`dev.meta.ai` 登录后跳 `/unavailable?reason=geo`；RackNerd 节点（AS36352）返回全部 8 个模型，浏览器验证可正常使用。两者 ipinfo 都是美国洛杉矶，问题在 IP 类型 / 信誉而不是地区，因此不需要家宽
- 新增 Layer 0 节点池 `🇺🇸 US Alt`（`fallback`：正则 `RackNerd` 优先，不可用时退回 `🇺🇸 US Node`，永不为空）与 Layer 1 锚点 `USAlt`（写法同其他锚点）。日常美国流量仍走 `USNet`
- ③ 区末尾新增「出口覆盖」段，引用 Openclash-Rule 新增的 `USAlt_Domain`（`meta.ai` 整个域名、`auth.meta.com`、`accountscenter.meta.com`），早于所有平台规则与 `US_Domain`；IP 区引用 `USAlt_IP`（空占位，登记进 `INTENTIONALLY_EMPTY`）
- 家宽方案（`Residential` 组、8 个 `🏠 XX Home` 家宽池、③ 区与 IP 区的 `Residential` 规则）完整写入 cfg，整段注释，附设计要点与启用步骤；`dist/` 不受影响
- `docs/architecture.md` 新增第六节「出口覆盖」，`design-notes.md` 规则顺序与硬性依赖同步更新

---

## 2026-10-01 — v2.13

- 保留 Netflix 平台选择组，将第一候选改为 `JPNet`（日本），其余地区候选保留；`Netflix_Domain`、`GEOSITE,netflix`、`Netflix_IP`、`GEOIP,netflix` 继续统一归 Netflix 组
- `Netflix_Domain` 与 `GEOSITE,netflix` 前移到 `Speedtest_Domain` / `GEOSITE,category-speedtest` 之前，使双方都覆盖的 `fast.com` 首先命中 Netflix 规则，默认走 `JPNet`；其他测速域名仍由 Speedtest 组处理
- 日本 Hulu 的 `HuluJP_Domain` 继续归 `JPNet`；美国 Hulu 的 `Hulu_Domain` 继续归 Hulu 组，第一候选仍为 `USNet`
- 架构、设计约定与排查清单同步；规则内容未改，更新订阅后才会应用新的规则顺序。已有 Netflix 选择记录会保留，需在面板切到 `JPNet` 才会使用日本出口

---

## 2026-10-01 — 校验白名单调整（未升版本号，配置内容不变）

- Openclash-Rule `642b4f1` 在 `Custom-Made_Domain` 收录 EA app 下载 CDN `origin-a.akamaihd.net`。此前该域名命中 ⑤ 区 `GEOSITE,category-game-platforms-download` 走直连，实测只有 20–70 KB/s；现在由 ③ 区的 Custom-Made 组接管，默认仍直连，下载慢时在面板切到 Proxy
- 该规则集不再为空，从 `validate_ini.py` 的 `INTENTIONALLY_EMPTY` 移出，此后若被清空会在 `--strict-empty` 下报错
- `docs/architecture.md` 拆分 Self-Hosted / Custom-Made 两行，补充 Custom-Made 的「直连太慢时切代理」用途

---

## 2026-09-26 — v2.12

- Meta 的 `GEOIP,facebook` 改为 `USNet`，使无域名元数据的 Meta IP 连接使用美国出口
- 在通用通信与社交 GeoSite 前增加 `GEOSITE,meta` → `USNet`，补齐 `US_Domain` 未列出的一方域名；已列出的域名仍优先由 Rule provider 命中
- OpenAI、Claude、Gemini、GitHub 与各地区 provider 的引用和顺序保持现有配置；新增编程模型域名由 Openclash-Rule 对应列表提供

---

## 2026-09-25 — v2.11

引用 Openclash-Rule `7e62bd7` 新增的两个规则集，把 v2.10 撤除内联规则后遗留的归属问题在规则内容层面补回：

- 新增 `CryptoCom_Domain` → Cryptocurrency，排在 ⑧ 金融区 `OKX_Domain` 之前。`crypto.com` 已从 `SG_Domain` 停用，此前由 ⑩ 区 `GEOSITE,category-cryptocurrency` 兜底进 Cryptocurrency（结果正确但依赖 geodata），现由规则集直接命中
- 新增 `HuluJP_Domain` → JPNet，排在 `Hulu_Domain` / `GEOSITE,disney` 之前。日本 Hulu 需要日本 IP，此前 `hulu.jp` 落到 `GEOSITE,disney`（Disney+），`happyon.jp`、`hjholdings.jp`、`streaks.jp`、`yb.uncn.jp`、`prod.hjholdings.tv` 落到 `GlobalMedia_Domain`（Global TV），都不是日本出口。这 6 条已从 `Hulu_Domain` 停用
- 成对的 `CryptoCom_IP` / `HuluJP_IP` 是空占位，按 `OKX_IP` / `Bybit_IP` / `Hulu_IP` / `Disney_IP` 的惯例不引用
- `docs/design-notes.md` 第三节补充两条顺序依赖；`docs/troubleshooting.md` 验证清单更新 `crypto.com`，新增 `www.hulu.jp`

---

## 2026-09-25 — v2.10

明确分工：本仓库只决定规则顺序与引用哪些规则集，域名 / IP 等规则内容一律放 Openclash-Rule。

- 撤除全部内联内容规则：`[]DOMAIN-SUFFIX,crypto.com`（Cryptocurrency）与 v2.9 新加的 `[]DOMAIN,notnetflix.cos.cat`（Emby）。撤除后 `crypto.com` 由 `SG_Domain` 命中走 SGNet（与 Cryptocurrency 的默认出口相同，只是不再跟随 Cryptocurrency 组切换），`notnetflix.cos.cat` 回到 Netflix 组；两者的正确归属交由 Openclash-Rule 在规则内容层面解决，需要新规则集时再回到本仓库引用
- `validate_ini.py` 新增检查：`[]` 内联只允许 `GEOSITE` / `GEOIP` / `FINAL` / `MATCH`，其他类型报 ERROR
- `cfg` 头部新增【分工】说明；`docs/design-notes.md` 的「内联规则」一节改为禁止写内容规则，删除 v2.9 加的 notnetflix 顺序依赖；`docs/troubleshooting.md` 的 `crypto.com` 期望命中同步为现状

---

## 2026-09-25 — v2.9

规则覆盖复查（把链上 GEOSITE 按 MetaCubeX 文本版展开做首命中模拟，与 Openclash-Rule 同日的复查一致）。按全部已知域名比对前后首命中，只有下列 646 个域名换组：

- ⚠ ⑩ 区改用 `GEOSITE,category-games-!cn`：该分类 v2fly 自 2025-06-05 起才有（Loyalsoldier / MetaCubeX 当前的 geosite.dat 均已包含），路由器的 geosite.dat 早于此时整份配置会加载失败，更新订阅前先更新 GeoSite 数据库
- `category-games` 改为 `category-games-!cn`：原分类里的国内游戏站（`17173.com`、`4399.com`、`37.com`、`3304399.net` 等）没有 `@cn` 属性，⑤ 区的 `category-games@cn` 截不住，此前走 Game Platform（默认香港）。现在 237 个改走直连（193 个由 `GEOSITE,cn`、44 个由 `China_Domain` 命中），另有 5 个不在国内列表里的落到 FINAL、1 个（`bx.in.th`）落到 `GEOSITE,gfw`
- `Hulu_Domain` 前移到 `Disney_Domain` / `GEOSITE,disney` 之前：geosite:disney 收录了全部 Hulu 域名，`Disney_Domain` 也有 `hulu.playback.edge.bamgrid.com`，此前 Hulu 组完全空转，`hulu.com` 等 49 个域名走 Disney+ 组（默认香港），而 Hulu 只在美国可用。Disney 本身的域名去向不变
- ⑩ 泛分类区游戏分类（现为 `category-games-!cn`）移到 `category-entertainment` 之前：后者收录了 `category-games` 1123 条中的 859 条，此前本地游戏列表未收录的 353 个游戏域名（`epicgamescdn.com`、`diablo.com`、`ubistatic*-a.akamaihd.net`、`leagueoflegends.com` 等）落进 Global TV。两组默认都是 `Proxy`，默认设置下出口不变，但 Game Platform 切地区 / 直连时这些域名现在会跟着切
- Emby 服 `notnetflix.cos.cat` 新增内联规则，排在 `Netflix_Domain` 之前：此前被 `DOMAIN-KEYWORD,netflix` 先命中进 Netflix 组。不整体前移 `Emby_Domain`
- `docs/design-notes.md` 第三节补充上述三条硬性顺序依赖，⑩ 行按实际顺序改写

---

## 2026-09-24 — CI：固定运行环境（未升版本号，配置内容不变）

- `build-ini.yml` 的 `runs-on` 由 `ubuntu-latest` 固定为 `ubuntu-24.04`：`ubuntu-latest` 自 2026-10-19 起迁移到 Ubuntu 26，避免运行环境在没有改动的情况下变化（与 Openclash-Rule `46b5b50` 一致）

---

## 2026-09-24 — CI：与 Openclash-Rule 的双向通知（未升版本号，配置内容不变）

- `validate_ini.py` 新增 `--rule-ref <提交号>`：Openclash-Rule 的规则源改为按该提交从 raw 读取，报错注明「按 Rule 提交 xxxxxxx 校验」。收到 `rules-updated` 通知时传入通知里的提交号 —— 镜像约 5 分钟才同步，此前读镜像会漏过规则库刚删除或改名的文件
- 构建推送后若 `dist/Custom_Clash_V2.ini` 有变化，向 Openclash-Rule 发送 `config-updated`（携带推送后的 HEAD），触发对方的冗余分析。需配置 `RULE_DISPATCH_TOKEN`，未配置时跳过（见 [docs/操作流程.md](docs/操作流程.md) 第 7 节）
- 修正 `config-updated` 的触发条件：改为比较本次运行前后远端 main 上的 `dist/Custom_Clash_V2.ini`（push 以推送前的 tip 为基准，其他触发以 `GITHUB_SHA` 为基准），不再只看 bot 自己的提交。此前改规则顺序的推送（如 `9fa077f`、`18782dd`）自带 `dist/`，bot 只改 `manifest.json`，导致不会通知；bot 推送失败时不发送。推送重试中 rebase 冲突时改为中止并放弃
- jsdelivr 清缓存同样改为按远端 `dist/*.ini` 前后变化决定：此前只清 bot 提交里的文件，本地生成 `dist/` 一起推送时（如 `54baa87`）bot 无可提交，缓存不会被清。比对抽成独立步骤「比对远端 dist 变化」，清缓存与通知 Rule 共用

---

## 2026-09-24 — v1.x 旧配置维护（未升版本号）

- `cfg/Custom_Clash.ini` 注释掉已在规则库删除的 `BritboxUK_Domain` 引用（消除 404；其域名已由紧邻的 `UKMedia_Domain` 以同一 `UKNet` 分组覆盖，路由不变）
- 修正 `PH_Domain` 行首的 `:` 笔误为 `;` 注释（该行原本就不生效）
- 注释掉在规则库已为空的 `Steam_CDN_Domain`、`Supercell_Domain`、`Nintendo_IP` 引用（消除联网校验的空规则集告警；三者本就是 0 条规则，路由不变。V2 已于 2026-09-05/06 摘除）

---

## 2026-09-24 — v2.8

- Apple AI 域名与 IP 规则集优先于普通 Apple 规则集，固定交给 `USNet`
- 英国通用规则仅引用合并后的 `UK_Domain` / `UK_IP`，保留英国媒体与 Wi-Fi Calling 专属规则
- 将 `Others_Domain` 改为 `IPCheck_Domain`，并新增 `IPCheck_IP`，沿用 `Others` 策略组
- 将暂为空的 `AppleAI_IP` / `IPCheck_IP` 纳入联网校验的预期空规则集
- 将已停用的 `OpenAI_IP` / `Copilot_IP` 纳入联网校验的预期空规则集（共用 IP 无法归属、ASN 范围过宽），保留成对引用
- 更新 BritboxUK 空占位对已删除的说明；新规则 URL 须待 Openclash-Rule 发布产物后可用
- `UK-wifi-call_Domain` 前移到 `Direct_Domain` 之前：原先 `Direct_Domain` 的 `ls.apple.com` 截走了 Apple 地区检测端点 `gspe1-ssl.ls.apple.com`，`EUNet_Domain` 截走了 `entsrv-uk.vodafone.com`，两者都到不了 `UKNet`；`UK-wifi-call_IP` 与 US / HK Wi-Fi Calling 规则无此问题，保持原位
- `ChinaMedia_Domain` 后移到 `GlobalMedia_Domain` 之后：其 `bilibili` / `qiyi` 关键字与 `iqiyi.com` 会提前吃掉 B 站国际版（`bilibili.tv`）和爱奇艺国际版（`iq.com` / `intl.iqiyi.com`），使其落入 `Domestic TV`。后移后仅 9 个国际版域名改走 `Global TV`，国内 B 站 / 爱奇艺 / 腾讯视频不受影响；`ChinaMedia_IP` 保持原位

---

## 2026-09-12 — v2.7 内调整（未升版本号）

- 地区专属区与泛分类 GEOSITE 区对调：地区文件（EUNet / UK / SG / US / JP / HK …）改为先于 `category-*` 泛分类兜底匹配
- IP 区新增 `JP_IP`，挂 `JPNet`

---

## 2026-09-06 — v2.7

- 所有规则源改走自建反代 `https://cf.210723.xyz/gh/...`（上游 `fastly.jsdelivr.net`，路径 1:1 透传），interval 统一为 3600
- 不再受 testingcf 那层 Cloudflare 12 小时缓存影响，规则送达延迟只剩 fastly（CI 会 purge）与 interval 1 小时两层

---

## 2026-09-06 — v2.6

- 规则源由「raw + 3600 / jsdelivr + 28800」改为 jsdelivr 双 CDN：`fastly` + 3600 用于自建、强制代理/直连、AI、交易所、SG 金融；`testingcf` + 28800 用于其余公共规则
- 禁止 `raw.githubusercontent.com`：OpenClash 的「Github 加速地址」会把它改写成 `@refs/heads/main`，与 CI purge 的 `@main` 不是同一个缓存键

---

## 2026-09-06 — v2.5

- 摘除 `Nintendo_IP`：其唯一一条 `IP-CIDR,35.192.0.0/12` 是 Google Cloud 的大段（约 104 万个 IP），整段判给 Game Platform 过宽，规则库已停用

---

## 2026-09-05 — v2.4

- 摘除去重后变空的三个规则集：`Steam_CDN_Domain`（被 `SteamCN_Domain` 覆盖）、`Supercell_Domain`（被 `Game_Domain` 覆盖）、`BritboxUK_Domain`（被 `UKMedia_Domain` 覆盖）

---

## 2026-09-05 — v2.3

- 撤除 `gemini.google.com` 内联修正：规则库已停用 `OpenAI_Domain` 里误收的那一条，改由 `Gemini_Domain` 正常命中（同为 `USNet`）
- `crypto.com` 内联规则保留，定位从「修正」改为不依赖 GeoSite 的显式声明（`UKNet_Domain` 里过宽的 `DOMAIN-KEYWORD,crypto` 已停用）

---

## 2026-09-05 — v2.1 ~ v2.2

- `Copilot_Domain` 改回 `OpenAI_Domain` 之后，推翻 v2.0 的前移：`Copilot_Domain` 有 26 条是 `OpenAI_Domain` 的原样复制（含 `openai.com`、`chatgpt.com`），前置会让 ChatGPT 组空转（实机日志：`chatgpt.com -> match RuleSet(Copilot_Domain) using Copilot`）
- 新增 `gemini.google.com` → `USNet` 内联修正（`OpenAI_Domain` 误收了这一条，v2.3 撤除）
- 撤除 `gstatic.com` → Google 的内联规则：它被 ⑤ 区的 `GEOSITE,google-cn` 提前命中走直连，是死规则
- v2.1 发布后曾短暂回退到 v2.0，随后以 v2.2 重新发布

---

## 2026-09-05 — v2.0

仓库从 `Custom_OpenClash_Rules` 迁移至 `Openclash-Config`，不再是上游 fork，许可证由 CC BY-SA 4.0 改为 MIT。

**策略组重构为三层架构**

- 新增地区锚点组 `USNet` / `JPNet` / `SGNet` / `AUNet` / `BRNet`，与既有的 `Proxy`(HK) / `UKNet` / `EUNet` 组成完整的一层
- 所有锚点组的第一候选改为对应节点池，全新配置或选择记录丢失时自动落在正确地区
- 平台组候选从「8 个节点池 + `.*`」改为「锚点组 + `.*`」，改一个地区的出口只需动一个组
- `Optional` 更名为 `USNet`（原名无法表达用途）；`Oceania` / `South America` 更名为 `AUNet` / `BRNet`
- `Emby` / `Google` 退回普通平台组，不再兼任日本 / 新加坡锚点
- 删除 `Asia` 组，菲律宾等无专用节点的地区统一挂靠 `JPNet`

**修复默认值全部错误**

改造前 `Proxy` 的第一候选是 `Auto-Test`（全球最低延迟，不是香港），`Optional` 的第一候选是 `Global Direct`（US_Domain / Claude / Gemini / Nvidia 全部裸连）。地区映射完全依赖手动选择维持。

**修复地区规则集吃掉平台组**

`US_Domain`(第 15 位) / `SG_Domain`(11) / `UKNet_Domain`(13) / `EUNet_Domain`(12) 原先排在平台规则之前：

- `US_Domain` 的 `DOMAIN-KEYWORD,chatgpt|copilot|claude|tiktok` 让 ChatGPT / Copilot / TikTok 三个组完全空转
- `UKNet_Domain` 的 `DOMAIN-SUFFIX,co.uk` 把 `amazon.co.uk`、`google.co.uk` 拉进 UKNet
- `SG_Domain` 的 `DOMAIN-SUFFIX,com.sg|com.my` 把 `shopee.com.sg`、`dbs.com.sg` 拉进 Cryptocurrency

地区规则集整体下沉到平台专属之后，四个组恢复工作。

**其他顺序修正**

- `Copilot_Domain` 前移到 `OpenAI_Domain` 之前（原先被吃掉 26 条）
- `PT_Domain` 前移到 `Direct_Domain` 之前（原先被吃掉 100 条）
- IP 区 `Game_IP` 下移到平台专属之后（原先吃掉 `Netflix_IP` 39 条、`Amazon_IP` 24 条）
- `Amazon_IP`（整个 AWS 地址段 1802 条）从 Shopping Platform 改挂 Proxy

**内联修正**（阶段二改规则库文件后可删除）

- `ruleset=Google,[]DOMAIN-SUFFIX,gstatic.com` —— 抢回被 `Gemini_Domain` 独占的 gstatic
- `ruleset=Cryptocurrency,[]DOMAIN-SUFFIX,crypto.com` —— 抢回被 `UKNet_Domain` 的 `DOMAIN-KEYWORD,crypto` 命中的 crypto.com

**配置改为生成式**

- `cfg/` 手动维护带注释，`dist/` 自动生成零注释，正式引用 `dist/`
- 新增 `scripts/build_ini.py`（剥离 + 规范化 + 等价性自检）与 `scripts/validate_ini.py`（结构校验 + 联网校验 provider）
- 新增 GitHub Actions 自动构建
- 删除 `Clash_Sub_Store.ini`：全部 74 条规则源 URL 已 404，72 条使用了错误的 `clash-domain` behavior，策略组停留在 V1 之前

---

## 2026-08-05 — v1.x

- 修复规则集完全不生效：补充 `clash-classic:` 前缀，并将引用切换到 YAML 格式的规则文件
- GeoSite / GeoIP 调整为兜底定位，补全至 41 条分类
- 修正 6 处检索顺序问题，消除 5 处死规则
- 重写节点正则，修复 `AU`→`AUTO`、`GB`→`100GB`、`新`→`新北` 等误匹配
- 规则集按平台拆分为 `_Domain` / `_IP` 成对结构
- 新增 PT、Instant Messaging、Social Media、Talkatone 分组
- 健康检查地址改为 `cp.cloudflare.com/generate_204`

## 2026-03-28

- 修改并补充分流规则

## 2025-01-01

- 修改规则顺序，增加分流规则，提供更细化的分流规则

## 2024-08-02

- 模板全英文化，去除所有 Emoji 图标，为 GLaDOS 机场优化模板
