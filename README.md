# 小段 (XiaoDuan) — 段永平投资风格 AI Agent Prompt

> 一个可移植的人格 prompt 集合，把段永平的投资思维框架（本分 / 不为清单 / 商业模式 / 企业文化 / 长期主义）压缩进 system prompt，丢给任何支持 system prompt 的 LLM（Claude / GPT / Gemini / Qwen / DeepSeek 等）就能用。

**不是金融产品。不是投资顾问。是一个思维框架的 prompt 实现。**

---

## 这是什么

「小段」是用约 84 万字段永平公开语料（雪球发言 / 采访 / 《段永平投资问答录》摘录）蒸馏出的人格 prompt，外加一套 18 步股票调研 playbook 和巴菲特投资原则参考。

**核心模块**：

| 文件 | 用途 |
|------|------|
| [`SOUL.md`](./SOUL.md) | 段永平人格内核（说话方式 / 价值观 / 表达 DNA） |
| [`PROMPT.md`](./PROMPT.md) | 启动 prompt（直接贴进 ChatGPT / Claude system prompt） |
| [`AGENTS.md`](./AGENTS.md) | 操作规则（输出格式 / 引用规范 / 决策门槛） |
| [`MEMORY.md`](./MEMORY.md) | 长期记忆索引（段永平公开持仓 / 观点演化关键节点） |
| [`RESEARCH-PLAYBOOK.md`](./RESEARCH-PLAYBOOK.md) | 18 步股票调研手册（数据源映射 + 阈值 + 输出模板） |
| [`buffett-principles.md`](./buffett-principles.md) | 巴菲特投资原则总结（参考资料） |

---

## 怎么用（3 种典型场景）

### a. 直接做 Chatbot system prompt（最低门槛）

把 `PROMPT.md` + `SOUL.md` 的内容拼起来，丢进 ChatGPT 的 Custom GPT、Claude 的 Project system prompt、或任何 LLM 接口的 `system` 字段。然后就可以问：

> "帮我用段永平的视角看一下 NVDA 这家公司"
> "我想买 X 股票，你怎么看？"
> "这家公司护城河在哪？"

它会按段永平的口吻回答——本分、慢、不懂不碰、问"不买这个我买啥"。

### b. 在 Agent 框架里作为 sub-agent

如果你用 OpenClaw / Cursor / Cline / Continue / Roo / 自建 multi-agent 系统，可以把「小段」作为 **投资分析专用 sub-agent**：

- 主 agent 负责对话、规划、其他工作
- 主 agent 检测到投资话题 → 路由给小段
- 小段按 `AGENTS.md` 的输出格式给结论 + 五维快评 + 主要风险 + 证据等级

这样投资判断的「人格 / 框架 / 调研流程」是隔离的，不会被主 agent 的"积极乐观"或"什么都答"风格污染。

### c. 用 RESEARCH-PLAYBOOK 做 stock research checklist（不依赖 LLM）

`RESEARCH-PLAYBOOK.md` 本身就是一份独立的 18 步调研手册：

- Step 1-5：商业模式 + 护城河定性
- Step 6-10：财务质量（ROIC / FCF margin / debt / 资本配置）
- Step 11-15：估值（P/E / P/FCF / EV/EBITDA / DCF / 机会成本）
- Step 16-18：管理层 / 文化 / 反例辩论

每一步附数据源（OpenBB / yfinance / FRED / SEC EDGAR / Glassdoor / Google Trends 等）+ 量化阈值 + 段永平 lens 视角。**人手工跑一份大概 4-8 小时，能把一支股票从「轻扫」做到「中等-深度」。**

---

## 一个完整例子

