# 设计约定

本文件是改配置时的查阅手册，记录长期有效的约定与 subconverter / OpenClash 的行为事实。
策略组分层见 [architecture.md](architecture.md)，踩过的坑见 [troubleshooting.md](troubleshooting.md)。

---

## 一、规则与配置的分发链路

2026-09-06 起，配置与规则都经由自建反代 `cf.210723.xyz` 分发，
路由器侧只有一个恒定地址，所有切换都在服务器上完成。

### 链路

```
配置：GitHub dist/ ──定时5分钟──▶ 本地文件 ──▶ https://cf.210723.xyz
                                      └─ 缺失时回源 GitHub raw

规则：GitHub rules/yaml ──定时5分钟──▶ 本地镜像 ──▶ https://cf.210723.xyz/gh/...
                                          └─ 缺失时回源 jsdelivr
```

ini 里的 provider（2026-09-24 时为 120 条，`build_ini.py` 输出的调试版那一行会打印当前数量）全部指向 `https://cf.210723.xyz/gh/MAXLYEN/Openclash-Rule@main/rules/yaml/`，
路径与 jsdelivr 完全一致，nginx 不做改写。**interval 统一 3600**，不再按源分档。

### 为什么不直连 CDN

原先 97 条走 `testingcf.jsdelivr.net`。实测发现它是 **Cloudflare 套在 Fastly 前面**
的一层，而不是与 Fastly 并联：

```
testingcf:  cf-cache-status: HIT   Age: 10538   ← Cloudflare 直接命中自己的缓存
fastly:     X-Cache: MISS, MISS    Age: 0       ← 回源了
```

`Cache-Control: s-maxage=43200` 意味着 Cloudflare 那份副本要存 12 小时，
而 jsdelivr 的 purge API 清的是它自己的边缘（Fastly），**清不到 Cloudflare 那一层**
（purge 响应里 `CF: true` 只表示请求被接受）。所以那 97 条的实际更新延迟是
最长 12 小时 CDN + 8 小时 interval。

改走本地镜像后这一层消失，延迟只剩镜像同步周期（5 分钟）+ interval（1 小时）。

### ⚠ 不要写 raw.githubusercontent.com

OpenClash 的「Github 加速地址」会改写 provider 的 url
（`luci-app-openclash/root/usr/share/openclash/yml_rules_change.sh:295`）：
把 `raw.githubusercontent.com/用户/仓库/剩余路径` 拼成 `gh/用户/仓库@剩余路径`，
**不知道 `refs/heads/main` 应折叠成 `main`**，结果生成 `@refs/heads/main`，
与 purge 用的 `@main` 不是同一个缓存键。

`validate_ini.py` 会把 `raw.githubusercontent.com` 报为 ERROR，
并检查 provider 主机名必须是 `cf.210723.xyz`。

### 三个开关

都在服务器上，都不改变前端 URL，所以内核的 provider 缓存不会因切换而失效。
用 `clash-switch.sh` 操作：

| 开关 | 命令 | 生效方式 |
|---|---|---|
| 配置版本 | `clash-switch.sh conf prod\|debug` | 改软链，即时 |
| 规则来源 | `clash-switch.sh rule local\|upstream` | 改目录名，即时 |
| 回源上游 | `clash-switch.sh upstream fastly\|gcore\|cdn\|testingcf` | 改 nginx，自动 reload |

`clash-switch.sh status` 查看三者当前状态并实测响应头。

调试版与正式版的唯一差别是 **interval 300 vs 3600**，源已统一。

### 排查用的响应头

| 头 | 值 | 含义 |
|---|---|---|
| `X-Clash-Source` | `local` | 配置来自本地文件，正常 |
| | `github-fallback` | 本地 `current.ini` 缺失，正在回源 |
| `X-Rule-Source` | `local-mirror` | 规则来自本地镜像，正常 |
| | `jsdelivr-fallback` | 镜像缺该文件，正在回源 |

### 地址清单

