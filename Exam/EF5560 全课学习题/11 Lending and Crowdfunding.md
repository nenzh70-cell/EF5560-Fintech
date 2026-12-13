---
title: "EF5560 11 Lending & Crowdfunding"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 11 | Lending & Crowdfunding

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/11/Lec11_Lending_and_Crowdfunding.pdf|Lecture 11]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q061

### Evaluate a Twelve-month Default Target

**Question type:** MCQ

**Key Concepts:** <u>Credit Workflow</u> · <u>Vintage & Validation</u> · <u>Leakage</u>

**Exam pattern:** Practice A, Section B3; course extension

A lender predicts default within twelve months of origination. It compares loans originated three months ago with loans observed for a complete twelve months, and proposes using later collection outcomes as application features. Which revision is appropriate?

A. Treat every loan without a recorded default after three months as a twelve-month non-default.

B. Include future collection outcomes because they improve training fit.

C. Replace credit evaluation with processing speed.

D. Use application-time inputs and comparable complete horizons or an appropriate censoring method.

**My attempt:**


> [!abstract]- 知识点讲解
> Credit Workflow贯穿申请、核验、定价、资金、服务和回收；标签观察期要与目标一致。Vintage比较须有完整观察期或适当删失处理，输入只能来自审批时。

> [!tip]- 解题思路
> 先固定“预测什么期限”，再检查特征是否提前可知、两组是否有相同机会发生违约。

> [!success]- 答案与步骤
> 答案D。完整成熟批次或说明删失处理才能比较12月目标；后来的催收结果不能作审批特征。A把尚未观察到违约当安全，B直接泄漏目标后信息，C认为加快审批就代表改善信用。

> [!warning]- 易错点
> 还要控制产品、客户、额度、平台外负债、季节性和经济时期。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q062

### Correct Ordering, Wrong Probability Levels

**Question type:** MCQ

**Key Concepts:** <u>Ranking vs Calibration</u> · <u>Expected Loss</u>

**Exam pattern:** Practice A, Section B3; Practice B, Section A14

For two comparable groups with complete observation horizons, predicted default rates are 3% and 8%, while realized rates are 4% and 10%. Which interpretation best informs a pricing review?

A. Keep all loss estimates unchanged because the ordering is correct.

B. The ordering is correct but PDs are too low; reassess calibration, expected losses and pricing.

C. Reverse the risk ordering because both actual rates exceed predictions.

D. The difference alone determines the exact dollar loss on every individual loan.

**My attempt:**


> [!abstract]- 知识点讲解
> Ranking比较风险高低顺序，Calibration比较预测概率水平与同期限实际频率。分组排序对，也可能系统性低估或高估违约概率，从而扭曲EL与定价。

> [!tip]- 解题思路
> 先分别排序，再算实际减预测的百分点差；随后把PD变化传入损失公式，并保留其他必要变量。

> [!success]- 答案与步骤
> 答案B。高风险组仍是第二组；两组分别低估1、2个百分点。若LGD/EAD等不变，原损失估计偏低、预期贡献偏高；应检查回收、暴露、样本稳定性后重评。A忽略校准；C错误倒置排序；D把概率频率直接当金额损失或确定因果。

> [!warning]- 易错点
> PD不是违约后损失比例，不能替代LGD。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q063

### Who Funds, Who Services, Who Absorbs Losses?

**Question type:** Short Answer

**Key Concepts:** <u>Funding & First Loss</u> · <u>Concentration Risk</u>

**Exam pattern:** Practice B, Section A15

An institutional investor buys a \$2,000 loan originated by a platform. The platform services it and guarantees the first \$150 of principal loss, honoring that guarantee. Recovery after default is \$1,400. A different institution provides 60% of new origination funding and stops making new commitments.

(a) Allocate the realized loss.

(b) Explain why selling a loan need not remove all platform risk.

(c) Distinguish effects on new origination fees, existing servicing fees and any obligation to repay investor principal.

**My attempt:**


> [!abstract]- 知识点讲解
> Origination、Funding、Servicing和Credit-risk Bearing可由不同主体承担；合同中的first-loss、自留或追索决定风险保留。资金集中度首先影响后续融资能力，不自动改写既有合同。

> [!tip]- 解题思路
> 先算总本金损失，再沿合同损失瀑布分配；把“新业务”“存量服务”“保证义务”分开。

> [!success]- 答案与步骤
> 总损失=2,000−1,400=\$600；平台承担前150，投资者承担剩余450。出售后平台因首损保证仍留信用风险，还可能有服务和声誉等风险。
> 大资金方停投会压缩新贷款规模和发起费；已融资贷款的服务费不必立即归零。若没有另行保证，不能据“平台”标签断言其须偿还所有投资者本金。分散资金来源有价值，但也可能增加融资/运营成本。

> [!warning]- 易错点
> 投资者出全部本金，并不必然承担全部最终损失。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q064

### Crowdfunding Is Defined by the Claim

**Question type:** Short Answer

**Key Concepts:** <u>Crowdfunding Rights</u>

**Exam pattern:** Course extension: short-answer style

