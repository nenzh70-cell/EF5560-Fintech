---
title: "EF5560 10 Payment Systems"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 10 | Payment Systems

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/10/Lec10_Payment_Systems.pdf|Lecture 10]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q055

### The Checkout Screen Is Not Settlement

**Question type:** MCQ

**Key Concepts:** <u>Payment Stages</u>

**Exam pattern:** Practice B, Section B3

A shopper sees “payment approved”. The merchant's bank balance will become available later after clearing, settlement and payout arrangements. Which statement is correct?

A. Approval proves that the merchant already has final usable bank cash.

B. Clearing always credits the merchant's bank account immediately.

C. Approval, clearing, settlement and merchant payout are distinct stages.

D. Irrevocable payments eliminate fraud and mistaken-payment recovery concerns.

**My attempt:**


> [!abstract]- 知识点讲解
> Authorization批准指令，Clearing核算义务，Settlement履行资金转移，Payout使商户按安排取得可用资金。这些完成时点可以不同。

> [!tip]- 解题思路
> 识别屏幕提示对应哪一环，再确认谁的哪一个账户已经收到可用资金。

> [!success]- 答案与步骤
> 答案C。批准不是最终到账；处理商还可能安排商户出金。A混同各时点，B误认为清分就是商户银行现金，D忽略不可撤销对误付追偿的影响。支付评价还要查退款、拒付、争议和责任分工。

> [!warning]- 易错点
> “Instant”应说明指即时授权、链上转移、结算还是收款人可花余额。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q056

### Interfaces, Credentials and Financial Claims

**Question type:** MCQ

**Key Concepts:** <u>Rails & Interfaces</u>

**Exam pattern:** Course extension: MCQ style

A phone initiates a payment using NFC and a substitute card credential. Another app stores prepaid value. Which assessment is correct?

A. NFC and card-token credentials describe parts of the interface and security process, not the full monetary claim or settlement rail.

B. NFC itself creates a new currency.

C. A substitute card number gives ownership of an underlying real-world asset.

D. Every prepaid balance is legally identical to an insured bank deposit.

**My attempt:**


> [!abstract]- 知识点讲解
> QR/NFC描述支付发起或凭证交换接口，不直接决定底层轨道、最终性与费率。Card Credential Tokenization降低真实卡号暴露，含义不同于记录资产权利的NFT/RWA tokenization。SVF余额也不自动等于存款。

> [!tip]- 解题思路
> 把界面技术、卡凭证、资金轨道、负债主体四层分开审查。

> [!success]- 答案与步骤
> 答案A。B把通信接口当新货币，C混淆凭证与产权token，D凭充值就推断存款保障。实际应查预付余额发行人、资金保障、提款/兑付规则及所用轨道。

> [!warning]- 易错点
> 熟悉的银行/钱包外观不能代替法律索偿和资金保障核验。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q057

### Three Payment Designs and an Authorized Agent

**Question type:** Short Answer

**Key Concepts:** <u>Network Cases</u> · <u>Open Banking</u> · <u>Business Model</u>

**Exam pattern:** Course extension: short-answer style

Compare an M-Pesa-style agent network, a UPI-style bank-account payment rail, and an Alipay-style conditional-payment arrangement. For each, state the main friction addressed and one remaining constraint. Then design permissions for a third-party agent that reads account data and initiates recurring utility payments through open banking.

**My attempt:**


> [!abstract]- 知识点讲解
> 支付创新可能解决现金兑换、互操作和交易双方信任等不同摩擦。Open Banking允许经授权第三方访问数据/发起指令，资金可仍在银行；授权范围不应由“自动化”一词替代。

> [!tip]- 解题思路
> 每个案例用“问题→机制→边界”三句话；代理权限按读/写、金额、频率、期限和撤销逐项列出。

> [!success]- 答案与步骤
> M-Pesa代理连接现金与电子价值，但代理两种余额都可能短缺；UPI共享银行账户轨道让应用竞争，app不因此另发货币；条件支付/托管缓解买卖信任，仍依赖交付证据、争议和平台责任。
> 代理应仅获所需账户/字段、指定收款人、单笔/周期限额、频率和到期时间；敏感异常需确认，支持撤销与审计，并规定误付责任和纠错。读取信息和发付款应分开授权。

> [!warning]- 易错点
> 更快执行不能替代明确的授权边界，也不消除银行和平台责任。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q058

### Compare the Same Cross-border Outcome

**Question type:** Short Answer

**Key Concepts:** <u>Cross-border Cost</u> · <u>Payment Connect</u> · <u>Payment Stages</u>

**Exam pattern:** Practice B, Section B3

For the same net recipient amount of RMB10,000, Bank A quotes HK\$11,030 all-in and promises same-day available funds only before a 15:00 cutoff. Bank B quotes HK\$10,880 plus HK\$120 FX margin and HK\$80 other fees, with next-business-day processing. The customer submits after A's cutoff.

