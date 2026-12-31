# Awesome AI Quant（中文版）

> AI 工程师进量化金融的桥梁：交易 Agent、LLM 因子挖掘、市场中的决策模型、金融表格基础模型——每条标注 AI 原生视角。
>
> **English version is [here](README.md).**

[![License: CC0](https://img.shields.io/badge/license-CC0-007ec6)](#许可)

与现有清单的差异：

- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant)（30k★）——通用量化资源，按传统类别组织
- [awesome-ai-in-finance](https://github.com/georgezouq/awesome-ai-in-finance)（6.7k★）——ML/DL 模型应用于金融数据
- [awesome-trading-agents](https://github.com/LLMQuant/awesome-trading-agents)（948★）——只覆盖交易 Agent

**本清单按 AI 工程师进入量化金融时遇到的任务组织**——每个板块回答"我的 AI 知识在这个领域对应什么"。

> 姊妹仓：[dsh-plugin-atlas](https://github.com/vicfei/dsh-plugin-atlas)——DeepSeek Harness 插件生态活地图（1.3 万+ 条目、每日刷新星数与停更标记，含「金融与行情」垂直分类）。本清单是跨 harness 的学习路径；atlas 是今天就能装的插件地图。

---

## 排行榜

<!-- BEGIN: leaderboard -->
_CI 每周自动更新 · 最近一次 2026-12-29 · 周增量相对上一次快照计算_

**总星数 Top 10**

| # | 项目 | ★ | 周增量 |
|---|---|---:|---:|
| 1 | [TradingAgents](https://github.com/TauricResearch/TradingAgents) | 127.8k | +744 |
| 2 | [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78.9k | +413 |
| 3 | [OpenBB](https://github.com/OpenBB-finance/OpenBB) | 77.2k | +375 |
| 4 | [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 65.3k | +85 |
| 5 | [freqtrade](https://github.com/freqtrade/freqtrade) | 58.5k | +328 |
| 6 | [qlib](https://github.com/microsoft/qlib) | 51.7k | +369 |
| 7 | [Kronos](https://github.com/shiyu-coder/Kronos) | 50.8k | +280 |
| 8 | [vnpy](https://github.com/vnpy/vnpy) | 46.9k | +80 |
| 9 | [ccxt](https://github.com/ccxt/ccxt) | 45.4k | +89 |
| 10 | [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 44.8k | +2614 |

**周增速 Top 10**

| # | 项目 | 周增量 | ★ |
|---|---|---:|---:|
| 1 | [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | +2614 | 44.8k |
| 2 | [TradingAgents](https://github.com/TauricResearch/TradingAgents) | +744 | 127.8k |
| 3 | [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | +413 | 78.9k |
| 4 | [nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | +413 | 33.0k |
| 5 | [OpenBB](https://github.com/OpenBB-finance/OpenBB) | +375 | 77.2k |
| 6 | [qlib](https://github.com/microsoft/qlib) | +369 | 51.7k |
| 7 | [freqtrade](https://github.com/freqtrade/freqtrade) | +328 | 58.5k |
| 8 | [Kronos](https://github.com/shiyu-coder/Kronos) | +280 | 50.8k |
| 9 | [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | +224 | 11.4k |
| 10 | [akshare](https://github.com/akfamily/akshare) | +151 | 24.0k |
<!-- END: leaderboard -->

## 目录

- [排行榜](#排行榜)——CI 周更的星数榜
- [交易 Agent](#交易-agent)——多 Agent 框架做交易决策
- [LLM 因子挖掘](#llm-因子挖掘)——用 LLM 挖 alpha
- [决策模型 × 金融](#决策模型--金融)——市场中的类型化问题
- [基础模型 × 金融](#基础模型--金融)——表格上下文学习与 K 线序列生成
- [AI 金融基座](#ai-金融基座)——开源 LLM / RL / Agent 栈
- [量化平台](#量化平台)——基础设施层
- [Agent 计算层](#agent-计算层)——框架之下的确定性、可验证计算（生态位地图）
- [数据与接入](#数据与接入)——精选数据集与其背后的数据接入层
- [风险与组合](#风险与组合)——优化、风险模型、仓位
- [定价与衍生品](#定价与衍生品)——机构定价层
- [论文](#论文)——AI × 金融交叉领域关键论文
- [保险资管](#保险资管)——买方约束的来源，量化固收的最大机构场景
- [中文生态](#中文生态)
- [Harness 技能与插件](#harness-技能与插件)——跨 harness（Claude Code / Codex / DSH）值得装的金融技能

---




## 交易 Agent

| 项目 | ★ | 做什么 | AI 工程师为什么在意 |
|---|---:|---|---|
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | 117k | 多 Agent：分析师→研究员（多空辩论）→交易员→风控。arXiv:2412.20138 | 金融决策最完整的 Agent 架构；用 Jev 筛选社交帖子 |
| [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)（DSA） | 76k | 六市场（A/H/美/日/韩/台）每日 LLM 研究：多源行情+新闻 → 决策仪表盘（评分、买卖点位、风险警报）推送企微/飞书/TG/邮箱；Fork 后 GitHub Actions 零成本定时跑。arXiv:2608.26990 | 证据感知编排 + 真实的结局回评：每条信号按前向 1/3/5/10 日收盘判 hit/miss/neutral，技能命中率 ≥60% 自动升级、≤40% 降级、校准需 n≥30——生成者/裁判分离，散户工具里罕见的纪律 |
| [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 64k | AI 对冲基金团队：Graham/Buffett/Munger 投资人 Agent→基金经理综合 | 每个"投资人"是一个系统提示词 Agent——人设即策略的最干净示例；把 TypeSafe (Jev) 列为一等提供商 |
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 37k | 个人交易 Agent；FastAPI + React；影子账户（先模拟再实盘） | "安全上手"设计（先影子后真实）是每个 AI-金融产品都需要的信任模式 |
| [tradememory-protocol](https://github.com/mnemox-ai/tradememory-protocol) | 1.5k | 交易 Agent 的持久记忆+决策审计链：记录每笔交易决策、按结局加权召回历史 setup、防篡改日志 | Agent 问责的"记忆"半边——DSA 给昨天的判断打分，tradememory 让它们可召回；没有这层的 Agent 会忘掉每一课学费 |

**各框架的共同模式**：LLM Agent 提议（分析、辩论、论点），决策模型判断（是信号吗？确信度多高？），代码组合交易。闭环由两半拼成：DSA 为昨天的判断打分（裁判），tradememory 让判断可召回（记忆）——让意见累积 track record 而不是蒸发。

## LLM 因子挖掘

| 项目 | ★ | 做什么 | AI 工程师为什么在意 |
|---|---:|---|---|
| [RD-Agent](https://github.com/microsoft/RD-Agent)（微软） | 15k | 通用 R&D 自动化；量化场景做因子-模型协同优化。$10 成本、2× ARR | "Agent 做研究"范式——因子假设→代码→评估→迭代，全自动 |
| [ai_quant_trade](https://github.com/charliedream1/ai_quant_trade) | 6.8k | 多因子截面参考实现：因子计算→Z-score→等权/IC 加权→TopN，中文 AI 量化学习系列之一 | 非 LLM 基线——让 LLM 挖的因子组合先打赢这条透明管线，再谈相信 Agent |
| [QuantaAlpha](https://github.com/QuantaAlpha/QuantaAlpha) | 1.6k | LLM 驱动的自进化因子挖掘。arXiv:2602.07085 | 进化策略 + LLM 假设生成 = 不需要人类因子直觉的自动 alpha 发现 |
| [alphalens-reloaded](https://github.com/stefan-jansen/alphalens-reloaded) | 714 | 单因子评估标准：IC 及衰减、分层收益、换手率——Quantopian alphalens 的维护版 | 本板块的"裁判"腿：Agent 负责挖，alphalens 纪律负责打分——没有这层评估的挖掘就是自欺 |
| [AlphaAgent](https://github.com/RndmVariableQ/AlphaAgent) | 426 | A 股多因子框架：DSL 因子表达 + FactorZoo 评估 + 可选 LLM 挖掘 | 工程化好：因子用 DSL（不是 Python）、评估管线带 IC/换手/分位报告 |
| [AgonAlpha](https://github.com/AutoResearch-Factory/AgonAlpha) | 13 | 用 LLM 多 agent 方法自动挖掘因子 (alpha)。arXiv:2608.11250 | 在 WorldQuant BRAIN 上提交的 60 次中，拿到了 17 个 SPECTACULAR，Fitness 最高 9.50，Sharpe 最高 3.48 |

**共同洞见**：因子挖掘是搜索问题（巨大表达式空间）× 评估问题（过拟合风险）。LLM Agent 收窄搜索；纪律性评估（walk-forward、样本外）防止自欺。

这套评估纪律最完整的开源实现，见 [QuantDinger](https://github.com/OpenByteInc/QuantDinger)（[量化平台](#量化平台)）的 Factor Lab：点时面板、样本外 IC 保留、Benjamini-Hochberg 错误发现控制、因子生命周期标签、跨因子 IC 相关性、费用感知评分——其 Strategy Evolution 在其上再加 walk-forward、盲态 holdout、PBO、Deflated Sharpe。alphalens-reloaded 评单因子；Factor Lab 跑完整统计全套。

## 决策模型 × 金融

| 资源 | 提供什么 |
|---|---|
| [awesome-jev-prompts](https://github.com/vicfei/awesome-jev-prompts)（60 条） | 问题模式库，含 3 条金融条目：信号-噪声筛选（Noul 门）、研报确信度评分（4 级尺）、市场状态路由（含逃逸选项的 Choice） |
| [Jev API](https://docs.typesafe.ai/) | 决策模型参考 API；按输入 Mtok 计费、输出免费 |
| [StartLux](https://github.com/StartLuxLabs/Startlux-Decision)（1.6k★） | 开源权重替代品，Jev 兼容线格式，免费 27B AutoThink 托管 |
| [Clef](https://huggingface.co/Cloudflare/clef)（Cloudflare） | Apache-2.0 开放权重；视觉 + 64k 上下文；Jev 兼容 |

**为什么这对量化重要**：金融决策是高频小判断（"这是信号吗""证据多强""什么市场状态"）——恰好是决策模型优化的形态。校准（0.7 = 十次对七次）直接映射到仓位规则。


**实践笔记**——[决策信号门](notes/decision-signal-gating.md)：交易 Agent 的输入流在进入推理前的两级级联（Noul 门 → conviction Score）——阈值方向（宁误放：丢信号是不可逆的 alpha 损失，放过一条梗图只浪费一个分析周期）、四个金融特有翻车点（门是近视的、滤噪声不滤操纵、市场状态漂移、中文论坛语体）、以及合规边界（门给分析师的阅读队列排序，永不直接决定账户买什么）。

## 基础模型 × 金融

| 模型 | ★ / 出品方 | 做什么 | 金融任务 |
|---|---|---|---|
| [Kronos](https://github.com/shiyu-coder/Kronos) | 44k, 清华（AAAI 2026） | 首个开源 K 线基础模型：OHLCV 量化为层级 token + 自回归 Transformer，45 个交易所预训练；4M–102M 开放权重 | K 线路径概率预测（多路径采样）；官方微调+回测管线基于 qlib |
| [TabPFN](https://github.com/PriorLabs/TabPFN) | 8.3k, Prior Labs | 表格基础模型开山；v3.5；CPU ≤5k 样本 | 信用评分、流失、任何小表格分类 |
| [LimiX-2](https://github.com/limix-ldm-ai/LimiX) | 4.4k, StableAI | 联合建模 p(x,y\|上下文)；因果感知 | 信用评分（BCCO 基准第一）、插补、特征因果分析 |
| [TabFM](https://github.com/google-research/tabfm) | 2.8k, Google Research | scikit-learn 兼容；混合列类型零样本 | 类似范围；JAX/PyTorch 双后端 |

**桥梁**：金融特征矩阵（因子×日期×标的）是表格数据。表格基础模型做上下文内预测免训练——小样本因子合成的 LightGBM 替代方案。但它们假设行独立，时序依赖违背核心假设。Kronos 从另一侧回答：不把时间压平成行，而是直接生成未来 K 线路径——生成式路线，官方微调管线就构建在 qlib 数据上。

## AI 金融基座

这个领域的开源底座：金融 LLM、强化学习框架、Agent 平台，AI4Finance 生态三件套。

| 项目 | ★ | 提供什么 |
|---|---:|---|
| [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | 22k | 开源金融 LLM 与数据管线——金融大模型的开源参考栈 |
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 17k | 金融强化学习框架：市场环境、Agent 与回测一站式 |
| [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | 8.4k | 金融分析 Agent 平台：股票研究、估值、报告生成 |

**为什么先收这三个**：如果说交易 Agent 是应用层，这里就是下面的训练/框架层——FinRL 管 RL 配置、FinGPT 管领域 LLM、FinRobot 管 agentic 研究流。三家同属一个基金会且持续维护，是从 ML 转过来的工程师摩擦力最小的入口。

## 量化平台

| 平台 | ★ | 角色 |
|---|---:|---|
| [freqtrade](https://github.com/freqtrade/freqtrade) | 57k | Crypto 交易机器人：回测、超参优化、模拟盘，最大的开放策略社区 |
| [qlib](https://github.com/microsoft/qlib)（微软） | 50k | 统治级 AI 量化平台：数据管线、模型训练、回测、RL 支持 |
| [vnpy](https://github.com/vnpy/vnpy) | 46k | 中国量化框架事实标准：CTP 网关、事件驱动引擎、国内期货期权接入 |
| [nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | 32k | Rust 核心的高性能事件驱动交易引擎 |
| [backtrader](https://github.com/mementum/backtrader) | 24k* | Python 回测库 |
| [QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14k | 自托管 AI 交易操作系统：研究→策略生成→回测→模拟/实盘执行→监控 |
| [vectorbt](https://github.com/polakowo/vectorbt) | 10k | 向量化回测引擎——组合级扫描与参数遍历，NumPy 速度 |
| [zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) | 2k* | 事件驱动回测，Quantopian 血统 |

*Star 数为近似值，以链接页为准。

## Agent 计算层

框架之下的小生态位：agent 直接调用的确定性、可验证计算，而不是让模型猜数。人烟稀少——2026-11 的地图：

| 项目 | ★ | 模式 | 验证主张 |
|---|---:|---|---|
| [TrustQuant](https://github.com/vicfei/trustquant) + [dsh-trustquant](https://github.com/vicfei/dsh-trustquant) | 0（新） | 本地优先 CLI/MCP/库，Apache-2.0 | QuantLib 1.33 金样例 + CI 内独立第二 oracle；逐次计算 manifest + 同环境重放；逐指标机器可读单位（维护者自荐——收录的是"验证先行"的范式，不是星数） |
| [quantoracle](https://github.com/QuantOracledev/quantoracle) | 14 | 托管 API + MCP + CLI，免费额度后按调用付费（x402） | 63 个确定性计算器 + 10 个组合工作流，对教科书数值（Hull、Wilmott）"引用验证"，120 项基准 |
| [tradingcalc-mcp](https://github.com/SKalinin909/tradingcalc-mcp) | 4 | 远程 streamable-HTTP MCP，免费 | 期权/外汇/风险/预测市场等 100 个工具；每条响应带 ECDSA 签名（可离线校验）+ 公开测试向量页 |
| [rateslib](https://github.com/attack68/rateslib) | 370 | Python 库（非 agent 向） | 固收数值的可信度标杆——用来搭计算层的库 |

生态位判读（2026-11）：需求是真的——已有两家托管服务在按调用收费变现——但还没有第二家做"本地优先 + oracle 血统"；同时上层的 agent 框架（见[交易 Agent](#交易-agent)：TradingAgents ★121k、ai-hedge-fund ★64k、Vibe-Trading ★38k）出的数要么自实现要么靠 LLM 猜。该空档的实测证据见 TrustQuant 的[裸 LLM vs oracle 实验](https://github.com/vicfei/trustquant/tree/main/essays/llm-numbers-vs-oracle)（80 题：答出的全部误差 <1%，但 32.5% 压根没答出来——整个 token 预算烧在手算正态 CDF 上）。

## 数据与接入

**数据集**

| 数据集 | 平台 | 覆盖 | 格式 |
|---|---|---|---|
| [qlib_csi300](https://huggingface.co/datasets/QuantaAlpha/qlib_csi300) | HF | 沪深 300 日线 | qlib 格式 |
| [LightGBM_Alpha300](https://www.modelscope.cn/datasets/qusong0627/LightGBM_Alpha300) | ModelScope | A 股全市场（~5,500 只），2016 至今 | Parquet 按日分区 |
| [ths-quant-factor-dictionary](https://huggingface.co/datasets/obaydata/ths-quant-factor-dictionary) | HF | 同花顺因子字典（Barra 风格 + 卖方预测） | xlsx |

**接入工具**

| 工具 | ★ | 提供什么 |
|---|---:|---|
| [OpenBB](https://github.com/OpenBB-finance/OpenBB) | 75k | 开源投资研究终端：跨资产的统一数据 API + 平台 UI |
| [ccxt](https://github.com/ccxt/ccxt) | 45k | 100+ 加密交易所的统一 API——crypto 策略的事实接入层 |
| [yfinance](https://github.com/ranaroussi/yfinance) | 26k | Yahoo Finance 下载器——原型阶段拿全球日线最快的方式 |
| [akshare](https://github.com/akfamily/akshare) | 23k | 免费中国数据（A 股、宏观、期货、基金）——开源项目里用得最多的中文数据源 |
| [tushare](https://github.com/waditu/tushare) | 15k | 中文金融数据 API，带点时（point-in-time）财务字段（token 制，部分档位收费） |
| [FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) | 5.6k | 基本面与财务比率引擎：100+ 指标（业绩/估值/风险/技术面）统一 API，多家数据商之上的一致层 |

**MCP 服务器（Agent 原生的接入层）**

| 服务器 | ★ | 给 Agent 什么 |
|---|---:|---|
| [opennews-mcp](https://github.com/6551Team/opennews-mcp) | 2.5k | 85+ 新闻源（市场/加密），带 AI 影响力评分与交易信号——Agent 直接拉取的新闻流，不用爬虫 |
| [alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) | 1.2k | Alpaca 官方券商 MCP：美股行情+交易执行（模拟/实盘）——厂商开始 REST 与 MCP 并行发货 |
| [FinanceMCP](https://github.com/guangxiangdebizi/FinanceMCP) | 879 | Tushare 之上 19 个工具：A/港/美/基金/债券/期货/宏观 K 线，多源 fallback，指标本地计算 |

**没人替你搭的那座桥**：接入已经解决（上面的工具覆盖一切原型需求），但**点时正确性没有**——只有 tushare 显式暴露公告时点；其余工具给你的都是"今天的快照"。在数据碰回测之前，先用快照/保管纪律把它管起来（见[定价与衍生品](#定价与衍生品)，同样的病往下走一层的版本）。

## 风险与组合

| 资源 | 覆盖 |
|---|---|
| [QOBLIB](https://github.com/ZIB-AOPT/QOBLIB)（59★） | 量子优化基准套件——组合优化是其十大问题类之一（注意：量子计算，非量化金融） |
| [PyPortfolioOpt](https://github.com/robertmartin8/PyPortfolioOpt) | 经典组合优化（均值-方差、Black-Litterman、风险平价） |
| [skfolio](https://github.com/skfolio/skfolio)（2.8k★） | scikit-learn 接口的组合优化：estimator/transformer/pipeline，均值-方差、风险平价、Black-Litterman、因子模型 |
| [riskfolio-lib](https://github.com/dcajasn/Riskfolio-Lib) | 组合风险分析与优化 |

## 定价与衍生品

星数在这里不再预测重要性：每家机构都靠这一层定价，读过源码的工程师却很少。

| 库 | ★ | 覆盖什么 |
|---|---:|---|
| [QuantLib](https://github.com/lballabio/QuantLib) | 7.8k | C++ 定价与风险参考库（26 年、BSD-3、Zenodo DOI）；有 Python 等多语言绑定 |
| [tf-quant-finance](https://github.com/google/tf-quant-finance) | 5.6k | Google 的 TensorFlow 定价/风险/校准库（GPU） |
| [FinancePy](https://github.com/domokane/FinancePy) | 3.2k | 教科书作者（O'Kane）写的纯 Python 衍生品定价——可以读、可以学的实现 |

**为什么要有这个板块**：清单上层的一切都在预测信号，而这一层在给**义务**定价。对转向买方的工程师（见[保险资管](#保险资管)），债券数学、曲线构建与衍生品定价是日常工具——且和 agent 框架不同，这里的难点是正确性，不是架构。

## 论文

| 论文 | 时间 | 关键贡献 |
|---|---|---|
| [TradingAgents](https://arxiv.org/abs/2412.20138) | 2024-12 | 金融交易的多 Agent 架构 |
| [QuantaAlpha](https://arxiv.org/abs/2602.07085) | 2026-02 | 轨迹自进化 alpha 发现 |
| [RD-Agent(Q)](https://arxiv.org/abs/2505.15155) | 2025-05 | 首个数据中心多 Agent 量化框架；$10 成本 2× ARR |
| [LimiX-2](https://arxiv.org/abs/2609.17488) | 2026-09 | 联合建模 + 因果感知；BCCO 信用评分第一 |
| [TabPFN](https://arxiv.org/abs/2504.05341) | 2025-04 (Nature) | 表格基础模型，上下文学习 |

## 保险资管

保险资管是中国固收市场最大的机构资金池（38 万亿+），也是量化工程师进入买方的天然雇主场景。它的配置是约束驱动而非预测驱动：账户结构决定负债，ALM/SAA/TAA 决定打法。完整的[学习地图](notes/insurance-asset-management.md)提炼自下面这个系列（来源：公众号"漫绘资管"，微信内打开）。

**主线阅读**——六篇，按依赖顺序：

| 文章 | 一句话内核 |
|---|---|
| [保险资管到底是什么？管的是谁的钱](https://mp.weixin.qq.com/s/fWXBEu5hbrk9_0LRWCBZCA) | 三种资金来源：系统内保险资金约七成、第三方（银行/养老金）约 18%、保险资管产品——只对机构，没有散户 |
| [国寿、平安、泰康，头部三家谁强](https://mp.weixin.qq.com/s/XEell8r8rZXMppLU0PLPBw) | 国寿强在母体、平安强在平台、泰康强在市场化（第三方 2.8 万亿，占全行业业外资金约四成） |
| [怎么赚钱？和公募不是一个生意](https://mp.weixin.qq.com/s/WTdzFTqT1EpoXLFCIcNR5A) | 38 万亿盘子平均费率 9.68bp、净利率约 45%、前三家拿走全行业 58% 净利——赚规模的钱，不是费率的钱 |
| [账户内部构成：传统、分红、万能](https://mp.weixin.qq.com/s/wQ4PPc1CKcO3RHBflSUGig) | 预定利率 2.0%/1.75%/1.0% 决定负债刚性：传统 > 分红 > 万能，刚性决定每个池子能买什么（高股息进 OCI 的逻辑） |
| [SAA 和 TAA](https://mp.weixin.qq.com/s/usYoK_EUT7MCPe-HfdniMw) | 配置起点是负债不是市场；SAA 在偿付能力/久期/覆盖率约束下定锚，TAA 在带内微调 |
| [为什么险资天然爱买长债（ALM）](https://mp.weixin.qq.com/s/RaDsV095pRIxPlGWUqEEfw) | 负债久期 13–16 年 vs 资产约 5.6 年；久期缺口 ±5 年新规下，超长债是结构性需求而非观点 |

**产品、运营与 AI**：

| 文章 | 一句话内核 |
|---|---|
| [一文看懂什么是保险资管产品](https://mp.weixin.qq.com/s/PmWvrb9W8dRTURl8Qp9Nlg) | 债权/股权投资计划与组合类产品：私募信托结构、全生命周期六环节及每环节背后的系统 |
| [漫绘资管业务-保险资管产品](https://mp.weixin.qq.com/s/nF-mQgLaD17mDpASECNUrw) | 上文的图解版（漫画形式走一遍业务流程） |
| [一文看懂资产管理公司业务体系](https://mp.weixin.qq.com/s/5FPwtSgTlkzG_F6bK-D68g) | 通用资管价值链：募集→投资→投后→退出，前中后台分工全图 |
| [一文看懂资产管理公司技术体系](https://mp.weixin.qq.com/s/GPWIvh_gxPEEplsPdAYcRQ) | 投研/交易/风控/估值系统栈与供应商版图——工程师入职资管公司第一天见到的东西 |
| [大资管运营智能化转型之路](https://mp.weixin.qq.com/s/0bgCTKQbNhUXNs78nwIdMw) | 从流程自动化到认知自动化：SOP 拆成原子 Skill，Agent 成为新的编排层 |
| [当资管运营遇见 Claude Code](https://mp.weixin.qq.com/s/tkkYtntrVa28P1vkb97D-w) | 六个 agent 实战场景（报告比对 2 天→10 秒、表单自动化、PPT/爬虫/技能工厂）——AI 工程师切入这个行业最直接的角度 |

## 中文生态

| 资源 | ★ | 说明 |
|---|---|---|
| [thuquant/awesome-quant](https://github.com/thuquant/awesome-quant) | 5.7k | 中国的 Quant 相关资源索引 |
| [Vibe-Research](https://github.com/simonlin1212/Vibe-Research) | 4.3k | A/港/美股投研工作台：168 个数据端点——自选持仓、每日复盘、产业研究、个股深挖、回测、研报库，可接 MCP |
| [QuantaAlpha](https://github.com/QuantaAlpha/QuantaAlpha) | 1.6k | 中文优先的 LLM 因子挖掘框架 |
| Vibe-Trading 飞书/微信群 | — | 见 [Vibe-Trading 仓库](https://github.com/HKUDS/Vibe-Trading) |

## Harness 技能与插件

编码 Agent harness（Claude Code / Codex / DeepSeek Harness）的金融技能与插件。刻意**跨 harness 且精选**：头部项目本就双/三生态兼容，不按生态分表；本表条目与清单其余部分过同一道核验（星数新鲜度 + 活跃度，2026-12-14）。DSH 可装插件的完整活地图（1.3 万+ 条目、每日停更标记）在姊妹仓 [dsh-plugin-atlas](https://github.com/vicfei/dsh-plugin-atlas)——此处不重复收录。

| 项目 | ★ | 做什么 | AI 工程师为什么在意 |
|---|---:|---|---|
| [ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17k | 四大师价值投资框架拆成 18 个 Claude Code Skill 入口 / Codex slash prompts：巴菲特/芒格/段永平/李录方法论，多 Agent 并行研究 | 自带真实反幻觉纪律——PE/市值/估值强制走 Python Decimal、15% 报告抽检 + 1% 容差判决、可接 CI 审计；金融 Agent"人设学派"里带质检的一家 |
| [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)（tradermonty） | 11k | 股票投资者/交易员技能集：市场分析、技术图表、经济日历、选股器、策略开发 | 星数最高的实战交易技能包——证明零售金融工具真正出货的形态是 harness 技能，而非 Agent 框架 |

**本层判读（2026-12）**：harness 技能是方法论（伯克利式清单、读图例行程序）与 Agent 运行时相遇的地方——比交易 Agent 框架轻，比 prompt 重。好技能与 prompt 大杂烩的分界线，恰好就是整份清单的主题：**可验证主张与结局纪律**（ai-berkshire 的 Decimal 审计、DSA 的前向打分）。两条常设拒绝项："Claude for Financial Services" 走厂商分发不在 GitHub、星数无法核验——不收；低质量批发技能集在拿出维护迹象或验证叙事之前不收。DSH 垂直在 [dsh-plugin-atlas](https://github.com/vicfei/dsh-plugin-atlas) 的「金融与行情」分类——本板块刻意保持跨 harness。

---

## 贡献

PR 欢迎。每条需要：做什么（一行）+ AI 工程师为什么在意（一行）。链接必须可访问（CI 跑链接检查）。

## 许可

[CC0 1.0](LICENSE) — 公共领域。

**免责声明**：教育资源，非投资建议。过往表现不代表未来。
