# Accurate for Whom

**Measuring and testing an AI system for bias, and deciding what the numbers mean: a unit on method**

Son-U Michael Paik · Founder, GRC Solutions Korea

17 December 2026

**Starting point.** A vendor sends a bias report on a screening model. It shows that the model is more accurate for the group it selects least often, and presents that as good news. Both statements can be true at once, and the second does not follow from the first. This unit is about reading numbers like these before they reach a board paper: which gap matters, which label the numbers rest on and who decided the trade-off that no model can avoid.

**For:** the owner of an AI system that sorts, scores or selects people; the governance, risk management and compliance lead who commissions or reviews a bias test; and internal audit. The unit uses a little algebra and one worked table. Nothing in it needs more than a spreadsheet.

**What this unit is and is not.** It is a method for one task: deciding which fairness measure fits a use, running the test so that its result can be trusted and reading someone else's test critically. It is not a statement of law and it states no legal threshold. Legal tests for discrimination differ by jurisdiction and by use (employment, credit, housing, services), and none of their numeric benchmarks is stated here. [*AI Governance for Boards*](https://github.com/rolldabones/ai-governance-for-boards) is this account's statement of the law for the EU, the United States and Korea. Confirm the legal test with counsel before any number is read against it. The unit adds no doctrine, step, gate, tier or form to this account. It is the companion to [*The Row and the Reason*](the-row-and-the-reason.md), which decides which groups and which harms a bias test should look at.

**How to use it.** Read Sections 1 to 6 once (about 40 minutes). Work the table in Section 4 by hand or in a spreadsheet (20 minutes). Use Section 8 the next time a bias report lands on your desk.

## In brief

1. A metric can show that a gap exists. Only the legal analysis, with its defenses, decides whether the gap is unlawful. Keep the two apart in every report.
2. Name the error that harms the person before running any number. In a hiring screen it is the false negative; in a fraud flag or a watch list it is the false positive.
3. When base rates differ between groups, a model that makes false positives cannot, outside degenerate cases, equalize predictive value and both error rates at once. The choice among fairness criteria is a decision, made in advance by a named person, not a toolkit default.
4. The data decide before the metric does. Which label stands for the outcome, which group labels exist and which records enter the test settle most of what a fairness number can show.
5. A mitigation that changes outcomes by group at the moment of decision can itself be unlawful. In US employment, Title VII makes it unlawful, in selecting or referring applicants or candidates for employment or promotion, to adjust the scores of employment related tests, use different cutoffs for them or otherwise alter their results by race, color, religion, sex or national origin (Section 7).

## Contents

1. What bias is, for governance purposes
2. Where bias enters a system
3. The quantities, and which error matters
4. One worked example
5. The trade-off no model escapes
6. Running a test that can be trusted
7. Mitigation and its limits
8. Reading someone else's bias report

Sources · Related Academy reading

## 1. What bias is, for governance purposes

The word carries three meanings, and a report that mixes them misleads.

- **Statistical sense.** Systematic error, as opposed to random error that averages out. It needs no prejudice and no intent.
- **Harm sense.** A system disadvantages a group when its errors or outcomes fall on that group more often or more heavily, whatever the cause. This is the sense the law and an impact assessment care about.
- **The engineering term.** The constant added inside a linear model or a neural unit is conventionally called the "bias". It has nothing to do with discrimination. I call it the offset to keep it out of governance documents.

Bias becomes a governance problem when a systematic difference in error or outcome falls on identifiable people without a justification that survives scrutiny.

