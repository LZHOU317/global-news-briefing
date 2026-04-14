---
name: global-news-briefing
description: "每日全球新闻晨间简报。扫描 Bloomberg(@business)、WSJ(@WSJ)、TechCrunch(@TechCrunch) 和 The Information(@theinformation) 的 X/Twitter 动态，将过去24小时的全球新闻聚合、分类，输出一个 one-pager 可视化卡片简报。Bloomberg 和 WSJ 按地域分组（美洲/欧洲/亚太/中东&非洲/全球性），TechCrunch 和 The Information 按科技子行业分组（AI & Agent / 硬件 / 融资并购 / 公司内幕）。每条新闻严格分离 Fact 和 Analysis，Analysis 包含历史背景对比。同一事件的多条报道自动聚合为一个事件簇。当用户说'今日新闻'、'全球新闻'、'morning brief'、'晨间简报'、'Bloomberg新闻'、'今天有什么大事'、'/global-news'、'新闻速递'、'每日简报'、'global news'、'news briefing'、'今天世界发生了什么'等时，必须触发本技能。即使用户只是随意问'有什么新闻'、'今天有啥大事'也要触发。"
allowed-tools: WebSearch, WebFetch
---

# Global News Briefing — 每日全球新闻晨间简报

## 用途
扫描 Bloomberg、WSJ、TechCrunch 和 The Information 四大媒体在 X/Twitter 上的动态，对过去 24 小时（可调整）的全球新闻进行聚合、分类、分析，以 one-pager 可视化卡片渲染输出。

---

## 数据源

| 来源 | X 账号 | 特点 | 抓取重点 |
|---|---|---|---|
| Bloomberg | @business | 全球各行业，量大，同一事件多条更新 | 事件聚合是关键 |
| WSJ | @WSJ | 与 Bloomberg 平行，覆盖面类似但视角不同 | 事件聚合，与 Bloomberg 互补交叉验证 |
| TechCrunch | @TechCrunch | 科技类，X 上只发 hook，正文在文章里 | 必须 fetch 文章全文，重点关注 AI/Agent/硬件 |
| The Information | @theinformation | 硅谷独家内幕，公司战略、高管变动、融资内幕 | snippet 优先（硬付费墙限制 fetch） |

Bloomberg 和 WSJ 是**平行来源**，搜索策略、事件聚合、分类逻辑完全一致。同一事件如果两家都报道了，聚合为一个事件簇，注明双来源。

TechCrunch 和 The Information 同属**科技 & AI 板块**，但定位不同：TechCrunch 侧重产品发布和行业趋势，The Information 侧重公司内幕和独家爆料。同一事件如果两家都报道了，聚合为一个事件簇，注明双来源。The Information 的独家报道（TechCrunch 未覆盖的）单独成卡片。

---

## 第一步：去重检查（搜索前必须先做）

扫描当前对话历史，找出本次会话中已报告过的新闻。记录：
- 已报告事件的关键词/标题/日期
- 已报告的来源

**去重规则：**
- 同一事件已报告过 → 跳过
- 之前报告过但有重大进展更新 → 可以补充，标注「🔄 更新」
- 去重完成后，在结果顶部告知：「已跳过 X 条之前报告过的新闻」

---

## 第二步：搜索策略

### 时间窗口
默认**过去 24 小时**。如果用户指定了其他时间范围（如"过去12小时"、"这周"），按用户要求调整。用今天日期（从系统上下文获取）计算时间边界。

### 2.1 Bloomberg + WSJ（5-7 轮搜索，snippet 优先）

对 Bloomberg 和 WSJ 执行相同的搜索模式。每个来源做以下搜索：

**轮次 1 — 综合大新闻**
```
Bloomberg news today {YYYY-MM-DD}
WSJ news today {YYYY-MM-DD}
```

**轮次 2 — 金融与市场**
```
Bloomberg markets economy {月份} {年份}
WSJ markets economy {月份} {年份}
```

**轮次 3 — 地缘政治**
```
Bloomberg geopolitics {月份} {年份}
WSJ geopolitics {月份} {年份}
```

可以将同类查询合并（如 `Bloomberg WSJ markets today`），但如果结果不够丰富，拆开分别搜。

**轮次 4 — 补充搜索（必做）**

