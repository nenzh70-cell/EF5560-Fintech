---
title: "EF5560 01 Data & AI-assisted Coding"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 01 | Data & AI-assisted Coding

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/1/Lec01_Data_and_Vibe_Coding.pdf|Lecture 01]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q001

### Information Available at Decision Time

**Question type:** MCQ

**Key Concepts:** <u>Point-in-time Data</u> · <u>Financial-text AI [L12]</u> · <u>Leakage</u>

**Exam pattern:** Practice B, Section B1

A firm's annual report covers the year ending 31 December 2025. It was first published at 18:00 on 20 March 2026. A strategy fixes its weekly orders at 09:00 every Monday. An AI extractor labels the revenue observation “31 December 2025”. Which policy is appropriate? Assume 23 March is a trading Monday.

A. Use the value from 31 December because it describes that financial year.

B. Use it no earlier than the 23 March decision, after verifying the source and units.

C. Use it for any March trade because the annual report was eventually published in March.

D. Backfill earlier missing revenue using the mean of all later reports.

**My attempt:**


> [!abstract]- 知识点讲解
> Point-in-time Data要求特征在决策发生前已可获得。报告期末描述“数据属于哪一期”，首次披露时点描述“市场何时知道”；两者不是同一个日期。AI抽取还须核对单位、币种、公司和指标口径。

> [!tip]- 解题思路
> 先画时间线：会计期末→首次公开→下单截止。只在公开之后寻找第一笔合资格决策，再检查是否使用了后来重述的数据。

> [!success]- 答案与步骤
> 答案B。20 March 18:00晚于当日此前的交易决策，但早于23 March 09:00，因此最早可用于23 March的规则决策。A把期末当公开日，C允许使用未来发布内容，D用全样本信息处理缺失，都会制造泄漏。还应保存原文证据、单位和数据版本。

> [!warning]- 易错点
> 统一延后一个月也未必正确；应查真实发布时间及具体下单时钟。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q002

### A Backtest That Looks Too Clean

**Question type:** MCQ

**Key Concepts:** <u>Data Quality & Bias</u> · <u>Leakage</u>

**Exam pattern:** Practice B, Section B1

A researcher downloads today's index members, removes all firms with missing histories, and calculates returns from unadjusted prices. A stock completes a two-for-one split. Which review best addresses the main data risks?

A. More observations automatically eliminate selection bias.

B. Record the split as a 50% investment loss and retain only surviving firms.

C. Keep only the longest histories, because they must represent the original investment universe.

D. Audit historical membership, delistings, missingness, and the price-adjustment convention.

**My attempt:**


> [!abstract]- 知识点讲解
> Data Quality包括价格复权、交易日、重复、缺失和公司标识。Survivorship Bias来自用后来存活/入选的公司代表过去可投资样本；删除不完整历史可能系统性排除退市或困难公司。拆股不是相同幅度的经济亏损。

> [!tip]- 解题思路
> 分别检查“谁进入样本”和“价格如何形成收益”，不要用数据行数多、图形平滑代替质量证据。

> [!success]- 答案与步骤
> 答案D。历史成员或明确声明的固定股票池可解释样本范围；退市/缺失处理应记录原因；价格需核对拆股和股息调整。A更多行不能修复样本选择，B会把机械除权视为亏损，C保留最长历史往往强化存活偏差。

> [!warning]- 易错点
> 复权价格与总收益价格不一定等价，仍应确认股息是否计入。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q003

### Simple, Log, Excess and Active Returns

**Question type:** Calculation

**Key Concepts:** <u>Return Definitions</u>

**Exam pattern:** Practice B, Section A2

A stock rises from 100 to 104, with no dividends. Over the same period the risk-free asset returns 0.10% and the benchmark returns 2.00%.

(a) Calculate the simple and log stock returns.

(b) Calculate excess and active returns.

(c) If a later model forecasts log return 0.02, convert it to a simple return. Explain the meanings of a zero excess-return forecast and a zero active-return forecast.

**My attempt:**


> [!abstract]- 知识点讲解
> Simple Return适合持仓加权与财富复利；Log Return是价格比例的对数，不能直接当简单收益加权。Excess Return减无风险收益；Active Return减指定比较基准。相同的“零预测”代表不同参照。

> [!tip]- 解题思路
> 先算价格收益，再分别减同频的无风险与基准收益。对数预测应用指数函数转回，不用直接乘100后当简单收益。

> [!success]- 答案与步骤
> (a) 简单收益=104÷100−1=4%。对数收益=ln(1.04)=0.0392207，即约3.9221%。
> (b) 超额收益=4%−0.10%=3.90%；主动收益=4%−2%=2%。
> 
> $$
> r=\frac{P_t}{P_{t-1}}-1,\quad \ell=\ln(1+r),\quad r=e^{\ell}-1
> $$
> 
> (c) exp(0.02)−1=0.0202013，约2.0201%。零超额预测表示匹配无风险收益；零主动预测表示匹配指定基准。

> [!warning]- 易错点
> 3.90%不是3.90这个小数；对数收益0.02不精确等于简单收益2%。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q004

### Build One Auditable Feature Row

**Question type:** Calculation

