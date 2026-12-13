---
title: "EF5560 09 Stablecoins & CBDCs"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 09 | Stablecoins & CBDCs

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/9/Lec09_Stablecoins_and_CBDCs.pdf|Lecture 09]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q049

### The Mechanism Behind a Stable Price

**Question type:** MCQ

**Key Concepts:** <u>Stablecoin Structure</u> · <u>Reserve Quality</u>

**Exam pattern:** Practice B, Section A13

Three tokens target a price of one dollar: one holds external cash and short-term assets, one uses excess crypto collateral, and one relies mainly on converting into an affiliated token whose market value can fall. Which analysis is most informative?

A. A historically stable quote makes all three structures equally safe.

B. Inspect reserves or collateral, redemption access, liquidation or conversion rules, and who bears losses.

C. Recording a token on-chain proves that external dollar assets exist.

D. All stablecoins are direct central-bank liabilities.

**My attempt:**


> [!abstract]- 知识点讲解
> Stablecoin Structure由储备/抵押/增发赎回机制支撑，而不是由“曾经接近1”的价格表现定义安全性。三类机制分别暴露于储备可用性、抵押清算与反身性信心风险。

> [!tip]- 解题思路
> 逐项追问谁承诺兑付、用什么资产、谁有资格、何时可变现，避免把目标价格当保证。

> [!success]- 答案与步骤
> 答案B。外部储备型查资产质量、托管、期限与赎回；超额抵押型查oracle、价格跌幅、清算和合约；关联token型查稀释和信心循环。A用过去价格替代机制，C把链上记录当外部储备，D错误认为三类均等同直接央行负债。

> [!warning]- 易错点
> “100%储备”还要问按面值还是市值、是否立即可用。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q050

### The Issuer Matters More Than the App

**Question type:** MCQ

**Key Concepts:** <u>Liability & CBDC</u>

**Exam pattern:** Practice A, Section A11

In a specified teaching design, a retail CBDC is a direct central-bank liability distributed through commercial-bank wallets. A separate ordinary deposit is the commercial bank's liability. Both appear in the same mobile app. Which statement is correct?

A. Both balances must be commercial-bank liabilities because the app belongs to a bank.

B. Every digitally transferred deposit becomes a central-bank liability.

C. Neither balance has an issuer because it is digital.

D. The specified CBDC remains a central-bank claim, while the ordinary deposit remains a bank claim.

**My attempt:**


> [!abstract]- 知识点讲解
> Liability取决于法律/制度安排，不由app品牌决定。Retail与Wholesale区分使用群体；two-tier distribution区分运营分工，不自动改变最终债务人。不同国家/阶段案例须按其条款判断。

> [!tip]- 解题思路
> 先找“谁对余额负债”，再判断谁负责钱包服务；不要将界面、运营者、债务人合并。

> [!success]- 答案与步骤
> 答案D。在明确题设下CBDC债务人为央行，普通存款为商业银行。A由app品牌推错债务人；B错误认为数字指令使存款转央行负债；C把数字形式误认为无债务。题设只是特定设计，不能不核条款就推广到所有数字货币安排。

> [!warning]- 易错点
> 银行运营的钱包仍可能有访问/恢复责任，即使底层货币负债不属于该银行。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q051

### A Death Spiral and Three Different Risks

**Question type:** Short Answer

**Key Concepts:** <u>Death Spiral</u> · <u>Reserve Quality</u> · <u>Stablecoin Structure</u>

**Exam pattern:** Practice B, Section A13; course extension

An algorithmic token can be redeemed by minting an affiliated token. Redemption pressure depresses the affiliated token's price. Separately, a reserve-backed token faces a temporary reserve-bank outage, and an exchange holding customers' tokens is hacked. Explain the feedback loop in the first case and distinguish the latter two cases from market depegging. Identify evidence needed before concluding that holders have suffered permanent credit losses.

**My attempt:**


> [!abstract]- 知识点讲解
> Death Spiral中赎回压力带来关联token增发，稀释/跌价又要求更多增发，形成负反馈循环。储备可用性、托管盗失、市场脱锚是不同层面；市场价格是结果而非完整病因。

> [!tip]- 解题思路
> 为三案例分别画资产/义务和资金可用时点，再问是暂时不可用、资产已经短缺，还是权利不清。

> [!success]- 答案与步骤
> 算法例：赎回→铸造关联token→卖压/稀释→价格更低→兑同一金额需要更多token→信心下降。不能把关联token市值当足额外部美元储备。
> 储备银行离线可能只是现金暂不可调；需核资产存在、市值、银行状况与恢复/替代支付。交易所被盗是托管操作层损失，需核客户隔离、赔偿与索偿；即使发行人储备无损，客户仍可能受损。脱锚本身不能区分这些原因；冻结地址也不等于资产已追回。

> [!warning]- 易错点
> 不能从“价格低于1”直接推出储备全损，也不能从“储备账面足额”保证立即兑现。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q052

### Measure Adoption and Separate Availability

**Question type:** Short Answer