The National Institute of Standards and Technology (NIST) gives the US federal reference for sorting the problem. Its Special Publication 1270 identifies three categories of bias in AI (systemic, statistical and human) and three broad challenges for mitigating it: datasets, human factors and testing and evaluation. It also says, in so many words, that it is not possible to achieve zero risk of bias in an AI system ([NIST SP 1270, *Towards a Standard for Identifying and Managing Bias in Artificial Intelligence*, March 2022](https://doi.org/10.6028/NIST.SP.1270)).

| Category | What it is | Where an assessor meets it |
|---|---|---|
| Systemic | Procedures and practices of institutions that advantage some groups and disadvantage others, with or without conscious prejudice | Historical labels; applicant pools; who framed the problem |
| Statistical and computational | Errors that arise when the sample does not represent the population | Training and test sets; proxies; metrics |
| Human | Systematic errors in how people perceive information, including AI output | Labeling; design choices; how reviewers act on outputs |

Two further points from the same publication bear on every test. It is not meaningful to assign bias to a model or algorithm without knowing the task it is used for. And debiasing methods fall into three families: changing the data before training, changing the learning algorithm and changing the outputs afterwards (Section 7).

Keep **aggregate harm** and **differential harm** on separate rows. An invented example: a benefits office replaces manual fraud referrals with a model, and false accusations fall by half overall, but the ones that remain now concentrate in two postcodes. Aggregate harm went down; differential harm appeared. A report that records only the first number misses the second.

## 2. Where bias enters a system

A working map. Each entry point is a place to look, not a finding.

| Entry point | Mechanism | What to ask |
|---|---|---|
| Target or label | The label measures something other than what the decision is about | What is the model trained to predict, and is that what the decision needs? |
| Sample | The training or test data does not look like the people the system will meet | Who is in the data, and who is missing? |
| Capture conditions | Image or record quality differs by setting and by group | Were the test conditions the use conditions? |
| Aggregation | A pooled figure hides a subgroup | Is every group and every intersection reported? |
| Explicit rule | A protected trait, or a cut on it, is written into the decision logic | Is any protected trait an input or a rule? |
| Threshold | Where a score is cut moves the balance between error types | Was the deployed threshold tested? |
| Human use | People act on outputs with more confidence than the outputs deserve | What do reviewers actually do with a flag? |
| Feedback | Outputs shape the data the next model learns from | Does the system train on its own decisions? |

The first row is the one most often missed, because a model that predicts its label well looks accurate. The standard example is a health-system algorithm that predicted health care costs in place of health need, so that patients from a group with less access to care were sicker at the same score; [*The Row and the Reason*](the-row-and-the-reason.md), Section 7, sets out the record.

**How protected traits reach a model.** Three routes:

- **Directly,** as an input or a written rule.
- **By proxy,** through inputs that correlate with the trait: postcode, school, gaps in employment, first name, a face image, device type.
- **Through the group labels themselves,** which may be self-reported, recorded by an institution or inferred, each with its own error.

Deleting the protected attribute from the inputs proves nothing. A practical screen: train a simple model to predict the protected attribute from the other inputs. If it can, the proxies are there, and the deletion has only made them harder to see.

**Sampling error is not the whole uncertainty.** An error bar measures sampling noise. It says nothing about whether the sample came from the population the system will meet. An invented example: a vendor validates a video-interview tool on volunteers recruited online, who record at home with good cameras; the buyer deploys it in branch offices where candidates share a room and a laptop. The validation intervals are narrow and correct for the volunteers. They do not cover the shift to branch conditions, which falls hardest on candidates who cannot record at home. Report the sampling error, then state in words the known differences between test conditions and use conditions, and which groups they affect.

## 3. The quantities, and which error matters

The quantities below are standard. Every group fairness metric fixes one of them to be equal across groups, so choosing the quantity is a normative decision that belongs to a named owner.

Within one group, count four outcomes: true positives (TP), false negatives (FN), false positives (FP) and true negatives (TN). "Positive" means the system gave the decision it exists to give: selected, flagged, labeled high risk.

| Quantity | Formula | Meaning |
|---|---|---|
| Selection rate | (TP + FP) / n | Share of the group receiving the positive decision |
| True positive rate | TP / (TP + FN) | Share of people who truly are positive that the system catches |
| False negative rate | FN / (TP + FN) | Share of truly positive people the system misses |
| False positive rate | FP / (FP + TN) | Share of truly negative people the system wrongly flags |
| Positive predictive value | TP / (TP + FP) | How often a positive decision is right |
| Accuracy | (TP + TN) / n | Share of all decisions that are right |

Three families of fairness criteria follow from them:

- **Decisions only** (no ground truth needed): equal selection rates, usually reported as an *impact ratio*, the group's selection rate divided by the highest group's rate, or as a *statistical parity difference*, the gap between the two rates.
- **Error rates** (ground truth needed): *equal opportunity* asks for equal true positive rates across groups; *equalized odds* asks for equal true positive and equal false positive rates. Hardt, Price and Srebro introduced both and showed how to adjust a trained predictor to meet them ([*Equality of Opportunity in Supervised Learning*, 2016](https://arxiv.org/abs/1610.02413)).
- **Predictions** (ground truth needed): *predictive parity* asks that a positive decision be right equally often in each group; *calibration* asks that a score mean the same probability of the outcome in each group.

**Direction matters.** In hiring or lending the positive decision is the benefit, so a low selection rate or a high false negative rate is the harm. In fraud detection, exam proctoring or face matching against a watch list the positive label is the burden, so a high false positive rate is the harm.

| Use | Error that harms the person |
|---|---|
| Hiring or promotion screen | False negative: a qualified person screened out |
| Credit decision | False negative: a creditworthy applicant denied |
| Risk score informing liberty | False positive: a person treated as higher risk than they are |
| Fraud, misconduct or proctoring flag | False positive: an honest person accused |
| Face matching against a watch list | False positive: a customer stopped, searched or removed |
| Medical screening | False negative: a condition missed |

Two rules follow. Name the harmful error before any number is run. Where both errors harm different people (a missed fraud harms the fund, a false accusation harms the claimant), record both rows and who decided the balance.

## 4. One worked example

Invented data. A screening model labels applicants "advance". The label "qualified" is the ground truth.

| | Group A (reference) | Group B |
|---|---|---|
| True positives | 300 | 120 |
| False negatives | 100 | 80 |
| False positives | 120 | 80 |
| True negatives | 480 | 720 |
| Applicants | 1,000 | 1,000 |
| Share qualified (base rate) | 0.400 | 0.200 |
| Selection rate | 0.420 | 0.200 |
| True positive rate | 0.750 | 0.600 |
| False negative rate | 0.250 | 0.400 |
| False positive rate | 0.200 | 0.100 |
| Positive predictive value | 0.714 | 0.600 |
| Accuracy | 0.780 | 0.840 |

Read it against the harm:

- **Impact ratio:** 0.200 / 0.420 = 0.476. Group B is selected at less than half the rate of group A.
- **Equal opportunity difference:** 0.600 minus 0.750 = minus 0.150. A qualified applicant from group B advances less often.
- **False negative rate:** 0.400 against 0.250. For a hiring screen this is the number that tracks the harm.
- **Accuracy:** 0.840 against 0.780. The model is *more* accurate for group B.

The last line is the one in the starting point. Accuracy is higher for the group that is worse off on every other measure, because rejecting most of a low base-rate group is cheap in accuracy terms. An accuracy comparison is not a fairness test.

And every number below the base rate row rests on the label "qualified". If that label came from past hiring decisions, the table measures how well the model imitates past practice, not whether it is valid.

## 5. The trade-off no model escapes

When base rates differ between groups, the confusion table forces a relationship between the error rates and predictive value. For a group with base rate p:

```math
FPR = \frac{p}{1-p} \cdot \frac{1-PPV}{PPV} \cdot (1 - FNR)
```

where FPR is the false positive rate, FNR the false negative rate and PPV the positive predictive value. Chouldechova used this relationship to show that a recidivism instrument meeting a predictive criterion can produce considerable disparate impact when prevalence differs across groups ([*Fair prediction with disparate impact*, 2016](https://arxiv.org/abs/1610.07524)).

Check it on the table above. Group A: (0.4/0.6) × (0.286/0.714) × 0.75 = 0.200. Group B: (0.2/0.8) × (0.4/0.6) × 0.6 = 0.100. Both match. Now give group B group A's predictive value and false negative rate while keeping its own base rate of 0.2: its false positive rate must be 0.075, not 0.200. Equal predictive value and equal false negative rates force unequal false positive rates.

Kleinberg, Mullainathan and Raghavan proved a general result for risk scores: they formalize three fairness conditions at the heart of the debate and show that, except in highly constrained special cases, no method can satisfy all three at once, and that even meeting them approximately requires data close to one of those special cases ([*Inherent Trade-Offs in the Fair Determination of Risk Scores*, 2016](https://arxiv.org/abs/1609.05807)).

| If you require | You give up, when base rates differ |
|---|---|
| Calibration or predictive parity | Equal false positive and false negative rates |
| Equalized odds | Calibration within groups |
| Equal selection rates | Accuracy, or equal error rates |
| All of them | Not available to a model that makes false positives, outside degenerate cases |

This is arithmetic, not a defect of any model. A bias report that lists six metrics and says four "pass" has not decided anything. Under **Final Liability**, the choice among incompatible criteria is a material decision that rests with a named Human with authority to make it, recorded before testing with reasons tied to the harm. It does not rest with the data science team by default or with the vendor's toolkit settings. A finding of "biased" or "not biased" without the criterion named is not a finding.

## 6. Running a test that can be trusted

A bias test is credible only if the groups, the criterion and the data were chosen before the numbers were run, by someone who knew what the system decides and for whom. It is one part of a risk assessment and of an audit, not a substitute for either.

**Nine steps.**

1. **Name the decision and its owner.** Which decision the output feeds, how much weight it carries and who will accept or reject the result.
2. **State the harm per group.** For each group the law or the risk assessment identifies, which error hurts it (Section 3).
3. **Choose the criterion and the threshold before seeing data.** Record why, and what is given up (Section 5).
4. **Define the groups and how their labels are obtained.** Self-reported labels are preferred. Some laws forbid inferred labels for their audits; check before inferring any.
5. **Fix the data.** Representative of deployment, held out from training and tuning, frozen before analysis, with the freeze recorded.
6. **Test the deployed configuration,** with counts, rates, ratios and intervals for every group and every intersection, then at other plausible thresholds for sensitivity.
7. **Read the result against the legal test,** not only against the metric, with counsel.
8. **Decide and record.** Deploy, mitigate and re-test, or stop. The owner signs.
9. **Monitor in use.** NIST recommends systems that monitor deployed AI for potential bias and alert the people who can act; laboratory results may not hold in the field, and data drifts.

**Access decides what a test can show.** With outputs only, which is often all the buyer of a vendor tool gets, a test can show that outcomes or errors differ by group. With some knowledge of the model and its features it can attribute part of the difference. With code, training data and logs it can say why outcomes differ and what would change them. The contract decides which of these the buyer has. Write the access into the contract before purchase.

**Test data.** Hold the test set out from training and tuning; data used to tune a model has already shaped it. Where the team allows, separate the people who curate the test data from those who build the model; where it does not, approve and freeze the data set before testing and log any change. Treat missing demographic data as a result to report, not rows to drop.

**Separate the tool from the setting.** A gap can come from the model, from the applicant pool or from the process around it. Break the results down by the units where decisions are made (job family, site, product, language, period), because an aggregate can hide a unit where the gap is large.

## 7. Mitigation and its limits

Check first whether a risk is removed by dropping a feature the decision does not need, or by disclosure. A better algorithm is the last resort, not the first.

Technical methods fall into the three families NIST names:

| Stage | What it changes | Needs the protected attribute | Strength | Weakness |
|---|---|---|---|---|
| Before training | The training data | In the training data | Works with any learner; no group use at decision time | Proxies can bring the pattern back |
| During training | The learning objective | In training | Direct control of the trade-off | Model-specific; harder to explain |
| After training | The outputs | At decision time | Simple; works on a purchased model | Treats individuals differently by group |

**An example of the first family.** Kamiran and Calders describe reweighing: give each training record a weight so that group and label are statistically independent in the weighted data, without changing any label ([*Data preprocessing techniques for classification without discrimination*, *Knowledge and Information Systems*, 2012, open access](https://link.springer.com/article/10.1007/s10115-011-0463-8)). The weight for a record is the share its group-and-label cell would have if group and label were independent, divided by the share it actually has. Invented numbers: 10,000 records; group b has 4,000 records with 1,000 positive labels (25 percent); group w has 6,000 with 2,400 positive (40 percent). The weights come out at 1.36 for positive b records, 0.88 for negative b records, 0.85 for positive w records and 1.10 for negative w records. In the weighted data both groups have a positive rate of 34 percent, and the total weight is still 10,000. No label was changed; the learner is told to count some records more than others.

**The legal edge of the third family.** Post-processing often means different thresholds or adjusted scores by group at the moment of decision. In US employment, Title VII makes it an unlawful employment practice, in connection with the selection or referral of applicants or candidates for employment or promotion, to adjust the scores of, use different cutoff scores for or otherwise alter the results of employment related tests on the basis of race, color, religion, sex or national origin ([42 U.S.C. § 2000e-2(l)](https://www.govinfo.gov/content/pkg/USCODE-2024-title42/html/USCODE-2024-title42-chap21-subchapVI-sec2000e-2.htm), read 17 December 2026). Whether a given AI tool's output is an "employment related test" is a question the text does not settle. ⚠ Treat group-specific cutoffs and score adjustments at decision time in US employment as a matter for employment counsel before use, and prefer mitigations that end in one rule applied identically to every person: better data, removal or repair of proxy features, validated job-related criteria and a search for a less discriminatory alternative model. Other jurisdictions and other uses (credit, housing, the EU) have their own rules, which this unit does not state.

Any mitigation must be re-tested on held-out data, for the chosen metric and for the others it may have worsened (Section 5).

## 8. Reading someone else's bias report

Nine questions find most defects:

1. Which configuration, threshold and population produced the numbers? Was the deployed threshold tested?
2. Which criterion was chosen, by whom and when? How does it track the harm?
3. What is the reference group, and how were the group labels obtained?
4. What are the sample sizes per group and per intersection, and what was excluded?
5. Is there an interval or a significance test, and which one?
6. Do aggregates hide units where decisions are made?
7. What else could separate the groups besides the protected trait?
8. Was any mitigation re-tested, for the chosen metric and for the others?
9. Do the charts show the whole scale and the intervals?

**Red flags:**

- One aggregate fairness number.
- No sample sizes, no intervals, no disclosure of excluded groups.
- Demographics inferred without justification, or a large unknown share not discussed.
- A fairness metric chosen after the results, or several metrics reported with no stated priority.
- Historical decisions used as ground truth without validation.
- "Bias-free", or a ratio above a threshold, presented as a legal conclusion.
- A mitigation described but not re-tested.

The report in the starting point fails the fourth red flag at least: it offers accuracy as the measure with no criterion chosen in advance. Ask the vendor which criterion it chose, before it saw the results, and why that criterion tracks the harm in your use.

**Exercise (20 minutes).** Take the table in Section 4. Assume the use is a fraud flag, not a hiring screen, so that "advance" now means "refer for investigation". Which row now tracks the harm? Which group is worse off? What would you ask the vendor first?

## Sources

Each was read on 17 December 2026 (KST), in the browser unless stated, in the respects this unit relies on.

- National Institute of Standards and Technology, [SP 1270](https://doi.org/10.6028/NIST.SP.1270) (March 2022): read from the publisher's PDF as text (the browser does not render it); the three categories, the three challenge areas, the statement on zero risk, the three families of debiasing methods, context and monitoring.
- Moritz Hardt, Eric Price and Nathan Srebro, [*Equality of Opportunity in Supervised Learning*](https://arxiv.org/abs/1610.02413), arXiv, 2016: the abstract page.
- Alexandra Chouldechova, [*Fair prediction with disparate impact*](https://arxiv.org/abs/1610.07524), arXiv, 2016: the abstract page. The identity in Section 5 follows from the definitions of the quantities and was checked on the worked example by script.
- Jon Kleinberg, Sendhil Mullainathan and Manish Raghavan, [*Inherent Trade-Offs in the Fair Determination of Risk Scores*](https://arxiv.org/abs/1609.05807), arXiv, 2016: the abstract page.
- Faisal Kamiran and Toon Calders, [*Data preprocessing techniques for classification without discrimination*](https://link.springer.com/article/10.1007/s10115-011-0463-8), *Knowledge and Information Systems*, 2012: the article page, open access. The reweighing example was computed by script.
- [42 U.S.C. § 2000e-2](https://www.govinfo.gov/content/pkg/USCODE-2024-title42/html/USCODE-2024-title42-chap21-subchapVI-sec2000e-2.htm), United States Code, 2024 edition, govinfo.gov: subsection (l).

Every figure in Sections 4, 5 and 7 was recomputed by script on 17 December 2026.

*Related Academy reading:* [*The Row and the Reason*](the-row-and-the-reason.md) for the risk and impact assessment that decides which groups and harms a bias test looks at; [*The Supplier and the Customer*](the-supplier-and-the-customer.md) for the vendor relationship that decides what access a buyer has.

---

*This document is provided for general informational and discussion purposes regarding the governance and use of AI. It does not constitute legal advice with respect to any specific matter, jurisdiction or engagement. Statements of law are made as at the dates and for the jurisdictions given beside them and should be confirmed with counsel before reliance.*

**Final Liability rests with the Human.**
