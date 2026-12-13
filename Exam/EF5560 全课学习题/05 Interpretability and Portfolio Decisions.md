---
title: "EF5560 05 Interpretability & Portfolio Decisions"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 05 | Interpretability & Portfolio Decisions

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/5/Lec05_Interpretable_Machine_Learning_and_Portfolio_Decisions.pdf|Lecture 05]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q025

### Model Dependence Is Not Causality

**Question type:** MCQ

**Key Concepts:** <u>Importance & Response</u>

**Exam pattern:** Practice B, Section A4

With a fitted model held fixed, SSE rises from 80 to 110 after a centered-rank predictor is set to zero. The zero-return benchmark SSE is 200. A separate response curve rises and then falls as that predictor changes, with other centered ranks fixed at zero. Which interpretation is correct?

A. Importance is 15%, so the predictor must have a constant positive effect.

B. Importance is 0.15; the curve is non-monotonic model behavior, not causal proof.

C. The experiment proves that changing the real-world predictor causes returns to rise.

D. The model must be refitted after setting the predictor to zero, and importance cannot be negative.

**My attempt:**


> [!abstract]- 知识点讲解
> Drop-to-zero Importance问固定模型依赖某输入多少，不重新拟合；分母为课程指定的零超额收益基准SSE。Response Curve看预测随输入如何变，并非真实收益或因果效应。

> [!tip]- 解题思路
> 先算误差增量除基准误差，再分别解释重要性大小与曲线形状，不能从重要性分数推出方向。

> [!success]- 答案与步骤
> 答案B。重要性=(110−80)÷200=0.15，表示按此口径拟合R²下降15个百分点。
> 
> $$
> \Delta R^2=\frac{\mathrm{SSE}_{\mathrm{zero}}-\mathrm{SSE}_{\mathrm{full}}}{\sum(r^e)^2}
> $$
> 
> Centered rank置0是置于横截面中间位置。A给出不存在的恒正方向；C将模型依赖写成因果；D改变为重拟合且错误断言重要性必非负。相关替代输入也可能压低某单项的重要性。

> [!warning]- 易错点
> 15个百分点不是投资收益15%；若置零后误差下降，分数可以为负。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q026

### Forecast Accuracy Versus a Timing Strategy

**Question type:** MCQ

**Key Concepts:** <u>Timing vs Selection</u> · <u>Timing Assumptions</u> · <u>Benchmark Choice</u>

**Exam pattern:** Practice A, Section C1

A log-return model beats MA12 in test MSE. A timing rule buys the market only when its predicted log return exceeds the training mean; otherwise it holds zero-return cash. The strategy trails buy-and-hold. Which statement is correct?

A. A lower MSE guarantees that every timing rule beats buy-and-hold.

B. The stated entry threshold must be the MA12 forecast.

C. Cash-return assumptions do not affect strategy comparisons.

D. Forecast error and investment performance can disagree; the conversion and trading assumptions must be checked.

**My attempt:**


> [!abstract]- 知识点讲解
> Timing决定何时持市场以及持多少；MSE衡量数值预测，不直接衡量仓位选择。门槛、现金收益、交易费和风险暴露共同影响投资结果。

> [!tip]- 解题思路
> 检查两项评价是否使用相同目标，然后核对从预测到仓位、从log到simple的转换。

> [!success]- 答案与步骤
> 答案D。预测误差改善与策略落后可以同时发生。投资时应把log预测/实际log收益按相应规则转成simple收益用于财富计算；题设门槛是训练均值而不是MA12。A把MSE当盈利保证，B偷换门槛，C忽略零现金与有息现金的差别。

> [!warning]- 易错点
> 比较策略Sharpe前，要统一频率、现金假设、成本和风险暴露。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q027

### From Forecasts to Positions

**Question type:** Calculation

**Key Concepts:** <u>Signal to Weight</u> · <u>Long-only Tilt</u> · <u>Exposure</u>

**Exam pattern:** Practice A, Section A6; course extension

Four excess-return forecasts are 1.2%, 0.6%, 0.0% and −0.6%. Ignore financing, cash interest and transaction costs.

(a) Demean the forecasts and construct signal-weighted long-short weights with gross exposure one.

(b) Compute net exposure and realized return if stock returns are 2%, −1%, 1% and −2%.

(c) For a long-only tilt, start from base weights 0.25 each, add ten times each decimal signal, truncate negative results to zero and normalize the weights to sum to one. Compute the weights. What should each rule do if every forecast is identical?

**My attempt:**


> [!abstract]- 知识点讲解
> Signal-weighted Portfolio使用排序和强度，先去均值保证信号和为0，再按绝对值和归一化。Long-only Tilt先对基准加信号，再截负并归一化；强度η取决于信号单位。

> [!tip]- 解题思路
> 先统一百分数与小数，再分三行写预测、去均值信号、权重；最后用带符号权重算收益。

> [!success]- 答案与步骤
> 预测均值0.3%；信号=(0.9,0.3,−0.3,−0.9)%；绝对值总和2.4%。
> 
> $$
> w_i=\frac{s_i}{\sum_j|s_j|}
> $$
> 
> (a) 权重=(0.375,0.125,−0.125,−0.375)，gross=1。
> (b) net=0；组合收益=0.375×2%+0.125×(−1%)−0.125×1%−0.375×(−2%)=1.25%。
> (c) 小数信号=(.009,.003,−.003,−.009)，u=(.34,.28,.22,.16)，和为1，所以即为最终权重。若预测全相同，信号全0：多空空仓，long-only保持基准。