**Key Concepts:** <u>Adoption & Availability</u> · <u>Eligibility & Timing</u>

**Exam pattern:** Practice A, Sections A12-A13; Practice B, Section B4

A wallet reports one million cumulative registrations. In a specified month, 40,000 registered wallets make at least one payment and 20,000 of those make more than one. The wallet app later fails while the ledger operates. A stablecoin summary says: “All holders receive bank cash tomorrow,” but the terms allow only approved business customers and promise next-business-day processing after the cutoff. Evaluate adoption, the outage and the summary separately.

**My attempt:**


> [!abstract]- 知识点讲解
> Adoption需要有明确分母和时期的活跃/复用数据；Availability是能否使用服务，不等于底层资产消失。Eligibility和Processing Time是不同条件，不能省略资格或把处理当到账。

> [!tip]- 解题思路
> 每个结论都绑定证据：活跃率的分母、重复使用的分母、系统在哪一层故障、条款原文承诺了什么。

> [!success]- 答案与步骤
> 活跃占累计注册=40,000÷1m=4%；活跃用户中重复付款比例=20,000÷40,000=50%，但注册分母跨历史，解释时应说明，后续还看留存和补贴退出后使用。
> 钱包故障不证明账本余额消失，也不能说用户仍能正常花钱；要查备用访问与恢复。
> 摘要两处越界：approved business不等于所有持有人，next-business-day processing不等于银行次日现金可用；还需完整申请、截止时点、营业日和银行结算安排。

> [!warning]- 易错点
> 不是看到一个漂亮注册数字，就能断定持续需求；也不能让LLM补造服务承诺。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q053

### Stablecoin Issuer Economics Under Lower Rates

**Question type:** Calculation

**Key Concepts:** <u>Issuer Economics</u>

**Exam pattern:** Course extension: calculation style

An issuer maintains average interest-earning reserves of \$120m. Reserve yield is 4%, distribution partners receive 50% of reserve interest, and other annual costs are \$1.2m. Assume no other revenues or costs and no interest paid directly to token holders.

(a) Calculate profit.

(b) Calculate profit if yield falls to 2% and derive the break-even yield.

(c) Would twice as many transfers necessarily restore profit if reserve balances stay constant?

**My attempt:**


> [!abstract]- 知识点讲解
> Issuer Economics与平均计息储备、收益率、收入分成和成本有关。交易次数可影响某些业务，但不能凭次数翻倍推出储备利息翻倍；发行人收入也不自动成为持币人收益。

> [!tip]- 解题思路
> 先算总储备利息，再分给渠道，最后扣成本；盈亏平衡时令利润为0反解收益率。

> [!success]- 答案与步骤
> 4%时总利息4.8m，分销后2.4m，利润=2.4m−1.2m=\$1.2m。2%时总利息2.4m，分销后1.2m，利润=0。
> 
> $$
> \Pi=By(1-s)-C,\quad y^*=\frac{C}{B(1-s)}
> $$
> 
> 盈亏平衡=1.2m÷(120m×50%)=2%。若余额、费收入假设和成本不变，转账次数加倍本身不会恢复利息利润；还可能增加处理成本。

> [!warning]- 易错点
> 不要把持有120m储备当120m利润，也不要漏扣分销分成。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q054

### Redemption Arbitrage and a CBDC Conversion

**Question type:** Calculation

**Key Concepts:** <u>Redemption vs Sale</u> · <u>Balance-sheet Effect</u>

**Exam pattern:** Practice B, Section A13; course extension

Consider two independent teaching examples.

(a) An eligible business buys 5,000 stablecoins at \$0.985 and redeems them at \$1 each. Total explicit fees are \$20. Compute profit before funding cost and describe two reasons the opportunity may not be immediately executable. Contrast redemption with selling to another holder.

(b) A customer converts \$4m of ordinary bank deposits into a direct central-bank-liability CBDC. Settlement uses the commercial bank's reserves at the central bank. Show the customer's and bank's balance-sheet changes and the immediate effect on bank equity.

**My attempt:**


> [!abstract]- 知识点讲解
> 一级赎回通常减少流通token，二级卖出仅更换持有人；套利受资格、费用、时点及履约影响。CBDC转换改变客户和银行资产负债组成，不等于银行立即损失等额权益。

> [!tip]- 解题思路
> (a) 按现金流算：赎回收入−买入成本−费用。(b) 分别列资产与负债，检查每张表平衡。

> [!success]- 答案与步骤
> (a) 买入成本=5,000×0.985=4,925；赎回5,000；净利润=5,000−4,925−20=\$55。仍可能受最低规模、账户资格、银行截止/周末、资金占用和发行人履约限制。卖给另一持有人不必销毁流通token。
> (b) 客户：银行存款−4m，CBDC+4m；银行：央行准备金资产−4m，客户存款负债−4m，权益当时不变。后续可有融资替代或缩表压力，但不能直接记成4m经营亏损。

> [!warning]- 易错点
> 两小问互相独立；不要把稳定币发行人的储备结构套到题设直接CBDC。

- [ ] 能独立完成并解释关键机制、单位和限制

---

