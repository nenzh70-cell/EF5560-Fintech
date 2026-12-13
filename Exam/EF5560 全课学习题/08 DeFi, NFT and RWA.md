---
title: "EF5560 08 DeFi, NFT & RWA"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 08 | DeFi, NFT & RWA

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/8/Lec08_DeFi_NFT_and_RWA.pdf|Lecture 08]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q043

### A Token Is Not the Whole Legal Package

**Question type:** MCQ

**Key Concepts:** <u>Rights & Tokenization</u>

**Exam pattern:** Practice A, Section A10; Practice B, Section A12

An NFT's metadata link breaks. A separate gold token claims physical backing, but no custody evidence or redemption contract is available. Which assessment best separates the issues?

A. Review token control, media access, custody evidence and contractual rights separately.

B. The broken link automatically erases all past NFT transfers.

C. A token balance proves full copyright and ownership of any advertised physical asset.

D. More token transfers establish larger physical gold reserves.

**My attempt:**


> [!abstract]- 知识点讲解
> NFT有token控制、媒体存储/访问、合同版权等层次。RWA可对应直接产权、载体索偿或价格敞口；链上记录不能独自确证链外资产存在和法律可执行权。

> [!tip]- 解题思路
> 分别问“我控制什么记录”“底层物在哪里”“合同允许做什么”。

> [!success]- 答案与步骤
> 答案A。B把链接失败误认为自动取消链上历史；C把token控制当版权/金条权；D把转账活动当实物证据。黄金需核托管记录、独立实物证明及持有人赎回资格、数量与费用；NFT版权须看明确许可。

> [!warning]- 易错点
> 成交价高、转账频繁或与BTC比价，都不能替代产权与资产核验。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q044

### TVL, Voting Power and Bridges

**Question type:** MCQ

**Key Concepts:** <u>TVL & Governance</u>

**Exam pattern:** Course extension: MCQ style

A user deposits \$100 in Protocol A, borrows \$60 and deposits that \$60 in Protocol B. A DAO allocates votes by tokens, and a bridge relies on locked assets and validators. Which combined statement is correct?

A. Combined TVL of \$160 proves \$160 of profit.

B. A DAO necessarily gives one vote to each human participant.

C. TVL can double-count reused capital, while voting and bridge risks depend on their rules.

D. Moving through a bridge removes custody and validation risk.

**My attempt:**


> [!abstract]- 知识点讲解
> TVL可因跨协议循环而重复统计；治理投票的计权规则决定权力，不一定一人一票；桥接资产依赖锁仓与验证，跨链并非凭空去除风险。

> [!tip]- 解题思路
> 追踪最初外部资本、之后借款再存入，再核治理和桥的实际控制机制。

> [!success]- 答案与步骤
> 答案C。两个协议TVL可显示160，但外部原始投入仍100，不能算160净新增资本或现金。A把TVL当利润；B把DAO标签当平等投票保证；D忽略桥的锁定资产和验证依赖。持60票者可以在简单多数规则下胜过40名各1票者。

> [!warning]- 易错点
> 供应余额还可能已借出，TVL也不等于立即可提金额。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q045

### Tokenized Cash Flows and Executable Liquidity

**Question type:** Short Answer

**Key Concepts:** <u>Cash Flow & Liquidity</u> · <u>Rights & Tokenization</u>

**Exam pattern:** Practice A, Section A9; Practice B, Sections A10-A11

A tokenized money-market fund has unchanged underlying holdings but ten times more token transfers. NAV is \$50 per unit; the executable weekend bid is \$49.80. An investor sells 1,200 units with no fees.

(a) Explain the source of fund income.

(b) Compute proceeds and the NAV discount in percent and basis points.

(c) Distinguish secondary trading, primary redemption and delivery-versus-payment. Does tokenizing a government bond change its debtor?

**My attempt:**


> [!abstract]- 知识点讲解
> Cash Flow来自基础资产扣费用；交易记录方式不创造额外利息。24/7可转让是二级流动性安排，不保证按NAV随时一级赎回。DvP联动券款，不消灭发行人信用风险。

> [!tip]- 解题思路
> 先辨认收入来源，再用实际买方bid计算卖出价款，最后拆开交易、赎回和法律债务人。

> [!success]- 答案与步骤
> (a) 基础短期证券/存款产生收入，基金扣费后归份额持有人，转账量本身不提高资产收益。
> (b) 卖出所得=1,200×49.80=\$59,760；NAV对应60,000，少240；折价=(50−49.80)÷50=0.40%=40bp。
> (c) 二级卖出需买方报价；一级赎回需满足资格、时段及条款。DvP减少券款不同步风险，不使发行人免违约。政府债的债务人仍为政府，平台不因代币化变为付息债务人；绿色债也不自动成为项目股权。

> [!warning]- 易错点
> 不能用NAV50假定实际收到60,000。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q046

### Savings Payments and Collateral Buffers

**Question type:** Calculation

**Key Concepts:** <u>Sky</u>

**Exam pattern:** Course extension: calculation style

