---
title: "EF5560 06 FinTech & Blockchain"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 06 | FinTech & Blockchain

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/6/Lec06_FinTech_Overview_and_Blockchain.pdf|Lecture 06]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q031

### What a Hash and a Signature Establish

**Question type:** MCQ

**Key Concepts:** <u>Hash & Signature</u> · <u>Financing & Evidence</u>

**Exam pattern:** Practice A, Section B4; Practice B, Section A8

A bank verifies that an invoice hash matches a previously registered hash and that a submission carries a valid signature from a key. Which conclusion is supported without additional evidence?

A. The submitted file matches the registered version, and the specified key signed the message.

B. The goods were certainly delivered and accepted.

C. The signer necessarily had every required corporate and legal approval.

D. The borrower is guaranteed to repay.

**My attempt:**


> [!abstract]- 知识点讲解
> Hash匹配支持文件相对可信登记版本未变；Digital Signature支持某密钥签署和消息完整性。二者都不自动核实原文件真实、货物交付、企业授权范围或偿付能力。

> [!tip]- 解题思路
> 把“文件完整性”“密钥授权”“商业事实”“信用风险”四层拆开。

> [!success]- 答案与步骤
> 答案A。B把不变当真实，C把密钥当商业全权限，D把数字证明当贷款保证。银行仍应核验身份与授权、买方确认/货物流转、争议、已有融资和借款人现金流。

> [!warning]- 易错点
> 同一份真实发票也可能被重复融资；只增加哈希次数不能识别总借款。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q032

### Valid Signatures and Conflicting Transfers

**Question type:** MCQ

**Key Concepts:** <u>Ledger & Consensus</u> · <u>PoW / PoS</u>

**Exam pattern:** Course extension: MCQ style

An account has ten tokens. Its controller signs two transfers of ten tokens each to different recipients. Which statement best explains the role of ledger rules and consensus?

A. Both transfers must settle because both signatures are genuine.

B. Consensus can turn an invalid signature into valid authorization.

C. Validity and ordering rules prevent inconsistent spending, while consensus coordinates an accepted history.

D. A proof-of-stake ledger eliminates custody and asset-price risk.

**My attempt:**


> [!abstract]- 知识点讲解
> Double Spending是同一可用资金被重复花费。两条指令可都有真签名，但余额/顺序规则不能让两笔都花同一资金。Consensus帮助形成被接受的有效历史，不赋予无效记录合法性。

> [!tip]- 解题思路
> 先问授权是否有效，再问余额是否足够及历史顺序如何确定；不要把签名与资金验证合为一项。

> [!success]- 答案与步骤
> 答案C。节点按规则判断可用资金与顺序，共识协调有效历史。A忽略余额，B错误认为共识能修复无效授权，D把PoS质押与免除风险混为一谈。PoW用算力/电力，PoS用质押及奖励惩罚；确认可降低重组风险，但不消除托管和价格风险。

> [!warning]- 易错点
> Blockchain不一定要发行可交易token；普通数据库也可以是ledger。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q033

### Does This Service Need a Shared Ledger?

**Question type:** Short Answer

**Key Concepts:** <u>Business Model</u> · <u>Ledger & Consensus</u> · <u>Shared Ledger Cases</u>

**Exam pattern:** Practice B, Section A8; course extension

Three banks finance exporters and repeatedly reconcile invoice identifiers and outstanding loans. A proposed platform stores only invoice hashes. A separate retailer controls its entire internal stock database.

(a) Explain which setting has a stronger shared-ledger rationale.

(b) Specify the additional shared state and governance needed for the banks.

(c) Relate the proposal to two course cases and identify a commercial adoption risk.

**My attempt:**


> [!abstract]- 知识点讲解
> Shared Ledger的价值在多个独立参与者协调同一状态，而不仅是保存文件。金融产品还分客户界面、服务、资金/数据轨道和治理层，须明确谁更新、谁承担责任。

> [!tip]- 解题思路
> 先找跨机构对账摩擦，再设计“记录什么、谁能改、怎么纠错、谁付钱”；最后问参与者是否有动机加入。

> [!success]- 答案与步骤
> (a) 三家独立银行共享应收融资状态更有理由；单一可信零售商的内部流程可能普通数据库更简单。
> (b) 需共同应收ID、未偿融资/偿还状态、及时更新和覆盖范围；约定访问权限、授权、隐私、纠错、责任和争议处理。
> (c) SAFE类案例关注贸易及重复融资，电子发票案例关注同一ID/报销状态；Kinexys或DLR体现资金/抵押品协调。TradeLens类经验提示参与激励和治理不足可使技术可行的网络仍难持续。

> [!warning]- 易错点
> 只让更多机构查看哈希，不等于它们已完整上报融资。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q034

### A Faster Pilot Is Not a Causal Credit Result

