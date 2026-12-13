---
title: "EF5560 03 Linear Machine Learning"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 03 | Linear Machine Learning

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/3/Lec03_Linear_Machine_Learning.pdf|Lecture 03]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q013

### Stabilizing Correlated Predictors

**Question type:** MCQ

**Key Concepts:** <u>Regularization</u> · <u>Ridge</u>

**Exam pattern:** Practice A, Section A1

Two highly correlated predictors make OLS slopes unstable across nearby training windows. The analyst wants to keep both inputs and control coefficient magnitude. Which statement best describes Ridge?

A. It changes only reported standard errors, leaving fitted coefficients unchanged.

B. It guarantees lower future SSE for every positive penalty.

C. It always keeps exactly one predictor and sets the other to zero.

D. It penalizes squared slopes and can trade some training fit for more stable coefficients.

**My attempt:**


> [!abstract]- 知识点讲解
> Ridge在平方误差外加入系数平方和惩罚，通常连续收缩而不把系数精确删为0。允许训练拟合变差，换取较小方差和更稳定的未来预测候选。截距通常不惩罚。

> [!tip]- 解题思路
> 把“保留输入、收缩系数”与“变量筛选、旋转成分、仅调整标准误”区分开。

> [!success]- 答案与步骤
> 答案D。L2惩罚直接改变最优系数，λ应通过验证选择。A描述的是仅改推断，B承诺了样本外保证，C更接近稀疏选择且“恰好一个”也无保证。Ridge不自动修复错误数据或泄漏。

> [!warning]- 易错点
> 保留全部输入不代表全部系数必须变大；更稳也不等于确定盈利。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q014

### Components With and Without the Target

**Question type:** MCQ

**Key Concepts:** <u>PCR vs PLS</u>

**Exam pattern:** Practice A, Section A3

One analyst forms components using only predictor variation. Another uses covariance between training predictors and training returns. Which description is correct?

A. PCR selects original variables solely by their individual p-values.

B. PCR uses X alone for components, whereas PLS also uses training y.

C. PLS must use final test returns to form components.

D. The largest-variance component must be the strongest return predictor.

**My attempt:**


> [!abstract]- 知识点讲解
> PCR先用X的方差结构提主成分，再回归目标；PLS让训练目标参与成分构造。解释X变化最多的方向，不一定最能预测y。二者都须在训练/验证内选成分数。

> [!tip]- 解题思路
> 检查降维这一步是否使用y，特别区分训练y与最终测试y。

> [!success]- 答案与步骤
> 答案B。A把成分提取误写为单变量显著性筛选；C擅自使用最终测试收益，产生泄漏；D将X高方差误当预测价值保证。PLS使用训练目标属于方法定义，不是允许使用未来目标。

> [!warning]- 易错点
> 保留较多成分可能提高训练拟合，却也增加过拟合。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q015

### Selection, Shrinkage and Mixed Penalties

**Question type:** Short Answer

**Key Concepts:** <u>Regularization</u> · <u>Forward Selection</u> · <u>LASSO</u> · <u>Elastic Net</u>

**Exam pattern:** Practice A, Section A1; course extension

A dataset has two correlated momentum measures and several noisy indicators.

(a) Compare forward selection, LASSO and Elastic Net.

(b) Explain a weakness of adding variables one at a time.

(c) Define the roles of lambda and rho in Elastic Net and propose a leakage-free selection procedure.

**My attempt:**


> [!abstract]- 知识点讲解
> Forward Selection逐次加入能改善验证指标的变量；LASSO的L1可产生零系数；Elastic Net结合L1稀疏与L2收缩，适合考虑相关信号共同保留。惩罚是预测设计，不是显著性检验。

> [!tip]- 解题思路
> 比较“搜索原变量子集”“惩罚系数”“两类惩罚混合”三种机制，再把参数选择放入时间验证。

> [!success]- 答案与步骤
> (a) Forward从截距或既定起点逐次加变量；LASSO同时优化，可能在相关变量中不稳定地选一个；Elastic Net加入L2后可缓和这种行为，但不保证固定选择结果。
> (b) 某两个变量只在联合使用时有效，逐个检验可能都不入选。
> 
> $$
> L+\lambda\left[\rho\sum_j|\beta_j|+\frac{1-\rho}{2}\sum_j\beta_j^2\right]
> $$
> 
> (c) λ控制总惩罚强度，ρ控制L1占比。训练内标准化；在后续验证段统一比较候选λ、ρ；选定后refit，最后一次评价测试。

> [!warning]- 易错点
> 不同软件损失缩放不同，同名lambda/alpha不能直接横比。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q016

### Do Not Choose the Winner Twice

**Question type:** Short Answer

**Key Concepts:** <u>Forecast vs Ranking</u> · <u>Model Selection</u>

**Exam pattern:** Practice A, Section C1; course extension

