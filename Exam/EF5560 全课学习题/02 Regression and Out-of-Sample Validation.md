---
title: "EF5560 02 Regression & Out-of-Sample Validation"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 02 | Regression & Out-of-Sample Validation

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/2/Lec02_Regression_Vibe_Coding.pdf|Lecture 02]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q007

### Evidence at Different Levels

**Question type:** MCQ

**Key Concepts:** <u>OLS</u> · <u>Statistical vs Economic Evidence</u>

**Exam pattern:** Practice B, Section A1

A slope has p=0.09. On a later test sample the model's SSE is lower than the MA12 benchmark's SSE, but its trading strategy loses money after costs. Which statement is defensible at the 5% significance level?

A. The slope is not significant at 5%; forecast error improved in this test sample, while the stated strategy was unprofitable.

B. Beating MA12 makes the slope significant at 5%.

C. The model has a 91% chance of beating the benchmark in the future.

D. These findings are logically impossible.

**My attempt:**


> [!abstract]- 知识点讲解
> Statistical Evidence问估计精度，OOS Evidence问未来样本误差，Economic Value问可执行决策的净结果。它们评价的对象不同，不存在自动相互推出关系。

> [!tip]- 解题思路
> 把题中三条证据分别放回对应层次，只作该证据直接支持的判断。

> [!success]- 答案与步骤
> 答案A。0.09>0.05，因此斜率未达5%显著；较低测试SSE说明在这段样本中预测更准确；扣费亏损说明该策略未显示正净利润。B把预测表现变成p值判断；C误把p值解释为未来胜率；D错把不同层次的结果视为逻辑矛盾。

> [!warning]- 易错点
> 未显著不等于证明系数为0；单段预测改善也不保证下一段继续成立。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q008

### What Adding Regressors Guarantees

**Question type:** MCQ

**Key Concepts:** <u>Training Fit</u>

**Exam pattern:** Practice A, Section A2

Two OLS models use identical observations and the same dependent variable. The larger model nests the smaller one and is estimated without coefficient penalties. What must hold?

A. Training SSE must strictly fall after every added regressor.

B. Test SSE must fall whenever training SSE falls.

C. Training SSE cannot rise, while test SSE may rise.

D. The larger model cannot reproduce the smaller model.

**My attempt:**


> [!abstract]- 知识点讲解
> 较大模型可以把新增系数都设为0，复制较小模型。因此其可选拟合集合更大，最小训练SSE不会增加；新增变量没有贡献时可完全持平。

> [!tip]- 解题思路
> 寻找一个可行解：把新增系数设零。如果它能复现原模型，就知道最优值不可能更差。

> [!success]- 答案与步骤
> 答案C。训练SSE弱下降、同一TSS下训练R²弱上升，但未来误差可因过拟合增大。A把弱下降误写成严格下降；B把训练性质外推到测试；D忽略本题模型嵌套且无惩罚的条件。

> [!warning]- 易错点
> 若样本因新增变量缺失而改变，或加入惩罚，不能直接套用这一比较。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q009

### Freeze the Whole Prediction Pipeline

**Question type:** Short Answer

**Key Concepts:** <u>Time Split</u> · <u>Sample Design</u> · <u>Leakage</u>

**Exam pattern:** Practice A, Section B2; Practice B, Section C1

You have 240 monthly observations. Allocate 144 months to development, 36 to validation and 60 to testing.

(a) State what is estimated or selected at each stage, including standardization.

(b) Explain what may change when refitting on the first 180 months.

(c) Explain why random row splitting is inappropriate for a weekly panel of many stocks.

(d) A related dataset loses two initial months to lagging. Why might its refit sample contain 178 rather than 180 months?

**My attempt:**


> [!abstract]- 知识点讲解
> Time Split保护未来评价。模型参数与标准化属于拟合步骤；超参数/特征设计由验证选择。Refit可用开发+验证重新估参数和变换，但不能看测试再挑设计。股票面板应按日期成组分配。

> [!tip]- 解题思路
> 画四个盒子，逐项写“能接触哪些数据”；区分重新估计既定设计与重新选择设计。

> [!success]- 答案与步骤
> 开发144月拟合候选系数及均值/标准差；验证36月用既定比较指标选变量、模型与超参数。选定后在前180月重估系数及训练变换，再对最后60月冻结预测。测试结果不得反过来改选“预选模型”。同周股票共享市场冲击，随机分行会让同一时期信息进入两侧。若原始开发块先因滞后损失2月，实际为142+36=178；应按可用观测计数，不机械沿用另一例的180。

> [!warning]- 易错点
> 滚动重训可以进行，但规则需预先规定，每次只用该时点以前的信息。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q010

### Three Benchmarks, Three Questions

**Question type:** Short Answer

**Key Concepts:** <u>Prediction Metrics</u> · <u>Benchmark Choice</u> · <u>Forecast vs Ranking</u>

**Exam pattern:** Practice A, Section C1

A market model is compared with MA12 for squared error, an always-positive rule for sign accuracy, and buy-and-hold for investment returns. A student replaces every benchmark with zero and compares hit rate only with 50%. Explain why the original three comparisons answer different questions. Also explain how useful stock rankings can coexist with weak numerical forecasts.