(a) Compare stated total costs.

(b) What timing information is still missing?

(c) Explain why linking existing systems does not remove FX/AML obligations, and why faster transfer cannot offset a buyer extending invoice terms from 60 to 150 days.

**My attempt:**


> [!abstract]- 知识点讲解
> Cross-border比较要固定净到账金额、币种、账户、资格和期限，纳入FX点差及各层费用。Payment Connect互联既有系统，不自动另发货币或消除监管义务；账期和转账时长是不同资金占用。

> [!tip]- 解题思路
> 先把报价放到同一发送币种；对超时、processing和available funds分别核条款。

> [!success]- 答案与步骤
> (a) A为HK\$11,030；B为10,880+120+80=HK\$11,080，A明确总价低50。
> (b) A过截止后的真正可用时点未知；B只承诺下一营业日处理，未等于可用现金到账。应确认营业日、完整申请、入/出金、中间行及收款资格。
> (c) 互联可减少协调步骤但仍有换汇和身份/反洗钱要求；账期延长150−60=90天，仍产生额外应收融资需求，不能靠几分钟转账消除。

> [!warning]- 易错点
> 不能只比headline fee，也不能据processing推断哪一家保证最快到账。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q059

### Retained Fees and a Fraud Confusion Matrix

**Question type:** Calculation

**Key Concepts:** <u>Processor Economics</u> · <u>Fraud Decision</u>

**Exam pattern:** Practice B, Section B3; course extension

A processor handles a \$2,400 payment, charging the merchant 2.60%, passing 1.50% to the issuer and 0.35% to the network. Its own stated processing and expected fraud costs are \$5 and \$2. Separately, a fraud system flags 100 transactions: 25 are truly fraudulent. There are 40 fraudulent transactions in the complete evaluated sample.

(a) Compute retained fee revenue and contribution after the stated costs.

(b) Compute precision, recall, false positives and false negatives.

(c) Explain why threshold choice needs more than either accuracy statistic.

**My attempt:**


> [!abstract]- 知识点讲解
> 处理商不保留全部商户费。Precision看报警中真欺诈比例；Recall看全部真欺诈中抓到了多少，需完整真值/漏报信息。阈值还影响正常交易误拒、调查和服务成本。

> [!tip]- 解题思路
> 费用先算净留存费率；分类先列TP、FP、FN，再代两个不同分母。

> [!success]- 答案与步骤
> 留存费率=2.60%−1.50%−0.35%=0.75%；留存收入=2,400×0.75%=\$18；扣所述5和2后贡献=\$11，未必是扣全公司固定费用后的净利润。
> TP=25，FP=100−25=75，FN=40−25=15。
> 
> $$
> \mathrm{Precision}=\frac{25}{100}=25\%,\quad \mathrm{Recall}=\frac{25}{40}=62.5\%
> $$
> 
> 阈值应综合漏放损失、误拒交易价值、调查人时/中断和实际净经济结果；统计指标改善不保证商户利润增加。

> [!warning]- 易错点
> 只给100报警和25确认时不能算recall；本题额外给40个全部欺诈才足够。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q060

### BNPL: Revenue, Cash Flow and Credit Loss

**Question type:** Calculation

**Key Concepts:** <u>BNPL</u> · <u>BNPL Example [A-C2]</u>

**Exam pattern:** Practice A, Section C2

A customer makes an HK\$3,000 BNPL purchase. The merchant fee is 5%, withheld from the provider's upfront payment. Expected funding cost is HK\$30, credit loss HK\$65 and servicing cost HK\$25. The customer pays no interest. Ignore all other costs and tax.

(a) Compute merchant proceeds and provider contribution.

(b) Recompute contribution if expected credit loss becomes HK\$100.

(c) Explain why repaid principal is not additional fee revenue and why unchanged purchase volume does not fix profitability.

**My attempt:**


> [!abstract]- 知识点讲解
> BNPL把付款体验与信用安排结合。商户先收到净额，提供方以后收客户本金；前后差额体现商户费，但资金成本、违约损失、服务成本仍由系统承担。

> [!tip]- 解题思路
> 先画时间上的两笔现金流：提供方向商户支付，客户以后还款；再单独计算收入减成本。

> [!success]- 答案与步骤
> 商户费=3,000×5%=HK\$150；商户到账=3,000−150=HK\$2,850。初始贡献=150−30−65−25=HK\$30。
> 新贡献=150−30−100−25=−HK\$5。损失增加35，其他不变所以贡献下降35。
> 收回本金主要是收回此前垫款，不应再加3,000收入；消费者免息不等于商户不付费或提供方没有成本。交易量不变只稳定某些收入基数，无法锁定信用表现。

> [!warning]- 易错点
> 第二问用100替换65，不是同时扣65与100。

- [ ] 能独立完成并解释关键机制、单位和限制

---