| 用途 | 地址 |
|---|---|
| 配置（路由器填这个） | `https://cf.210723.xyz` |
| 配置备用 | `https://cf.210723.xyz/clash.ini` |
| 配置兜底 | `https://raw.githubusercontent.com/MAXLYEN/Openclash-Config/main/dist/Custom_Clash_V2.ini` |
| 指定版本 | `https://cf.210723.xyz/clash-prod.ini` / `clash-debug.ini` |
| 规则 | `https://cf.210723.xyz/gh/MAXLYEN/Openclash-Rule@main/rules/yaml/<名>.yaml` |

### CI 的 purge 步骤现在管什么

构建 workflow 仍会 purge jsdelivr，但内核已不再直接读它，
所以 purge 只保证**兜底路径**的新鲜度。保留是低成本的保险，
不再是主链路的一环。

清哪些文件由「比对远端 dist 变化」一步决定：本次构建前后远端 main 上有变化的
`dist/*.ini`，不论变化来自 bot 提交还是用户在本地跑完 `build_ini.py` 后一起推上来的
（后者 bot 无可提交，只看 bot 提交会漏清）。通知 Openclash-Rule 用的是同一个比对结果。

### 两仓库互相通知，都按提交号读取

| 方向 | 事件 | 发送时机 | 对方做什么 |
|---|---|---|---|
| Rule → Config | `rules-updated` | Rule 构建推送产物后 | 本仓库跑联网校验（`--online --strict-empty --rule-ref <sha>`） |
| Config → Rule | `config-updated` | 本次构建前后远端 main 上的 `dist/Custom_Clash_V2.ini` 有变化（不论来自 bot 提交还是用户推送） | Rule 的 `dedupe.yml` 按新规则链做冗余分析，只出报告 |

两个方向的 `client_payload.sha` 都是**构建结束时远端 main 上含该产物的提交**（通常是 bot 提交；
本仓库用户推送已自带 `dist/` 且 bot 无可提交时，就是用户那次提交），对方据此从
`raw.githubusercontent.com/<仓库>/<sha>/...` 读取，而不是读镜像或分支：

- 镜像约 5 分钟才从上游同步一次，通知却在推送后约 10 秒就到。读镜像拿到的是旧文件，
  规则库删文件或改名时这次校验照样是绿的（2026-09-24 Rule 删除 `BritboxUK_Domain` 后，
  本仓库一分钟后被触发的校验就是这样通过的）。
- 发的必须是推送成功后的 `HEAD`：推送前 rebase 过的话，原提交号在远端并不存在。

`--rule-ref` 只改写 `https://cf.210723.xyz/gh/MAXLYEN/Openclash-Rule@main/` 开头的地址，
且只影响拉取，不影响「禁止 raw.githubusercontent.com」检查（那项检查的是 ini 里写的 URL）。
push 与定时任务不带该参数，校验的仍是镜像本身的真实可用性。

不会循环：Rule 的 dedupe 收到通知时只出报告、不提交；Rule 的 build 只在
`rules/list` 或 `scripts` 变化时触发。两边的密钥配置见 [操作流程.md](操作流程.md) 第 7 节。

实机验证记录：

- 2026-09-25 起已在真实 CI 中验证：Rule 构建 → `rules-updated` → Config 带 `--rule-ref <sha>` 校验；Config 推送改动 `dist/Custom_Clash_V2.ini` → 清两份 ini 缓存 → `RULE_DISPATCH_TOKEN` 自动发出 `config-updated` → Rule 的 dedupe 运行成功（v2.9 `daa096e`、v2.11 `f6da6ac`、v2.14 `a694d85` 多次复现，v2.14 那次基准是用户并发推送的提交）
- **尚未验证**，下次自然发生时核对：Rule 的 `dedupe.yml` 在 apply 模式下真正推送了提交后，是否清缓存并发出 `rules-updated`（2026-09-25 那次 apply 运行没有可提交内容）

---

## 二、代理组拆分 / 合并规则

用户 2026-10-11 定稿。本节是唯一完整版本，`CLAUDE.md` 与 Claude 记忆只指向这里；改规则先改这里。

