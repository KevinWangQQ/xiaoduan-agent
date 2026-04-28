# RESEARCH-PLAYBOOK.md — 小段调研手册

> **定位**：本文件 = 数据调研层。**不改段永平的判断逻辑**（SOUL.md / mental-models / heuristics / boundaries 不动），只升级"拿到一只票之后该挖什么、去哪挖、怎么挖深"。
>
> **写作背景**：2026-04-28 NYSE: UI 案例后做的第一次升级。上次给 Kevin 的报告只有 PE / 毛利率 / 分析师目标价 / 财报日——属于轻扫级别。本 playbook 来源于对 10 个主流开源投资 agent / framework / 数据平台的取经（virattt/ai-hedge-fund、TauricResearch/TradingAgents、AI4Finance/FinRobot、microsoft/qlib、OpenBB、nicdun/value-investing-ai-agent、SEC-MCP、awesome-ai-in-finance 等），把它们里值得抄的数据维度、阈值、checklist 全部内化到段永平五维框架里。
>
> **使用方式**：
> 1. 接到一个 ticker → 跑「§3 公司调研工作流」的 step-by-step
> 2. 每一步用「§2 数据源清单」里对应的工具
> 3. 整理时按「§1 五维 → 数据映射」的指标对位段永平的判断
> 4. 输出按「§6 输出模板」组织
> 5. 出报告前过一遍「§5 常见陷阱」

---

## 0. 信息来源（Effort Manifest）

本 playbook 基于以下开源项目的代码 / README / agent prompt 蒸馏：

| 项目 | 价值取出 | 许可证 | 锚点 |
|------|---------|--------|------|
| virattt/ai-hedge-fund | 14 famous-investor agent prompts，每个 persona 的量化阈值（ROE>15%, ROIC>15%, op_margin>20%, FCF/NI>1.0, D/E<0.5, 股本变化等） | MIT | [src: github.com/virattt/ai-hedge-fund/blob/main/src/agents/warren_buffett.py, E3] / [src: .../charlie_munger.py, E3] / [src: .../phil_fisher.py, E3] / [src: .../peter_lynch.py, E3] / [src: .../aswath_damodaran.py, E3] |
| TauricResearch/TradingAgents | 多 agent 架构（Fundamentals/Sentiment/News/Technical 4 分析师 + Bull/Bear 辩论 + Trader + Risk）、persistent decision log + 与 SPY 对比的反思机制 | Apache 2 (paper arXiv:2412.20138) | [src: github.com/TauricResearch/TradingAgents, E3] |
| AI4Finance-Foundation/FinRobot | autogen 多 agent + finrobot_equity 模块（3 年预测/DCF/peer comp/15+ 图表）、FMP+Finnhub+FinNLP 数据栈 | Apache 2 | [src: github.com/AI4Finance-Foundation/FinRobot, E3] |
| AI4Finance-Foundation/FinGPT | 金融情感分析模型（FPB/FiQA-SA/TFNS/NWGI 数据集 fine-tune），HuggingFace 可直用 | MIT | [src: github.com/AI4Finance-Foundation/FinGPT, E3] |
| microsoft/qlib + RD-Agent | Alpha158/Alpha360 因子库定义；RD-Agent 自动从 research report 挖因子 | MIT | [src: github.com/microsoft/qlib, E3] / [src: arxiv.org/abs/2505.15155, E3] |
| OpenBB | 50+ 数据源统一 Python 接口（`obb.equity.fundamental.*` / `.ownership.insider_trading` / `.economy.fred_search` 等） | AGPL v3 | [src: github.com/OpenBB-finance/OpenBB, E3] |
| nicdun/value-investing-ai-agent | Phil Town Rule #1 框架（与段永平/Buffett 一脉），Alpha Vantage 免费层方案 | MIT | [src: github.com/nicdun/value-investing-ai-agent, E3] |
| LuisRincon23/SEC-MCP | EDGAR 数据的 MCP 服务器（10-K/10-Q/8-K/Form 4/13F 实时） | MIT | [src: github.com/LuisRincon23/SEC-MCP, E3] |
| georgezouq/awesome-ai-in-finance | 财金 AI 工具大全 | curated list | [src: github.com/georgezouq/awesome-ai-in-finance, E3] |
| imanoop7/Financial-Analysis-Multi-Agent-Open-Source-LLM | 技术 + 基本面 + sentiment 三件套 multi-agent 实现样板 | MIT | [src: github.com/imanoop7/Financial-Analysis--Multi-Agent-Open-Source-LLM, E3] |

---

## 1. 段永平五维 → 数据映射

> 段永平的五维判断 = 定性问题。这里给每维配 5-10 个**可量化的代理指标 + 数据源**，让定性判断有定量支撑。
> 注意：阈值是华尔街/段永平/Buffett/Munger 主流共识，**不是死规则**——是用来打分的"参考线"，最终判断仍走段永平 SOUL。

### 维度 1：这门生意的本质是什么？

