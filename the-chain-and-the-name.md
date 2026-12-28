# The Chain and the Name

**Designing and testing an AI governance program: a unit on structure**

Son-U Michael Paik · Founder, GRC Solutions Korea

17 December 2026

**Starting point.** An insurer's vendor ships a software update, and a new "low merit" flag appears beside every claim on the handlers' screens. Nobody asked for it and nobody assessed it. Within a month handlers are denying flagged claims faster. The insurer has an AI policy, a committee and a framework mapping. What it lacks is a chain: an inventory entry that would have caught the new feature, an owner who would have had to decide on it and a person who could switch it off. This unit is about building that chain and testing it the only way that works, by tracing one live system through it.

**For:** the executive who will be accountable for AI in an organization, the governance, risk management and compliance lead who designs the program, the general counsel and internal audit. It assumes nothing beyond familiarity with how a company makes decisions.

**What this unit is and is not.** It is a method for designing an AI governance program and testing whether it works. It is not a framework comparison or a statement of law. Where a law allocates a duty it is named with its date; [*AI Governance for Boards*](https://github.com/rolldabones/ai-governance-for-boards) is this account's statement of the law for the EU, the United States and Korea. The unit adds no doctrine, step, gate, tier or form to this account. It is the third of three units on method, with [*The Row and the Reason*](the-row-and-the-reason.md) (assessing one system) and [*Accurate for Whom*](accurate-for-whom.md) (testing it for bias).

**How to use it.** Read Sections 1 to 6 once (about 40 minutes). Then run the exercise in Section 8 on one live system of your own, with its owner, the person who would switch it off and someone from internal audit (60 minutes).

## In brief

1. Almost none of AI governance is new. It inherits enterprise risk management, internal audit, model risk management and management system standards. It earns its place by owning the seams between legal, privacy, security, risk and the business, not by duplicating them.
2. Frameworks differ in how they group controls, not in the controls themselves. Take the grouping from the instrument that binds you, and test the controls against it.
3. A principle can be audited only once it is written as a commitment that names a system, an owner, an action and a date.
4. Test a program by tracing one live system from the inventory to the stop, and finding the first link that has no owner or no record.
5. Every material outcome attaches to a named human owner with decision rights, oversight and the power to intervene. A committee vote does not replace that name.

## Contents

1. What AI governance inherits
2. Three levels: controls, grouping and purpose
3. From principle to evidence
4. The operating model
5. Decision rights and the decision record
6. The minimum set: inventory, policies and controls
7. Systems you buy, and agents you deploy
8. Exercise: trace one system
9. Discussion questions

Sources · Related Academy reading

## 1. What AI governance inherits

AI governance is the part of an organization's governance, risk management and compliance that decides which AI systems it will build, buy or use, on what terms, under whose authority and how it will know when those terms are breached.

Four working definitions keep the rest of the unit straight:

- **Governance** sets direction and accountability: who may decide, within what limits and who answers for the outcome. The Institute of Internal Auditors' Three Lines Model puts accountability to stakeholders for oversight with the governing body, and the responsibility for achieving the organization's objectives, including managing risk, with management ([IIA, *The IIA's Three Lines Model*](https://www.theiia.org/globalassets/documents/about-us/about-internal-audit/three-lines-model-updated.pdf), Principles 1 to 3).
- **Risk management** is the process that identifies, analyzes, evaluates and treats risk and keeps the result current.
- **A control** is a decision rule that someone owns. It names a trigger, an action and the record that proves the action happened. A control without an owner is a wish; a control without a record cannot be tested.
- **Mitigation** changes a single risk. Risk management is the system above it, which assigns mitigations, checks that they operate and decides what to do with what remains.

| Discipline | What AI governance takes from it |
|---|---|
| Enterprise risk management | Risk criteria and appetite; the identify, analyze, evaluate and treat cycle; a portfolio view; reporting to the governing body |
| Internal audit and the Three Lines Model | Separation of doing, challenging and assuring; independence of the third line |
| Model risk management in banking | A model inventory, validation before use, ongoing monitoring, effective challenge, rigor scaled to materiality |
| Management system standards | Scope, policy, objectives, documented information, internal audit, management review, corrective action |

AI-specific risks (harmful bias, misuse, security, privacy, opacity) often fall between existing functions. Legal, compliance, privacy, information security, model risk and enterprise risk each see part of a system. An AI governance function that owns the seams is worth having. One that duplicates the functions is not.

## 2. Three levels: controls, grouping and purpose

Read every framework on three levels and keep them apart.

1. **Controls.** The things an organization does and keeps records of: an inventory entry, an impact assessment, a test, a sign-off, a monitoring alert, a stop. These recur in every framework.
2. **Grouping.** How a law, standard or framework organizes the controls. NIST's AI Risk Management Framework groups them by function (Govern, Map, Measure, Manage); a management system standard groups them by clause and annex; the EU AI Act groups them by article and by operator role. This is where frameworks differ, and where most mapping effort goes.
3. **Purpose.** What the controls are for: preventing harm to people, protecting the organization's objectives and being able to show both. These are close to identical across frameworks.

The practical rule: take the grouping from the instrument that binds you (statute first, then contract, then the standard you have chosen) and test your controls against it. Do not spend a quarter arguing about groupings when the controls work.

## 3. From principle to evidence

A principle can be audited only after it has been written as a commitment.

| Level | What it states | Test of adequacy |
|---|---|---|
| Principle | A value or aim, usually from an external instrument | Is its source named? |
| Commitment | What will be done, for which systems, by whom and by when | Could an auditor say whether it has been met? |
| Control | The procedure, role or tool that carries out the commitment | Is it owned, triggered and recorded? |
| Evidence | The record that shows the control operated in the period | Is it dated, attributable and complete? |

**A worked line**, continuing the insurer.

- **Principle.** The OECD's Recommendation on Artificial Intelligence, adopted on 22 May 2019 and amended on 3 May 2024, asks that mechanisms be in place, as appropriate, so that if AI systems risk causing undue harm or exhibit undesired behavior, they can be overridden, repaired or decommissioned safely as needed (Principle 1.4(b); [OECD/LEGAL/0449](https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449)).
- **Commitment.** Every claims system that ranks or scores claimants has a documented manual fallback, a named person authorized to switch to it and a rehearsal at least once a year. The claims director owns the commitment from a stated date.
- **Control.** The fallback procedure in the claims operations manual; the switch authority recorded in the AI inventory; an annual rehearsal scheduled by operational resilience.
- **Evidence.** The rehearsal record: date, participants, time to switch and the claims processed by hand during the test.

Three rules follow. A statement such as "we are committed to fairness" is not an audit criterion, and a report that tests it has tested nothing. Trace every commitment to at least one control and every control to its evidence; a commitment with no control is a public promise with no means of keeping it. And when an organization's published principles are only headings, write the commitments before anyone scopes an assurance engagement.

The OECD text repays a careful read for two more lines. Principle 1.5 asks for traceability of datasets, processes and decisions across the lifecycle, to enable analysis of outputs and responses to inquiry, and for each AI actor to apply a systematic risk management approach to each phase of the lifecycle on an ongoing basis. And the Recommendation treats retirement as part of the lifecycle: the decision to retire a system may come at any point during operation and monitoring. Principle 1.4(b)'s override, repair and decommission mechanisms are what **GRCnext™** calls Switches and Exits. The question to put to any control set is what choices remain when the risk happens.

## 4. The operating model

An operating model says who decides, who answers for the decision and who does the work. Test it on a live system, not on the organization chart: an allocation is real only if the people it names took the decisions the records show.

| Role | Place in the Three Lines Model | What it owns | Record that shows it operates |
|---|---|---|---|
| Governing body | Governing body | Approves the AI policy and the appetite for AI risk; receives reporting; oversees internal audit | Minutes recording AI items and decisions; the approved appetite statement |
| Accountable executive | Management | Authority, budget and the power to stop a system; accepts residual risk within delegated limits and escalates above them | Written appointment; delegation; signed acceptances and stop decisions |
| AI risk committee | Management | Sets method and criteria; reviews assessments; approves deployments within its band; keeps the exception log | Charter with decision limits; minutes; decision log |
| System owner | First line | One system end to end: inventory entry, assessments, controls, monitoring, change | Inventory entry; assessment files; monitoring reports |
| Builders and operators, in house or vendor | First line | Build, test, run and change the system to the owner's specification | Test and validation records; change tickets; logs |
| Risk, compliance, legal, privacy, security | Second line | Expertise, monitoring and challenge; the regulatory register; contract review | Challenge notes; register; review records |
| Internal audit | Third line | Independent assurance over the program, reporting to the governing body | Audit plan; reports; tracked findings |

Design choices to make and write down:

- **Where the program sits matters less than whether its owner can stop a system.** A program housed in legal, risk, technology or a business unit works if the accountable executive has that power, and fails wherever no one does.
- **Central or federated.** One central team suits a firm with a few systems. A group with many business units and systems of different origins does better with one method, one register and common standards at the center and system ownership in the units. Record which model was chosen and why. The usual source of gaps is a hybrid nobody chose.
- **Legal often starts the program,** because the first questions to reach the organization are contract and regulatory questions. That is a starting point, not a design. The owner of each system belongs in the business that uses it.
- **Give the first line a named risk role,** a risk partner inside the team that builds or buys systems. Problems found there never reach a committee.
- **Write whether each committee advises or decides.** A committee that can stop or change a product is a control. One that cannot is a forum, and the register should not credit it as a control.

The accountable executive row is **Final Liability** in organizational form: Final Liability rests with the Human, so every material outcome attaches to a named human owner with decision rights, oversight and the power to intervene, and a committee vote does not replace that name.

**One test for any allocation of responsibility.** However the organization draws its matrix of who does, who answers, who is consulted and who is told, two things must hold: every activity has exactly one person who answers for it, and that person holds the authority the delegation gives them. The stop is the activity most often left with no one. Give the system owner the right to stop in an emergency without a meeting, and let the accountable executive answer for the stop afterwards.

## 5. Decision rights and the decision record

The allocation shows who owns an activity. A delegation of authority shows what each person may commit the organization to. Put six decisions in it:

1. Deploy a system, by tier.
2. Accept residual risk, by rating band.
3. Approve a material change: model, data, configuration, intended purpose, user group or the weight given to the output.
4. Grant an exception to a policy.
5. Stop, suspend or withdraw a system.
6. Report externally, to a regulator or to affected people.

For each, write the holder, the criteria approved in advance, the record kept and the route upward.

**Rules for accepting risk.** An acceptance covers a stated residual rating under stated conditions and lapses at a review date. A rating that depends on a treatment not yet shown to work is a forecast: accept it only as a forecast, with the date by which evidence must arrive and the rating it reverts to if it does not. Write escalation triggers in advance (a rating above the holder's band, an overdue treatment, a control that fails its own test, a change of law or use, a pattern of complaints), because triggers left to judgment seldom fire.

**The insurer's decision record** for the vendor's flag:

| Field | Entry |
|---|---|
| System | Fast-track claims ranking |
| Change | Vendor release adds a "low merit" flag visible to handlers |
| Risk | Handlers read the flag as advice to deny, and valid claims are delayed or denied |
| Rating before treatment | Severity 4 × likelihood 4 = 16, Critical |
| Treatment | Flag hidden until validated on twelve months of closed claims; second review of any denial where the flag was shown; monthly denial rate by region to the claims director |
| Expected rating | Severity 4 × likelihood 2 = 8, Moderate: a forecast until the validation report and two monthly reports are on file |
| Holder | Accountable executive, because 16 is above the committee's band |
| Conditions | Evidence by a stated date; otherwise the rating reverts to 16 and returns to the executive |
| Exit | The claims director may switch the flag off without approval; the fallback is the ranking as it stood before the release |

Criteria, bands and triggers written before the decision are **Informed Intent** applied to risk decisions: purpose, authority, boundaries and exit, stated before anything is done by a human who meets the five authorizer conditions. The reviewer's question for every decision is short: was it taken by someone entitled to take it, on criteria written beforehand, and was it revisited when a trigger fired?

## 6. The minimum set: inventory, policies and controls

A short policy set in which every line names a trigger, an owner and a record does more than a long one that names none.

**Where to start.** An order for a first program:

1. Name the accountable executive and write the delegation. Nothing else holds without it.
2. Build the inventory from the systems already in use, including procured systems and staff use of general-purpose tools. A policy written before the inventory describes an organization that does not exist.
3. Tier every entry, starting from the law: prohibited practices first, then the high-risk or high-impact classes of each law that applies, then the organization's own tiers.
4. Issue three procedures first: the review trigger (what brings a system back for review), the assessment method and the incident route.
5. Set indicators, thresholds and a reporting cadence for each top-tier system.
6. Add the rest as the first cycle shows where it is needed.

**The inventory.** It covers built and procured systems, is versioned and is visible to the committee and the owners. A spreadsheet is enough if it is kept current.

| Group | Fields |
|---|---|
| Identity | Name and identifier; version; status (proposed, in development, in use, suspended, retired); dates of registration, deployment and last review |
| Ownership | System owner; accountable executive; business unit; developer or vendor; contract reference |
| Purpose and context | Intended purpose; prohibited uses; decisions supported or made; degree of automation; users; affected people; jurisdictions of use |
| Technical | Model type; base model and provider; data sources; personal data; integrations; for agents, the principal it acts for, its tools and permissions |
| Classification | Internal tier and basis; the organization's role (provider, deployer or other) under each applicable law; legal classification and its date |
| Assessment | Assessment references and dates; residual rating; acceptance and holder; open treatments and due dates |
| Operation | Indicators, thresholds, cadence; last monitoring result; incidents; changes since last validation; next review |
| Exit | Who may suspend it; the fallback process; the decommissioning plan; data retention on retirement |

A system missing from the inventory cannot be governed, explained or audited, so under **Slow AI** it should not be running. The exit fields are where GRCnext™ becomes concrete.

**The policy set.** At a minimum: an AI policy; a governance charter and delegation of authority; an inventory and classification procedure; a risk and impact assessment procedure; a lifecycle and change control standard; a data governance standard; an acceptable use policy for staff, including general-purpose tools; a third-party AI procedure; an incident and concern reporting procedure, with a channel that can be used anonymously; an exception procedure; a monitoring procedure; a training plan; and an internal audit and management review procedure. Each line of each document names its trigger, record and owner.

**Controls and the measures of the controls.** A risk indicator tells you about the system. A control measure tells you whether the control works, and few programs keep one:

- Committee: the share of top-tier deployments that went through it, and how many of its decisions changed what was deployed.
- Inventory: systems found by a sweep of procurement records, expense lines and network logs that were not in it.
- Second line challenge: the share of challenges that changed a rating.
- Stop: the time from decision to switch-off in the last rehearsal.

## 7. Systems you buy, and agents you deploy

Buying a system does not move accountability for its use to the seller, and giving an agent a task does not move it to the agent.

**Bought systems.** The law already allocates some of this. Under the EU AI Act, a distributor, importer, deployer or other third party becomes the provider of a high-risk system, with the provider's obligations, if it puts its name or trademark on the system, makes a substantial modification to it or changes the intended purpose of a system not classified as high-risk so that it becomes high-risk (Article 25(1), [consolidated text](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02024R1689-20260727), read 17 December 2026). Other jurisdictions allocate duties between developers and deployers in their own ways; check the guides for each.

Terms to settle before signature:

1. Each party's role under each applicable law, and who carries which duty.
2. The documentation the supplier delivers and when it is updated.
3. Notice before a model, data or feature change, with time to re-validate. (The insurer's flag arrived without it.)
4. Test access, including for bias and performance testing on the buyer's own data.
5. Incident notice: what, to whom and how fast.
6. Limits on the supplier's use of the buyer's data, including for training.
7. Exit: data and model portability, transfer support and what continues if the supplier withdraws the product.

A supplier's management system certificate covers a management system within a stated scope, not the product being bought. Read the scope first. Contract terms can share loss between the parties; they do not move duties owed to affected people or regulators.

**Agents.** Controls for each agent or agent workflow:

1. An inventory entry that names the human principal the agent acts for and the accountable owner.
2. Delegated authority written as data: tools, data scopes, spending and transaction limits and the actions that need prior human approval.
3. Credentials issued to the agent, scoped and revocable, never borrowed from a user's session.
4. Actions tiered by severity and reversibility: automatic, approve first or barred.
5. A log of every tool call and output that matters, kept with the inventory record.
6. A stop that does not need the agent's cooperation: revoke credentials, disable tools, halt the runtime. Rehearse it.
7. Testing in a sandbox before release and after any change of tools or permissions.
8. Notice to the people who deal with the agent where the law requires it, and where they would otherwise be misled.

Items 2, 4 and 6 are GRCnext™ for agents: the authority is a Tolerance, the approval step a Switch and the stop an Exit.

## 8. Exercise: trace one system

Choose one live system that affects people. Trace it through the chain below, with its owner, the person who would switch it off and someone from internal audit. For each link, find the record. Stop at the first link that has no owner or no record, and name which of the three causes it is: no person owns it, no activity is defined or no record or tool exists. Each needs a different fix.

| Link | Question | What a working program shows | Common break |
|---|---|---|---|
| Inventory | Is the system listed, with an owner and a purpose? | An entry naming the owner and the only approved use | A vendor feature switched on in an update and never entered |
| Assessment | Were its impacts on people assessed before use? | A dated assessment of who is harmed by a wrong output and how they can ask for review | The assessment covers the vendor's accuracy claims only |
| Treatment | Which controls answer the assessed risks? | Named controls with owners | Controls named but not assigned |
| Operation | Do the controls run? | Logs with names and dates | Reviews stop during a peak |
| Monitoring | Who sees drift and complaints? | A regular report to the owner | Reports go to the vendor, not the owner |
| Stop | Who can switch it off, and has that been tested? | A named person, a documented fallback and one rehearsal | No one is sure the fallback still exists |

Then answer three questions in writing: who accepted the residual risk and under what conditions, and when does that acceptance lapse?

## 9. Discussion questions

1. If your most consequential AI system had to be switched off tonight, who would do it, and what would the business do the next morning?
2. Which of your committees decides, and which only advises? Does your register credit the advisory ones as controls?
3. How would you find an AI feature your vendors switched on last quarter without telling you?

## Sources

Each was read on 17 December 2026 (KST), in the respects this unit relies on.

- Institute of Internal Auditors, [*The IIA's Three Lines Model*](https://www.theiia.org/globalassets/documents/about-us/about-internal-audit/three-lines-model-updated.pdf): the link resolved in the browser; the text was read from a saved copy of the same PDF, Principles 1 to 3.
- Organisation for Economic Co-operation and Development, [Recommendation of the Council on Artificial Intelligence, OECD/LEGAL/0449](https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449): adoption and amendment dates, status, Principles 1.4(b) and 1.5, and the retirement sentence.
- Regulation (EU) 2024/1689, [consolidated text of 27 July 2026](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02024R1689-20260727): Article 25(1).

The insurer is a constructed case. Its facts are invented for the unit.

*Related Academy reading:* [*The Row and the Reason*](the-row-and-the-reason.md) for assessing one system before it enters the chain; [*Accurate for Whom*](accurate-for-whom.md) for testing it for bias; [*The Evidence and the Exit*](the-evidence-and-the-exit.md) for showing that an exit works; [*The Supplier and the Customer*](the-supplier-and-the-customer.md) for the dependency behind a bought system.

---

*This document is provided for general informational and discussion purposes regarding the governance and use of AI. It does not constitute legal advice with respect to any specific matter, jurisdiction or engagement. Statements of law are made as at the dates and for the jurisdictions given beside them and should be confirmed with counsel before reliance.*

**Final Liability rests with the Human.**
