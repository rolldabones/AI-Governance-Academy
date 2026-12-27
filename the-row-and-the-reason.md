# The Row and the Reason

**Assessing the risks and impacts of one AI system in one setting: a unit on method**

Son-U Michael Paik · Founder, GRC Solutions Korea

17 December 2026 · revised 28 December 2026

**Starting point.** A plant licenses a tool that ranks production operators for promotion. For each vacancy HR receives ten names. Ask HR how often anyone has looked at name eleven. In the constructed case in Section 8, the answer is never. Nothing in the vendor's bias report, the procurement file or the IT works agreement records that one cut, and much of the risk the tool creates runs through it. This unit is about finding cuts like that before the tool decides who gets interviewed, and about writing the finding down so that someone with authority has to accept it or change it.

**For:** the person who owns an AI system that affects people, the governance, risk management and compliance lead who runs the assessment, internal audit and the senior approver who will sign the decision. No technical background is assumed beyond knowing what the system is for.

**What this unit is and is not.** It is a method for one task: assessing the risks and impacts of one AI system in the setting where it is used, and ending with a decision a named person signs. It is not a statement of law. Where a legal instrument demands an assessment of its own (the EU AI Act's fundamental rights impact assessment, a data protection impact assessment, a state or federal impact assessment in the United States), the method feeds it; the instrument's text controls, and [*AI Governance for Boards*](https://github.com/rolldabones/ai-governance-for-boards) is this account's statement of the law for the EU, the United States and Korea. The unit adds no doctrine, step, gate, tier or form to this account. It uses the NIST AI Risk Management Framework and the Council of Europe's HUDERIA as its public anchors, because both are free to read and widely mapped.

**How to use it.** Read Sections 1 to 7 once (about 45 minutes). Then run the exercise in Section 8 with three to five people: the system owner, someone who knows the data, someone who will speak for the people affected and the person who will accept the result (90 minutes, debrief included). Section 9 is the register to keep afterwards.

## In brief

1. An assessment answers four questions about one system in one setting: whom it can hurt and through what; how badly and how often; and what is left once the controls that demonstrably work are counted.
2. Describe the system as it is used, not as it was sold. The six elements are purpose and authority; inputs; decision logic; outputs and reach; oversight as practiced; boundaries and exits. Oversight is observed, not read from a policy.
3. Work from the affected person outward. "Bias", "drift" and "hallucination" are sources. A harm is a consequence for an identified person or group.
4. Rate magnitude and likelihood separately, with written reasons, on the most affected group, and credit no control that has no record of working. Keep the aggregate and the differential versions of a harm on separate rows.
5. Residual risk is accepted by a named person, never by a committee or a score. The entry is not complete until it names who can stop the system and how it is withdrawn.

## Contents

1. Four questions and two vocabularies
2. Describe the system as it is used
3. Start from the person
4. Sources, and links in both directions
5. Rate with reasons
6. Decide, treat and carry the residual
7. Two records worth reading
8. Exercise: the promotion list
9. The register
10. Discussion questions

Sources · Related Academy reading

## 1. Four questions and two vocabularies

The four questions in brief point 1 are the whole job. Everything else in this unit serves them.

Two public frameworks give the vocabulary. The NIST AI Risk Management Framework (AI RMF 1.0) treats risk as a composite of the probability of an event and the magnitude of its consequences; for a negative impact, risk is a function of the magnitude of harm and the likelihood that it occurs ([NIST AI RMF 1.0, section 1](https://airc.nist.gov/airmf-resources/airmf/1-sec-risk/)). The Council of Europe's HUDERIA, its methodology for assessing the risks and impacts of AI systems on human rights, democracy and the rule of law, builds on four established concepts: scale, scope, probability and reversibility ([Council of Europe, HUDERIA](https://www.coe.int/en/web/artificial-intelligence/huderia-risk-and-impact-assessment-of-ai-systems)). The Committee of Ministers approved the methodology on 26 February 2025 and its companion model on 25 February 2026; both are guidance, not law.

**Risk assessment and impact assessment.** The terms overlap, and legal instruments use them inconsistently. I keep them apart by the question each answers. A risk assessment asks how significant each risk is and what is done about it; its output is a register that drives treatment. An impact assessment asks what the system does to whom and why it matters to them; its output is an account of consequences that drives the decision to proceed and what affected people are told. Run them together. An impact account with no register is a narrative nobody acts on. A register with no impact account aims its controls at the organization's exposure, not at the people affected.

Three neighbors, kept apart:

- A bias assessment is a subset. The risk and impact assessment decides which groups, measures and data the bias work uses, and its results come back to re-rate the rows.
- An assessment is not an audit. An assessment advises and ends in a prioritized list. An audit tests a system against stated criteria, with independence, and ends in an opinion.
- An assessment is not a decision. Accepting residual risk is a governance decision that the assessment informs.

**Who will read it.** Decide this before the first meeting, because the reader sets the depth. The system owner needs to know whether the system achieves its purpose and whether to proceed, which is NIST's Manage 1.1 determination ([AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)). The senior approver needs to know whether the residual risk sits inside the stated tolerance and who is accepting it. A regulator, buyer or auditor needs a record they can check against evidence. Affected people need to know what the system does to them and how to challenge it. The test team needs a prioritized list of what to measure, starting with the most significant risks (Measure 1.1).

A single overall rating is the weakest output. It hides which row drives the decision.

**When.** Canada's federal Algorithmic Impact Assessment is a sound model for timing: complete it at the beginning of the design phase, then a second time before production, to check that the results reflect the system actually built; the second version is the one published ([Government of Canada, Algorithmic Impact Assessment](https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/responsible-use-ai/automated-decision-making/algorithmic-impact-assessment.html)). Use the same two points for any system: once to shape the design, once to confirm the build.

The chain to keep visible is system and setting, stakeholders, impacts, sources, likelihood and magnitude, controls and residual risk, then the decision. The test of finished work is whether each link can be traced to evidence and whether anything changed because the assessment was done. **Slow AI** makes the ability to govern, explain and audit a precondition of deployment; an assessment that cannot trace this chain is evidence that the precondition is not met.

## 2. Describe the system as it is used

The object of assessment is the system with its people, data, rules and surroundings, not the model alone. A thin description produces an assessment that looks complete, misses stakeholders and overrates human oversight.

| Element | What to establish | What is usually missed |
|---|---|---|
| Purpose and authority | The decision the system serves, who authorized it, under what mandate, for which population | Nobody examined the authority to automate |
| Inputs | Every input and its source; what the inputs leave out | Information lost when a human procedure became a data pipeline |
| Decision logic | Models, rules, thresholds and the order they run in; third-party components | A second model, a vendor score or a hard cutoff nobody mentioned |
| Outputs and reach | What the output is, who acts on it and whom it reaches | "Advisory" outputs that decide in practice |
| Oversight as practiced | Who sees which cases, with what time and authority; who can stop the system | Oversight read from policy instead of observed |
| Boundaries and exits | Non-goals, known limits, foreseeable misuse and the route to suspend or withdraw | No withdrawal route at all |

Standard frameworks fold purpose and oversight into "context". I split them out and give exits a row of their own, because those are where governance fails.

Keep three lists from the first meeting: what is **known**, with its evidence; what is **assumed**, with who assumed it; and what is **open**, with an owner and a date. The description describes. Judgment of harm comes later.

The description is the factual base for **Informed Intent**: purpose, authority, boundaries and exit cannot be authorized in advance for a system nobody has described. A description written after deployment records what the organization inferred its intent to have been.

**Ten intake questions.** Few people can answer all ten. Name one person accountable for knowing the system end to end, put that person in every session and keep the answers in one place instead of circulating a questionnaire.

1. What decision does the system inform or make, and what human judgment does it assist or replace?
2. Who is subject to that decision, and who among them is more exposed to harm?
3. How long do its effects last, and can they be reversed?
4. What process existed before, and what were its known failures?
5. What data goes in, and from where? What is left out?
6. Does the system act automatically above or below a threshold, how was the threshold set and was it tested by group?
7. Does the system change after deployment (retraining, prompt or model updates), and under what change control?
8. Who sees each case, and who can override or stop the system?
9. What records does it keep of its outputs and of what people did with them?
10. Who has been consulted, inside and outside the organization?

**Unknown answers.** Canada's questionnaire tells a department to select the lowest-scoring option where an answer is unknown. That keeps a scored questionnaire computable. In a register it would understate risk. My rule for a register: an unknown is an open item with an owner and a date, rated at the level the evidence cannot rule out.

Two cautions from NIST belong on the first page of any assessment file. An inability to measure an AI risk does not show that the risk is high or low. And people tend to perceive AI systems as more objective than humans ([AI RMF 1.0, section 1](https://airc.nist.gov/airmf-resources/airmf/1-sec-risk/)), which is why oversight has to be observed, not assumed.

## 3. Start from the person

A failure mode explains a harm. It is not the harm.

**Stakeholders.** List everyone the system can affect, helped or harmed, including people who never touch it. NIST makes the point directly: communities or sub-groups who may be harmed are not always direct users of a system. Then:

1. Separate the affected (the people the system acts on) from the responsible (those who build, buy, operate, approve and supervise it).
2. Refine the affected list by vulnerability and power. Who is more exposed to this harm, and who has less ability to object?
3. Split composite roles. A buyer is a procurement function and an operating team. An "employer" is a works council, a line manager and an HR function.
4. Add collective stakeholders: a neighborhood, a school, a profession, a market.
5. Keep the list open for the whole engagement. Interviews add stakeholders.

**Five terms.** Keep them apart, and the register writes itself. The illustration is an insurer's claims-triage model.

| Term | Meaning | Illustration |
|---|---|---|
| Interest | What a person has at stake | Prompt payment of a valid claim |
| Harm | A negative impact on that interest, for an identified person or group | A valid claim is held in fraud review for weeks |
| Source | A feature or condition of the system as used that can cause the harm | A model trained on past investigator referrals, which carry the investigators' own selection habits |
| Risk | The possibility of that harm through that source | Valid claims from some postcodes are referred more often |
| Control | A measure acting on the source, the likelihood or the severity | Referral rates monitored by postcode; a deadline for review; payment pending review below a value limit |

A right is an interest someone else has a duty to protect. Two routes to a harm list, used together: from rights (start with the instruments that apply to the people affected) and from evidence (incidents, complaints, research, enforcement actions and similar systems).

Aggregate harm and differential harm are separate rows. A system can lower the total and still concentrate what remains on one group. Section 7 has the standard example.

**Completeness checks.** No taxonomy is authoritative. Brainstorm first, then check the list against at least two. NIST's Figure 1 gives examples of potential harms to people, organizations and ecosystems. HUDERIA's companion model maps a system's context, design and deployment to identify risks. Use NIST for breadth and HUDERIA when a public function or a collective interest is engaged.

## 4. Sources, and links in both directions

State a source precisely enough to investigate. It does not prove harm; it tells the assessor what evidence to look for.

| Where to look | Typical sources |
|---|---|
| Data | Unrepresentative samples; historical decisions used as labels; missing groups; stale data |
| Target and model | A convenient proxy standing in for the thing that matters; an objective that rewards the wrong behavior; instability across runs |
| Thresholds and rules | One cutoff for all groups; automatic action above or below a line |
| Interface and instructions | Scores shown without uncertainty; instructions nobody reads; defaults that steer |
| People and process | Reviewers without time or authority; incentives to accept outputs; no route to challenge |
| Integration and environment | Third-party models and data; upstream changes; shifts in the population; adversarial use |

Keep measures narrow: a false negative rate for one group at one threshold, not "accuracy"; the completion rate of one reviewer training module, not "oversight". NIST sets the order: measure the most significant mapped risks first, and document what will not or cannot be measured (Measure 1.1).

Then draw the links both ways and treat each gap as a finding.

- **A harm with no source** means the description is incomplete or the system has a problem nobody has named. Go back to Section 2 before rating.
- **A source with no harm** is either harmless in this setting or a harm nobody has thought of. Test it against the taxonomies before dropping it.
- **One source, several harms; one harm, several sources.** Rate the harm row and record every source that feeds it, because treatment acts on sources.
- **The interface.** Many sources sit where the system meets the people who use it. A model that performs well can still cause harm through how its output is shown and acted on.

The links are a thinking aid, not a scoring engine. Do not score a source apart from the people it affects: the same false negative rate matters differently to a claimant waiting for payment and to the insurer's cash forecast.

## 5. Rate with reasons

A rating with no reasons cannot be reviewed, audited or defended.

**The convention.** For one harm to one group, risk R is magnitude M times likelihood L, each on a scale of 1 to 5:

```math
R = M \times L
```

The product is an ordinal ranking device, not a measurement. Magnitude is judged over scale, scope, reversibility and the rights engaged. I do not multiply inside M: multiplying severity by numbers affected lets serious harm to a small or vulnerable group disappear into the arithmetic. Likelihood needs a credible pathway from source to harm and evidence for it. NIST lists the evidence: expected use, past uses of AI systems in similar contexts, public incident reports, feedback from outside the team or other data (Map 5.1). Production data beats analogy; analogy beats intuition.

**Initial risk credits no control that has not been shown to work.** The alternative convention, rating with every claimed control in place, produces a residual figure on day one and hides the controls that exist only on paper. State the convention in writing before the first rating.

**Compare with the alternative.** Rate the same harm under the nearest alternative or the status quo, on the same scales and by the same people, and record the difference. A system that is better in aggregate has not closed the analysis. If the claims model pays valid claims faster overall but concentrates the remaining delays on claimants from a few postcodes, that differential row stands and is rated on its own.

**A working scale.** The anchors below are mine, built from the variables NIST and HUDERIA name; no standard prescribes them. So are the bands: 1 to 4 Low, 5 to 9 Moderate, 10 to 15 High, 16 to 25 Critical. Adjust both to the organization's own criteria and record the adjustment.

| Score | Magnitude: severity to an affected person | Reversibility | Likelihood |
|---|---|---|---|
| 1 | Inconvenience; no loss of opportunity, money, health or liberty | Self-correcting within days | No credible pathway found |
| 2 | Small, bounded loss or delay | Reversed by a routine request | Pathway exists, but several conditions must coincide |
| 3 | Loss of one significant opportunity or a material sum | Reversible with effort through a working appeal | Pathway shown in comparable systems or limited testing |
| 4 | Denial of employment, credit, housing, education or care; sustained psychological harm | Hard to reverse; remedy slow or uncertain | Pathway observed in this system's own test or production data |
| 5 | Physical injury, loss of liberty or lasting exclusion from an essential service | Irreversible in practice | Occurs in normal operation |

Six rules for use:

1. Rate magnitude on the worst credible outcome for the most affected group, then check scope. Do not average severity across a population.
2. Rate the aggregate and the differential versions of a harm on separate rows.
3. Every rating carries its reasons, evidence, assumptions and uncertainty.
4. Uncertainty calls for more evidence, not a moved rating. Record a range where evidence is thin.
5. Keep M and L visible beside the product. A 5 × 2 and a 2 × 5 both score 10 and call for different treatment: the first for severity controls and a stop rule, the second for frequency controls.
6. A three-point scale or a probability from 0 to 1 works as well, if it is fixed in advance and used across the whole register.

**The rating session.** Each member rates M and L alone, before discussion, and writes a reason for each. The group compares reasons, not numbers. Disagreement is resolved by evidence and argument, never by averaging; where it cannot be resolved, the majority rating stands and the dissent is recorded with its reasons. The group lists the assumptions that carry each rating, assigns each to someone to test and re-rates afterwards, recording what moved and why.

**Tolerance.** NIST defines risk tolerance as an organization's readiness to bear risk in order to achieve its objectives, and does not prescribe one. The tolerance is the board's to set. The assessment supplies the evidence and does not wait for the tolerance before rating.

## 6. Decide, treat and carry the residual

Analysis asks how significant a risk is. Evaluation asks what to do about it, under criteria fixed in advance.

| Level | Default response |
|---|---|
| Low (1 to 4) | May be accepted with routine monitoring |
| Moderate (5 to 9) | The owner reviews; treat where it is cheap or where rights are engaged |
| High (10 to 15) | Treat before use, or a named senior approver records a decision to accept |
| Critical (16 to 25) | No use until treated; escalate at once |

The score is a floor, not a ceiling: a modest score on discrimination, safety, liberty or a legal duty can still demand treatment. Ask whether the feature that drives a risk is needed for the purpose at all; a dispensable feature carrying a high risk is removed, not mitigated. And keep one vivid risk from crowding out the rest of the register.

**The stop rule.** NIST says it plainly: where a system presents unacceptable negative risk, such as where significant negative impacts are imminent, severe harms are occurring or catastrophic risks are present, development and deployment should cease in a safe manner until the risks can be sufficiently managed. Manage 1.1 makes the proceed-or-not determination an explicit output. Write the stop rule into the decision record before it is needed.

**Treatment.** NIST's options are mitigating, transferring, avoiding or accepting (Manage 1.3); acceptance belongs to governance. For each control, name what it acts on (the source, the likelihood or the severity), how often it runs, who runs it and what happens on a finding. Re-rate magnitude and likelihood separately afterwards; a control usually moves one, not both. A control with no record of operation is not credited.

**Three states of residual risk**, in separate columns:

| State | Meaning |
|---|---|
| Initial | Rated with no unproven control credited |
| Expected residual | Rated on the assumption that the proposed measures work |
| Residual | Rated after evidence shows the measures work |

NIST defines residual risk as risk remaining after treatment and notes that it falls directly on end users and affected communities; Manage 1.4 asks that negative residual risks to downstream acquirers and end users be documented. **Final Liability** rests with the Human: a residual risk is accepted by a named person with decision rights, oversight and the power to intervene, or it is treated further.

A residual entry is not complete until it names three things that **GRCnext™** asks for: the switch (who can stop or override the system), the exit (how it is withdrawn) and the tolerance that triggers each. NIST's Manage 2.4 asks for the same mechanisms: responsibilities assigned and understood to supersede, disengage or deactivate a system whose performance or outcomes are inconsistent with intended use.

**Reassessment triggers.** An assessment is a lifecycle record. Reopen it when any of these changes: the model, its version, prompts or configuration; the data or how it is recorded; the purpose or scope of use; the population; the tools the system can call; the oversight arrangements; incident or complaint patterns; monitoring results; or the legal and social environment. Canada requires departments to review and update a published assessment on a schedule and when the system's functionality or scope of use changes. Once the sources are known, a reassessment examines only what changed and what it touches.

## 7. Two records worth reading

Each comes from a primary record and shows a failure an assessment exists to catch.

**A proxy target.** Obermeyer, Powers, Vogeli and Mullainathan studied a commercial algorithm health systems used to identify patients with complex needs for extra help ("Dissecting racial bias in an algorithm used to manage the health of populations", *Science*, 2019; [abstract on PubMed](https://pubmed.ncbi.nlm.nih.gov/31649194/)). At a given risk score, Black patients were considerably sicker than White patients. The algorithm predicted health care costs rather than illness, and unequal access to care meant less was spent on Black patients. Remedying the disparity would raise the share of Black patients receiving extra help from 17.7 to 46.5 percent. Cost looked like an effective proxy by some measures of predictive accuracy.

What an assessment had to do: record, in the description, that the target the model predicts (cost) and the thing the decision is about (need) are different; name the proxy as the source, knowing it will not show up as an accuracy problem; keep an aggregate row and a differential row; test the score against illness, by group; and treat by changing the target, not the threshold. Accuracy on a convenient label is not validity for the decision.

**An unverifiable risk model.** On 5 February 2020 the District Court of The Hague held the Dutch legislation behind SyRI, a system that linked government data to produce risk reports on benefits and tax fraud, unlawful under Article 8(2) of the European Convention on Human Rights and declared it to have no binding effect ([judgment, English translation](https://data.rechtspraak.nl/uitspraken/content?id=ECLI:NL:RBDHA:2020:1878)). Because it could not be verified how the risk model was generated, a person flagged could hardly defend against a report, and a person whose data was processed without a report could not know it was processed on correct grounds (paragraph 6.90). SyRI had been used only in so-called problem districts; with large volumes of data and risk profiles there was a real risk of links based on bias such as lower socio-economic status or an immigration background (paragraph 6.93), and without verifiable insight into the risk indicators and model it could not be assessed whether that risk was neutralized. A human check for false positives and false negatives did not cure it (paragraph 6.94).

What an assessment had to do: keep the risk indicators, model logic and validation in a form an outsider can test; treat people processed without an adverse output as stakeholders; treat a targeted district as a collective stakeholder; name socio-economic and origin proxies as sources and test them; and assess each deployment, not just the framework. An assessment that only its authors can check protects nobody.

## 8. Exercise: the promotion list

A constructed case; the plant and its facts are invented. Run it as a group in 90 minutes, filling in the register in Section 9.

**The setting.** A tire plant in the European Union, with more than 500 employees and an elected works council, licenses a vendor's tool to rank production operators for promotion to shift supervisor. The tool scores each operator from scrap rate, line stoppages logged against the shift on duty, attendance and completed training, plus a language model's summary of free-text annual appraisals. For each vacancy, HR receives the ten highest-ranked operators and interviews from that list. Anyone else is considered only if a supervisor nominates them.

**Step 1, mandate (5 minutes).** Name the owner, the decision served (whether to use the tool in the next round, and on what conditions), the depth and the convention that initial risk credits no unproven control.

**Step 2, describe (15 minutes).** Complete the six elements. Things to find: the stoppage log assigns every stoppage to the operator on shift, whatever its cause; the vendor's weights are not disclosed; nobody in the pilot has looked below rank ten; there is no route to suspend the tool mid-round; and nobody knows whether attendance separates parental leave, sick leave and disability-related absence from other absence.

**Step 3, map people (10 minutes).** Affected: operators, and within them operators with protected absences, part-time operators and operators who write appraisals in a second language. Responsible: supervisors, the production manager, HR, the data protection officer, plant management, the vendor and the works council.

**Step 4, harms and sources (20 minutes).** A reference answer:

| ID | Harm | Sources |
|---|---|---|
| H1 | A capable operator is left off the list | Stoppages attributed by shift, not cause; undisclosed weights; no person looks below rank ten |
| H2 | Operators with protected absences or part-time schedules are left off more often | Attendance that does not separate protected leave; rates not normalized for hours worked |
| H3 | Operators writing in a second language are scored down | A summary that rewards fluent, longer text |
| H4 | Operators passed over get no reason and cannot correct the data | No explanation procedure; no correction route |
| H5 | Operators stop reporting stoppages | Stoppage logs now feed promotion |

**Step 5, rate (20 minutes).** A reference answer: H4, 3 × 5 = 15; H2, 4 × 3 = 12; H1, 3 × 4 = 12; H3, 3 × 3 = 9; H5, 2 × 3 = 6. H1 and H2 score the same and stay on separate rows, because H2 engages non-discrimination law and H1 does not. Then test the claimed controls. The vendor's bias report covers another country's workforce and neither the attendance nor the language feature; HR sees only the top ten; the nomination route was used twice and nominations were not tracked; the works agreement on IT systems predates the tool. None is credited.

**Step 6, treat and decide (15 minutes).** A reference answer: remove protected absence from attendance and normalize for hours worked, with shortlist rates by group each round against a threshold agreed with the works council (H2); attribute stoppages by cause and have HR review ranks 11 to 25 and every nomination (H1); a written explanation on request and a route to correct line data (H4); drop the appraisal summary until a matched test passes (H3); an agreement with the works council limiting the use of stoppage data (H5). The plant manager, as the named approver, defers the next round until the H1, H2 and H4 measures are in place, and signs. Switch: the HR director can suspend the tool for a round. Exit: the contract's termination clause. Triggers: a vendor model update, a new input, a complaint pattern, a group rate outside the threshold.

**Debrief (5 minutes).** One design feature sits behind the lost interview in H1, H2 and H3: a cut at rank ten below which no person looks. Treat that first.

**The legal overlay is not part of the exercise.** For orientation only: under the EU AI Act, a system intended to make decisions affecting promotion is listed in Annex III, point 4(b), and an Annex III system that profiles natural persons is always high-risk (Article 6(3)), with the deployer duties applying from 2 December 2027 ([consolidated text](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02024R1689-20260727), read 17 December 2026). The data protection and works council rules of the Member State concerned apply as well. ⚠ A real deployment of this kind needs employment and data protection counsel in that Member State before the tool is used for a promotion round.

## 9. The register

One row per harm to one stakeholder group. The fields follow the order of the method, and the right-hand column shows where the field is anchored, so that a register built this way can feed a fundamental rights impact assessment under Article 27 of the EU AI Act, or a data protection impact assessment. It replaces neither. The text of the instrument decides what must be added.

| Field | Rule | Anchored in |
|---|---|---|
| ID | Stable across versions | |
| System and version | Ties the row to a dated version of the six-element description | EU AI Act Art. 27(1)(a) |
| Period and frequency of use | The period of time the system is intended to be used and how often | Art. 27(1)(b) |
| Stakeholder | One group per row, with the differential subgroup where relevant | Art. 27(1)(c); NIST Map 5.1 |
| Interest or right | Name the right where one is engaged | HUDERIA |
| Harm | A consequence for that stakeholder, not a source word such as "bias" | Art. 27(1)(d) |
| Source | Narrow enough to test: "false negative rate for applicants over 50", not "accuracy" | Section 4 |
| Pathway | How the source produces the harm, in one or two sentences | Section 4 |
| Evidence | Documents, records, data, interviews and tests relied on; gaps logged | NIST Map 5.1 |
| Assumptions and unknowns | Each with an owner and a date; an unknown is rated at the level the evidence cannot rule out | Section 2 |
| Magnitude and likelihood | Each 1 to 5, each with reasons, rated on the most affected group | Section 5 |
| Initial score and band | No unproven control credited | Section 5 |
| Existing controls | What, how often, by whom; credited only on evidence of operation | Art. 27(1)(e) |
| Proposed treatment | Mitigate, transfer, avoid or accept, with the control specified and what is done if the harm occurs, internal governance and the complaint route included | NIST Manage 1.3; Art. 27(1)(f) |
| Expected residual | M and L rated separately | Section 6 |
| Residual | Blank until evidenced | NIST Manage 1.4 |
| Assurance need | The evaluation question passed to testing, or "governance" | NIST Measure 1.1 |
| Risk owner | A named person, not a committee | |
| Acceptance | Named accepter, date and signature reference, with the switch, exit and tolerance | Section 6 |
| Review triggers and date | Events and a calendar date | Section 6 |

Benefits go in their own rows, rated the same way, with the stakeholder who receives them. They are never netted against a harm inside a row.

**Example row (H2).** Promotion-ranking tool, pilot version; used for each vacancy, period of use still to be recorded; operators with protected absences or part-time schedules; equal treatment in promotion; left off the shortlist more often; attendance that does not separate protected leave, rates not normalized for hours worked; the list decides who is interviewed and nobody looks below rank ten; evidence: the feature list and the pilot logs; unknown: shortlist rates by group; M 4, L 3, 12, High; no credited controls; treatment as in Step 6; expected residual 4 × 2 = 8, Moderate; residual blank; assurance need: shortlist rates by group over two rounds; owner: the plant HR director; acceptance pending; review on a vendor model update or a group rate outside the threshold.

> **ForHumanity.** ForHumanity's Risk Management project publishes a risk management framework for AI, algorithmic and autonomous systems that builds on ISO 31000, with guiding documents that include a Risk Taxonomy (v2.1) and guidance on managing residual risks and disclosing them to users and stakeholders ([Risk Management project page](https://forhumanity.center/projects/risk-management/), read 17 December 2026). This unit's method rests on NIST AI RMF 1.0 and HUDERIA, not on ForHumanity's documents, and ForHumanity has not reviewed or endorsed it. Disclosure: I am a ForHumanity Certified Auditor, and GRC Solutions Korea is a ForHumanity licensee.

## 10. Discussion questions

1. In your organization, who would sign the acceptance in Section 6 for a system like the promotion tool, and could that person stop it mid-round tomorrow?
2. Pick one AI system your organization uses. What is its rank-ten cut: the point below which no person looks?
3. Your vendor says its bias report covers your use. Which three questions would you ask before crediting it as a control?

## Sources

Each was read in the browser on 17 December 2026 (KST), in the respects this unit relies on.

- National Institute of Standards and Technology, [AI RMF 1.0, section 1, "Framing Risk"](https://airc.nist.gov/airmf-resources/airmf/1-sec-risk/): the definitions of risk, risk tolerance and residual risk; the measurement cautions; the stop rule.
- National Institute of Standards and Technology, [AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/): Map 5.1, Measure 1.1 and Manage 1.1 to 1.4 and 2.4.
- Council of Europe, [HUDERIA, risk and impact assessment of AI systems](https://www.coe.int/en/web/artificial-intelligence/huderia-risk-and-impact-assessment-of-ai-systems): the four concepts and triage; the companion model's mapping of context, design and deployment; the approval dates. The Methodology and Model documents themselves were not read for this unit.
- Government of Canada, [Algorithmic Impact Assessment](https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/responsible-use-ai/automated-decision-making/algorithmic-impact-assessment.html): timing, publication, review and the instruction on unknown answers.
- Obermeyer, Powers, Vogeli and Mullainathan, *Science* 366 (2019), [abstract on PubMed](https://pubmed.ncbi.nlm.nih.gov/31649194/): the abstract only; the full paper was not read.
- District Court of The Hague, judgment of 5 February 2020, ECLI:NL:RBDHA:2020:1878, [English translation](https://data.rechtspraak.nl/uitspraken/content?id=ECLI:NL:RBDHA:2020:1878): the summary and paragraphs 6.90, 6.93 and 6.94. The later history of the case was not checked.
- Regulation (EU) 2024/1689, [consolidated text of 27 July 2026](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02024R1689-20260727): Article 6(3), Article 27(1) and Annex III, point 4(b).
- ForHumanity, [Risk Management project page](https://forhumanity.center/projects/risk-management/).

*Related Academy reading:* [*The Evidence and the Exit*](the-evidence-and-the-exit.md) for showing that an exit works; [*The Supplier and the Customer*](the-supplier-and-the-customer.md) for the vendor dependency behind a deployer's controls; [*The Mandate and the Switch*](the-mandate-and-the-switch.md) for authority given in advance, which is Informed Intent in practice.

---

*This document is provided for general informational and discussion purposes regarding the governance and use of AI. It does not constitute legal advice with respect to any specific matter, jurisdiction or engagement. Statements of law are made as at the dates and for the jurisdictions given beside them and should be confirmed with counsel before reliance.*

**Final Liability rests with the Human.**
