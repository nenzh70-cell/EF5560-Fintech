---
title: "EF5560 04 Nonlinear Machine Learning"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 04 | Nonlinear Machine Learning

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/4/Lec04_Nonlinear_Machine_Learning.pdf|Lecture 04]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q019

### Why Randomize Features at Each Split?

**Question type:** MCQ

**Key Concepts:** <u>Bagging</u> · <u>Random Forest</u>

**Exam pattern:** Course extension: MCQ style

Bootstrap trees repeatedly choose the same dominant predictor and make highly correlated errors. Which change best describes the extra randomization in a random forest?

A. Randomly mix future test dates into training.

B. Force every tree to use exactly the same splits.

C. Sample a subset of candidate predictors at each split.

D. Make each new tree fit only the previous ensemble residuals.

**My attempt:**


> [!abstract]- 知识点讲解
> Bagging对训练样本有放回抽样并平均预测；Random Forest再在每个分裂节点随机抽候选特征，降低树之间的相似性。平均主要减少不共同的误差，不能消除所有共享错误。

> [!tip]- 解题思路
> 定位随机发生在哪一层：训练样本、节点候选特征，还是错误地打散时间验证。

> [!success]- 答案与步骤
> 答案C。节点抽特征能使树依赖不同信息。A破坏时间外评价；B把每棵树固定为同样预测，不产生互补；D是Boosting顺序拟合残差，不是RF定义。RF还要调树深、叶样本数和候选特征数。

> [!warning]- 易错点
> 训练内部bootstrap可以使用；把所有未来日期随机切进训练则是另一回事。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q020

### Depth Without Nonlinearity

**Question type:** MCQ

**Key Concepts:** <u>Neural Network</u>

**Exam pattern:** Practice B, Section B2

A neural network stacks three affine layers but uses no nonlinear activation. The analyst claims that extra layers alone guarantee nonlinear return interactions and better future performance. Which response is correct?

A. The stacked model remains affine, and extra layers alone provide neither claimed guarantee.

B. Every extra affine layer creates a new nonlinear interaction.

C. A neural network does not require a later test sample.

D. Lower training loss guarantees positive net trading returns.

**My attempt:**


> [!abstract]- 知识点讲解
> 多个线性/仿射变换复合后仍是一个仿射变换。非线性激活让隐藏单元在不同输入区域产生不同响应，才有能力表达更丰富交互；能力增加也增加过拟合风险。

> [!tip]- 解题思路
> 先判断函数集合是否改变，再判断即使集合扩大，是否已有未来验证证据。

> [!success]- 答案与步骤
> 答案A。全仿射层可合并为一个仿射映射，层数本身不带来所称非线性；也不存在未来改善保证。B混淆层数与激活，C错误取消时间测试，D把训练拟合当投资保证。

> [!warning]- 易错点
> “可以表示某关系”不等于有限样本已经学到了稳定关系。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q021

### A State-dependent Momentum Effect

**Question type:** Short Answer

**Key Concepts:** <u>Interaction</u> · <u>Regression Tree</u> · <u>Neural Network</u>

**Exam pattern:** Practice B, Section B2

Momentum is associated with higher returns in calm conditions but lower returns in stressed conditions.

(a) Describe a regression-tree structure that can represent this pattern.

(b) Explain why changing only an intercept cannot reverse the momentum effect.

(c) Give an alternative using an explicit interaction and explain how nonlinear hidden units offer another representation.

**My attempt:**


> [!abstract]- 知识点讲解
> Interaction表示一个输入的作用取决于另一输入。树的叶子是训练目标的区域均值；不同分支的高低叶值可表达方向反转，不意味着每个叶子都自动估计斜率。

> [!tip]- 解题思路
> 先分状态，再比较状态内高低动量。用“斜率是否随状态变化”检验拟议线性模型。

> [!success]- 答案与步骤
> (a) 先按波动/压力指标分平静与紧张，再各自按动量分裂。平静分支高动量叶值更高；紧张分支高动量叶值更低。
> (b) a(state)+b×momentum中的斜率始终是b，改截距只能整体上下移。
> 
> $$
> y=a+b m+c s+d(ms)
> $$
> 
> (c) 令s=0/1，动量斜率分别b和b+d；取相反符号即可表示翻转。非线性隐藏单元在不同(m,s)区域激活，输出组合这些响应。两种方式都需时间验证而非仅看训练图。

> [!warning]- 易错点
> 简单加法模型不够，不代表所有线性回归都无法表示交互。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q022

### Rows Are Not Independent Dates

**Question type:** Short Answer

**Key Concepts:** <u>Panel Dependence</u> · <u>Time Split</u>