Classify four campaigns: contributors receive (i) no financial claim, (ii) a promised future product, (iii) company ownership rights, or (iv) a principal-and-interest claim. For each, identify the first due-diligence concern. A reward campaign raises \$30,000 under an all-or-nothing rule and pays a hypothetical 5% platform fee. Calculate funds after that fee. Explain why successful funding does not prove delivery and why an interest-free return to a Kiva-like lender need not mean zero risk or zero cost to the borrower.

**My attempt:**


> [!abstract]- 知识点讲解
> Crowdfunding的分类以出资人实际拿到的权利为准：Donation、Reward、Equity、Debt。平台筹资规则、履约能力与金融回报是不同问题。

> [!tip]- 解题思路
> 先把每个承诺匹配到权利类型，再问资金用途、交付、估值治理或违约回收。

> [!success]- 答案与步骤
> (i) Donation：核资金用途与受益真实性；(ii) Reward：核产品交付和退款；(iii) Equity：核估值、稀释、治理/退出；(iv) Debt：核借款人、期限、违约与回收。
> 费用=30,000×5%=1,500；余28,500尚未扣支付处理及生产/履约成本。达到筹款门槛只证明获得资金，不保证能制造交付。Kiva类出借人不收息仍可能损失本金；借款人也可能向当地合作机构付息或费用。

> [!warning]- 易错点
> 产品预售不自动是股权；“零利息”须说明对哪一方。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q065

### Expected Loss and Contribution Sensitivity

**Question type:** Calculation

**Key Concepts:** <u>Expected Loss</u> · <u>Ranking vs Calibration</u>

**Exam pattern:** Practice A, Section B3; course extension

A one-period loan has EAD \$20,000, PD 3% and LGD 40%. Interest and fee income is \$1,600, funding cost \$600 and operating cost \$300.

(a) Compute expected loss and contribution.

(b) Recompute them if PD rises to 6% with other quantities unchanged.

(c) Find the break-even PD.

(d) Explain two limitations of this simplified calculation.

**My attempt:**


> [!abstract]- 知识点讲解
> EL=PD×LGD×EAD把给定期限的违约概率、违约损失比例和暴露金额连接起来。Contribution是题设收入减所列成本/损失，不等于完整会计净利润或多期信用损失估值。

> [!tip]- 解题思路
> 先算“如果违约会损失多少钱”LGD×EAD，再乘PD；盈亏平衡时令贡献为0反解。

> [!success]- 答案与步骤
> (a) 条件损失=40%×20,000=8,000；EL=3%×8,000=\$240；贡献=1,600−600−300−240=\$460。
> (b) EL=6%×8,000=\$480；贡献=\$220。
> 
> $$
> \mathrm{PD}^*=\frac{1{,}600-600-300}{0.40\times20{,}000}=8.75\%
> $$
> 
> (d) 未建模现金流时点/贴现、资本/税/固定成本；PD/LGD/EAD可随客户、期限及经济环境变动，且要有完整观察期和回收数据。

> [!warning]- 易错点
> PD翻倍不意味着所有公司的净利润必然减半；必须通过具体收入成本结构计算。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q066

### Two Fee Bases and Operating Leverage

**Question type:** Calculation

**Key Concepts:** <u>Fee Timing</u> · <u>Operating Leverage</u> · <u>Business Model</u>

**Exam pattern:** Practice B, Section B3; course application

In a hypothetical institutional-lending platform, the lender funds a \$100,000 loan. The platform deducts a 3% arrangement fee from the advance. Separately, the lender pays a 1% annual servicing fee on average outstanding principal of \$80,000. Ignore all other loan fees. At segment level, revenue rises from \$80m to \$104m and profit before tax from \$12m to \$20m.

(a) Compute borrower cash received, arrangement revenue and annual servicing revenue.

(b) Derive implied net expenses and their growth, revenue growth and profit growth.

(c) Explain why the results do not prove that automation caused all improvement or reveal the exact fee on another loan.

**My attempt:**


> [!abstract]- 知识点讲解
> Fee Timing区分付款人、计费基数和取得时点；本金由资金方提供，不全是平台收入。Operating Leverage表现为收入较费用增长快而利润更快，但费用差额、产品组合和分摊口径需解释。

> [!tip]- 解题思路
> 贷款层画出本金与两类费；分部层用收入减税前利润得到题设隐含费用，再按旧值计算相对增长。

> [!success]- 答案与步骤
> (a) 安排费=100,000×3%=3,000；借款人收97,000。服务费=80,000×1%=800/年，由资金方另付，按平均未偿本金计。
> (b) 隐含费用原68m、新84m；收入增长24÷80=30%；费用增长16÷68=23.5294%；利润增长8÷12=66.6667%。
> (c) 收入增长快于该费用指标与经营杠杆一致，但产品结构、成本分摊等也会改变利润率，不能全归AI。分部覆盖多产品/期限，平均费率也不能替代另一笔贷款的合同报价。

> [!warning]- 易错点
> 隐含费用是本题差额指标，不应未经说明当作某单项会计费用科目。

- [ ] 能独立完成并解释关键机制、单位和限制

---