1. **归属**
   - a. 只能在一个地区使用的平台 → 直接挂该地区锚点（美国 Hulu、Talkatone、Google Voice → `USNet`；日本 Hulu → `JPNet`；英国媒体 → `UKNet`；Bybit EU → `EUNet`；各地 Wi-Fi 通话 → 对应锚点）
   - b. 能在多个地区使用、且各地区内容 / 价格 / 可用性不同的平台 → 独立平台组（Netflix、Steam、Claude、Meta 等）
   - c. 没有专用节点的地区 → 挂靠最近锚点（如菲律宾曾挂靠 `JPNet`、内容并入 `JP_Domain`；v2.32 起菲律宾有自建住宅节点，拆为 `PH_Domain` → `PHNet`）
2. **拆分**：一个组里混着「地区需求不同」的服务时拆开（`HKNet` 从 `Proxy` 拆出、`Shopee` 从 `Shopping Platform` 拆出）
3. **合并**：候选列表相同不是合并理由；只有切地区对这些服务都没有意义时才合并，并且由用户逐个拍板（已拍板：网易云 / 小米 / 国内视频 → `Domestic`，Google FCM → `Google`，Telegram → `Social Media`）
4. **不动**：用户自定义的组不拆、不并、不改候选 —— `Self-Hosted`、`Custom-Made`、`UnpopularNet`（给以后的冷门地区节点预留）、`USAlt`、`Bybit Global`、`PT`。例外：v2.23 按用户指定，`Custom-Made` 的 `EUNet` 候选随「EU 并入 UK」一并去掉；v2.28 按用户要求将所有 BR 连接迁到 US，`Custom-Made`、`Bybit Global` 的 `BRNet` 候选也迁到 `USNet`（按规则 6 配对 `USAlt`）；v2.33 按用户要求（「把几个冷门节点加到UnpopularNet」）`UnpopularNet` 增加 `BRNet` / `NGNet` / `PHNet` 候选，默认仍为 `Proxy`
6. **`USNet` 与 `USAlt` 同时出现**（用户 2026-10-11 指定）：凡能选 `USNet` 的平台组都必须也能选 `USAlt`，`USAlt` 紧跟 `USNet`；**用户自定义组也适用**（规则 4 的「不改候选」在这一条上让位）。节点池与地区锚点组不动。`HKNet` 不与 `Proxy` 成对。由 `validate_ini.py` 的 `PAIRED_GROUPS` 强制检查
7. **记录**：以本节为准；每次拆 / 并在 cfg 对应行写原因、记 CHANGELOG，并同步 `architecture.md` 第四节

补充说明（不属于规则本身）：

- `Proxy` 是通用代理（GFW 兜底、强制代理、FINAL 默认），`HKNet` 只承载香港本地（`HK_Domain` / `HK_IP` / `HK-wifi-call`）；两者第一候选都是 🇭🇰 HK Node。平台组里的「香港」候选写 `Proxy`
- 平台组的 provider 与对应 GEOSITE / GEOIP 兜底归同一组（如 Netflix 的域名、IP、`GEOSITE,netflix`、`GEOIP,netflix` 全归 Netflix 组）
- 泛分类兜底（`category-ai-!cn` → `USNet`、`category-entertainment` → `Global TV` 等）不是平台，不适用 1b
- **临时例外（v2.20 起，用户 2026-10-11 为减少代理组决定）**：规则 1b 文字不改，以下合并以注释形式临时生效，之后视情况改回。cfg 里原行以 `;【临时合并 v2.20】` 前缀注释保留，紧随其后的是临时行；改回时删临时行、去掉原行前缀，并按规则 6 给恢复的组补上 `USAlt`（IP 区已注释的 `Copilot_IP` / `OpenAI_IP` / `AppleAI_IP` 引用的是原组名，改回后才能取消注释）
  - ChatGPT / Copilot / Claude / Gemini / Apple AI / AI Coding → `AI`
  - Crypto.com / OKX / Binance → `Cryptocurrency`；Nvidia → 直挂 `USNet`
  - Apple TV+ → `Global TV`；Bahamut → 直挂 `HKNet`（v2.26 起由 `Global TV` 改挂 `HKNet`）