**Question type:** Short Answer

**Key Concepts:** <u>Causal Limits</u>

**Exam pattern:** Practice B, Section A9

After a shared-ledger pilot, average processing time falls from 50 to 30 minutes and reconciliation cases fall from 10% to 6%. Default frequency rises from 2.0% to 2.2%. There is no control group and borrower composition changes.

(a) Calculate the relative time reduction and the percentage-point changes.

(b) State what can be concluded.

(c) Propose evidence for a stronger evaluation.

**My attempt:**


> [!abstract]- 知识点讲解
> Relative Change用差额除旧值，Percentage-point Change直接相减百分比。效率、信用损失、净经济价值和因果效果是不同层次。

> [!tip]- 解题思路
> 先把描述性算术做好，再检查有没有同时期对照及可比客户；不要从机制名称跳到因果结论。

> [!success]- 答案与步骤
> (a) 时间减少(50−30)÷50=40%；对账率下降4个百分点；违约率上升0.2个百分点。
> (b) 样本里处理指标改善，既不能证明技术导致改善，也不能证明降低信用风险；违约上升也未必由平台造成。还缺贷款金额/LGD，不能说违约变化必定抵消节约。
> (c) 对照同期相近产品/客户，记录实施与人员变化；核对完整贷款观察期、损失金额、实施与运营成本、每单净节约。

> [!warning]- 易错点
> 10%到6%是下降4个百分点，或相对下降40%，不是下降4%。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q035

### Transaction Volume, Revenue and Profit

**Question type:** Calculation

**Key Concepts:** <u>Business Model</u> · <u>Unit Economics</u>

**Exam pattern:** Course extension: calculation style

A platform processes 200,000 transactions per month, averaging \$50 each. Its fee is 0.40% of value. Monthly fixed costs are \$12,000 and variable processing cost is \$0.08 per transaction. Assume no other costs.

(a) Calculate volume, revenue, total cost, profit and average processing cost.

(b) Find break-even transaction count if ticket size and fee remain fixed.

(c) Explain why doubling volume need not double profit in practice.

**My attempt:**


> [!abstract]- 知识点讲解
> Unit Economics将交易额转为费收入，再扣固定与变动成本。平均成本随规模变化，因为固定成本被更多交易分摊；但真实风险和容量成本未必固定。

> [!tip]- 解题思路
> 把每笔收入先算成钱：均额×费率；与每笔变动成本相减得到单位贡献，再覆盖固定成本。

> [!success]- 答案与步骤
> 交易额=200,000×50=\$10m；收入=\$40,000。变动成本=\$16,000，总成本=\$28,000，利润=\$12,000；平均处理成本=28,000÷200,000=\$0.14。
> 每笔费收入=\$0.20，单位贡献=\$0.12。
> 
> $$
> N^*=\frac{12{,}000}{0.20-0.08}=100{,}000
> $$
> 
> 在给定简化下翻倍规模会使利润变为\$36,000，并非翻倍；现实还可能改变均额、费率、欺诈损失、客服和系统容量成本。

> [!warning]- 易错点
> \$10m交易额不是平台收入；盈亏平衡分母是单位贡献而非全部费收入。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q036

### Financing Capacity and Simple Payback

**Question type:** Calculation

**Key Concepts:** <u>Financing & Evidence</u> · <u>Hash & Signature</u>

**Exam pattern:** Practice A, Section B4

A receivable has face value RMB3m and an aggregate financing cap of 75%. Existing financing is RMB1.8m, all accurately recorded.

(a) Find remaining capacity.

(b) Calculate simple interest on a new RMB300,000 loan for 90 days at 8% annually using a 360-day basis.

(c) A platform investment costs RMB360,000 and saves RMB120,000 net per year. Find simple payback.

(d) State limitations of the capacity and payback calculations.

**My attempt:**


> [!abstract]- 知识点讲解
> 融资上限约束所有贷款合计，不是每家银行各享有一份上限。简单利息需日基准；Simple Payback只比较投入与年度净节约，不处理时间价值或后续现金流分布。

> [!tip]- 解题思路
> 总允许金额减全部占用；利息的90天先转成年份比例；回收期金额单位一致后相除。

> [!success]- 答案与步骤
> (a) 3m×75%−1.8m=RMB450,000，所以拟新增300,000未超题设上限。
> (b) 300,000×8%×(90/360)=RMB6,000。
> (c) 360,000÷120,000=3年。
> (d) 容量依赖完整及时的所有融资记录，不证明货物已交付或贷款能回收；payback未贴现，也未评价三年后现金流、风险及节约能否持续。

> [!warning]- 易错点
> 若已有融资遗漏，45万元只是基于不完整记录的数字，不能安全当真实余额。

- [ ] 能独立完成并解释关键机制、单位和限制

---