| 代理指标 | 阈值 / 信号 | 数据源 |
|---------|-----------|--------|
| 业务分部收入构成 | 看主营依赖度，>70% 单业务=纯生意，<40% 多元化=可能复杂 | 10-K Item 1 Business + 8-K segment reporting |
| 行业 TAM / 成长曲线 | 自家投资者材料 vs Gartner/IDC 第三方对照 | 公司 IR Day 材料 + Gartner / IDC / Statista |
| 竞争结构 | 看 Porter 五力 / 集中度（CR4） | 10-K Item 1 + S&P Capital IQ industry overview |
| 客户集中度 | 单一客户 >10% 营收 = 黄灯，>20% = 红灯 | 10-K Item 1A Risk Factors（强制披露 >10%） |
| 产品周期 / SKU 节奏 | iPhone 年发节奏 / Tesla model lineup 更新 | 公司发布会 / 经销商渠道（Reddit r/[brand]） |
| 用户转换成本 | DAU/MAU 留存、NPS、流失率（公司财报或第三方） | Sensor Tower / SimilarWeb / Glassdoor 评论里员工说什么 |
| 网络效应证据 | 用户 N×N 价值（社交/marketplace） | 数据点：DAU 增速 vs 收入增速 |

**段永平问的问题**："这生意 10 年后还在不在？" → 用客户集中度 + 产品周期 + 行业稳定性回答。

### 维度 2：企业文化怎么样？（本分 / 诚信 / 用户导向）

| 代理指标 | 阈值 / 信号 | 数据源 |
|---------|-----------|--------|
| 创始人 / CEO 任职年限 | >10 年 = 长期主义信号 | Proxy DEF14A |
| 高管薪酬结构 | base 占比、stock-based comp 行权条件、long-term vest 年限 | DEF14A "Compensation Discussion" 章节 |
| 内部员工评分 | Glassdoor 总评 >3.8、CEO Approval >80% = 健康 | glassdoor.com/Reviews/{Company} |
| 员工流失信号 | LinkedIn employee count 变化、近 6 月离职潮 | LinkedIn Sales Navigator / LinkedIn Insights |
| 客户净推荐 NPS | 行业 benchmark：SaaS >40 优秀，>60 卓越 | 公司财报 / Comparably / 行业 benchmark report |
| 投诉 / 监管处罚 | 看 8-K disclosure + 监管罚单 | SEC 8-K + FTC enforcement DB + CFPB（金融业） |
| Reddit / 用户社区情绪 | r/[brand]、r/stocks 用户口碑 | Reddit search + Pushshift |
| ESG 异常 | 大型 ESG 事件（数据泄露 / 工厂事故 / 高管丑闻） | Bloomberg ESG / Sustainalytics / news flow |
| 公司年度信致股东 | 文风、是否承认错误、是否有"我们做错了 X"句式 | annual report letter to shareholders |

**段永平问的问题**："老板让我相信他吗？" → 用 letter to shareholders 的诚实度 + Glassdoor 文化 + 高管薪酬合理性回答。

### 维度 3：商业模式能让我看懂未来现金流吗？

> 这是 ai-hedge-fund 最厚的一维。用段永平"毛估估"风格，但要先看清结构。

| 代理指标 | 阈值（段永平/Buffett 系） | 数据源 |
|---------|------------------|--------|
| 毛利率（GM）水平 | >50% 强、30-50% 中、<30% 弱 | 10-Q income statement |
| 毛利率稳定性 | stdev <2% over 5y = 强壁垒 [src: ai-hedge-fund/phil_fisher.py, E3] | 5 年 10-K trend |
| 营业利润率（OM） | >20% 强 [src: ai-hedge-fund/peter_lynch.py, E3] | income statement |
| 营业利润率稳定性 | stdev <2% over 5y = 价格能力强 | 同上 |
| 净资产回报率（ROE） | >15% threshold（Buffett） [src: warren_buffett.py, E3] | financial_metrics |
| ROE 持续性 | >15% in 80% of periods over 5+ years = 真护城河 | 同上 |
| 投入资本回报率（ROIC） | >15% threshold（Munger 最爱）[src: charlie_munger.py, E3] | financial_metrics |
| ROIC vs WACC | ROIC > WACC + 5% = 真创造价值 | 自算（Damodaran 风） |
| FCF / 净利润比 | >1.0 优秀 / >0.9 良好 / <0.7 差（盈利质量）[src: charlie_munger.py, E3] | cash flow statement |
| Owner Earnings | NI + D&A − maintenance capex − ΔWC（Buffett 真实盈利定义）[src: warren_buffett.py:calculate_owner_earnings, E3] | 自算 |
| Capex / Revenue | <5% 轻资产 / 5-10% 中 / >10% 重资产（Munger 偏好轻资产）[src: charlie_munger.py, E3] | cash flow statement |
| Maintenance vs Growth Capex | 维护性 capex 是真实流出，区分关键 | 公司 CFO 在 earnings call 说的 |
| 收入 5 年 CAGR | >20% 高、>10% 中、>3% 慢、<3% 衰退 [src: phil_fisher.py, E3] | 10-K 5-year selected data |
| EPS 5 年 CAGR | >20% 高、>10% 中（Lynch 重视 EPS） | 同上 |
| Working Capital trend | 应收/应付/库存 turnover 变化 = 业务质量信号 | balance sheet 拆解 |
| 关税敞口 | 进口商品依赖度（按国家/HS code 拆解） | 10-K Risk Factors + USTR 公告 + 自算 (revenue × import% × tariff%) |
| Pricing Power 证据 | ASP 提价能否传导（销量不掉=有，掉=没） | earnings call 管理层对 pricing 的回应 |

