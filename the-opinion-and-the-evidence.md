# The Opinion and the Evidence

**What an AI audit is, what assurance can and cannot say, and how to read the report: a unit on assurance**

Son-U Michael Paik · Founder, GRC Solutions Korea

17 December 2026

**Starting point.** A vendor's sales deck says its hiring model has been "independently audited for bias". Ask four questions. Who did the work, and did they help build the model? Against which criteria, fixed when? On which version of the model, over which period? And what did the report conclude, in words? If the deck cannot answer, the word "audited" is carrying more than the work behind it. This unit is about telling the difference between an audit, an assessment, a certification and a red team exercise, and about what each one can and cannot tell a buyer, a board or a regulator.

**For:** buyers of AI systems who are handed audit reports; boards and audit committees; general counsel; governance, risk management and compliance leads who commission assurance; and practitioners who give it.

**What this unit is and is not.** It is a method for classifying an engagement and reading its report, built on the international standard for assurance engagements other than audits of financial statements, ISAE 3000 (Revised). It is not a statement of the law that requires particular audits; where a statute prescribes an audit, its own terms come first, and [*AI Governance for Boards*](https://github.com/rolldabones/ai-governance-for-boards) states the law for the EU, the United States and Korea. Paragraph numbers below are those of the 2013 text of ISAE 3000 (Revised); check the numbering in the IAASB's current handbook before quoting it in a report. The unit adds no doctrine, step, gate, tier or form to this account. It reads after the three units on method, [*The Row and the Reason*](the-row-and-the-reason.md), [*Accurate for Whom*](accurate-for-whom.md) and [*The Chain and the Name*](the-chain-and-the-name.md): they produce the evidence; this one tells you what can be concluded from it.

**How to use it.** Read Sections 1 to 5 once (about 35 minutes). Keep Section 7 beside you the next time someone hands you an AI audit report.

## In brief

1. Six words describe six different engagements: audit, assessment, assurance, certification, conformity assessment and red teaming. Classify an engagement by what it does, not by what it is called.
2. Assurance needs a practitioner who is independent, criteria fixed before the work and available to the users, enough appropriate evidence and a written conclusion. Remove any one and what remains is an assessment, however it is labeled.
3. A management system certificate says an organization runs a conforming system of management. It says nothing about whether a given AI system is accurate, fair or robust.
4. The two preconditions that most often fail in AI work are suitable criteria and access to evidence. A developer that will not give access to the system, its test data or its logs has failed before the work starts.
5. A firm does not give assurance on work it helped produce. Advice and assurance on the same subject matter, in the same or the preceding period, are incompatible whatever the engagement letter says.

## Contents

1. Six words, six engagements
2. Five questions that classify any engagement
3. What a certificate covers, and what it does not
4. What assurance requires
5. The engagement, stage by stage
6. Consulting and assurance
7. Reading an AI audit report

Sources · Related Academy reading

## 1. Six words, six engagements

Most disputes about "AI audits" are disputes about which of these is meant.

- **Assurance engagement.** A practitioner aims to obtain sufficient appropriate evidence to express a conclusion designed to raise the confidence of intended users, other than the responsible party, about the outcome of measuring or evaluating a subject matter against criteria (ISAE 3000 (Revised), paragraph 12(a)).
- **Audit.** The word has two lineages. In management-system auditing it means a systematic, independent and documented evaluation of evidence against audit criteria. In the international assurance standards it is reserved for engagements on historical financial statements; every other engagement meeting the definition above is an assurance engagement. Establish which lineage a statute, contract or report uses before relying on the word.
- **Assessment.** An evaluation that need not follow a standard, need not be independent and usually ends in an open list, such as a prioritized register of risks. It is the right tool for an organization's own risk work and the wrong document to show a third party as assurance.
- **Certification.** A third party's attestation that a management system, product, process, service or person conforms to specified requirements, issued by a body that itself works under a conformity assessment standard.
- **Conformity assessment.** The demonstration that specified requirements are fulfilled. It is the genus; testing, inspection, certification and a manufacturer's own declaration are species. Under the EU AI Act, providers of the high-risk systems listed in points 2 to 8 of Annex III follow the internal control procedure, which involves no notified body ([Article 43(2)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02024R1689-20260727)).
- **Red teaming.** Adversarial testing that looks for failures. It produces findings, not a conclusion against criteria, and no number of unsuccessful attacks proves that a weakness is absent.

Not everything a practitioner does is assurance. ISAE 3000 (Revised) puts three kinds of work outside its scope: agreed-upon procedures and compilations; the preparation of tax returns with no assurance conclusion; consulting or advisory engagements (paragraph 6). A report from such work must not imply assurance.

## 2. Five questions that classify any engagement

Labels on reports are unreliable. Ask these in order.

| Question | If yes | If no |
|---|---|---|
| 1. Does a practitioner conclude, in writing, on information about a subject matter, for users other than the party responsible for it? | Go to 2 | Assessment, consulting or testing: findings or advice, not a conclusion |
| 2. Were the criteria fixed before the work, and are they available to the users? | Go to 3 | Not an assurance engagement |
| 3. Is the practitioner independent of the subject matter and of the party responsible for it? | Go to 4 | Internal review or self-assessment, whatever the report calls itself |
| 4. Is the conclusion given at a stated level of assurance, reasonable or limited? | An assurance engagement | A certification decision, a conformity declaration or a management-system audit conclusion: find which scheme governs it |
| 5. Does a statute or order prescribe the engagement? | Apply the statute's own terms first, and the professional standard where both apply | The engagement letter governs |

One point of confusion worth clearing up. Nothing in ISAE 3000 (Revised) requires criteria to be pass or fail rules. Criteria may be embodied in law, issued by recognized expert bodies, developed collectively, published in scholarly work, sold on a proprietary basis or designed for the engagement (A48), provided they are suitable. A scheme that writes its criteria as binary rules has made a design choice, a defensible one, not followed a rule of the assurance standards.

## 3. What a certificate covers, and what it does not

**Technical assurance** concludes on claims about a specific system: how often it errs, for whom, under what conditions. **Organizational assurance** concludes on a management system.

A certificate against an AI management system standard such as ISO/IEC 42001 says that an organization runs a conforming system of management, within the scope printed on the certificate. It gives no assurance that any given AI system is accurate, fair or robust. A buyer's questions about a particular system need evidence about that system: test results under the buyer's conditions, with the method and the uncertainty stated.

Two habits follow. Read the scope of a supplier's certificate before reading anything else; it may not cover the product being bought. And when a board paper says a system is "certified", ask what was certified, by whom, against what and when.

**Slow AI** requires that a system can be governed, explained and audited before it is deployed. This section supplies the test for the third limb: a system is auditable only if suitable criteria exist and sufficient appropriate evidence about it can be obtained.

## 4. What assurance requires

**Five elements.** A three-party relationship (practitioner, responsible party and intended users); an appropriate underlying subject matter; suitable criteria; sufficient appropriate evidence; and a written report. For an AI system, the subject matter is the system and its lifecycle (model, data, deployment, governance), and the responsible party may differ by layer: the developer for the model, the deployer for its configuration and use. Name each in the engagement terms.

**Seven preconditions.** Before accepting, the practitioner determines that all of these are present (paragraph 24):

1. Suitable roles and responsibilities of the parties.
2. An appropriate underlying subject matter.
3. Suitable criteria.
4. Criteria that will be available to the intended users.
5. An expectation of obtaining the evidence needed.
6. A written report with a conclusion in the form suited to the level of assurance.
7. A rational purpose, including, for limited assurance, an expectation of obtaining a meaningful level of assurance.

If the preconditions are absent and cannot be cured, the engagement is not accepted as an assurance engagement unless law requires it, and a report on such work may not refer to compliance with the standard (paragraph 25). If the engaging party imposes a limitation on scope that the practitioner believes would lead to a disclaimer, the engagement is not accepted as assurance, again unless law requires it (paragraph 26).

**Rational purpose** is where the standard meets the problem sometimes called audit-washing. Among the considerations the standard lists (A56) are who the intended users are and whether the report is likely to be distributed more broadly than to them, what is excluded from scope and why, who chose the criteria, and whether the engaging party intends to associate the practitioner's name with the subject matter inappropriately. A sales deck that quotes "independently audited" without the report is that last consideration in practice.

**Reasonable and limited assurance.** Reasonable assurance reduces engagement risk to an acceptably low level and gives a positive opinion. Limited assurance reduces it to a level that is acceptable but higher, with less extensive procedures, and gives a conclusion in negative form ("nothing has come to our attention"). Both are assurance. A reader who mistakes a limited conclusion for a positive opinion has read more into the report than it says.

**The scope a report covers.** Assurance covers the system as measured, under the conditions measured, for the period measured. Read the chain backward from the conclusion: it rests on evidence; the evidence on procedures; the procedures on criteria applied to a defined subject matter. A retrained model is not the model that was assured.

## 5. The engagement, stage by stage

Ten stages, each leaving a record. They overlap and loop: new evidence can send the practitioner back to the risk assessment or to the preconditions.

1. **Acceptance.** Independence and ethics confirmed; a team with the competence the subject matter needs, which for AI means enough statistical or machine learning skill to take responsibility for the conclusion, or a practitioner's expert brought in.
2. **Preconditions.** The seven in Section 4. Fix the system version, configuration and period in the subject matter, and settle access before acceptance.
3. **Terms.** Written. Access to data, code, test environments, logs and people is in the terms, and so is what happens if the system is retrained during the engagement.
4. **Planning, criteria and materiality.** Confirm that the criteria are suitable, and fix materiality, quantitative and qualitative, before any result is seen.
5. **Understanding the system and the risk of misstatement.** The risk assessed here is that the information about the system is misstated, not the system's own risk. Common sources in AI work: figures recomputed by hand after a retrain, small subgroup samples, inferred group labels and results selected after the fact.
6. **Evidence.** Relevance and reliability weighed; inconsistencies resolved; samples drawn outside the responsible party's control; an expert's work, including a model provider's own evaluation, evaluated before it is used.
7. **Written representations.** Requested and tested against other evidence. They are the lowest tier of evidence and replace none.
8. **Subsequent events.** A retrain, threshold change or incident between the measurement date and the report date is considered, and so are performance claims printed beside the report.
9. **Conclusion and review.** Contradicting evidence weighed with corroborating evidence; uncorrected misstatements aggregated; the conclusion qualified, disclaimed or, where law allows, withdrawn when evidence is insufficient.
10. **Report and file.** The conclusion clearly separated from findings and recommendations. The responsible party may check the draft for factual accuracy; the conclusion is not negotiated. The file allows an experienced practitioner with no connection to the engagement to follow the work.

**Final Liability** puts the decision to act on the report on a named person: Final Liability rests with the Human, and the report hands that person information, not the decision.

## 6. Consulting and assurance

Consulting and assurance are different services with different duties.

| | Consulting or assessment | Assurance |
|---|---|---|
| Works for | The Client that engages it | Intended users other than the responsible party |
| Method | Agreed with the Client and adjusted as the work goes | Criteria fixed before evidence is evaluated |
| Output | Advice, risk lists, designs, tests | A written conclusion in a report |
| Independence | Not required | Required |
| Who relies on it | The Client | Users who may not be party to the contract |

Where a statute sets an independence rule for a particular audit, the statute governs. Where none applies, the rule I follow is simple: a firm does not give assurance on subject matter it helped produce, in the same or the preceding period. Separate teams inside one firm are a safeguard for advice on other subject matter; they do not cure self-review.

**Readiness work** stays on the advisory side when it tells the Client what the criteria require and where evidence is missing. It crosses the line when the firm designs the control, runs the test or writes the document it will later evaluate.

**Keeping the line in practice:**

1. Name the service. The engagement letter and the deliverable title say "advisory" or "assurance". An advisory deliverable does not use "audit", "assure" or "certify".
2. Keep a register of services by Client, subject matter and period, and check it at every assurance acceptance.
3. On the assurance side, write findings, not fixes. A finding states the criterion, what the evidence showed and the gap. A remediation design is advisory work.
4. Where the team uses AI tools in either service, record the tool, its purpose, the review performed and the reviewer, and treat the output as the firm's own work product.

> **ForHumanity.** ForHumanity's [Independent Audit of AI Systems](https://forhumanity.center/independent-audit-of-ai-systems/) is its program of audit rules for AI and autonomous systems, developed through a crowdsourced process. Its page explains that it writes its criteria to avoid ambiguity, because ambiguous criteria push auditors toward presuming noncompliance, and that it licenses the rules to auditors and others (page read 17 December 2026). This unit's method rests on ISAE 3000 (Revised), not on ForHumanity's rules, and ForHumanity has not reviewed or endorsed it. Disclosure: I am a ForHumanity Certified Auditor, and GRC Solutions Korea is a ForHumanity licensee.

## 7. Reading an AI audit report

Twelve questions, in the order a careful reader asks them.

1. **What kind of engagement was it?** Run the five questions in Section 2. If it was an assessment or a red team exercise, read it as one.
2. **Who did the work, and were they independent?** Did they design, build, sell or advise on the system in the same or the preceding period?
3. **Who is the responsible party, and who are the intended users?** Are you one of them? A report written for the developer may not support your reliance.
4. **What exactly was the subject matter?** Which system, which version, which configuration, which deployment, which period?
5. **Which criteria?** Named, fixed before the work and available to you? Suitable for your use?
6. **What level of assurance?** A positive opinion, a conclusion in negative form or no conclusion at all?
7. **What evidence?** Did the practitioner have access to the system, its test data and its logs, or only to summaries the developer chose to share?
8. **What was excluded, and why?** Scope exclusions are where the risk you care about may sit.
9. **What did the report actually conclude, in words?** Separate the conclusion from findings, recommendations and marketing.
10. **Is the conclusion modified?** A qualification, a disclaimer or an emphasis of matter paragraph changes what the report supports.
11. **What has changed since?** Retraining, a new threshold, a new population or a new use can each take the system outside what was assured.
12. **What does it not cover that you need?** A management system certificate does not cover a product's accuracy; a bias test does not cover security; a red team does not prove safety.

Then write one sentence for the board: what the report shows, for which system and period, against which criteria and with what limits. If that sentence cannot be written, the report is not yet evidence.

**Exercise (15 minutes).** Take the vendor's line in the starting point. Write the email to the vendor asking for what you need before you will rely on it. Use questions 1 to 8, and no more than 150 words.

## Sources

Each was read on 17 December 2026 (KST), in the respects this unit relies on.

- International Auditing and Assurance Standards Board, [ISAE 3000 (Revised), *Assurance Engagements Other than Audits or Reviews of Historical Financial Information*](https://www.iaasb.org/publications/international-standard-assurance-engagements-isae-3000-revised-assurance-engagements-other-audits-or): the publication page and its effective date (reports dated on or after 15 December 2015) in the browser; paragraphs 6, 12(a), 24 to 26, A48 and A56 read from a saved copy of the IAASB's 2013 PDF.
- Regulation (EU) 2024/1689, [consolidated text of 27 July 2026](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02024R1689-20260727): Article 43(2).
- ForHumanity, [Independent Audit of AI Systems](https://forhumanity.center/independent-audit-of-ai-systems/).

The vendor in the starting point is invented.

*Related Academy reading:* [*The Chain and the Name*](the-chain-and-the-name.md) for the program an audit tests; [*Accurate for Whom*](accurate-for-whom.md) for reading a bias test; [*The Evidence and the Exit*](the-evidence-and-the-exit.md) for evidence that an exit works; [*The Row and the Reason*](the-row-and-the-reason.md) for the assessment that comes before any audit.

---

*This document is provided for general informational and discussion purposes regarding the governance and use of AI. It does not constitute legal advice with respect to any specific matter, jurisdiction or engagement. Statements of law are made as at the dates and for the jurisdictions given beside them and should be confirmed with counsel before reliance.*

**Final Liability rests with the Human.**