**My attempt:**
The three benchmarks evaluate different abilities. MA12 assesses whether the model produces lower squared forecast errors than a historical moving-average forecast. The always-positive rule assesses whether the model predicts directions better than simply predicting an increase every period. Its hit rate equals the proportion of positive periods, which need not be 50%. Buy-and-hold evaluates whether the trading strategy outperforms a simple investment alternative.

Replacing all benchmarks with zero changes the questions being asked. A zero-return forecast may be a valid additional benchmark, but it does not replace the original comparisons.

Weak numerical forecasts can coexist with useful stock rankings. For example, a model may overestimate every stock’s return by the same amount while preserving their correct order. Such rankings may support stock selection, although profitability still depends on future performance, trading costs and risk.


> [!abstract]- 知识点讲解
> 预测误差基准是y的替代预测；方向基准是符号预测规则；投资基准是资金如何配置的策略。它们的分母和经济含义不同。数值校准与横截面排序也不同。

> [!tip]- 解题思路
> 为每项指标写一句“它在比较什么”；再构造排序正确但预测幅度偏大的例子。

> [!success]- 答案与步骤
> MA12用过去12月信息预测市场，零可能是股票超额收益例的基准，不能随意互换。若正收益月份占65%，always-positive可有65%命中率，50%不是唯一合理门槛。买入持有包括风险暴露与财富累积，不能代入OOS R²分母。模型把实际高/低组1%/0%预测成10%/5%，排序仍对，数值误差却很大；排序价差还须检验成本、显著性与时段稳定。

> [!warning]- 易错点
> 低MSE不直接指定持仓；任何经济结论还需交易规则、现金和成本假设。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q011

### Out-of-Sample Error, Step by Step

**Question type:** Calculation

**Key Concepts:** <u>Prediction Metrics</u> · <u>OOS Example [A-C1]</u>

**Exam pattern:** Practice A, Section C1

Four realized monthly returns are 0.02, −0.01, 0.03 and 0.00. Model forecasts are 0.01, 0.00, 0.02 and 0.01; benchmark forecasts are 0.01 in every month. All numbers are decimals and all forecasts use prior information.

(a) Calculate both SSEs and MSEs.

(b) Calculate OOS R-squared.

(c) State exactly what the result establishes and what further evidence is needed for investment profitability.

**My attempt:**


> [!abstract]- 知识点讲解
> SSE把每期预测误差平方后相加，MSE再除观测数。OOS R²衡量模型相对指定基准减少了多少平方误差；不是收益率或盈利概率。

> [!tip]- 解题思路
> 逐列列出误差→平方→求和。两组必须使用同样的四个月，最后才计算比例。

> [!success]- 答案与步骤
> 模型误差=(0.01,−0.01,0.01,−0.01)，平方均为0.0001，SSE_model=0.0004，MSE_model=0.0001。
> 基准误差=(0.01,−0.02,0.02,−0.01)，SSE_base=0.0001+0.0004+0.0004+0.0001=0.0010，MSE_base=0.00025。
> 
> $$
> R^2_{\mathrm{OOS}}=1-\frac{0.0004}{0.0010}=60\%
> $$
> 
> 表示这四个月平方误差比基准低60%；仍需预先规定的持仓规则、交易成本、现金收益、风险和更长样本，才能评价投资价值。

> [!warning]- 易错点
> 不要把60%写成投资赚60%；若用百分数而非小数算SSE，两组必须一致。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q012

### Read a Regression in Its Stated Units

**Question type:** Calculation

**Key Concepts:** <u>OLS</u> · <u>Statistical vs Economic Evidence</u> · <u>Standardization</u>

**Exam pattern:** Course extension: calculation style

A fitted model is y=0.20+0.30x, where y is excess return in percentage points and x is a predictor in its original units.

(a) Forecast y at x=2 and x=3.

(b) Convert the x=2 forecast to decimal return.

(c) Training x has mean 2 and standard deviation 4. Rewrite the same fitted rule using z=(x−2)/4.

(d) Does this rescaling remove correlation with another predictor?

**My attempt:**


> [!abstract]- 知识点讲解
> OLS斜率必须结合单位解释。标准化是可逆的尺度变换：x=μ+sz。对同一拟合函数改写坐标，会改变截距和斜率的数值，但不会凭空改变预测或消除共线性。

> [!tip]- 解题思路
> 先代原始x，检查百分数单位；再把x=2+4z整体代回原方程，不能只换变量名。

> [!success]- 答案与步骤
> (a) x=2：0.20+0.30×2=0.80%，x=3：1.10%，增加1单位使拟合收益增0.30个百分点。
> (b) 0.80%=0.008。
> (c) y=0.20+0.30(2+4z)=0.80+1.20z，仍以百分点表示；z=0时预测0.80%。
> (d) 线性尺度变换不使相关变量独立；共线性可能仍在。这里是同一OLS规则改写，不是在不同尺度下重新选择惩罚。

> [!warning]- 易错点
> 0.30个百分点不是相对增加30%；重新标准化也不授权使用测试分布。

- [ ] 能独立完成并解释关键机制、单位和限制

---