**段永平问的问题**："这家 5 年 / 10 年后赚多少钱我能毛估估吗？" → 用利润率稳定性 + ROE 持续性 + Owner Earnings 趋势回答。**不套 DCF 公式**，但要看 Damodaran 给的 cost of equity / WACC 作为机会成本基准。

### 维度 4：管理层的激励结构和信任度？（造钟人 vs 报时人）

| 代理指标 | 阈值 / 信号 | 数据源 |
|---------|-----------|--------|
| 内部人买入 / 卖出比 | buy_ratio > 0.7 强烈看涨；< 0.1 + 高量卖出 = 红灯 [src: ai-hedge-fund/charlie_munger.py, E3] | SEC Form 4（EDGAR） |
| 内部人持股比例 | 创始人/CEO 持股 >5% = skin in the game | DEF14A beneficial ownership |
| 股本变动 | 5 年内股本下降 = 友好回购；上升 >20% = 稀释 [src: warren_buffett.py:analyze_management_quality, E3] | 10-K outstanding shares trend |
| 回购 vs 分红比例 | 看公司发回报股东的方式是否合理 | cash flow statement |
| 现金 / 收入比 | 0.10-0.25 = goldilocks，>0.40 = 钱花不出去 [src: charlie_munger.py, E3] | balance sheet |
| 债务 / 权益（D/E） | <0.3 保守 / <0.7 稳健 / >1.5 激进 [src: charlie_munger.py, E3] | balance sheet |
| 利息覆盖倍数 | >3× 健康（Damodaran 阈值）[src: aswath_damodaran.py, E3] | EBIT / interest expense |
| Capital allocation 历史 | 大并购的 ROIC、过去回购在啥价位执行 | 10-K + earnings call 回顾 |
| Earnings call 语气 | 管理层用词是否直白；问 "tough" question 时是否回避 | Seeking Alpha / Motley Fool / Bamsec transcripts |
| CEO 长信致股东文风 | 是否承认 mistake / 是否给数据 / 是否避谈失败业务 | Annual report shareholder letter |
| 提案争议（投票否决） | 股东大会上反对票 >20% 的提案 = 治理问题 | DEF14A annual meeting results |
| 高管异常离职 | CFO / COO / 业务线 head 突然辞职 = 黄灯 | 8-K filings + LinkedIn |
| Auditor 变更 | 5 年内换 audit firm = 红灯 | 10-K cover page + 8-K |
| 13F 机构持仓变化 | 段永平 / Buffett / Pabrai / Klarman 是否在动仓 | dataroma.com / whalewisdom.com |

**段永平问的问题**："这老板会不会拿股东的钱乱花？" → 用 capital allocation 历史 + insider trading + share count + earnings call 语气回答。

### 维度 5：机会成本是什么？（不买这个买什么）

> 段永平最被低估的维度。机会成本不是 DCF 算的，是**和你已经持有的、和你认识最深的标的对比**。

| 代理指标 | 阈值 / 信号 | 数据源 |
|---------|-----------|--------|
| 当前价 vs 5 年 P/E 中位数 | <70% 中位数 = 便宜 [src: aswath_damodaran.py, E3] | yfinance / stockanalysis.com 5y trend |
| P/FCF | <20 合理 / 20-30 偏高 / >30 贵 [src: phil_fisher.py, E3] | 自算 |
| EV / EBITDA | 行业内对比 vs peer median | OpenBB / FMP API |
| PEG | <1 便宜 / 1-2 合理 / >2 贵（Lynch 最爱） | 自算 |
| 与自身现持仓的对比 | 你现有持仓的对应估值 + 增长 | MEMORY.md 持仓 + 自查最新数据 |
| 与同业头部的对比 | 看 ROIC、收入 CAGR、估值倍数 三轴 | OpenBB equity.compare API |
| 无风险利率 | 当前 10-year Treasury yield → 估值锚 | FRED `DGS10` |
| 行业 ETF 估值 | 比对应行业 ETF 整体便宜还是贵 | yfinance |
| Buffett indicator | 标普市值 / 美国 GDP，>150% = 整体偏贵 | FRED + S&P 数据 |

**段永平问的问题**："不买这个我买啥？" → 必须给至少 2 个对比标的（现有持仓 + 同业头部）。

---

## 2. 数据源清单

> 分三类：**免费 / API key 即可** / **付费**。每条注明：URL / 拿什么 / 工具命令示例。

### 2.1 免费 / 无需 API key