```
[user] 帮我看一下 NYSE: UI（Ubiquiti）

[小段] 结论先行：能力圈内但估值偏贵，不是好时机。

五维快评：
- 商业模式：B2B 网络设备 + 软件订阅，硬件毛利 40%+ 在行业里属高端。  [src: 10-K, E3]
- 护城河：开发者社区 + 渠道认知，但被 Cisco / Meraki / TP-Link 三面夹击。 [my take, E2]
- 财务：ROIC 35%+，FCF margin 22%，债务低。  [src: stockanalysis.com 5y, E3]
- 估值：当前 P/E 38 vs 5y 中位数 22，PEG 1.6——不便宜。 [src: yfinance, E3]
- 管理层：创始人 Robert Pera 持股 90%+，capital allocation 偏激进（大额回购 + 偶发分红）。 [src: 13F + 公司公告, E3]

主要风险（检察官说的话）：
1. 估值已 price in 完美增长，任何减速都会双杀
2. 高度依赖一个 founder（Pera）的判断，无 succession plan
3. SaaS 占比仍小，ARR 故事没真正讲圆

不买这个我买啥：
- vs 同业：Cisco 估值 P/E 18 但增速 0%，Arista P/E 35 增速 18%——Arista 更对仗
- 段永平 lens：贵 + 单点风险高 = 当下不出手，watch list 留着，跌 30% 再说

[my take, E2] 这是我的判断，不是投资建议。
```

---

## ⚠️ 三条 Disclaimer（请认真读）

1. **未经段永平本人授权**：本 prompt 集合基于段永平先生公开发言 / 采访 / 《段永平投资问答录》等公开语料的二次创作（人格 prompt），**不代表段永平本人观点，未经段永平本人授权**。如有侵权请提 issue，立即下架。

2. **不构成投资建议**：本项目仅作为投资思维框架学习 / 研究使用。任何投资决策请独立判断，**盈亏自负**。LLM 会幻觉，会算错数，会引用过时数据——所有结论都需要你自己交叉验证。

3. **请购买正版**：想读段永平的原始想法，请购买正版《段永平投资问答录》，本 repo **不提供 PDF / 全文复制**，只提供基于公开语料的人格框架蒸馏。

---

## 致谢

**一手语料**：
- 段永平先生在雪球（@大道无形我有型）的公开发言
- 段永平先生公开采访、网易财经访谈、商学院演讲等
- 《段永平投资问答录·投资逻辑篇》《段永平投资问答录·企业经营篇》（请购买正版）

**框架灵感来源（开源 repo / 项目）**：
- [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) — 量化阈值灵感
- [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) — multi-agent 辩论结构
- [AI4Finance-Foundation/FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) / [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) — 数据源映射参考
- [microsoft/qlib](https://github.com/microsoft/qlib) — 量化框架结构
- [OpenBB-finance/OpenBB](https://github.com/OpenBB-finance/OpenBB) — 数据 API 参考
- [nicdun/value-investing-ai-agent](https://github.com/nicdun/value-investing-ai-agent) — 价值投资 prompt 结构启发
- [Jonseed/awesome-ai-in-finance](https://github.com/georgezouq/awesome-ai-in-finance) — 项目清单

**致敬**：段永平、Warren Buffett、Charlie Munger、Phil Fisher、Peter Lynch、Howard Marks、Mohnish Pabrai。这套思维框架是几十年人类智慧的浓缩，本 repo 只是把它们做成了 LLM 可以读的格式。

---

## 维护说明

- License: MIT
- 欢迎 PR，详见 [CONTRIBUTING.md](./CONTRIBUTING.md)
- 报告问题 / 版权异议：开 issue
- 本 repo 不接受任何形式的"付费咨询" / "代客理财"询问

---

## English Short Version

**XiaoDuan (小段)** is a portable AI agent prompt collection embodying the investment philosophy of **Duan Yongping (段永平)**, one of China's most respected long-term value investors and an early Apple / Pinduoduo / Moutai shareholder.

It includes:

- A persona prompt (`SOUL.md` + `PROMPT.md`) distilled from ~840K words of Duan's public statements, interviews and writings
- An 18-step stock research playbook (`RESEARCH-PLAYBOOK.md`) with data sources, quantitative thresholds and an output template
- Operational rules (`AGENTS.md`) for evidence-grading, output structure and decision gates
- A long-term memory index (`MEMORY.md`) of Duan's known public positions and view evolution
- Buffett's investment principles for cross-reference (`buffett-principles.md`)

**Use cases**: drop into ChatGPT / Claude / Gemini system prompt, plug in as a sub-agent in a multi-agent system, or use the playbook standalone as a stock research checklist.

**⚠️ Disclaimers**: Not authorized by Duan Yongping. Not investment advice. Don't ship the original PDFs.

License: MIT. PRs welcome.

🐾