A Sky-like teaching system earns \$7m from collateral-related activity and \$5m from other assets, with \$3m operating costs. Savings claims total \$300m.

(a) Find the sustainable payment rate using only these stated net revenues.

(b) Find the shortfall if the system pays 4%.

(c) A separate vault has collateral worth \$180 and debt \$100, with minimum collateral ratio 150%. Calculate the ratio after a 20% collateral-price fall and distinguish liquidation from insolvency.

**My attempt:**


> [!abstract]- 知识点讲解
> 储蓄支付率需由底层收入或明确补贴支持，治理设定不能保证收入。超额抵押稳定币的铸造、储蓄索偿、治理权不同；清算阈值可以早于资产低于债务的时点。

> [!tip]- 解题思路
> 先扣成本再除储蓄余额；抵押情景只改变资产价值，债务暂不变。

> [!success]- 答案与步骤
> (a) 可分配收入=7m+5m−3m=9m；收支平衡支付率=9m÷300m=3%。
> (b) 4%需12m，缺口3m需额外收入、储备或补贴，不能称永久自给。
> (c) 新抵押=180×80%=144；抵押率144÷100=144%，低于150%可能触发清算。资产仍高于债务，权益44为正，因此尚未等同于资不抵债。抵押铸币也不同于从Aave式池借已有币。

> [!warning]- 易错点
> 支付率不是无风险承诺；“有正净资产”并不能阻止按规则清算。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q047

### Health Factor and a Liquidation Bonus

**Question type:** Calculation

**Key Concepts:** <u>Aave & Liquidation</u> · <u>Liquidation Payment</u>

**Exam pattern:** Course extension: calculation style

An existing loan has 8 ETH collateral and debt of 12,000 USDC after market-price movements. The maximum initial LTV is 60% and the liquidation threshold LT is 80%. Ignore interest changes.

(a) At ETH price 2,000, calculate LTV and HF, and assess further borrowing.

(b) Find the price where HF=1.

(c) At price 1,800, a liquidator repays 3,000 USDC for a 5% bonus. Compute ETH received, remaining debt and collateral, new HF and the borrower's equity loss. Keep price constant during liquidation.

**My attempt:**


> [!abstract]- 知识点讲解
> LTV限制初始借款；HF用清算阈值衡量安全缓冲，HF<1可清算。清算人代还债务并取得带奖励的抵押品，借款人净权益减少奖励及其他费用。

> [!tip]- 解题思路
> 分别算V、D、LT；找临界价时令8×P×80%÷12,000=1。清算后必须同时更新抵押和债务。

> [!success]- 答案与步骤
> (a) V=16,000；LTV=75%，HF=16,000×80%÷12,000=1.0667。已高于初始60%上限，不能继续增借，但HF尚大于1。
> 
> $$
> \mathrm{HF}=\frac{V\times\mathrm{LT}}D,\quad P^*=\frac{D}{8\times\mathrm{LT}}
> $$
> 
> (b) 临界价=1,875。
> (c) 清算前V=14,400，HF=0.96；得币=3,000×1.05÷1,800=1.75ETH。余6.25ETH=11,250，债9,000；新HF=1。权益从2,400变2,250，损失150奖金。

> [!warning]- 易错点
> 初始60%上限不能代入HF阈值；HF=1在本题规则下是边界，不是小于1。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q048

### Yield Is Not Immediately Available Cash

**Question type:** Calculation

**Key Concepts:** <u>Supply Yield & Risk</u>

**Exam pattern:** Course extension: calculation style

A lending pool has supplied balances of \$2m, loans of \$1.5m, a 6% annual borrower rate and a 20% protocol reserve share of interest. Ignore compounding.

(a) Compute utilization, annual supplier rate, borrower interest and protocol/supplier allocations.

(b) If suppliers request \$0.8m at once and no loans are repaid immediately, calculate the cash shortfall.

(c) Separately, collateral can be sold for \$95, sale costs are \$5, and debt is \$100. Calculate the credit shortfall.

**My attempt:**


> [!abstract]- 知识点讲解
> 供应利率取决于实际借出比例和利息分成，而不是直接等于借款利率。Liquidity Risk是现在没现金支付；Credit Loss是最终回收不足，两者可分别发生。

> [!tip]- 解题思路
> 将收益率、年度利息金额、当下现金三本账分开算。

> [!success]- 答案与步骤
> u=1.5m÷2m=75%；供应利率≈75%×6%×80%=3.6%。借款利息90,000；协议留存18,000，供应者72,000，除2m仍为3.6%。
> 
> $$
> r_s\approx u\times r_b\times(1-f)
> $$
> 
> 池内现金=2m−1.5m=0.5m，面对0.8m提款短缺0.3m，即使所有借款暂未违约也可能受限。独立信用例可回收95−5=90，债100，损失缺口10。

> [!warning]- 易错点
> 不能用2m供应账面余额回答“现在能提多少现金”。

- [ ] 能独立完成并解释关键机制、单位和限制

---