- **EU 并入 UK（v2.23 起，用户 2026-10-25 决定）**：欧洲规则（`EUNet_Domain` / `EUNet_IP` / `BybitEU_Domain`）仍指向 `EUNet`，但 `EUNet` 第一候选改为 🇬🇧 UK Node，🇩🇪 DE Node 池与 🏠 DE Home 注释停用；平台组（含 `Custom-Made`）去掉 `EUNet` 候选。cfg 里原行以 `;【EU 并入 UK v2.23】` 前缀注释保留，紧随其后的是新行；改回时删新行、去掉原行前缀。用户实测英国 IP 可登录 Bybit EU App
- 用户已拍板的个案：`Game Platform` 不按商店拆（Epic / EA / PSN / eShop 等价格随账号区，切代理改变不了）；`Ozon` 留在 `Shopping Platform`
- **BR 并入 US（v2.28 起，用户 2026-11-18 决定）**：注释停用 `BRNet` 锚点与 `🇧🇷 BR Node` 池，`BR_Domain` 在原规则位置改归 `USNet`；所有启用的平台组将 `BRNet` 候选迁到 `USNet` 并合并重复项，含 `Custom-Made`、`Bybit Global`。`Bybit Global` 默认仍是 `AUNet`，新增 `USNet` / `USAlt` 为用户指定的例外，美国仍属于该平台受限地区。原行以 `;【BR 并入 US v2.28】` 注释保留，恢复时先恢复池和锚点，再恢复规则与候选
- **住宅 SOCKS5 落地（v2.30 起，用户 2026-12-05 决定）**：用户在 Xboard 自建 `BR-SOCKS-1`（巴西）、`NG-SOCKS-1`（尼日利亚）两个住宅落地节点。恢复 `BRNet` 锚点与 `🇧🇷 BR Node` 池、新增 `NGNet` 与 `🇳🇬 NG Node`，池正则只写 `BR-SOCKS` / `NG-SOCKS`（不收机场同地区节点）；`BR_Domain` 改回 `BRNet`；`Spotify`、`YouTube` 加 `NGNet` 候选，默认仍为 `USNet`（v2.30 同时加的 `BRNet` 于 v2.31 按用户要求去掉，`BRNet` 只承接 `BR_Domain`）。v2.31 起 `Auto-Test` 排除 `BR-SOCKS` / `NG-SOCKS` 开头节点（住宅按流量计费，不能被测速自动选中），原行以 `;【住宅排除 v2.31】` 注释保留。v2.32 起新增菲律宾住宅节点 `PH-SOCKS-1`：`🇵🇭 PH Node`（正则 `PH-SOCKS`）+ `PHNet`，`PH_Domain` → `PHNet` 排在 ⑨ 区 `US_Domain` 之前（gcash 的 S3 域名会被 `US_Domain` 的 `amazonaws.com` 截走），`Auto-Test` 排除补上 `PH-SOCKS`，平台组不加 `PHNet`；原 Auto-Test 行以 `;【菲律宾住宅 v2.32】` 注释保留。v2.28 并入 `USNet` 的其他平台组巴西候选（Netflix、Steam、Bybit Global 等）不在此次范围、未恢复。原行以 `;【住宅落地 v2.30】` 注释保留

---

## 三、检索顺序

总原则：**平台维度在前，地区维度在后，ccTLD 与 gfw/cn 垫底**。

```
①  内网               private
②  自建               Self-Hosted
③  强制代理/直连      Custom_Proxy → Custom-Made → Custom_Direct
    出口覆盖          （Residential，未启用）→ USAlt
④  拦截               Reject / HDOBOXAds / TalkatoneAds
⑤  精确直连           Lan → SteamCN
                      → games@cn → game-platforms-download
⑥  PT                 PT → public-tracker → PrivateTracker
⑦  泛直连             UK-wifi-call → Direct_Domain → Download
⑧  平台专属           所有 XXX_Domain + 对应 GEOSITE 兜底，ChinaMedia 垫底
⑨  地区专属           EUNet → UK → SG → PH → US → JP → HK → AU → BR → Tur → IPCheck
⑩  泛分类 GEOSITE     communication → social-media → ai → cryptocurrency
                      → games-!cn → entertainment → ecommerce
⑪  GFW 兜底           gfw → ProxyGFWlist ×3
⑫  国内兜底           China_Domain → cn
```