前三轮完成后，检查是否有明显的覆盖盲区。无论如何都执行以下补充搜索：
```
Bloomberg headlines today {YYYY-MM-DD}
WSJ breaking news {YYYY-MM-DD}
```
这两条查询用于兜底，捕捉前三轮按行业/地域搜索可能遗漏的重要新闻。

**Token 优化原则：搜索要广，fetch 要精准。**
- `web_search` 返回的 snippets 已经包含标题 + 摘要，足够做事件识别、分类、聚合
- 不要对每条新闻都 `web_fetch`，绝大多数靠 snippet 即可完成 Fact 撰写
- 只对**重大事件**（见第三步定义）做 `web_fetch` 深入阅读

### 2.2 TechCrunch（2-3 轮搜索 + 精准 fetch）

**轮次 1 — AI / Agent / 硬件**
```
TechCrunch AI agent hardware {月份} {年份}
```

**轮次 2 — 融资与创业**
```
TechCrunch funding startup {月份} {年份}
```

**轮次 3（可选）— 补充搜索**
```
TechCrunch launch announcement {月份} {年份}
```

TechCrunch 在 X 上只发一句 hook，信息量不足。对所有 AI/Agent/硬件相关文章，必须 `web_fetch` 抓取全文再总结。fetch 时设置 `text_content_token_limit: 3000` 控制返回长度。

**TechCrunch 数量不足时的回退策略：** 如果 24h 内 TechCrunch AI/Agent/硬件相关文章不足 3 条，自动将搜索时间窗口扩展到 48 小时，并在输出中注明"含过去 48h 内的文章"。

### 2.3 The Information（1-2 轮搜索，snippet 优先）

The Information 以独家内幕报道见长，是硬付费墙，`web_fetch` 通常拿不到全文。策略是靠 `web_search` snippet 提取关键信息。

**轮次 1 — AI 与科技公司动态**
```
The Information exclusive AI {月份} {年份}
```

**轮次 2 — 公司战略与融资内幕**
```
theinformation.com {月份} {年份}
```

**抓取原则：**
- 不依赖 `web_fetch`（付费墙），snippet 中的标题和摘要通常已包含独家信息的核心要点
- The Information 的价值在于独家性：如果某条信息 TechCrunch/Bloomberg 已覆盖，以那些来源为主；如果是 The Information 独家，则以 snippet 信息成卡
- 归入"科技 & AI"板块，与 TechCrunch 相同的子分类体系（AI & Agent / 硬件 / 融资并购 / SaaS & 工具）
- The Information 独有的子分类：**公司内幕**（高管变动、战略转向、内部冲突等 TechCrunch 通常不覆盖的内容），标签色 `#EC4899`（粉）

### 2.4 重大事件纵向对比搜索（按需）

对第三步中判定为重大的事件，额外执行 1-2 轮搜索获取近 1 周同话题报道：
```
Bloomberg {事件关键词} past week
WSJ {事件关键词} past week
```
用于 Analysis 中的纵向对比。如有必要可 `web_fetch` 一篇早期报道。

---

## 第三步：事件聚合与重大事件判定

### 3.1 事件聚合

Bloomberg 和 WSJ 一天会发几十条内容，很多是同一事件的持续更新。搜索完成后，必须先做事件聚合：

1. 扫描所有搜索结果（包括四个来源），按事件主题归类
2. 同一事件的多条报道合并为一个**事件簇**
3. 事件簇内保留时间线（最早→最新），提取最完整的信息
4. Bloomberg 和 WSJ 对同一事件的报道合并到同一簇，注明双来源
5. TechCrunch 和 The Information 对同一事件的报道也合并，注明双来源
6. 如果同一科技事件横跨所有来源（如 Anthropic Mythos 同时被 Bloomberg、The Information、TechCrunch 报道），在最相关的板块展示，标注所有来源

**聚合示例：**
- Bloomberg 发了 3 条伊朗局势 + WSJ 发了 2 条 → 聚合为 1 个事件簇「伊朗局势」，标注来源 Bloomberg(3) + WSJ(2)
- TechCrunch 报道 Microsoft Claw + The Information 提供独家内幕细节 → 聚合为 1 个事件簇，标注 TechCrunch + The Information
- The Information 独家报道某公司战略转向，其他来源未覆盖 → 单独成卡，标注 🔒 The Information 独家

