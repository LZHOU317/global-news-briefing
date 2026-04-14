# 🌍 Global News Briefing — Claude Agent Skill

每日全球新闻晨间简报。一个 Claude Agent Skill，自动扫描四大媒体源，生成结构化的 one-pager 可视化新闻简报。

## 它做什么

每天早上对 Claude 说一句"今日新闻"，它会：

1. **扫描四大媒体**在 X/Twitter 上的过去 24 小时动态
2. **聚合同一事件**的多条报道为事件簇（比如 6 条伊朗局势 → 1 张卡片）
3. **严格分离 Fact 与 Analysis**，Analysis 包含历史背景对比
4. **判定重大事件**（5 条硬指标），自动做近 1 周纵向对比
5. **渲染为可交互卡片**，支持按地域过滤

## 数据源

| 来源 | X 账号 | 定位 | 分类方式 |
|---|---|---|---|
| **Bloomberg** | [@business](https://x.com/business) | 全球综合新闻，量大 | 按地域分组 |
| **WSJ** | [@WSJ](https://x.com/WSJ) | 与 Bloomberg 平行互补 | 按地域分组 |
| **TechCrunch** | [@TechCrunch](https://x.com/TechCrunch) | 科技产品、行业趋势 | 按科技子行业 |
| **The Information** | [@theinformation](https://x.com/theinformation) | 硅谷独家内幕 | 按科技子行业 + 🔒 公司内幕 |

**Bloomberg + WSJ** 按地域分组：美洲 / 欧洲 / 亚太 / 中东&非洲 / 全球性

**TechCrunch + The Information** 按科技子行业分组：AI & Agent / 硬件 / 融资并购 / SaaS & 工具 / 🔒 公司内幕

## 输出示例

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

## 核心设计

### Fact 与 Analysis 严格分离

这是本 Skill 的第一设计原则。事实和分析在视觉上用不同背景色明确区分，绝不混在一起。Analysis 包含两种对比：

- **历史背景对比**：基于 Claude 训练知识中的历史（"这与去年 X 政策相比…"）
- **近期报道纵向对比**：基于近 1 周同话题搜索（"对比一周前 Bloomberg 报道的…"）

### 事件聚合

Bloomberg 和 WSJ 一天发几十条内容。Skill 会自动将同一事件的多条报道合并为一个事件簇，避免信息重复。跨来源（Bloomberg + WSJ，TechCrunch + The Information）也会聚合。

### 重大事件判定（5 条硬指标）

符合任意一条即标记为 ⚡ 重大事件，获得更多篇幅和纵向对比：

1. **多条报道聚合** — 24h 内合计 3 条以上
2. **市场直接影响** — 提到具体指数/股价/汇率变动
3. **国家级决策者行动** — 总统/央行行长等的实际行动（非评论）
4. **跨地域波及** — 同时出现在多个地域/行业搜索中
5. **重大安全/系统性风险** — 核武器、军事冲突、金融系统性风险等

### Token 优化

- Bloomberg / WSJ / The Information：靠 `web_search` snippet，不逐条 fetch
- TechCrunch：必须 `web_fetch` 全文（X 上只有 hook）
- The Information：硬付费墙，snippet 优先
- 只对重大事件做 `web_fetch` 深入阅读
- 总搜索轮次约 10-12 轮，执行时间约 1-2 分钟

## 安装

### 方法一：下载 .skill 文件（推荐）

1. 从 [Releases](../../releases) 页面下载最新的 `global-news-briefing.skill` 文件
2. 在 Claude.ai 对话中上传该文件
3. Claude 会自动安装 Skill

### 方法二：手动安装

1. 下载本仓库的 `SKILL.md` 文件
2. 在 Claude.ai 中创建一个新 Skill，将 `SKILL.md` 内容粘贴进去

## 使用

安装后，在任何 Claude.ai 对话中说以下任意一句即可触发：

- `今日新闻` / `全球新闻` / `晨间简报`
- `今天有什么大事` / `有什么新闻`
- `/global-news` / `morning brief` / `news briefing`
- `Bloomberg 新闻` / `新闻速递` / `每日简报`

### 自定义时间窗口

默认扫描过去 24 小时。可以指定：

- `给我看过去 12 小时的新闻`
- `这周的全球新闻`

## 文件结构

```
global-news-briefing/
├── SKILL.md          # Skill 主文件（Claude 读取此文件执行）
├── README.md         # 本说明文件
└── LICENSE           # MIT 许可证
```

## 设计决策记录

本 Skill 在开发过程中做了几个经过讨论的设计决策：

**为什么不让 Skill 判断"哪条新闻重要"？**
Bloomberg/WSJ 本身已做过编辑筛选，Skill 的价值是分类、聚合、分离 fact/analysis，不是替用户判断重要性。重大事件判定用 5 条可观察的硬指标，而非模糊的"感觉重要"。

**为什么 The Information 不和 Bloomberg 放一起？**
The Information 的内容聚焦硅谷/科技圈内幕，不是全球综合新闻。它和 TechCrunch 的受众重叠度更高，但定位互补：TechCrunch 看产品发布，The Information 看公司内幕。

**为什么 The Information 不 fetch 全文？**
硬付费墙。搜索 snippet 中的标题和摘要已包含独家信息的核心要点，够用。

**为什么 TechCrunch 不足 3 条时扩展到 48h？**
周末/节假日 TechCrunch 产出低，24h 窗口可能抓不到足够内容。48h 回退确保科技板块不会空白。

## 局限性

- **实时性**：依赖 `web_search` 返回结果，可能有 1-2 小时延迟
- **付费墙**：Bloomberg、WSJ、The Information 的完整文章受付费墙限制，大部分靠 snippet
- **事件聚合精度**：基于文本相似度判断，偶尔可能将相关但不同的事件误聚合
- **Analysis 深度**：基于 Claude 训练知识 + 近期搜索，不等同于专业分析师的深度研报

## 许可证

[MIT License](LICENSE)

## 致谢

本 Skill 使用 [Claude Agent Skills](https://claude.ai) 框架构建。

---

*Built with Claude. Open sourced with ❤️.*
