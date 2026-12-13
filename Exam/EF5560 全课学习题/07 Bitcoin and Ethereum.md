---
title: "EF5560 07 Bitcoin & Ethereum"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 07 | Bitcoin & Ethereum

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/7/Lec07_Bitcoin_and_Ethereum.pdf|Lecture 07]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q037

### Shared History, Separate Networks

**Question type:** MCQ

**Key Concepts:** <u>BTC vs ETH</u> · <u>Fork</u> · <u>PoW / PoS</u>

**Exam pattern:** Practice A, Section A8

Two crypto networks share history before a fork and then apply different validation rules. A student also compares Bitcoin's supply schedule with Ethereum's issuance and fee burning. Which statement is correct?

A. A common pre-fork history fixes the two assets at the same later price.

B. Holding either asset creates a contractual claim on all miners in both networks.

C. Ethereum supply must decline in every period because fees can be burned.

D. Post-fork histories and prices may diverge, and supply rules do not guarantee demand.

**My attempt:**


> [!abstract]- 知识点讲解
> Fork后可以有独立历史和市场价格。BTC的补贴按区块高度递减、协议总量趋近21m；ETH净供给由发行减销毁决定，不保证每期通缩。稀缺规则不保证需求或购买力。

> [!tip]- 解题思路
> 区分历史共同性、之后规则、供给机制和投资者合同权利。

> [!success]- 答案与步骤
> 答案D。A把共用旧账本当价格绑定；B凭空创造另一链的矿工收入索偿；C把ETH销毁机制写成任何时期都通缩。Bitcoin以PoW、Ethereum课程例以PoS讨论安全资源；不同网络代币不自动共享经济权利。

> [!warning]- 易错点
> BTC减半触发条件是210,000个区块，不是每个固定日历四年日。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q038

### An Offline Wallet and a Frozen Exchange

**Question type:** MCQ

**Key Concepts:** <u>Wallet & Custody</u>

**Exam pattern:** Practice A, Sections A7 and A13

A self-custody wallet app is offline while its blockchain operates. Separately, a centralized exchange suspends withdrawals and advertises a large cold-wallet balance. Which investigation best separates the relevant risks?

A. Both events prove that every underlying asset has disappeared.

B. Check alternative key-based access for the wallet, and custody terms, segregation and liabilities for the exchange.

C. A large exchange wallet proves full repayment to every customer.

D. A spot ETF always gives each shareholder an unrestricted right to withdraw coins.

**My attempt:**


> [!abstract]- 知识点讲解
> 钱包管理密钥或访问接口，链上余额不会因某app离线自动消失。托管平台的可回收性则取决于合同、资产隔离、受限资产和其他负债/索偿，不只是链上看见的总额。

> [!tip]- 解题思路
> 先确认谁持密钥和用户持有什么权利，再分别检查访问恢复与托管偿付。

> [!success]- 答案与步骤
> 答案B。A把不可用当财产消灭；C拿可见资产替代完整资产负债与客户权利审查；D把ETF份额误当直接提币权。自托管仍须防丢密钥/恶意签名，ETF还存在费用、价差和底层价格风险。

> [!warning]- 易错点
> 冷钱包降低某些在线攻击面，却不确定客户法律优先权。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q039

### Correct Code, Incorrect External Information

**Question type:** Short Answer

**Key Concepts:** <u>Smart Contract & Oracle</u> · <u>Gas & Layer 2</u>

**Exam pattern:** Course extension: short-answer style

A smart contract releases trade finance when an oracle reports delivery. A compromised oracle falsely reports delivery, and the contract executes exactly as written. The transaction uses an Ethereum rollup.

(a) Identify the failure.

(b) Propose controls beyond code correctness.

(c) Explain base fees, tips and one benefit and one remaining risk of Layer 2.

**My attempt:**


> [!abstract]- 知识点讲解
> Smart Contract按被调用时的代码与输入执行；Oracle将链外信息送入链上，错误输入可产生正确执行的错误业务结果。Layer 2批处理可分摊成本，但不自动消除外部数据与提款依赖。

> [!tip]- 解题思路
> 沿“现实事实→数据来源→授权输入→合约执行→资金回收”找边界，不要只核代码是否报错。

> [!success]- 答案与步骤
> (a) 失败在外部交付信息/来源控制，不是凭执行成功就能确认交货；合约也不会无交易触发而自行持续执行。
> (b) 独立交付核验、oracle权限/多源确认、异常阈值、暂停与争议流程、审计日志及责任分工。
> (c) Ethereum base fee按机制销毁，tip等给验证者，用户gas不全部为验证者收入。Rollup可批量分摊处理/结算成本，但仍查服务商、证明/结算安排、提款时延和桥接风险。

> [!warning]- 易错点
> 自动付款完成不等于链外货物或法律权利真实成立。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q040

### Mining Revenue and Staking Value

**Question type:** Calculation

**Key Concepts:** <u>Mining & Staking</u> · <u>BTC vs ETH</u>