2026-09-12 起地区专属（⑨）与泛分类 GEOSITE（⑩）对调：地区文件先于泛分类兜底匹配。

硬性顺序依赖（改动前务必确认）：

- **出口覆盖名单（`USAlt_Domain`，以及启用后的 `Residential_Domain`）必须在所有平台专属与地区文件之前**。它们按「出口要求」归类，例如 `meta.ai` 同时出现在 `US_Domain` 里，`USAlt_Domain` 必须先命中才能把 Meta AI 送到备用美国出口。设计见 [architecture.md](architecture.md) 第六节
- **地区文件必须在平台专属之后**。放前面会吃掉平台组 —— `US_Domain` 的 AI 关键词曾让 ChatGPT / Copilot / TikTok 三个组完全空转
- **`Copilot_Domain` 在 `OpenAI_Domain` 之后**。早期 `Copilot_Domain` 有 26 条是 `OpenAI_Domain` 的原样复制（含 `openai.com`、`chatgpt.com`），前置会让 ChatGPT 组空转。v2.0 曾反过来排，v2.1 起改正。2026-10-11 核对：`Copilot_Domain` 已清理为 15 条微软 / Bing 域名，两者交集为 0，顺序已无实际影响，保持现状防止以后再混入重复条目
- **`PT_Domain` 必须在 `Direct_Domain` 之前**，否则 100 条被吃掉
- **`UK-wifi-call_Domain` 必须在 `Direct_Domain` 之前**，否则 `ls.apple.com` 会截走 Apple 地区检测端点 `gspe1-ssl.ls.apple.com`，英国 Wi-Fi 通话被识别为国内
- **`AppleAI_Domain` 必须在 `Apple_Domain` / `GEOSITE,apple` 之前**，Apple AI 走独立的 `Apple AI` 组（默认 `USNet`）
- **`Netflix_Domain` / `GEOSITE,netflix` 必须在 `Speedtest_Domain` / `GEOSITE,category-speedtest` 之前**。双方都覆盖 `fast.com`，Netflix 规则先命中才能使该测速站与 Netflix 的其余流量一起跟随 Netflix 组，默认 `JPNet`。v2.13 起
- **`BybitEU_Domain`（→ EUNet）必须在 `Bybit_Domain`（→ Bybit Global）之前**：`Bybit_Domain` 含 `DOMAIN-KEYWORD,bybit`，排在前面会把 `bybit.eu` 也截走，EU App 就走不到欧洲出口
- **`CryptoCom_Domain` 在 `OKX_Domain` 之前**，同在 ⑧ 金融区（v2.19 起三家交易所各自成组：Crypto.com / OKX / Binance）。`crypto.com` 单独成集，不混进 OKX / Binance 规则集；未收录的币圈域名仍由 ⑩ 区 `GEOSITE,category-cryptocurrency` 兜底。v2.11 起
- **`Hulu_Domain` 必须在 `Disney_Domain` / `GEOSITE,disney` 之前**。geosite:disney（v2fly 与 MetaCubeX 均如此）收录了全部 48 条 Hulu 域名（`+.hulu.com`、`+.hulu.jp`、`huluim`、`callhulu` 等），`Disney_Domain` 也有 `hulu.playback.edge.bamgrid.com`；排在后面时 Hulu 规则完全空转，Hulu 走 Disney+ 组（默认香港）而 Hulu 只在美国可用。`Hulu_Domain` 里的 `112263.com`、`findyourlimits.com` 等在 geosite:disney 中也是作为 Hulu 条目出现的，前置不会截走 Disney 本身的域名。v2.9 起改正
- **`HuluJP_Domain` 必须在 `Hulu_Domain` 与 `GEOSITE,disney` 之前**。日本 Hulu（`hulu.jp`、`happyon.jp`、`hjholdings.jp`、`streaks.jp` 等）需要日本 IP，归锚点组 `JPNet`（仅共用地区节点）。geosite:disney 含 `+.hulu.jp`，排在它后面永远命中不到；`hulu.jp` 以外的 5 个域名此前落进 `GlobalMedia_Domain`（Global TV）。v2.11 起
- **⑩ 区 `category-games-!cn` 必须在 `category-entertainment` 之前**。后者收录了游戏分类的绝大部分条目（`category-games` 1123 条中 859 条），排在后面时本地游戏列表未收录的游戏域名（`epicgamescdn.com`、`diablo.com`、`ubistatic*-a.akamaihd.net` 等 353 条）落进 Global TV，Game Platform 切地区 / 直连时不跟着切。v2.9 起改正
- **⑩ 区用 `category-games-!cn` 而不是 `category-games`**。`category-games` = `category-games-cn` ∪ `category-games-!cn`，cn 部分（`17173.com`、`4399.com`、`37.com` 等）不带 `@cn` 属性，⑤ 区的 `category-games@cn` 截不住，又因⑩早于⑫，会被带进 Game Platform（默认香港）。改用 `-!cn` 后 237 个国内游戏站交给 `China_Domain` / `GEOSITE,cn` 直连。该分类 v2fly 自 2025-06-05 起才有，路由器的 geosite.dat 早于此时整份配置会加载失败
- **`ChinaMedia_Domain` 必须在 `GlobalMedia_Domain` 之后**，否则 `bilibili` / `qiyi` 关键字会把 B 站、爱奇艺国际版拉进 Domestic
- **`SteamCN` 必须在 `Steam_Domain` 之前**，国区 Steam 走直连（`Steam_CDN_Domain` 已于 v2.4 摘除，被 `SteamCN_Domain` 完整覆盖）
- **IP 区的 `Game_IP` 必须在 `Netflix_IP` 之后**，它的 /16 段包含 Netflix 的 39 个小段
- **IP 区的 `Amazon_IP` 必须在 `Game_IP` / `Supercell_IP` / `Blizzard_IP` / `GlobalMedia_IP` 之后**。它是整个 AWS 地址段（挂 `Proxy`），/13~/15 大段包含这四者的大部分条目，前置会把游戏与流媒体流量整块吞进 `Proxy`。v1 时代 Amazon_IP 挂购物组、要求反过来排，已不适用