### 3.2 重大事件判定

符合以下**任意一条**即标记为重大事件（⚡ 标记）：

1. **多条报道聚合** — Bloomberg + WSJ 在 24h 内对同一事件合计发了 3 条以上报道（持续跟踪本身就是重要性信号）
2. **市场直接影响** — 提到具体指数/股价/汇率变动（如 "S&P 500 drops 2%"、"oil surges"、"dollar weakens"）
3. **国家级决策者行动** — 涉及总统、央行行长、财长等国家级人物的实际行动（"签署"、"宣布"、"制裁"、"出兵"），不是评论或表态
4. **跨地域波及** — 一个事件在搜索结果中出现在多个地域/行业关键词下（如伊朗局势同时出现在中东搜索和能源搜索中）
5. **重大安全/系统性风险** — 内容涉及核武器、军事冲突升级/结果、大规模制裁、金融系统性风险（银行倒闭/主权债务）、重大公共卫生事件。无论报道数量多少，直接标记为重大

**重大事件获得的额外处理：**
- 触发近 1 周纵向对比搜索（第二步 2.4）
- Analysis 部分更详细，包含时间线回顾
- 在卡片中获得 ⚡ 标记和更大的视觉权重

---

## 第四步：内容处理 — Fact 与 Analysis 严格分离

这是本 Skill 的核心设计原则。每个事件簇的输出必须包含两个明确分区：

### Fact（事实陈述）
- 客观描述：什么发生了、谁、什么时候、在哪里、影响范围
- 只用搜索结果中的确切信息，不加推测
- 如果 Bloomberg 和 WSJ 报道有差异，如实呈现两方说法
- 语言风格：简洁、直接、无修饰

### Analysis（分析，用 🔍 前缀标记）
- 2-3 句简短分析，必须与 Fact 视觉上明确分离
- **历史背景对比**：基于训练知识中的历史背景（"这与去年 X 政策相比…"、"这延续了 Q1 以来的 Y 趋势…"）
- **近期报道纵向对比**（重大事件）：基于近 1 周搜索到的同话题报道，呈现事态演变
- Analysis 开头统一用 `🔍 Analysis:` 标记，卡片中用不同背景色区分

**示例：**
```
📰 Fact:
伊朗在经历五周美以联合轰炸后，其核武器制造所需的大部分关键设施仍然完好。
来源：Bloomberg + WSJ

🔍 Analysis:
这一结果意味着军事行动未能达成"消除伊朗核能力"的核心目标。对比一周前
Bloomberg 报道的"美以对关键核设施展开新一轮精确打击"，实际效果远低于预期。
后续可能推动外交谈判路径重新回到议程。
```

---

## 第五步：分类

### Bloomberg + WSJ — 按地域分组

| 地域 | 覆盖范围 | 标签色 |
|---|---|---|
| 🌎 美洲 | 美国、加拿大、拉美 | `#3B82F6`（蓝） |
| 🌍 欧洲 | 欧盟、英国、东欧 | `#8B5CF6`（紫） |
| 🌏 亚太 | 中日韩、东南亚、澳洲、印度 | `#F59E0B`（橙） |
| 🏜️ 中东 & 非洲 | 中东、非洲 | `#EF4444`（红） |
| 🌐 全球性 | 跨地域议题、国际组织 | `#6B7280`（灰） |

同时为每个事件标注行业 tag（可多选）：
- `金融市场` / `地缘政治` / `能源气候` / `医疗健康` / `贸易产业` / `其他`

### TechCrunch + The Information — 按科技子行业分组

两个来源共用同一套子分类，卡片上标注各自来源名称。

| 子行业 | 标签色 | 说明 |
|---|---|---|
| 🤖 AI & Agent | `#3B82F6`（蓝） | 两个来源都覆盖 |
| 🔧 硬件 | `#10B981`（绿） | 两个来源都覆盖 |
| 💰 融资 & 并购 | `#F59E0B`（橙） | 两个来源都覆盖 |
| 🛠️ SaaS & 工具 | `#8B5CF6`（紫） | 两个来源都覆盖 |
| 🔒 公司内幕 | `#EC4899`（粉） | The Information 独有：高管变动、战略转向、内部冲突、未公开财务数据等 |