**Exam pattern:** Course extension: calculation style

A miner earns \$120,000 per month: 75% from subsidy and 25% from transaction fees.

(a) If only the subsidy halves, compute new revenue and the percentage decline.

(b) A separate ETH investor earns 5% more coins through staking while the dollar price falls 15%. Compute dollar return.

(c) Name two reasons why these calculations do not determine realized profit or risk.

**My attempt:**


> [!abstract]- 知识点讲解
> Mining Revenue含补贴与交易费，减半只直接作用于补贴。Staking以币计的数量增长与法币计的价格变化相乘，不能简单把百分数相加。

> [!tip]- 解题思路
> 先拆收入来源；质押另算“期末币数倍数×期末价格倍数”。

> [!success]- 答案与步骤
> (a) 原补贴90,000、费用30,000；新收入45,000+30,000=\$75,000，减少45,000÷120,000=37.5%。
> 
> $$
> 1+R_{\mathrm{USD}}=(1+g_{\mathrm{coins}})(1+R_{\mathrm{price}})
> $$
> 
> (b) 1.05×0.85−1=−10.75%。
> (c) 矿工利润还扣电力/硬件，且币价、算力份额、费收入可变；质押还涉及罚没、服务商、退出/流动性及费用风险。

> [!warning]- 易错点
> 总收入不是自动减50%；5%−15%=−10%漏掉交叉项。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q041

### Issuing Shares Above or Below NAV

**Question type:** Calculation

**Key Concepts:** <u>NAV & Share Issuance</u> · <u>Ownership vs Value</u>

**Exam pattern:** Practice B, Section C2

A company has \$90m of crypto assets, no liabilities or preferred claims, and 6m common shares. Consider two separate scenarios starting from this same position. It issues 2m shares at either \$18 or \$12 and invests all proceeds without fees or price changes.

(a) Compute initial NAV per share and post-issue NAV per share in each scenario.

(b) Compute old shareholders' ownership percentage.

(c) Explain why market price and NAV need not move together.

**My attempt:**


> [!abstract]- 知识点讲解
> NAV先扣负债与优先权利，再除普通股数。增发是否稀释每股NAV取决于发行价相对旧NAV，而非仅看股数增加；持股比例稀释和每股价值稀释不同。

> [!tip]- 解题思路
> 两情景分别重回原始90m/6m；新增现金加入资产，新增股数加入分母。

> [!success]- 答案与步骤
> 初始每股NAV=90m÷6m=\$15。
> 
> $$
> v_{\mathrm{new}}=\frac{V+nP}{N+n}
> $$
> 
> \$18发行：新资产126m、新股数8m，NAV=\$15.75，增5%。\$12发行：新资产114m、股数8m，NAV=\$14.25，减5%。旧股东比例均为6÷8=75%。
> 市场股价含溢/折价与预期，不保证等于NAV；未实现币价上涨不是付息现金，股价下跌也不自动触发强制卖币，须看债务、抵押、到期和管理决策。

> [!warning]- 易错点
> 不能先完成18元发行，再在那个结果上叠加12元情景。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q042

### Three AMM Prices and LP Fee Income

**Question type:** Calculation

**Key Concepts:** <u>AMM</u> · <u>LP Revenue</u>

**Exam pattern:** Course extension: calculation style

A constant-product pool initially holds 50 ETH and 100,000 USDC. Ignore swap fees and gas for parts

(a) and (b). A trader buys 5 ETH from the pool.

(a) Calculate USDC paid, average execution price and final marginal price.

(b) Explain why these differ from the initial price.

(c) In a separate fee-income example, monthly volume is \$3m, the fee rate is 0.20%, and an LP owns 4% of the pool. Compute fee income and explain why it is not total investment profit.

**My attempt:**


> [!abstract]- 知识点讲解
> AMM常数乘积xy=k使储备比例随交易改变。初始边际价、整笔均价、交易后边际价不同；LP费收入之外还承担池内资产价值变化及相对持有的损益。

> [!tip]- 解题思路
> 先固定k、扣掉买走的ETH，再解新USDC余额；“付款”是新旧USDC差额。

> [!success]- 答案与步骤
> k=50×100,000=5,000,000；新ETH=45，新USDC=5,000,000÷45=111,111.11。
> 
> $$
> \Delta y=\frac{k}{x-\Delta x}-y,\quad p_{\mathrm{avg}}=\frac{\Delta y}{\Delta x}
> $$
> 
> 付款11,111.11 USDC；均价2,222.22 USDC/ETH；终价=111,111.11÷45=2,469.14。初价为2,000；买入不断减少ETH储备，提高后续边际价。
> (c) 3m×0.20%×4%=\$240。费用只是收入一部分，不能当LP净利润。

> [!warning]- 易错点
> 不能用初价2,000乘5当精确支付额；该费收入例与无费换币例是独立情景。

- [ ] 能独立完成并解释关键机制、单位和限制

---