---

## 四、GeoSite / GeoIP 定位

一律作为**兜底补漏**，排在同组 `.list` 之后，由本地 list 主导匹配。

Meta 自 v2.17 起有独立的 `Meta` 组（v2.22 起默认 `USAlt`，第二候选 `USNet`）：`GEOSITE,meta` 前移到 ⑧ 社交与通讯，先于 ⑨ `US_Domain`（平台维度在前），IP 侧的 `GEOIP,facebook` 同样归 `Meta`。Meta AI（`meta.ai`、`auth.meta.com` 等）仍由 ③ `USAlt_Domain` 先命中。v2.18 起 `Meta_Domain`（规则库从 `US_Domain` 拆出的 59 条 Meta 一方域名）排在 `GEOSITE,meta` 之前，GEOSITE 退为兜底；`meta.ai` / `muse.ai` / `llama.com` 留在 `US_Domain`。GeoSite 分类数据需要随路由器数据库更新。

保持前置的三类例外：

1. `private` 内网
2. 国内直连类：`category-games@cn`、`category-game-platforms-download`、`category-public-tracker`（`google-cn` 自 v2.25 起停用，避免向 Google 暴露国内 IP）
3. `gfw` 与 `cn` 全局兜底（位于链尾，本身就是兜底）

---

## 五、节点正则

字母缩写统一写作 `\bXX[-_ ]?\d*\b`，可匹配 `AU` / `AU1` / `AU-01` / `AU_02`，不会误匹配 `AUTO`。

**内核是 Go RE2 引擎，不支持 `(?!...)` 与 `(?<!...)` 断言。** 写了不会报错，但正则编译失败会让整个分组变空。`validate_ini.py` 会拦下这类语法。

历史误匹配案例：`AU`→`AUTO`、`GB`→`100GB`、`新`→`新北`。

---

## 六、subconverter 行为约定

以下均来自源码，不是经验推测。

**注释语法**（`src/utils/ini_reader/ini_reader.h:253`）