> [!warning]- 易错点
> 不能将0.9当作0.9%的小数；gross=1不保证某个固定波动率。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q028

### Costs, Compounding and Drawdown

**Question type:** Calculation

**Key Concepts:** <u>Performance</u> · <u>Sharpe Ratio</u> · <u>Trading Costs</u> · <u>Drawdown</u>

**Exam pattern:** Practice A, Section A5; Practice B, Section A5

Each week a strategy buys 25% and sells 25% of portfolio value, at 8 bp per trade. Gross mean excess return is 0.24% and excess-return volatility is 2.00%; assume constant costs leave volatility unchanged.

(a) Compute net mean excess return, weekly Sharpe and annualized Sharpe using 52 weeks.

(b) A separate two-month investment earns +20% then −10%. Compute ending wealth from 100, arithmetic mean monthly return and annualized compound return.

(c) For a separate wealth path 100, 125, 100, 120, find maximum drawdown.

**My attempt:**


> [!abstract]- 知识点讲解
> Costs按买卖总额双边计算；Sharpe用超额收益均值和标准差，不用CAGR。财富要连乘；Drawdown以此前最高财富为分母。不同小问为独立情景，不能混用频率或收益序列。

> [!tip]- 解题思路
> 先将bp转小数，再扣成本；复利独立列财富路径。年化分别使用√K或K/T指数。

> [!success]- 答案与步骤
> (a) 成本=0.0008×(0.25+0.25)=0.0004=0.04%；净均值=0.20%。周Sharpe=0.20%÷2%=0.10；年化=√52×0.10≈0.7211。
> (b) 财富=100×1.20×0.90=108；月算术均值=(20%−10%)÷2=5%；两个月的年化复合收益=1.08^(12/2)−1≈58.6874%，是样本路径年化而非未来预测。
> 
> $$
> \mathrm{CAGR}=\left(\frac{W_T}{W_0}\right)^{K/T}-1
> $$
> 
> (c) 峰值125到100，最大回撤损失=25÷125=20%。

> [!warning]- 易错点
> 5%月算术均值不能代替本题复利；平方根年化忽略序列相关。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q029

### Alpha Depends on the Benchmark

**Question type:** Short Answer

**Key Concepts:** <u>Alpha & Beta</u> · <u>Statistical vs Economic Evidence</u>

**Exam pattern:** Practice A, Section A4; Practice B, Section A6

A Hong Kong equity strategy is evaluated monthly. A regression using a matching local market gives alpha 0.10% and beta 1.20. In one month the local market excess return is 2.00%, risk-free return is 0.05%, and actual strategy return is 2.80%.

(a) Compute fitted excess and total return and the realized residual.

(b) Explain why the positive residual does not establish positive long-run alpha.

(c) Explain what a benchmark change can alter.

**My attempt:**


> [!abstract]- 知识点讲解
> Alpha是控制所选市场暴露后的回归截距；Beta是对该市场超额收益的敏感度。Residual是某期实际减拟合，长期能力需估计不确定性及适当基准支持。

> [!tip]- 解题思路
> 先在超额收益方程代入，若求总收益才加无风险；实际也转同一口径再比较。

> [!success]- 答案与步骤
> 拟合超额=0.10%+1.20×2%=2.50%；拟合总收益=2.55%。实际超额=2.80%−0.05%=2.75%，残差=2.75%−2.50%=0.25%。
> 
> $$
> r_p-r_f=\alpha+\beta(r_m-r_f)+\varepsilon
> $$
> 
> 单月残差只是该月未解释部分，不能代替多期alpha估计或显著性。改用不相关的市场会改变所控制的风险及估计alpha；应匹配持有资产、频率、币种/无风险约定，避免把遗漏暴露当能力。

> [!warning]- 易错点
> 不得把0.25%残差直接称为这只策略的长期alpha。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q030

### A Risk-constrained Market Allocation

**Question type:** Calculation

**Key Concepts:** <u>Timing vs Selection</u> · <u>Timing Assumptions</u>

**Exam pattern:** Course extension: calculation style

An investor divides expected monthly excess return by risk aversion times monthly variance, then restricts the resulting market weight to the interval from zero to one. Risk aversion gamma is 4, expected monthly excess return is 0.60%, and annualized volatility is 12%. Convert volatility to monthly variance.

(a) Compute the weight.

(b) Recompute it for expected monthly excess returns 0.20% and −0.10%.

(c) In the 0.20% case, the market later returns 1.50% and monthly cash returns 0.10%. Compute total portfolio return, assuming no costs.

**My attempt:**


> [!abstract]- 知识点讲解
> 连续仓位比较预期超额收益与风险厌恶乘方差；均值和方差必须同频。clip/max/min把允许仓位限制在0到1，剩余资金仍获得现金收益。

> [!tip]- 解题思路
> 年波动先除√12再平方；不是直接把年波动12%塞进分母，也不是把标准差当方差。

> [!success]- 答案与步骤
> 月方差=(0.12÷√12)²=0.0012，γσ²=0.0048。
> 
> $$
> w^*=\max\left(0,\min\left(1,\frac{\hat\mu}{\gamma\hat\sigma^2}\right)\right)
> $$
> 
> (a) 0.006÷0.0048=1.25，经上限截为1。
> (b) 0.002÷0.0048=0.416667；负均值情景得到负原始值，经下限截为0。
> (c) 总收益=(5/12)×1.50%+(7/12)×0.10%=0.683333%。

> [!warning]- 易错点
> 这是题设配置规则，不是对真实客户的最优配置保证；现金为0收益会改变结果。

- [ ] 能独立完成并解释关键机制、单位和限制

---