**Exam pattern:** Practice A, Section B2

A panel contains 80 stocks observed over 150 weeks. A tree leaf contains 240 rows, but all come from three crisis weeks. Another tree splits monthly market observations by lagged inflation.

(a) Explain why 12,000 panel rows do not provide 12,000 independent dates.

(b) Assess the leaf's apparent sample size.

(c) Contrast the economic groups created by a monthly inflation split and a within-week firm-size split.

**My attempt:**


> [!abstract]- 知识点讲解
> Panel Dependence来自同一时期公司共享市场冲击，行数大不等于独立时间信息丰富。时间状态划分与横截面公司类型划分回答不同问题。

> [!tip]- 解题思路
> 同时数“有多少行”和“有多少日期”；把分裂变量与观测单位对应起来。

> [!success]- 答案与步骤
> (a) 只有150个不同周，同周80股有相关误差；按日期分开发/验证/测试才符合未来预测。
> (b) 240行仅覆盖3个危机周，阈值可能被少数事件支配，应检查日期分布、后续稳定性与叶大小，而不只引用240。
> (c) 宏观通胀把月份分为不同经济状态；size在同周把股票分为公司规模组。二者都可产生条件均值，但不能都称为同一种“时间状态”。

> [!warning]- 易错点
> 更多股票不能完全补偿很短的历史时期。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q023

### Follow the Tree to the Terminal Leaf

**Question type:** Calculation

**Key Concepts:** <u>Regression Tree</u> · <u>Interaction</u>

**Exam pattern:** Course extension: calculation style

A regression tree predicts excess return as follows. If volatility ≤ 2%, use the calm branch: momentum ≤ 1% gives −0.20%, otherwise +0.80%. If volatility > 2%, use the stressed branch: momentum ≤ 1% gives +0.10%, otherwise −0.60%. Predict for A=(1.5%,2%), B=(3%,2%), and C=(3%,0%), where each pair is (volatility,momentum). Then compute the equal-weight forecast of A, B and C and explain the interaction.

**My attempt:**


> [!abstract]- 知识点讲解
> Regression Tree通过阈值将输入划入终端区域，使用叶预测。路径上的比较条件必须按顺序执行；阈值边界的≤与>影响归属。

> [!tip]- 解题思路
> 给每只股票写两步路径：先波动，后动量；到叶子后停止，不平均中间节点。

> [!success]- 答案与步骤
> A：1.5%≤2%走calm，2%>1%，预测+0.80%。B：3%>2%走stressed，2%>1%，预测−0.60%。C：stressed且0%≤1%，预测+0.10%。
> 等权预测=(0.80%−0.60%+0.10%)÷3=0.10%。平静状态从低到高动量，叶值增1.00个百分点；紧张状态则减0.70个百分点，体现状态交互。

> [!warning]- 易错点
> 输入波动3%不是预测收益3%；不能只看momentum而跳过第一层状态。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q024

### Residual Updates and Early Stopping

**Question type:** Calculation

**Key Concepts:** <u>Gradient Boosting</u> · <u>Early Stopping</u>

**Exam pattern:** Practice A, Section B2

Targets are 1%, 3% and 2%. A squared-loss boosting model starts at the training mean. The first fitted weak learner outputs −1%, +1% and 0%; the learning rate is 0.20.

(a) Calculate initial residuals, updated predictions and new residuals.

(b) Candidate iteration counts 5, 10 and 20 have validation MSE 0.0018, 0.0013 and 0.0015, while training MSE keeps declining. Select a duration and state how to evaluate it.

**My attempt:**


> [!abstract]- 知识点讲解
> Gradient Boosting逐轮拟合当前残差，再用学习率小步加到旧模型；不是独立模型平均。Early Stopping按验证误差选复杂度，避免继续拟合训练噪声。

> [!tip]- 解题思路
> 先求常数初值；旧预测加学习率乘弱模型，不能直接替换成弱模型输出。选择轮数只看预定验证准则。

> [!success]- 答案与步骤
> 初值F₀=(1%+3%+2%)÷3=2%；初始残差=(−1%,+1%,0)。
> 
> $$
> F_1=F_0+0.20h_1
> $$
> 
> 更新预测=(1.8%,2.2%,2.0%)；新残差=(−0.8%,+0.8%,0)。选择10轮，因为验证MSE最低0.0013，而非训练误差最低的20轮。按既定方案refit后，在从未参与选择的后续测试段评价。

> [!warning]- 易错点
> ν=0.20乘的是修正项，不是将全部预测乘0.20。

- [ ] 能独立完成并解释关键机制、单位和限制

---

