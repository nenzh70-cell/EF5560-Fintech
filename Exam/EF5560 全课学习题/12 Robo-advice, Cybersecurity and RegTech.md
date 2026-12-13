---
title: "EF5560 12 Robo-advice, Cybersecurity & RegTech"
updated: 2026-12-04
tags: [EF5560, Exam, 主动学习]
---

# 12 | Robo-advice, Cybersecurity & RegTech

[返回学习总览与知识点索引](00%20EF5560%20%E5%85%A8%E8%AF%BE%E5%AD%A6%E4%B9%A0%E9%A2%98%E6%80%BB%E8%A7%88.md)

课件：[[EF5560 Fintech/Modules/12/Lec12_Robo_Cybersecurity_and_RegTech.pdf|Lecture 12]] · 原卷：[[EF5560 Fintech/practice_exam_A (1).pdf|Practice A]] / [[EF5560 Fintech/practice_exam_B (1).pdf|Practice B]]

## Q067

### Willingness Does Not Settle Suitability

**Question type:** MCQ

**Key Concepts:** <u>Robo-advice</u> · <u>Willingness vs Capacity</u>

**Exam pattern:** Practice A, Section A14; Practice B, Section A16

A client says that a 25% investment loss would not worry her, but most of the money must pay tuition in eight months. Another client has no near-term cash need and a twenty-year horizon. Which robo-advice response is appropriate?

A. Review the near-term liability and loss capacity, separating required cash from long-term investment funds.

B. Give both clients the same risky allocation because their stated willingness is high.

C. Rely on frequent rebalancing to guarantee tuition money.

D. Use the cheapest equity fund and ignore the eight-month deadline.

**My attempt:**


> [!abstract]- 知识点讲解
> Willingness是主观接受损失的意愿，Capacity是目标、期限、流动性、收入和负债允许承受的能力。Robo流程先问目标/风险/约束，再做组合与持续监控。

> [!tip]- 解题思路
> 把短期必须支付金额从可长期投资资金中分开，再核其他储蓄和目标能否延期。

> [!success]- 答案与步骤
> 答案A。问卷得分不能覆盖已知近期开支约束，应核金额、时点、替代资金和承受能力，再决定配置。B仅看意愿；C把再平衡当本金保证；D用低费率试图抵消资产价格风险。生活事件或答案冲突时还需人工复核。

> [!warning]- 易错点
> Yu’e Bao等钱包渠道的便利不改变底层货币市场基金属性，也不能据界面推断存款保障。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q068

### Resolve a Screening Conflict

**Question type:** MCQ

**Key Concepts:** <u>KYC / AML / Sanctions</u>

**Exam pattern:** Practice A, Section A15

A sanctions tool matches an applicant's name to a listed person, but the dates of birth conflict and the document number is unverified. The bank uses an external identity vendor. Which next action is most appropriate?

A. Reject automatically because a matching name proves identity.

B. Approve automatically because one conflicting field proves a false match.

C. Verify original identifiers, resolve the evidence and document or escalate the decision under the bank's rules.

D. Copy the listed person's document number into the application and let the vendor assume all responsibility.

**My attempt:**


> [!abstract]- 知识点讲解
> KYC核身份与实际控制人；AML Monitoring标记异常供调查；Sanctions Screening比较可能的名单匹配。工具输出是证据/线索，不是自动完成法律事实判断。机构不能把最终责任外包掉。

> [!tip]- 解题思路
> 列出匹配字段、冲突字段和缺失证据，核原始证件并记录可审计的决定；疑点仍在则升级。

> [!success]- 答案与步骤
> 答案C。A把同名当同一人；B把单项冲突当充分排除；D篡造缺失信息且错误转移银行责任。应核多项标识、证件真实性、冲突原因，按规则复核/升级并留痕，不能为解决一例而无依据修改所有阈值。

> [!warning]- 易错点
> Vendor提供核验工具，不表示银行可放弃账户决策责任。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q069

### From an Alert to a Tested Recovery

**Question type:** Short Answer

**Key Concepts:** <u>CIA</u> · <u>Detection & Response</u> · <u>Operational Resilience</u> · <u>Fraud Decision</u>

**Exam pattern:** Practice B, Section B4

A financial firm observes an employee account downloading unusually large files. Later, ransomware encrypts live data and backups controlled by the same administrator credentials. A supplier outage also interrupts a separate payment channel.

(a) Map the issues to confidentiality, integrity and availability without assuming every anomaly is malicious.

(b) Outline an incident-response sequence.

(c) Design a better recovery arrangement and a pilot scorecard for an AI detection tool.

**My attempt:**


> [!abstract]- 知识点讲解
> CIA分别问谁能读取、谁能改动、服务能否使用。异常下载可能合法也可能是账户被盗；供应商故障不必来自攻击。Operational Resilience需要关键服务实际可恢复，而非只留一份同权限备份。

> [!tip]- 解题思路
> 先验证事件，再限制损失；恢复设计需去掉共同失陷点，最后用业务结果检验而非只数报警。

> [!success]- 答案与步骤
> (a) 未授权外流涉及保密性，数据/指令被改涉及完整性，加密和渠道离线影响可用性；下载是否恶意须核设备、权限、日志与外流证据。
> (b) 隔离会话/设备和受损权限、限制进一步损失→调查留证→验证数据/服务恢复→分阶段重开；冻结不等于追回，赔偿承诺不等于恢复提款。
> (c) 备份独立保护、分离凭据、适当离线/不可改保存，定期实际恢复演练并测试人员和供应商。检测试点同时看漏报、误报、调查人时、真实损失和中断；报警减少本身不证明改善。