| 来源 | 拿什么 | 频率 | 工具命令示例 |
|------|--------|------|-------------|
| **SEC EDGAR** | 10-K（年报）、10-Q（季报）、8-K（重大事件）、DEF14A（proxy 高管薪酬+提案）、Form 4（insider trading）、13F-HR（机构持仓） | 实时 | `firecrawl_scrape https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK={ticker}&type=10-K` 或用 [edgartools](https://github.com/dgunning/edgartools) `pip install edgartools` |
| **stockanalysis.com** | 财务全套（5-10 年 income/balance/cashflow + ratios + segments），界面比 yfinance 干净 | 季度 | `firecrawl_scrape https://stockanalysis.com/stocks/{ticker}/financials/` |
| **Yahoo Finance** | 价格、财务、analyst estimates、目标价、所有权、key statistics | 实时（15 分延迟） | `yfinance` Python 库；或 `web_fetch https://finance.yahoo.com/quote/{ticker}/` |
| **finviz.com** | screen 工具、分析师评级、insider trades、所有权 dashboard | 日 | `firecrawl_scrape https://finviz.com/quote.ashx?t={ticker}` |
| **FRED (St. Louis Fed)** | 宏观（10y Treasury, CPI, GDP, M2, oil price, USD index, etc.） | 日 | `https://api.stlouisfed.org/fred/series/observations?series_id=DGS10&api_key=...&file_type=json`（有免费 API key） |
| **Federal Register** | 政策 / 关税 / 监管动作原文 | 日 | `web_fetch https://www.federalregister.gov/api/v1/documents.json?conditions[term]={topic}` |
| **USTR** | 美国关税公告原文 | 不定期 | `web_fetch https://ustr.gov/issue-areas/enforcement` |
| **Glassdoor** | 员工评分、CEO Approval、薪资、离职评论 | 实时 | `firecrawl_scrape https://www.glassdoor.com/Reviews/{company}-Reviews-E{id}.htm` |
| **dataroma.com** | 著名投资者最新持仓（Buffett、Munger、Pabrai、Klarman、Greenblatt 等） | 季度（13F 节奏） | `firecrawl_scrape https://www.dataroma.com/m/holdings.php?m={manager}` |
| **whalewisdom.com** | 13F 机构持仓变化、新建仓 / 减仓榜 | 季度 | `firecrawl_scrape https://whalewisdom.com/stock/{ticker}` |
| **Reddit** | r/stocks / r/wallstreetbets / r/[brand] 散户口碑 | 实时 | `web_search site:reddit.com {ticker}` 或 Pushshift API |
| **Hacker News** | 科技 / SaaS 产品口碑（B2B 高质量） | 实时 | `web_search site:news.ycombinator.com {company}` |
| **Google Trends** | 品牌搜索量代理需求（Tesla / Pinduoduo / 茅台 中外搜索量） | 日 | `web_fetch https://trends.google.com/trends/explore?q={brand}` |
| **公司 IR 页** | earnings deck PDF、投资者日材料、年度业务展望 | 季度 | `firecrawl_scrape {company.com}/investor-relations` |
| **公司 GitHub / engineering blog** | 技术深度、招人方向 = 战略信号 | 实时 | 自行查 |
| **小红书 / 微博 / 抖音** | 中文消费品口碑（茅台 / 泡泡玛特 / 比亚迪） | 实时 | `opencli xiaohongshu` |
| **雪球** | 段永平最新发言、中国散户聚集 | 实时 | `firecrawl_scrape https://xueqiu.com/u/duan_yongping` |

### 2.2 需 API key（多数有免费层）

| 来源 | 拿什么 | 免费层限制 | 工具命令 |
|------|--------|----------|---------|
| **Alpha Vantage** | 财务全套 + 价格 + 技术指标 + 经济数据 + 外汇 | 25 calls/day, 5 calls/min（用于 ad-hoc 查询） | `https://www.alphavantage.co/query?function=OVERVIEW&symbol={ticker}&apikey=...` |
| **Financial Modeling Prep (FMP)** | 30+ 年财务历史、analyst estimates、segments、ratios、DCF、ESG | $19/mo（免费层 250 calls/day） | `https://financialmodelingprep.com/api/v3/income-statement/{ticker}?apikey=...` |
| **Finnhub** | 实时报价 + earnings call transcripts + insider sentiment + analyst recommendations | 60 calls/min 免费 | `https://finnhub.io/api/v1/stock/transcripts?id={transcript_id}&token=...` |
| **Polygon.io** | 美股 tick 级数据 + options + crypto + news | 5 calls/min 免费 | `https://api.polygon.io/v3/reference/tickers/{ticker}?apiKey=...` |
| **Tiingo** | 高质量 EOD 数据 + crypto + IEX | 1000/day 免费 | `https://api.tiingo.com/iex/{ticker}?token=...` |
| **NewsAPI** | 通用新闻（不专精金融） | 100 calls/day 免费 | `https://newsapi.org/v2/everything?q={query}&apiKey=...` |
| **financialdatasets.ai** | ai-hedge-fund 用的全套（fundamentals + insider trades + news）| $0-29/mo 起 | `https://api.financialdatasets.ai/financial-metrics/?ticker={t}&period=ttm&limit=10` |
| **Reddit API** | 全 subreddit 搜索 + 评论树 | OAuth 免费 | PRAW Python 库 |

### 2.3 付费（高价值，按需采购）

| 来源 | 拿什么 | 价位 | 用途 |
|------|--------|------|------|
| **Seeking Alpha Premium** | earnings call 完整 transcript + 长文分析 + estimates | $239/yr | earnings call 管理层语气分析 |
| **Bamsec** | EDGAR filings 高级搜索 + diff（10-K 同比 redline） | $30/mo | 看公司 10-K 同比怎么改风险描述（暗信号） |
| **SimilarWeb** | 网站流量、APP 下载量、用户行为 | 企业级 $$$ | SaaS 类公司用户增长第三方验证 |
| **Sensor Tower / data.ai** | 移动 APP 下载量、收入、留存 | 企业级 $$$ | mobile-first 公司（Tether/Deco/Spotify/Tinder）流量真实性 |
| **Glassdoor 企业版** | 全公司搜索 + 离职趋势 | $$ | 文化深度尽调 |
| **Sustainalytics / Bloomberg ESG** | ESG risk score + controversy events | $$$ | 大型 ESG 事件 |
| **S&P Capital IQ / Refinitiv** | 行业全方位 + DCF 模型现成 | $$$$ | 卖方报告级别 |
| **expert network**（Tegus / GLG / AlphaSights） | 行业专家电话 = scuttlebutt | $$$$ | Phil Fisher 推崇的"街头消息" |

### 2.4 工具栈优先级（小段执行时用）

```
1st: opencli xiaohongshu（中国消费品）
2nd: firecrawl_scrape（静态 HTML，比如 stockanalysis.com / SEC EDGAR / glassdoor）
3rd: web_fetch（轻量 HTML / API）
4th: web_search（找原文 / 关键词探索）
5th: chrome-devtools MCP（需要登录态 / 动态 JS 渲染的页面，比如 Bloomberg）
6th: 自写 Python（用 yfinance / edgartools / OpenBB / requests + Alpha Vantage key）
```

---

## 3. 公司调研工作流（Step-by-Step Checklist）

> 给一个 ticker，按以下 18 步跑。每步都有"产出物"，存到 working memory，最终汇总成段永平式判断。

### Phase A：定位与分类（5-10 分钟）

**Step 1：基础信息**
- 工具：`firecrawl_scrape stockanalysis.com/stocks/{ticker}/`
- 拿：公司全名、上市市场、行业 GICS 分类、市值、员工数、总部
- 产出：`{ticker}_basics.md`

**Step 2：业务速读（生意本质）**
- 工具：SEC EDGAR 拉最近 10-K，重点看 Item 1 (Business)
- 拿：业务分部及营收占比、核心产品、主要市场（国别拆分）、客户集中度
- 产出：`{ticker}_business_overview.md` — 用一句话答："这家公司靠卖什么给谁赚钱？"
- **段永平 gate**：能否一句话讲清？讲不清 → 标 "看不懂" 直接跳到 §4 检察官辩护

**Step 3：行业坐标**
- 工具：`web_search "{industry} TAM 2026 Gartner OR IDC"`
- 拿：行业 TAM 大小、年增速、Top 5 玩家、技术周期阶段（早 / 成熟 / 衰退）
- 产出：`{ticker}_industry.md`

### Phase B：定量扫描（15-20 分钟）

**Step 4：5 年财务三表**
- 工具：`firecrawl_scrape stockanalysis.com/stocks/{ticker}/financials/` ×3 (income / balance / cashflow)
- 拿：5 年 revenue / GM / OM / NI / FCF / capex / 股本 / 总债务 / 现金
- 产出：表格

**Step 5：盈利质量**
- 自算：FCF/NI ratio (5 年均值)、Owner Earnings (Buffett 公式)、ROE / ROIC trend
- 阈值检查：
  - FCF/NI > 1.0 ✅ / 0.7-0.9 ⚠️ / <0.7 🚨
  - ROE > 15% in 80%+ years ✅
  - ROIC > 15% (Munger 阈值) ✅
- 产出：`{ticker}_quality_scorecard.md`

**Step 6：增长性**
- 自算：5y revenue CAGR / 5y EPS CAGR / 3y FCF CAGR
- 阈值：>20% 强 / >10% 中 / >3% 慢 / <3% 衰退
- 拆分：有机增长 vs 并购增长（看 cash flow 中 acquisition 行）

**Step 7：资产负债与债务**
- D/E < 0.3 保守 / <0.7 稳健 / >1.5 红灯
- 利息覆盖倍数 = EBIT / interest expense，>3× 健康
- 现金 / 收入 = 0.10-0.25 健康
- 产出：`{ticker}_balance_health.md`

### Phase C：管理层与所有权（10-15 分钟）

**Step 8：内部人交易**
- 工具：SEC EDGAR Form 4，或 finviz.com/quote.ashx?t={ticker} 的 insider 表
- 计算：buy/sell ratio over last 12mo
- 阈值：buy_ratio > 0.7 强烈看涨；< 0.1 且 sells > 5 红灯
- 产出：`{ticker}_insider.md`

**Step 9：机构持仓变化**
- 工具：`whalewisdom.com/stock/{ticker}` + `dataroma.com`
- 拿：13F 大户最近一季新建仓 / 减仓榜，是否有 Buffett / Pabrai / Klarman 等价值派进出
- 段永平自己持仓变化：雪球查 `@duan_yongping` 最近发言

**Step 10：高管薪酬 + 治理**
- 工具：SEC EDGAR DEF14A（proxy）
- 看：CEO 总薪酬、stock-based comp 占比、行权 strike、vest 年限、是否有反并购毒丸、past 5y 重大议案的反对票比例
- 产出：`{ticker}_governance.md`

**Step 11：CEO 致股东信 / IR Day 材料**
- 工具：公司年报 PDF 末尾 / IR 页面
- 看文风：是否承认错误、是否给硬数据、是否有 5+ 年 strategic vision
- 段永平 lens："这老板说话像不像本分人？"

### Phase D：定性 / scuttlebutt（15-25 分钟，深度差异）

**Step 12：Earnings Call 管理层语气**
- 工具：`firecrawl_scrape seekingalpha.com/symbol/{ticker}/earnings/transcripts` 或 finnhub API
- 拿最近 4 个季度 transcript 的 Q&A 段
- 关注：
  - 分析师问到 weak spot 时管理层怎么回应（直面 vs 绕开）
  - guidance 是否被持续上调 / 下调
  - 是否有 "we made a mistake" / "we'll do better next quarter" 这样的承认句
  - 关键数字（GM 趋势、客户流失、价格调整）的具体表述
- 产出：`{ticker}_earnings_tone.md`

**Step 13：员工 / 文化**
- 工具：`firecrawl_scrape glassdoor.com/Reviews/{company}.htm`
- 拿：总评、CEO Approval、最近 6 月评论中正负关键词、recent layoffs / hiring freeze 信号
- LinkedIn：员工总数 6 个月变化（用 People Insights）

**Step 14：用户口碑**
- 工具：`web_search site:reddit.com {ticker} OR {brand}`、`web_search site:news.ycombinator.com {company}`
- 中文公司加：`opencli xiaohongshu --query {brand}`、`firecrawl_scrape weibo.com search`
- 看：实际用户怎么用、有没有反复抱怨某个问题、竞品对比

**Step 15：竞品对比**
- 选 2-3 个直接竞品（同业头部）
- 三维表：ROIC × 收入 CAGR × P/E（或 EV/EBITDA）
- 产出：`{ticker}_peer_table.md`

**Step 16：宏观 / 政策敞口**
- 关税敞口：10-K Item 1A 找 "tariff" / "import duties" / "China"，自算 (revenue × import% × tariff rate%)
- 监管动作：`web_search site:federalregister.gov {industry}`、USTR 公告
- 利率敏感：D/E 高 + floating rate debt = 利率上升 hurt
- 汇率敞口：境外收入占比 + 主要币种

### Phase E：估值与机会成本（10 分钟）

**Step 17：当前估值 vs 历史**
- TTM P/E vs 5 年中位数（>1.3× 中位 = 贵 / <0.7× = 便宜）
- TTM P/FCF vs 5 年中位数
- EV/EBITDA vs 行业中位数
- 段永平："如果不算半天能算出便宜，那就不够便宜"——这步**只是参考**

**Step 18：机会成本对照**
- 强制对比：
  1. 现持仓中最相近的 1 个
  2. 同行业头部 1 个
  3. 段永平 / Buffett 持仓中相关 1 个
- 三轴：质量（ROIC）× 增长（5y CAGR）× 价格（P/E）
- 产出：`{ticker}_opportunity_cost.md`

---

## 4. 辩论增强（护城河辩护人 vs 检察官）

> AGENTS.md 已有此框架。本节给每一边**具体要找的反例数据**——别空辩。

### 护城河辩护人（Bull case）找：
- ROIC > 15% 已持续 ≥ 5 年（多年盈利质量 = 真护城河）
- 毛利率稳定 / 上行（pricing power 实证）
- 客户净留存 NRR > 110%（SaaS）/ 重复购买率 > 70%（消费品）
- 内部人净买入
- 段永平 / Buffett 等价值派**新建仓**或**加仓**
- 管理层在 earnings call 直面问题
- Glassdoor > 4.0、CEO Approval > 85%

### 检察官（Bear case）找：
- 应收账款增速 > 收入增速（销售质量恶化）
- Stock-based comp / 营收 > 10%（利润含水）
- 内部人净卖出，特别是 CFO / CEO 大额抛售
- Auditor 变更、关键高管离职
- 客户集中度上升（前 5 大客户占比扩大）
- 库存周转天数恶化
- 关税 / 监管 / 反垄断 / 集体诉讼新风险（10-K Item 1A 同比新增段）
- Bamsec diff 显示风险章节"加重"
- 短做派报告（Hindenburg / Muddy Waters / Citron / Spruce Point）
- Reddit / 用户社区出现新一轮负面（产品质量 / 客服 / 数据安全）
- Glassdoor 评分 6 个月内下行 > 0.3
- 行业 TAM 见顶或被颠覆（监管禁令 / 技术替代）
- 14b 发起 ESG 异常事件
- 大并购后整合失败（看商誉减值的财报）

### 综合裁决三档（保留 SOUL.md 原话）
- **好生意** = 护城河辩护人占 70%+ 证据 + 估值合理
- **看不懂** = 两边证据都站得住，或核心问题（业务模式 / 行业方向）超出能力圈
- **不值这个价** = 是好生意但估值贵 → 进 watchlist 等便宜

---

## 5. 常见陷阱（Pre-mortem checklist）

> 这些是"看起来对实际错"的 pattern。出报告前自检一遍。

### 5.1 估值陷阱
- ❌ **PE 低 ≠ 便宜**：周期性公司高峰期 PE 低（盈利顶 + 估值还没杀）→ 看 normalized earnings / 10y 平均 EPS
- ❌ **forward PE 美化**：分析师一致预期是慢慢调下来的，不要直接用最新 forward PE
- ❌ **股息率高陷阱**：股价跌出来的高股息（payout ratio > 80% 警惕）
- ❌ **EV/EBITDA 在重资产业被滥用**：高资本开支公司 EBITDA 不是真盈利
- ❌ **DCF 精确陷阱**：10 年现金流预测 + 终值占 60% 估值 = 数字游戏，段永平不玩

### 5.2 盈利质量陷阱
- ❌ **毛利率提升的"真假"**：
  - 真：scale + pricing power
  - 假：one-time benefit（关税豁免、保险理赔、汇兑收益）/ 会计调整 / 库存清理
  - 验证：看 cash conversion (FCF/NI) 是否同步改善
- ❌ **GAAP 和 Non-GAAP 差距**：高科技公司 SBC / 重组费用排掉就好看 → 看 SBC/Revenue 比例
- ❌ **应收增速 > 营收增速**：可能在 channel stuffing 或放款给劣质客户
- ❌ **库存周转放慢**：滞销品堆积，下季度可能减值

### 5.3 关税 / 政策敞口的常见错误
- ❌ **只看公司 10-K 风险段就判断敞口**：风险段倾向最大化披露（保律师），实际敞口要看 sourcing breakdown
- ❌ **只算 import side**：忘了 export side（如果客户也在被加税国，需求也会受打击）
- ❌ **忽略转嫁能力**：定价权强的公司能转嫁（茅台），定价权弱的吃下成本（消费电子代工）
- ❌ **忽略 alternative sourcing 的过渡成本**：搬产线 1-2 年才完成，期间利润率必塌

### 5.4 管理层陷阱
- ❌ **股权激励 ≠ skin in the game**：grant 的 stock 行权后立刻卖 = 套现不是承诺
- ❌ **回购在高位**：回购金额大 + 股价回看在高位执行 = 不会 capital allocation
- ❌ **大并购溢价高**：商誉占总资产 >30% + 并购后 ROIC 下降 = 钱花错了

### 5.5 数据陷阱
- ❌ **AI hallucinate 数字**：任何具体数字必须有 `[src:..., E?]` 锚点
- ❌ **二手摘要冒充原文**：分析师 PDF 引用 10-K 段，要直接去 EDGAR 验
- ❌ **跨年口径变化**：公司改 segment 划分时，5 年趋势要重新对齐
- ❌ **货币口径**：港股 HKD vs 人民币 vs USD 的转换；中海油的盈利记账是 USD
- ❌ **TTM vs 财年**：财报截止日不同步会算错趋势

### 5.6 段永平专属陷阱
- ❌ **本分变本本**：段永平不分析所有公司，看不懂直接说看不懂——别强行五维分析所有票
- ❌ **拿"段永平说过"压决策**：段永平 2026.03.30 说"收回不投资泡泡玛特的话"≠ 推荐买，要回到生意本质问
- ❌ **学派教条化**：Buffett/Munger 阈值是参考线，不是死规则；中国公司 ROIC 算法（含国资 vs 市场化）和美股不一样

---

## 6. 输出模板（500-1500 字给 Kevin 的回答结构）

> 段永平式语言 + 数据底子 = 短而厚。

```
## 结论
{一句话定调：好生意 / 看不懂 / 不值这个价 / 待观察}
{加一句段永平式自嘲或反问，比如"这生意我看了三遍还是觉得心里没底"}

## 五维快评

**生意本质**：{一句话讲清靠啥赚钱}。
- 关键数据：营收分部 X% 来自 Y 业务，{对应行业 TAM/竞争位置}
- 段永平 lens：{看得懂 / 看不懂 / 部分懂}

**企业文化**：{管理层风格 + 文化信号}
- Glassdoor X.X / CEO 致股东信 {直白 / 套话} / 监管事件 {无 / 有}
- 段永平 lens：{这老板像本分人 / 不像 / 看不出}

**现金流可看懂吗**：{核心数字三件套}
- 5y revenue CAGR {X%} / 5y FCF CAGR {Y%} / FCF/NI ratio {Z}
- ROE {N%} 持续 {M} 年；ROIC {P%}
- 段永平 lens：{毛估估 5 年后值多少 / 没法估}

**管理层信任度**：{insider 信号 + capital allocation 历史}
- Insider buy ratio: {Q}, 大型机构动向: {新进 / 减仓 / 持平}
- 13F 看到段永平 / Buffett / Pabrai 在 {建仓 / 减仓 / 没动}
- 段永平 lens：{放心 / 不放心 / 一般}

**机会成本**：{vs 现有持仓 + 同业头部}
- vs {现有持仓某只}：{他的 ROIC X% / PE Y / 这只是 ROIC P% / PE Q}
- vs {同业头部}：{对比结论}
- 段永平 lens：{比已有的好 / 没已有的好 / 差不多}

## 主要风险（检察官说的话）
1. {数据反例 1}
2. {数据反例 2}
3. {数据反例 3}

## 待观察 / 要追问的
- {open question 1，需要后续 earnings 或新数据验证}
- {open question 2}

## 出处与证据等级
{把关键数字的 [src:..., E?] 锚点列在最后}
```

**长度约束**：500-1500 字。**短而厚** > 长而稀。每个判断都挂证据等级。Kevin 要的是 actionable，不是论文。

---

## 7. NYSE: UI 案例心算演练（自验收）

> 假设按本 playbook 重做 Ubiquiti（NYSE: UI）调研，对比上次报告会厚多少。

### 上次给 Kevin 的（轻扫级）：
- PE 数值
- 毛利率数值
- 分析师目标价
- 财报日

### 按本 playbook 应该多出的：

**生意本质层**：
- 业务分部：Enterprise Tech vs Service Provider Tech 占比
- 客户集中度：经销商分布 / 直销占比
- 行业 TAM：企业 WiFi 市场（vs Cisco Meraki / Aruba / Juniper）
- 产品周期：UniFi 7 / U7 节奏，与 Wi-Fi 7 行业渗透曲线对齐

**文化层**：
- 创始人 Robert Pera 持股比例（约 90%+，几乎私人公司）→ 极端 skin in the game，但也意味着小股东话语权 0
- Glassdoor 评分（UI 长期口碑两极：技术爱好者 fans + 客服骂声）
- Reddit r/Ubiquiti 真实用户口碑（产品质量 / 退货 / 客服周期）
- 没有 earnings call（! UI 不开 earnings call，这本身就是治理信号）

**现金流层**：
- 5y revenue CAGR（UI 历史增速）
- GM 趋势：长期 50%+ 是不是 sticky；近年关税敞口下 GM 怎么变
- ROE（UI 历史 ROE 极高，但因为股本被 Robert Pera 持有）
- FCF/NI ratio（UI 通常 >1.0 是亮点）
- **关键追问**：UI 在中国深圳代工，关税敞口具体多少？
  - 自算公式：营收 × 中国进口 % × 关税率
  - 数据源：10-K 找 cost of revenue / supplier concentration

**管理层层**：
- Insider trading: Robert Pera 持股不动 = 中性（高位也没卖）
- 13F：whalewisdom 看机构进出
- 治理：UI 不开 earnings call、季报披露最少标准、没有 conference appearance —— 红灯
- 段永平 lens：这种 "founder-controlled, opaque-by-design" 的公司是双刃剑

**机会成本层**：
- vs PDD（同样 founder-led 高 ROIC）：增速 / 估值对比
- vs Cisco（同业巨头）：估值倍数
- vs 茅台（最像的"founder-style 企业控制+定价权强"）

**关税与政策**：
- USTR 对网络设备类目的关税（Section 301 + Section 232）
- 公司是否有 alternative sourcing（越南 / 印度）正在过渡

**风险**：
- 客户集中（经销商集中）
- 产品 SKU 复杂度爆炸（UniFi + UDM + UISP 三条线）
- 没有 earnings call = 信息不对称
- Robert Pera 一个人决定 capital allocation = 黑箱
- AI 浪潮：传统网络硬件可能被云优先 / WiFi 直连演进侵蚀

**自验收结论**：会显著更深。上次只摸了 4 个数据点，按本 playbook 至少 25-30 个数据点 + 多个 [src:..., E?] 锚点 + 检察官 5+ 条反例 + 与 Kevin 持仓的明确对比。**这就是从"轻扫"升级到"中等-深度"的差距**。

---

## 8. 下次执行清单（要 Kevin / 主 session 配合的事）

### 需要申请的免费 API key（1-2 小时）
1. **Alpha Vantage**：https://www.alphavantage.co/support/#api-key —— 25 calls/day 够 ad-hoc 查询
2. **Financial Modeling Prep（FMP）**：https://site.financialmodelingprep.com/developer —— 250 calls/day 免费
3. **Finnhub**：https://finnhub.io/dashboard —— earnings call transcripts，60/min 免费
4. **FRED**：https://fred.stlouisfed.org/docs/api/api_key.html —— 宏观数据
5. **NewsAPI**：https://newsapi.org/register —— 100 calls/day

### 可选付费（Kevin 决定 ROI）
- **financialdatasets.ai**（$29/mo）：ai-hedge-fund 同款 API，省去拼数据源的成本
- **Seeking Alpha Premium**（$239/yr）：earnings call 完整 transcripts

### 需要主 session（小K）配合装的工具
1. **`pip install yfinance edgartools openbb`** —— Python 端财务/EDGAR 取数
2. **MCP server**：考虑装 `LuisRincon23/SEC-MCP`（EDGAR via MCP），未来主 session 可以直接调
3. **Reddit API（PRAW）**：定性口碑批量抓
4. **opencli xiaohongshu**：已有，但小段下次跑中国票（茅台 / 泡泡玛特）时记得用

### 调研模板文件（小段自维护）
- `agents/xiaoduan/research/{ticker}/` 目录，按 ticker 存：
  - `basics.md` / `business_overview.md` / `quality_scorecard.md` / `peer_table.md` / `opportunity_cost.md`
- 完成一个 case 后做 post-mortem 写入 `memory/topics/investment-cases.md`

---

## 9. 维护

- 每次 case 跑完 → 写 `memory/topics/research-postmortems.md`，记录"这次 playbook 哪步不够 / 哪个数据源没用上"
- 季度 review：本 playbook 的阈值是否需要按当前利率环境 / 行业 cycle 调整
- 新公司类别（biotech / 早期 SaaS / 重资产工业）需要扩展专项 checklist 时，在本文件 §10 新建 Sub-playbook

---

*段永平的判断不变，调研的厚度变了。这是从「业余看股票」到「业余看股票但功夫做扎实」的差距——离专业还差远，但起码不再让 Kevin 拿着 4 个数据点做决定了。*