**Key Concepts:** <u>Lagged Features</u> · <u>Fundamental Ratios</u>

**Exam pattern:** Course extension: calculation style

To predict week t, prices at t−5 through t−1 are 100, 102, 101, 103 and 104. For annualization, use the rounded sample standard deviation of the four simple weekly returns, 1.4004%. The latest publicly available accounts show revenue 200, net income 24, assets 500, equity 180, prior-year assets 450 and operating cash flow 35, all in the same currency and scale. Calculate four-week momentum, annualized volatility, moving-average deviation, profit margin, leverage, asset growth and the cash-flow-to-assets ratio.

**My attempt:**


> [!abstract]- 知识点讲解
> Lagged Features只使用目标收益开始前的价格。四期收益需要五个价格；四周均价用t−4到t−1的四个价格。Fundamental Ratios把规模不同的公司变为可比较比例，但披露时点仍须正确。

> [!tip]- 解题思路
> 把价格窗口写出来；给定标准差无需再估。逐一确定财务比率分子、分母，检查它们的公司与报告期是否一致。

> [!success]- 答案与步骤
> 动量=104÷100−1=4%。年化波动=√52×1.4004%≈10.0984%。四周均价=(102+101+103+104)÷4=102.5；均线偏离=104÷102.5−1=1.4634%。
> 
> $$
> \mathrm{Momentum}_t=\frac{P_{t-1}}{P_{t-5}}-1,\quad \sigma_{\mathrm{ann}}=\sqrt{52}\,s_{\mathrm{week}}
> $$
> 
> 利润率=24÷200=12%；杠杆=1−180÷500=64%；资产增长=500÷450−1=11.1111%；现金流资产比=35÷500=7%。这些只在相关报表已公开时才可进入该行特征。

> [!warning]- 易错点
> 均价窗口不含t周价格，也不应把t−5加入四周均价；杠杆不是资产÷权益。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q005

### Specify and Audit an AI Coding Task

**Question type:** Short Answer

**Key Concepts:** <u>Research Workflow</u> · <u>Data Quality & Bias</u> · <u>Leakage</u>

**Exam pattern:** Practice B, Section B1

You ask an AI assistant to build a weekly stock-return dataset. Its code runs without errors.

(a) Write the essential requirements that the prompt should specify.

(b) Propose a minimum audit of three consecutive feature-target rows.

(c) Explain why successful execution is insufficient evidence that the dataset is financially valid.

**My attempt:**


> [!abstract]- 知识点讲解
> Research Workflow依次定义问题、取原始数据、核验字段/时间、构造特征、手工检查并保存可复现产物。执行成功只说明代码路径没有触发错误，不代表定义、时点和金融口径正确。

> [!tip]- 解题思路
> 按输入、变换、输出、验收四类列要求；再挑连续行追踪“原始价格→滞后特征→下一期目标”。

> [!success]- 答案与步骤
> (a) 写明股票代码与股票池规则、日期/频率、数据来源、复权/股息口径、目标是excess还是active、特征窗口/滞后、披露时钟、缺失/退市处理、输出与验收条件。
> (b) 手核三行日期，确认每项特征最大可用时点早于目标；检查收益需N+1价格、窗口无未来值，抽查一项比率/标准化及目标错位。
> (c) 代码仍可能下载错公司、把拆股当跌价、用全样本标准化或未来财报回填。应保存原始输入、变换参数、代码版本和核验记录。

> [!warning]- 易错点
> 只核对最终平均收益，不能发现每行时点错误。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q006

### A Relative-Value Trade and Its Limits

**Question type:** Short Answer

**Key Concepts:** <u>Long-short Hypothesis</u> · <u>Exposure</u>

**Exam pattern:** Practice A, Section B1

A student expects expansion spending to hurt Firm J's near-term margins relative to Firm P. She goes long P with weight +0.5 and short J with weight −0.5. P later returns 6% and J returns 2%. The backtest begins two years before the expansion.

(a) Explain the trade's business thesis and compute its return.

(b) State its gross and net exposure.

(c) Identify risks that remain and explain why the backtest does not establish causality.

**My attempt:**


> [!abstract]- 知识点讲解
> Long-short Hypothesis交易的是相对表现，而非要求空头股票必须下跌。Gross把多空绝对值相加；Net保留正负号。美元中性可减少部分共同暴露，但不保证beta或公司特有风险中性。

> [!tip]- 解题思路
> 先把业务观点映射到多空方向，再算每条腿贡献；最后把“发生了什么”与“为什么发生”分开。

> [!success]- 答案与步骤
> (a) 看好P相对J，所以多P空J；收益=0.5×6%−0.5×2%=2%。J虽上涨，P涨得更多，价差仍获利。
> (b) Gross=0.5+0.5=1，Net=0.5−0.5=0。
> (c) 两家公司beta、行业子业务、执行、融资/借券风险仍可不同。样本包含事件前两年，整段正收益不能归因于后来扩张；缺少可信反事实且有同期冲击。须明确事件时点、比较组和其他解释。

> [!warning]- 易错点
> Net=0不等于零风险；回测为正不等于业务假说已获得因果证明。

- [ ] 能独立完成并解释关键机制、单位和限制

---