> [!warning]- 易错点
> “备份复制成功”不是“关键服务已验证能恢复”。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q070

### Audit Two AI-generated Financial Statements

**Question type:** Short Answer

**Key Concepts:** <u>Financial-text AI [L12]</u> · <u>Point-in-time Data</u> · <u>Eligibility & Timing</u> · <u>Answer Structure</u>

**Exam pattern:** Practice B, Sections B1 and B4

A filing first published on 15 April reports revenue of HK\$150 million for the latest year and HK\$125 million for the previous year. An AI record says “Revenue: HK\$150; available at the previous 31 December.” Another AI summary converts “approved business holders; complete requests after the cutoff are processed next business day” into “all token holders receive bank cash the next day.” Identify the errors, calculate revenue growth, specify two further extraction checks, and rewrite the conclusions without inventing missing facts.

**My attempt:**


> [!abstract]- 知识点讲解
> Financial-text AI要核金额/单位、公司与指标/期间、原文依据和实际可用时点。Eligibility与Timing不能在摘要中丢失。好答案用“结论→题设证据→机制→边界”明确为什么错。

> [!tip]- 解题思路
> 逐字对齐原文的数量级、日期、客户范围和动词；每一项判断都对应可追溯证据，不填造未给定的时刻或银行到账承诺。

> [!success]- 答案与步骤
> 收入应为150 million港元，或150,000,000港元；可用时点不能前移到12月31日，应核15 April的准确公开时刻并与下单截止对应。增长率=150÷125−1=20%。另核是集团或分部、全年或季度、营收而非利润，并核公司ID/重述版本。
> 赎回仅面向approved business holders；完整申请过截止后下一营业日处理，不保证所有持有人次日银行现金可用。需保留完整性、营业日、资格与银行结算边界。新增文本特征仍应以相同模型有/无该特征的未来样本比较检验价值。

> [!warning]- 易错点
> 能正确提取数字不等于可以立即用于预测，也不等于可任意扩写条款。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q071

### Rebalancing a Drifted Portfolio

**Question type:** Calculation

**Key Concepts:** <u>Rebalancing</u> · <u>Trading Costs</u> · <u>Robo-advice</u>

**Exam pattern:** Course extension: calculation style

A portfolio is worth \$200,000 before rebalancing. Its target is 40% equities and 60% bonds, but price movements have changed weights to 55% and 45%. Each purchase or sale costs 12 bp. Ignore the tiny effect of fees on the target weights.

(a) Calculate dollar sales and purchases needed.

(b) Calculate total cost in dollars, percent of the portfolio and basis points.

(c) Explain the objective of rebalancing and one reason not to rebalance continuously.

**My attempt:**


> [!abstract]- 知识点讲解
> Rebalancing恢复约定风险配置，不一定依赖预测上涨下跌。换手以当前漂移权重为起点，卖出和买入两边都产生题设费用。

> [!tip]- 解题思路
> 先求当前/目标金额差，再分别计算买卖费，最后用组合价值归一化。

> [!success]- 答案与步骤
> 当前股票110,000、目标80,000，卖30,000；债券当前90,000、目标120,000，买30,000。
> 
> $$
> \mathrm{Cost}=0.0012\times(30{,}000+30{,}000)=72
> $$
> 
> 总成本\$72；占200,000的0.036%，即3.6bp。再平衡把股票风险拉回40%目标，不能保证盈利或满足短期硬性付款。持续小额交易会增加费用，也需结合客户目标/约束变化复核。

> [!warning]- 易错点
> 只算卖出一边会得到错误的\$36；12bp=0.0012。

- [ ] 能独立完成并解释关键机制、单位和限制

---

## Q072

### The AUM Needed to Cover a Robo-adviser's Costs

**Question type:** Calculation

**Key Concepts:** <u>AUM Economics</u> · <u>Robo-advice</u> · <u>Unit Economics</u>

**Exam pattern:** Practice A, Section A16

A robo-adviser charges 0.50% annually on constant AUM. Variable servicing cost is 0.15% of AUM and fixed annual cost is \$700,000. Assume no other revenue or costs.

(a) Find break-even AUM.

(b) Calculate profit at AUM \$250m.

(c) Find the new break-even AUM if the fee falls to 0.40%.

(d) For a \$2,000 account, compute annual fee revenue at 0.50% and explain why low fees do not remove suitability, custody and servicing responsibilities.

**My attempt:**


> [!abstract]- 知识点讲解
> AUM Economics用净费率f−v覆盖固定成本；小账户收入小，但开户、核验、客服、合规存在固定工作量。自动化降低重复工作，不代表服务免费或客户适当性自动成立。

> [!tip]- 解题思路
> 所有费率先转小数，盈亏平衡用固定成本除净费率；降价情景只替换管理费，不把变动成本删除。

> [!success]- 答案与步骤
> 净费率=0.005−0.0015=0.0035。
> 
> $$
> A^*=\frac{F}{f-v},\quad \Pi=(f-v)A-F
> $$
> 
> (a) 700,000÷0.0035=\$200m。
> (b) 0.0035×250m−700,000=\$175,000。
> (c) 新净费率0.004−0.0015=0.0025，盈亏平衡\$280m。
> (d) 年收入=2,000×0.50%=\$10；仍需核客户目标、期限/承受能力、产品与托管、执行/持续监控，必要时人工复核。

> [!warning]- 易错点
> 若f≤v，正的固定成本不能靠增加AUM达到此简化模型的盈亏平衡。

- [ ] 能独立完成并解释关键机制、单位和限制

---