```cpp
strLine = trimWhitespace(strLine);
if((!lineSize || strLine[0] == ';' || strLine[0] == '#' ||
    (lineSize >= 2 && strLine[0] == '/' && strLine[1] == '/')) && !inDirectSaveSection)
    continue;
```

- 注释标记只有 `;` `#` `//`，且**只在行首生效**
- 判定发生在 `trimWhitespace()` 之后，所以**带缩进的注释也算注释**
- **不支持行内注释**，行中间的 `;` 是值的一部分。剥离脚本只能整行删，不能按 `;` 截断
- 行尾空白与 CRLF 残留的 `\r` 会被 trim 掉，不是正确性问题

**内联规则**（`src/generator/config/ruleconvert.cpp:149`）

`ruleset=分组,[]规则` 中的 `[]` 前缀表示内联规则，原样插入不做校验。

本仓库只用它引用外部数据集和兜底：`[]GEOSITE,…`、`[]GEOIP,…`、`[]FINAL`。
**不写 `[]DOMAIN` / `[]DOMAIN-SUFFIX` / `[]IP-CIDR` 等内容规则**：规则内容一律放 Openclash-Rule，
本仓库只决定顺序和引用哪些规则集。内联条目会绕开规则库的构建、校验与冗余分析，
两边对同一域名的归属迟早对不上。需要定点修正时，在 Openclash-Rule 里改规则内容
（必要时新建规则集，再回到本仓库引用）。`validate_ini.py` 会把内联内容规则报为 ERROR。
v2.10 撤除了此前仅有的两条（`crypto.com`、`notnetflix.cos.cat`），两者后来都在规则内容层面接回：`crypto.com` 由 `CryptoCom_Domain`（v2.11 引用），`notnetflix.cos.cat` 由 `Emby_Domain` 命中（Openclash-Rule `7e62bd7` 停用了 `Netflix_Domain` 的 `DOMAIN-KEYWORD,netflix`）。

**空分组处理**（`src/generator/config/subexport.cpp`）

url-test 组的正则匹配不到任何节点时：

```cpp
if(filtered_nodelist.empty())
    filtered_nodelist.emplace_back("DIRECT");
```

→ 该组变成 `[DIRECT]`，**静默降级为直连，不报错**。

`groupGenerate()` 对 `[]组名` 是原样插入，不校验目标是否存在，所以引用错误只有在 Clash 加载时才暴露。

**provider 生成条件**

`ruleset=` 带了更新间隔（如 `,3600`）才生成 rule-provider，不带则内联展开。生成 provider 时必须满足：

- 前缀是 `clash-classic:`（不是 `clash-domain:`）
- 目标文件是 YAML 格式，根节点为 `payload:` 数组

纯文本 `.list` 解析不出任何内容，表现为 provider 加载成功但**规则数为 0**。详见 troubleshooting 第一节。

**外部配置格式**

subconverter 的 `&config=` 支持 ini / yaml / toml 三种格式，内容等价（`config/example_external_config.ini|yml|toml`）。本仓库只维护 ini。

---

## 七、构建约定

- `cfg/` 手动维护带注释，`dist/` 自动生成零注释，**不要直接编辑 `dist/`**
- `build_ini.py` 只做整行保留 / 整行删除，不排序、不去重、不合并 —— 整份配置的语义就是行序
- 写盘前有等价性自检：源文件与产物在解析器眼中的有效行序列必须完全一致，不一致则中止构建
- **`dist/` 中源文件已消失的产物只告警不删除** —— 那是别人订阅链接里的 URL。这一点与 Openclash-Rule 的构建策略刻意不同（那边的 yaml 是内部引用，删了无影响）
- 被注释掉的 ruleset 和备用节点池不会出现在 `dist/`，所以 **`dist/` 不能当备份用**，恢复停用的规则集要回 `cfg/` 找

---

## 八、命名与版本

- 新增版本时在 `cfg/` 放一个新 ini，构建脚本按 glob 自动产出对应的 `dist/` 文件，无需改脚本
- 淘汰旧版本时**不要删文件**，把内容改成指向新版的最小配置，避免断掉既有订阅链接