Validation MSE is 0.010 for Model R and 0.011 for Model L. Test MSE is 0.014 for R and 0.012 for L. Model R also has a positive high-minus-low stock-return spread, but a negative OOS R-squared against zero.

(a) Identify the preselected model.

(b) Assess a claim that L was the preselected winner because its test MSE is lower.

(c) Explain the coexistence of R's spread and OOS result.

**My attempt:**


> [!abstract]- 知识点讲解
> Model Selection使用验证数据决定规则；测试数据用于评价已冻结流程。Forecast Level与Ranking分别衡量预测数值与相对次序，可以给出不同排序。

> [!tip]- 解题思路
> 先锁定“在看到测试前会选谁”；再分开评价数值误差与组合价差的证据强度。

> [!success]- 答案与步骤
> (a) 按较低验证MSE应预选R。
> (b) L在这次测试更好可以如实报告，但不能倒称其为预选赢家；若据此修改流程，需要新的未使用样本评价。
> (c) R可能高估所有收益幅度而仍排出高低，因此对零基准的误差较差，价差却为正。价差还需看统计不确定性、前后期稳定、gross规模、借券和交易成本；单个正值不证明可靠盈利。

> [!warning]- 易错点
> 不要用股票代码给完全相同的预测破同分，然后把结果称作模型选股能力。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q017

### Standardize Before Applying LASSO

**Question type:** Calculation

**Key Concepts:** <u>Standardization</u> · <u>LASSO</u> · <u>Standardization Example [B-C1]</u>

**Exam pattern:** Practice B, Section C1

Training means for momentum and volatility are 3 and 5; their standard deviations are 2 and 4. A new stock has raw inputs 7 and 3. The fitted excess-return rule is 0.15% plus 0.25% times standardized momentum, with a zero volatility coefficient.

(a) Standardize both inputs.

(b) Calculate the forecast.

(c) Interpret the zero coefficient and explain why the test sample must not supply a new mean or standard deviation.

**My attempt:**


> [!abstract]- 知识点讲解
> 系数对应训练时的输入尺度。LASSO零系数只是所选惩罚和特征组合下不保留该直接线性贡献，不代表原始变量为0或永远无信息。

> [!tip]- 解题思路
> 每个变量用自己的训练均值与标准差；代入标准化值后再处理百分点、小数。

> [!success]- 答案与步骤
> 动量z₁=(7−3)÷2=2；波动z₂=(3−5)÷4=−0.5。
> 
> $$
> z_j=\frac{x_j-\mu_{j,\mathrm{train}}}{s_{j,\mathrm{train}}}
> $$
> 
> 预测=0.15%+0.25%×2+0×(−0.5)=0.65%=0.0065。波动原值3、标准化值−0.5都不为0，只是它在此拟合规则中乘的系数为0。换成测试分布会使用未来信息并改变系数对应尺度；可以按预定历史滚动流程重训，但不能临时改当前规则。

> [!warning]- 易错点
> 不要把0.25%直接乘原动量7；0.65%是超额收益，未包含另行给定的无风险收益。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q018

### Cross-sectional Features and a Zero Signal

**Question type:** Calculation

**Key Concepts:** <u>Feature Families</u> · <u>Standardization</u> · <u>Forecast vs Ranking</u>

**Exam pattern:** Course extension: calculation style

Within one week, four stocks have momentum percentile ranks 0.125, 0.375, 0.625 and 0.875. Define centered rank as percentile minus 0.5. A common-intercept forecast is 0.10% + 0.40% × centered rank.

(a) Calculate all centered ranks and forecasts.

(b) If the slope is shrunk to zero, can the model rank these stocks?

(c) Name the six technical-feature families and distinguish a monthly market-data row from a stock-panel row.

**My attempt:**


> [!abstract]- 知识点讲解
> Centered Rank衡量同一时点股票间的位置，而非动量原始百分比；0代表中间位置。共同截距且所有斜率为0时，每只股票预测相同，模型不提供排序信号。

> [!tip]- 解题思路
> 先逐个减0.5，再用百分点口径代入；不要把横截面排名解释为未来收益概率。

> [!success]- 答案与步骤
> (a) centered ranks为−0.375、−0.125、0.125、0.375；预测分别−0.05%、0.05%、0.15%、0.25%。
> (b) 斜率为0后四股均预测0.10%，无法按模型区分。多空信号应置零或按明确的无信号规则处理，不能任意破同分。
> (c) 六类：Trend、Candlestick Shape、Trading Activity、Volatility、Oscillators、Market Risk。市场预测通常一行=一个月；选股面板一行=一只股票的一周。

> [!warning]- 易错点
> 当周排名只能用决策时已可得的滞后特征，不能使用目标周结束后的价格。

- [ ] 能独立完成并解释关键机制、单位和限制

---

