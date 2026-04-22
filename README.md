# 🌍 Global News Briefing — Claude Agent Skill

[English](#english) · [简体中文](#简体中文)

---

## English

A daily global-news morning briefing. A Claude Agent Skill that scans four major media outlets automatically and produces a structured, one-pager visual news briefing.

### What it does

Every morning, say "today's news" to Claude and it will:

1. **Scan four media outlets** on X/Twitter for the past 24 hours
2. **Aggregate same-event reports** into event clusters (e.g. 6 posts on Iran → 1 card)
3. **Strictly separate Fact and Analysis**, with historical context comparisons in the Analysis block
4. **Flag major events** using 5 hard criteria, with automatic week-over-week comparison
5. **Render as interactive cards**, filterable by region

### Sources

| Source | X Handle | Positioning | Grouping |
| --- | --- | --- | --- |
| **Bloomberg** | [@business](https://x.com/business) | Global general news, high volume | By region |
| **WSJ** | [@WSJ](https://x.com/WSJ) | Parallel complement to Bloomberg | By region |
| **TechCrunch** | [@TechCrunch](https://x.com/TechCrunch) | Tech products, industry trends | By tech subcategory |
| **The Information** | [@theinformation](https://x.com/theinformation) | Silicon Valley insider scoops | Tech subcategory + 🔒 Insider |

**Bloomberg + WSJ** group by region: Americas / Europe / APAC / MEA / Global

**TechCrunch + The Information** group by tech subcategory: AI & Agent / Hardware / Funding & M&A / SaaS & Tools / 🔒 Insider

### Example output

```
┌──────────────────────────────────────────────┐
│  🌍 Global Morning Brief — April 14, 2026     │
│  Bloomberg: 9 | WSJ: 5 | TC: 2 | TI: 3        │
├──────────────────────────────────────────────┤
│  ⚡ Today's major events                       │
│  ├─ US–Iran: blockade, talks, oil shock       │
│  ├─ Hungary turns: Orbán loses after 16 yrs   │
│  └─ Anthropic Mythos: Goldman joins cyber-def │
├──────────────────────────────────────────────┤
│  📰 Global news [Americas|Europe|APAC|MEA tabs]│
├──────────────────────────────────────────────┤
│  🤖 Tech & AI (TechCrunch + The Information)  │
├──────────────────────────────────────────────┤
│  📊 Markets at a glance                        │
└──────────────────────────────────────────────┘
```

Every card contains:

- **Fact block** — objective description, no speculation
- **🔍 Analysis block** — 2–3 sentences with historical context and week-over-week comparison
- **Source tag** — Bloomberg / WSJ / dual-source / TechCrunch / The Information / 🔒 Exclusive

### Core design

**Strict Fact / Analysis separation.** The first design principle. Fact and Analysis are visually distinguished by different background colors — never mixed. Analysis contains two types of comparison: historical context (from Claude's training knowledge) and week-over-week comparison (from past-week same-topic searches).

**Event aggregation.** Bloomberg and WSJ publish dozens of posts per day. The Skill automatically merges multiple reports on the same event into a single event cluster. Cross-source aggregation (Bloomberg + WSJ, TechCrunch + The Information) also happens.

**Major-event detection (5 hard criteria).** Any one flags an event as ⚡ major:

1. **Multi-report aggregation** — 3+ reports within 24h
2. **Direct market impact** — mentions specific index / stock / FX movements
3. **Nation-level decision-maker action** — president / central bank governor acting, not just commenting
4. **Cross-regional reach** — appears in multiple region/industry searches simultaneously
5. **Major security or systemic risk** — nuclear weapons, military conflict, systemic financial risk

**Token optimization.** Bloomberg / WSJ / The Information rely on `web_search` snippets without per-post fetch. TechCrunch requires `web_fetch` (X only shows the hook). The Information has a hard paywall — snippets preferred. Only major events get deep fetch reads. Total ~10–12 search rounds per run, ~1–2 min execution time.

### Installation

**Option 1 — Download the `.skill` file (recommended)**

1. Download the latest `global-news-briefing.skill` from [Releases](https://github.com/LZHOU317/global-news-briefing/releases)
2. Upload it in a Claude.ai conversation

**Option 2 — Manual install**

1. Download `SKILL.md` from this repo
2. Create a new Skill in Claude.ai and paste in the `SKILL.md` content

### Usage

Trigger it with any of these:

- `Today's news` / `Global news` / `Morning brief`
- `/global-news` / `news briefing`
- `Bloomberg news` / `daily brief`

Custom time windows:

- `Show me news from the past 12 hours`
- `This week's global news`

### Design decisions

**Why doesn't the Skill decide "which news is important"?**
Bloomberg / WSJ have already done editorial filtering. The Skill's value is classification, aggregation, and Fact/Analysis separation — not deciding importance for the user. Major-event detection uses 5 observable hard criteria, not fuzzy "feels important."

**Why isn't The Information grouped with Bloomberg?**
The Information focuses on Silicon Valley / tech insider content, not general world news. It's complementary to TechCrunch: TechCrunch covers product launches, The Information covers company internals.

**Why doesn't The Information get full-text fetched?**
Hard paywall. The headline + summary in search snippets already contains the core of the scoop.

**Why does TechCrunch fall back to 48h when under 3 posts?**
TechCrunch output drops on weekends/holidays. The 48h fallback keeps the tech section from going blank.

### Limitations

- **Real-time latency** — depends on `web_search` results; may lag 1–2 hours
- **Paywalls** — Bloomberg, WSJ, and The Information are paywalled; mostly working from snippets
- **Aggregation precision** — based on text similarity; occasionally merges related-but-distinct events
- **Analysis depth** — not equivalent to a professional analyst's research report

### License

[MIT](./LICENSE)

---

## 简体中文

每日全球新闻晨间简报。一个 Claude Agent Skill，自动扫描四大媒体源，生成结构化的 one-pager 可视化新闻简报。

### 它做什么

每天早上对 Claude 说一句"今日新闻"，它会：

1. **扫描四大媒体**在 X/Twitter 上的过去 24 小时动态
2. **聚合同一事件**的多条报道为事件簇（比如 6 条伊朗局势 → 1 张卡片）
3. **严格分离 Fact 与 Analysis**，Analysis 包含历史背景对比
4. **判定重大事件**（5 条硬指标），自动做近 1 周纵向对比
5. **渲染为可交互卡片**，支持按地域过滤

### 数据源

| 来源 | X 账号 | 定位 | 分类方式 |
| --- | --- | --- | --- |
| **Bloomberg** | [@business](https://x.com/business) | 全球综合新闻，量大 | 按地域分组 |
| **WSJ** | [@WSJ](https://x.com/WSJ) | 与 Bloomberg 平行互补 | 按地域分组 |
| **TechCrunch** | [@TechCrunch](https://x.com/TechCrunch) | 科技产品、行业趋势 | 按科技子行业 |
| **The Information** | [@theinformation](https://x.com/theinformation) | 硅谷独家内幕 | 按科技子行业 + 🔒 公司内幕 |

**Bloomberg + WSJ** 按地域分组：美洲 / 欧洲 / 亚太 / 中东&非洲 / 全球性

**TechCrunch + The Information** 按科技子行业分组：AI & Agent / 硬件 / 融资并购 / SaaS & 工具 / 🔒 公司内幕

### 输出示例

```
┌──────────────────────────────────────────────┐
│  🌍 全球晨间简报 — 2026年4月14日              │
│  Bloomberg: 9条 | WSJ: 5条 | TC: 2条 | TI: 3条│
├──────────────────────────────────────────────┤
│  ⚡ 今日重大事件                               │
│  ├─ 美伊局势：封锁、谈判与油价震荡             │
│  ├─ 匈牙利变天：Orbán 执政16年后落败           │
│  └─ Anthropic Mythos：Goldman 加入网络防御     │
├──────────────────────────────────────────────┤
│  📰 全球新闻 [美洲|欧洲|亚太|中东] tab 切换    │
├──────────────────────────────────────────────┤
│  🤖 科技 & AI（TechCrunch + The Information）  │
├──────────────────────────────────────────────┤
│  📊 市场数据速览                               │
└──────────────────────────────────────────────┘
```

每张卡片包含：

- **事实区块**：客观描述，不加推测
- **🔍 分析区块**：2-3 句分析，含历史对比和近期报道纵向对比
- **来源标注**：Bloomberg / WSJ / 双来源 / TechCrunch / The Information / 🔒独家

### 核心设计

**Fact 与 Analysis 严格分离。** 这是本 Skill 的第一设计原则。事实和分析在视觉上用不同背景色明确区分，绝不混在一起。Analysis 包含两种对比：历史背景对比（基于 Claude 训练知识）和近期报道纵向对比（基于近 1 周同话题搜索）。

**事件聚合。** Bloomberg 和 WSJ 一天发几十条内容。Skill 会自动将同一事件的多条报道合并为一个事件簇。跨来源（Bloomberg + WSJ，TechCrunch + The Information）也会聚合。

**重大事件判定（5 条硬指标）。** 符合任意一条即标记为 ⚡ 重大事件：

1. **多条报道聚合** — 24h 内合计 3 条以上
2. **市场直接影响** — 提到具体指数/股价/汇率变动
3. **国家级决策者行动** — 总统/央行行长等的实际行动（非评论）
4. **跨地域波及** — 同时出现在多个地域/行业搜索中
5. **重大安全/系统性风险** — 核武器、军事冲突、金融系统性风险等

**Token 优化。** Bloomberg / WSJ / The Information 靠 `web_search` snippet，不逐条 fetch。TechCrunch 必须 `web_fetch` 全文（X 上只有 hook）。The Information 硬付费墙，snippet 优先。只对重大事件做深入 fetch。总搜索轮次约 10-12 轮，执行时间约 1-2 分钟。

### 安装

**方法一：下载 .skill 文件（推荐）**

1. 从 [Releases](https://github.com/LZHOU317/global-news-briefing/releases) 下载最新的 `global-news-briefing.skill` 文件
2. 在 Claude.ai 对话中上传该文件

**方法二：手动安装**

1. 下载本仓库的 `SKILL.md` 文件
2. 在 Claude.ai 中创建一个新 Skill，将 `SKILL.md` 内容粘贴进去

### 使用

安装后，在 Claude.ai 对话中说以下任意一句即可触发：

- `今日新闻` / `全球新闻` / `晨间简报`
- `今天有什么大事` / `有什么新闻`
- `/global-news` / `morning brief` / `news briefing`

自定义时间窗口：

- `给我看过去 12 小时的新闻`
- `这周的全球新闻`

### 设计决策记录

**为什么不让 Skill 判断"哪条新闻重要"？**
Bloomberg/WSJ 本身已做过编辑筛选，Skill 的价值是分类、聚合、分离 fact/analysis，不是替用户判断重要性。重大事件判定用 5 条可观察的硬指标。

**为什么 The Information 不和 Bloomberg 放一起？**
The Information 聚焦硅谷/科技圈内幕，不是全球综合新闻。它和 TechCrunch 互补：TechCrunch 看产品发布，The Information 看公司内幕。

**为什么 The Information 不 fetch 全文？**
硬付费墙。搜索 snippet 中的标题和摘要已包含独家信息的核心要点。

**为什么 TechCrunch 不足 3 条时扩展到 48h？**
周末/节假日 TechCrunch 产出低，48h 回退确保科技板块不会空白。

### 局限性

- **实时性**：依赖 `web_search` 返回结果，可能有 1-2 小时延迟
- **付费墙**：Bloomberg、WSJ、The Information 的完整文章受付费墙限制
- **事件聚合精度**：基于文本相似度判断，偶尔可能将相关但不同的事件误聚合
- **Analysis 深度**：不等同于专业分析师的深度研报

### 许可证

[MIT](./LICENSE)

---

*Built with Claude. Open sourced with ❤️.*