---

## 第六步：渲染输出

搜索、聚合、分类全部完成后，调用 `show_widget` 渲染为一个 one-pager 卡片简报。不要只输出纯文本 Markdown。

### 卡片整体布局

```
┌──────────────────────────────────────────────┐
│  🌍 Global Morning Brief — {日期}             │
│  Bloomberg: X条 | WSJ: X条 | TechCrunch: X条 | The Information: X条 │
│  已跳过: X条已报告                              │
├──────────────────────────────────────────────┤
│  ⚡ 今日重大事件（符合重大标准的 top 事件）       │
│  每条含 Fact + Analysis，视觉突出               │
├──────────────────────────────────────────────┤
│  📰 全球新闻（Bloomberg + WSJ）                │
│  按地域 tab 切换：美洲 | 欧洲 | 亚太 | 中东非洲  │
│  每个事件簇：标题 + 地域tag + 行业tag           │
│              Fact 区块                         │
│              🔍 Analysis 区块（不同背景色）      │
│              来源标注 Bloomberg/WSJ/双来源       │
├──────────────────────────────────────────────┤
│  🤖 Tech & AI（TechCrunch + The Information）          │
│  按子行业分组：AI&Agent | 硬件 | 融资 | SaaS | 公司内幕│
│  每条：标题 + Fact + 🔍 Analysis                       │
│  AI/Agent/硬件类文章有更详细的总结                       │
│  The Information 独家标注 🔒                            │
├──────────────────────────────────────────────┤
│  📊 数据速览（如搜索结果中有具体市场数据）        │
│  主要指数/汇率/大宗商品的当日变动（如有）        │
└──────────────────────────────────────────────┘
```

### 卡片内每个事件簇的结构

```
[地域tag] [行业tag] [来源: Bloomberg+WSJ]  [⚡重大 — 如适用]
📰 事件标题（10字以内中文）
────────────────────
Fact:
{客观事实，2-4句}

🔍 Analysis:
{2-3句分析，含历史对比或近期报道纵向对比}
────────────────────
```

### 交互功能
- 地域 tab 切换过滤
- 事件簇可折叠/展开（默认展开重大事件，折叠普通事件）
- 点击来源标注可跳转原文链接

### 配色方案
- 重大事件背景：`#FEF3C7`（浅金色）
- Fact 区块背景：白色/透明
- Analysis 区块背景：`#F0F4FF`（浅蓝灰）
- 地域和行业 tag 颜色见第五步表格

---

## 注意事项

1. **今天日期从系统上下文获取**，用于计算时间窗口和搜索查询
2. **所有输出内容必须使用中文**。包括卡片标题、Fact、Analysis、地域标签、行业标签、section 标题等全部用中文。英文人名、机构名、专业术语保留原文，首次出现可附中文注释（如 "Strait of Hormuz（霍尔木兹海峡）"）。不要出现整段英文内容。
3. **Fact 和 Analysis 必须严格分离**，绝不混在一起。这是本 Skill 的核心设计原则
4. **先完成所有搜索和处理，再统一调用一次 `show_widget` 渲染**，避免多次渲染
5. **事件聚合优先于逐条展示**。宁可聚合过度（用户可以点开看详情），不要出现同一事件重复出现多张卡片
6. **来源忠实性**：Fact 部分只使用搜索结果中的确切信息。如果 Bloomberg 和 WSJ 说法不同，如实呈现两方信息，不做裁判
7. **TechCrunch 必须 fetch 全文**：X 上的 hook 信息量不够写 Fact，必须 web_fetch 文章后再总结
8. **The Information 不依赖 fetch**：硬付费墙，靠 web_search snippet 提取核心信息。独家报道标注 🔒，与 TechCrunch 共用子分类体系
9. **Token 优化**：Bloomberg 和 WSJ 的大部分新闻靠 snippet 处理，只对重大事件 fetch 深入。TechCrunch 的 AI/Agent/硬件文章必须 fetch。The Information 只用 snippet。fetch 时设置 `text_content_token_limit: 3000`
10. **数据速览是可选的**：只有在搜索结果中自然出现具体市场数据时才展示，不要为此额外搜索
