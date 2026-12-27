# The Signature and the Source

**A lawyer's duties when AI does part of the work: conduct rules, courts, privilege and four checklists**

Son-U Michael Paik · Founder, GRC Solutions Korea

17 December 2026 · revised 28 December 2026

**Starting point.** An associate asks a chatbot for authority on a limitation point, gets three cases with plausible citations and pastes them into a brief. A partner signs it. Two of the cases do not exist. Opposing counsel notices, and the associate's first reply to the court says the research was done "with standard tools". Most of the rules that decide what happens next were written before generative AI: the duty to read what you cite, the duty not to mislead a court, the duty to supervise, the duty to keep Client information confidential. This unit is about those duties as courts, bars and regulators now apply them to AI, and about the controls that keep a legal function on the right side of them.

**For:** practicing lawyers, general counsel and the managers of legal functions; law students; governance, risk management and compliance leads who must explain to lawyers what the profession's own rules already require.

**What this unit is and is not.** It is a statement, as at the dates given, of how professional conduct rules, court decisions and privilege law apply to lawyers' use of AI in the United States (New York, California, Florida and the ABA's national guidance), England and Wales and the European Union, and a set of working checklists built from them. It is not legal advice and not a survey of every jurisdiction or every judge's standing order; check the rules of your own bar and court on the day. Where a statement is my inference and not the holding of a source, it says so. The law of the EU AI Act, United States AI statutes and Korea is in [*AI Governance for Boards*](https://github.com/rolldabones/ai-governance-for-boards). The unit adds no doctrine, step, gate, tier or form to this account.

**How to use it.** Read Sections 1 to 5 once (about 45 minutes). Copy the checklists in Section 7 into your own procedures and adapt them.

## In brief

1. In the sources read for this unit, no jurisdiction covered here has amended its rules of professional conduct for AI. California has legislated instead: from 1 January 2027 a statute governs how an attorney uses generative AI (2.3). Its State Bar has also put proposed rule amendments out for comment. Competence, confidentiality, communication, candor, supervision and reasonable fees apply as they always did; the guidance differs mainly on when Client consent and disclosure are required.
2. Courts sanction the filing, not the tool. Every sanctions decision below turns on a lawyer who did not read and confirm what was cited, and the sanctions have grown from fines in 2023 to disqualification, publication and regulatory referral in 2025.
3. Signing is checking. Lawyers who signed or approved a filing without checking it have been sanctioned alongside the lawyer who used the tool.
4. Privilege follows its old elements. A client's own sessions with a consumer chatbot, under terms that allowed disclosure and without counsel's direction, were held neither privileged nor work product; counsel's own prompts have been held opinion work product.
5. The legal function that builds an approved-tool list, a written policy, training, vendor diligence and a stop for its own AI use has built the prototype of the organization's AI management system.

## Contents

1. The risk in one sentence
2. The duties you already have
3. What courts have done
4. Privilege, confidentiality and the logs
5. Agents in a law office
6. Two working rules
7. Four checklists

Sources · Related Academy reading

## 1. The risk in one sentence

AI output rests on probabilistic inference, not verified knowledge. The model does not know; it estimates. Output is fluent and confident and may be wrong, and the reasoning behind it is not open to inspection.

Two facts turn that sentence into a professional problem.

- **Legal products are not exempt.** Some legal research providers have marketed retrieval-augmented generation (RAG) as eliminating or avoiding hallucinations. The first preregistered evaluation of those tools found the claims overstated: hallucination was lower than in a general-purpose chatbot, but the tools from LexisNexis and Thomson Reuters each hallucinated between 17 and 33 percent of the time ([Magesh et al., *Journal of Empirical Legal Studies*, 2025](https://doi.org/10.1111/jels.12413)). The figures describe the versions tested, not today's products. The lesson is not about any vendor. A product built on a language model inherits the model's limits whatever the packaging.
- **The provider has already allocated the risk to you.** OpenAI's Services Agreement for business customers makes the customer responsible for its use of output and for evaluating whether output is accurate and appropriate for its use case (section 4.3), and its consumer Terms of Use tell users not to rely on output as a sole source of truth or a substitute for professional advice ([Services Agreement](https://openai.com/policies/services-agreement/); [Terms of Use](https://openai.com/policies/row-terms-of-use/)). The point is contractual: whoever relies on output carries its accuracy, so the lawyer's own system of checks must carry it.

## 2. The duties you already have

### 2.1 ABA Formal Opinion 512

The American Bar Association's Standing Committee on Ethics and Professional Responsibility issued Formal Opinion 512, *Generative Artificial Intelligence Tools*, on 29 July 2024. An ABA formal opinion is advisory; it binds no one until a jurisdiction adopts its reasoning. It applies the Model Rules as they stood in August 2023.

| Model Rule | Duty | How Opinion 512 applies it to generative AI |
|---|---|---|
| 1.1 and comment 8 | Competence, including the benefits and risks of relevant technology | A reasonable understanding of the specific tool's capabilities and limits, not expertise, kept current as tools change. How much independent checking is needed depends on the tool and the task. Judgment cannot be delegated to the tool. |
| 1.6 | Confidentiality | Assess the risk that inputs are disclosed or accessed by others. Informed consent is required before information relating to the representation goes into a self-learning tool, and boilerplate in an engagement letter is not informed consent. Read the terms of use and privacy policy, or consult someone who has. |
| 1.4 | Communication | Disclosure depends on the facts. It is required when the Client asks, when engagement terms or outside counsel guidelines require it, before Client information goes into a tool that needs Rule 1.6 consent, and where AI use bears on the fee or on a significant decision. The opinion does not claim its list is complete. |
| 3.1, 3.3 and 8.4(c) | Meritorious claims, candor, no misrepresentation | Review output before submission and correct false statements. Check local rules on disclosure. |
| 5.1 and 5.3 | Supervision | Managers set clear policies on permitted use. Supervisors ensure training. Vendors are vetted for credentials, security, confidentiality agreements and retention. |
| 1.5 | Fees | Hourly billing covers time actually spent, prompting and review included, not time saved. A flat fee can become unreasonable if the tool makes the work much faster. General tools are overhead. |

The ABA's website was down on 17 December 2026 (its outage notice was first published on 2 December), so the opinion was read from a widely circulated copy ([Opinion 512, copy](https://www.lawnext.com/wp-content/uploads/2024/07/aba-formal-opinion-512.pdf)).

### 2.2 The consent question

- **Issue.** Must a lawyer obtain informed consent before putting Client information into a generative AI tool?
- **Rule.** Model Rule 1.6 bars revealing information relating to the representation without informed consent, implied authority or an exception, and requires reasonable efforts to prevent unauthorized access. Opinion 512 requires informed consent before input to a self-learning tool. The New York City Bar's Formal Opinion 2024-5 bars confidential Client information, absent consent, from any system that will share it with third parties, and from any system without adequate confidentiality and security protections unless the Client has given informed consent ([NYC Bar](https://www.nycbar.org/reports/formal-opinion-2024-5-generative-ai-in-the-practice-of-law/)). Florida's Opinion 24-1 recommends consent before a third-party tool receives confidential information ([Florida Bar](https://www-media.floridabar.org/uploads/2024/01/FL-Bar-Ethics-Op-24-1.pdf)). California's 2026 guidance says that, as a general matter, confidential Client information must not go into a tool that may present material risks to confidentiality or security without informed Client consent ([State Bar of California](https://www.calbar.ca.gov/sites/default/files/portals/0/documents/ethics/Generative-AI-Practical-Guidance.pdf)).
- **Application.** The variable is where the information goes and what the provider may do with it: train on it, retain it, let staff or subprocessors see it, disclose it. A consumer tool whose terms allow training and disclosure is the clear consent case, and after *Heppner* (Section 4) a privilege risk as well. An enterprise deployment with contractual no-training, retention limits and access controls looks like any other vetted cloud vendor.
- **Conclusion.** Consent is not a universal precondition. It is required, and must be specific, where the tool learns from or exposes inputs. For other tools the duty is documented diligence on the terms and the configuration. A lawyer who cannot say where the data goes has met neither standard.

### 2.3 New York, California and Florida

- **New York.** The New York State Bar Association's *Legal Ethics Guidelines for Lawyers' Use of Artificial Intelligence*, approved by its House of Delegates on 31 October 2026, are the most current New York statement ([NYSBA](https://nysba.org/wp-content/uploads/2026/10/APPROVED-REPORT-AIETC-Ethics-Guidelines-2026-10-23-11AM-V7-FINAL-with-comments.pdf)). They are guidance and do not amend the Rules of Professional Conduct, and they reach legal departments and government law offices as well as firms. Among them: verify material output before relying on it; verify that each citation and quotation exists and supports its point; treat AI note-takers as recordings, with the consent and data-flow controls that implies; disclose AI use when the Client asks or when it significantly supports a decision reserved to the Client; bill actual time; and, for AI systems that can act, define their authority and require a lawyer's approval for consequential actions (Section 5). The New York City Bar's Formal Opinion 2024-5 adds that citations supplied by the Client must be checked too.
- **California.** The State Bar's *Practical Guidance for the Use of Generative Artificial Intelligence in the Practice of Law*, approved by the Board of Trustees on 14 May 2026, replaces the 2023 guidance and addresses agentic AI. It ties confidentiality diligence to the tool's access and autonomy; requires a lawyer to consider disclosing intended AI use and to follow Client instructions that restrict it; treats general tools as overhead and allows matter-specific AI costs only where the fee agreement provides for them, at actual cost; and says no AI system may file, communicate with a court or make representations without attorney review and approval. **By statute, from 1 January 2027:** Business and Professions Code section 6068.1, added by SB 574 (Chapter 858 of 2026, approved 30 September 2026), bars an attorney from delegating the practice of law to generative AI. It bars entering confidential, personal identifying or other nonpublic information into a system whose access to it is not restricted to the attorney and authorized persons bound to protect it. It requires reasonable steps to verify output, citations included, and to correct errors. It requires disclosure of the use of generative AI to the court for all documents submitted to it, and consideration of disclosure for content provided to the public. The same act amends Code of Civil Procedure section 128.7: no paper filed in court may contain a citation that a responsible attorney has not personally verified ([SB 574](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260SB574), read 28 December 2026). The act states no operative date, so the date given is the general one for statutes enacted in 2026. **Proposed, not adopted:** AI amendments to Rules 1.1, 1.4, 1.6, 3.3, 5.1 and 5.3, in a third comment period that closes on 12 January 2027 ([State Bar](https://www.calbar.ca.gov/public-comment/proposed-amendments-rules-professional-conduct-related-artificial-intelligence-0), read 28 December 2026).
- **Florida.** Ethics Opinion 24-1 (19 January 2024) allows generative AI, applies the standards for nonlawyer assistants by analogy, requires a Client-facing chatbot to tell prospective Clients they are dealing with an AI program and bars duplicate or inflated billing.

### 2.4 Europe

- **European Union.** The Council of Bars and Law Societies of Europe (CCBE) published a guide on generative AI for lawyers on 2 October 2025, reading the technology against confidentiality, competence, independence, transparency toward the Client and conflicts of interest ([CCBE guide](https://www.ccbe.eu/wp-content/uploads/2026/09/EN_ITL_20251002_CCBE-guide-on-the-use-of-the-use-of-generative-AI-for-lawyers.pdf)). Its technical guide of 27 March 2026 sets out deployment options from on-premises to vendor-managed services, ties the choice to professional secrecy and says that whether prompts are used for training depends on the provider's contract terms and configuration, not on the model ([CCBE technical guide](https://www.ccbe.eu/wp-content/uploads/2026/09/EN_ITL_20260327_CCBE-technical-guide-on-the-use-of-AI-tools-and-models-by-lawyers.pdf)).
- **England and Wales.** The Solicitors Regulation Authority's Risk Outlook report of November 2023 says firms stay responsible and accountable for AI output, cannot pass responsibility to a vendor or an IT team and should tell Clients when AI will be used on their matter ([SRA](https://www.sra.org.uk/sra/research-publications/artificial-intelligence-legal-market/)). The Law Society's *Generative AI: the essentials* adds supplier due diligence, attention to the often limited warranties in providers' terms and clear communication with Clients on when and how AI tools are used in their matters ([Law Society](https://www.lawsociety.org.uk/topics/ai-and-lawtech/generative-ai-the-essentials)).

### 2.5 Side by side

| Topic | ABA Opinion 512 | New York | California (2026) | Florida | England and Wales |
|---|---|---|---|---|---|
| Consent before input | Required for self-learning tools; no boilerplate | Required for open systems and systems without adequate protections | Required where the tool may present material confidentiality or security risks; from 2027 no nonpublic information into a system without the restricted access the statute requires (2.3) | Recommended for third-party tools receiving confidential information | Check terms and Client agreements |
| Disclosure of use | Fact-dependent; several triggers | On request, for decisions reserved to the Client, or with consent or fee impact | Must consider disclosing to the Client; follow Client restrictions; from 2027 disclose to the court for documents submitted | Notice for costs; chatbots identify themselves | Tell Clients; agree use |
| Fees | Actual time; flat fees may become unreasonable | Actual time; disclose AI charges | Actual time; general tools are overhead | No inflation; actual cost | Not addressed in the pages read |
| Verification | Proportionate to tool and task | Every citation and quotation | Review all output before submission; from 2027 every citation in a court paper personally verified | As for a nonlawyer assistant | Check against authoritative sources |
| Agentic AI | Not addressed | Guideline 9E | Limits, monitoring, review; no autonomous filing | Not addressed | Not addressed in the pages read |

## 3. What courts have done

### 3.1 Four decisions

| Decision | Court and date | What happened | Outcome |
|---|---|---|---|
| *Mata v. Avianca, Inc.*, 678 F. Supp. 3d 443 | S.D.N.Y., 22 June 2023 | Fabricated decisions generated by ChatGPT were cited. Counsel did not withdraw the filing when the cases were questioned and gave shifting explanations. | Rule 11 violation and subjective bad faith; a USD 5,000 penalty on two lawyers and the firm, jointly and severally; letters to the Client and to each judge falsely named as an author ([opinion](https://www.courtlistener.com/opinion/9885417/mata-v-avianca-inc/)) |
| *Park v. Kim*, 91 F.4th 610 | 2d Cir., 30 January 2024 | A reply brief cited a nonexistent decision obtained from ChatGPT and never read. | Counsel referred to the court's Grievance Panel ([opinion](https://www.govinfo.gov/content/pkg/USCOURTS-ca2-22-02057/pdf/USCOURTS-ca2-22-02057-0.pdf)) |
| *Johnson v. Dunn*, 792 F. Supp. 3d 1241 | N.D. Ala., 23 July 2025 | Two motions carried five fabricated citations. Two other lawyers signed or approved without checking. | Public reprimand, publication of the order, disqualification from the case and referral to the state bar for all three; the court found fines an insufficient deterrent ([opinion](https://www.courtlistener.com/opinion/11311593/frankie-johnson-v-jefferson-s-dunn/)) |
| *Ayinde v. London Borough of Haringey* and *Al-Haroun v. Qatar National Bank* [2025] EWHC 1383 (Admin) | Divisional Court, 6 June 2025 | Nonexistent cases in judicial review grounds; in the second case 18 of 45 cited authorities did not exist. | The threshold for contempt was met in *Ayinde* but proceedings were not initiated; referrals to regulators; a list of the court's powers, from public admonition to police referral ([judgment](https://caselaw.nationalarchives.gov.uk/ewhc/admin/2025/1383)) |

What to carry forward:

- **AI use is not the wrong.** The court in *Mata* said there is nothing inherently improper about using a reliable AI tool for assistance. The violation was filing without checking, made worse by what counsel did once challenged.
- **The floor.** *Park* holds that Rule 11 requires, at a minimum, that counsel read and confirm the existence and validity of the authorities cited, and that no AI-specific rule is needed to say so.
- **Signers and supervisors.** *Johnson* sanctioned the lawyers who signed or approved without checking, not only the one who used the tool.
- **Leadership.** *Ayinde* says practical and effective measures must now be taken by those with leadership responsibility, such as heads of chambers and managing partners, and by regulators.

My inference: the first response after a challenge decides much of the sanction. Prompt, full and truthful correction is what mitigated in *Ayinde*, and its absence is what aggravated.

### 3.2 Court rules

- **Fifth Circuit.** After public comment the court decided not to adopt a proposed rule requiring certification of AI use in briefs, reminding counsel that existing rules already require filings to be checked for truthfulness and accuracy and that "I used AI" will not excuse sanctionable conduct ([Fifth Circuit notice](https://www.ca5.uscourts.gov/docs/default-source/default-document-library/court-decision-on-proposed-rule.pdf)).
- **New York state courts.** Administrative Order AO/75/2026, signed 25 March 2026 and effective 1 June 2026, added Part 161 to the Rules of the Chief Administrator. The court system's policy is not to prohibit AI in preparing papers and not to require disclosure by default; each court may adopt a part rule on the model in Appendix A, under which the signature certifies that the paper was reviewed and contains no fabricated authority ([AO/75/2026, copy](https://cdn.eriebar.org/2026/03/AO-75-Artifical-Intelligence.pdf)).
- **Standing orders.** Individual judges' orders are too many and too changeable to list. Check the court's rules and the assigned judge's practices on the day of filing, record the check and comply with any certification as written.

### 3.3 AI output as evidence

In the United States federal courts, proposed Federal Rule of Evidence 707, which would have applied the expert-testimony reliability standard to machine-generated evidence offered without an expert, was published for comment in 2025. The Advisory Committee on Evidence Rules voted in May 2026 to withdraw it as published and to study a modified version ([October 2026 agenda book](https://www.uscourts.gov/sites/default/files/document/2026-10_evidence_rules_agenda_book_9-23_final.pdf)). No version is in force or out for comment ([proposed amendments published for comment](https://www.uscourts.gov/forms-rules/proposed-amendments-published-public-comment)). Until a rule exists, AI output offered as evidence is argued under Rules 702, 901 and 403. Practice point: preserve the system's version, configuration, inputs and validation records from the moment its output may become evidence.

### 3.4 Legal tech and the EU AI Act

- **Issue.** Is a research or drafting tool sold to law firms a high-risk AI system under the EU AI Act?
- **Rule.** Annex III point 8(a) lists AI systems intended to be used by a judicial authority, or on its behalf, to assist in researching and interpreting facts and law and applying the law to concrete facts, and systems used in a similar way in alternative dispute resolution ([consolidated text of 27 July 2026](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02024R1689-20260727)). [Recital 61](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202401689) says final decision-making must remain a human-driven activity, excludes purely ancillary administrative tasks and points to whether a dispute resolution outcome has legal effects for the parties.
- **Application.** A tool whose intended purpose is to assist lawyers advising or representing Clients is not used by or for a judicial authority. The same tool supplied to a court, a tribunal secretariat or an arbitral institution to help decide cases falls within the text. Arbitrators and mediation bodies are the contested edge.
- **Conclusion.** My inference: lawyer-facing legal tech is outside point 8(a); decision support for courts and dispute resolution bodies is inside it. The provider's stated intended purpose decides, so vendor documentation and the contract's scope clause matter. Timing and the rest of the Act are in *AI Governance for Boards*.

### 3.5 Not being the maker is not a defense

A reading in my own course said that securities liability attaches only to the person with ultimate authority over a statement. That is the "maker" test of *Janus Capital Group, Inc. v. First Derivative Traders*, 564 U.S. 135 (2011), under Rule 10b-5(b), and it is not the whole law. In *Lorenzo v. SEC*, 587 U.S. 71 (2019), the Supreme Court held that a person who disseminates false statements to investors with intent to defraud can be liable under Rule 10b-5(a) and (c) and related provisions even if not the maker ([Supreme Court](https://www.supremecourt.gov/opinions/18pdf/17-1077_21o3.pdf)). A lawyer who circulates an AI-drafted statement cannot rely on not having made it.

## 4. Privilege, confidentiality and the logs

Privilege follows the same elements as before AI: a communication between client and counsel, kept confidential, for legal advice. Work product follows counsel's involvement. The decisions of 2024 to 2026 apply those elements to prompts, outputs and logs.

### 4.1 Counsel's prompts

In *Tremblay v. OpenAI, Inc.*, No. 23-cv-03223-AMO (N.D. Cal. 8 August 2024), plaintiffs' counsel had tested ChatGPT and pleaded some of the results. The district judge held that prompts crafted by counsel reflect counsel's mental impressions and are opinion work product, and that waiver reached only the prompts, outputs and settings behind the results put in the complaint, not counsel's undisclosed tests ([order, copy](https://www.law.berkeley.edu/wp-content/uploads/archive/2025/12/Tremblay-v-OpenAI-Inc.pdf)). Practice point: what counsel files from an AI session defines the waiver. Keep test sessions apart from sessions whose output will be used.

### 4.2 A client's consumer chatbot sessions

*United States v. Heppner*, 820 F. Supp. 3d 292 (S.D.N.Y. 2026), memorandum of 17 February 2026 after a bench ruling on 10 February ([memorandum](https://www.courtlistener.com/opinion/11085399/united-states-v-bradley-heppner/)).

- **Issue.** Were documents recording a criminal defendant's exchanges with a consumer AI platform, later sent to his lawyers, protected by privilege or work product?
- **Rule.** Attorney-client privilege requires a communication between client and attorney, intended to be and kept confidential, for the purpose of legal advice. Work product requires preparation by or at the direction of counsel in anticipation of litigation.
- **Application.** The platform was not an attorney. Its privacy policy told users that inputs and outputs are collected, may be used for training and may be disclosed to third parties, governmental regulatory authorities included, so there was no reasonable expectation of confidentiality. Sending unprivileged material to counsel afterward does not make it privileged. Counsel had not directed the sessions, so they were not work product.
- **Conclusion.** Neither protection applied. The court suggested that if counsel had directed the use, the tool might arguably have worked like a lawyer's agent within the privilege, citing *United States v. Adlman*, 68 F.3d 1495 (2d Cir. 1995), which relies on *United States v. Kovel*, 296 F.2d 918 (2d Cir. 1961).

This is a district court ruling and only persuasive elsewhere; its reasoning rests on the specific privacy policy in evidence. The tool in the case happened to be Claude, the model I build with; the reasoning would be the same for any consumer service on the same terms.

### 4.3 The logs themselves

In the consolidated copyright litigation against OpenAI in the Southern District of New York (No. 25-md-3143), a magistrate judge ordered OpenAI on 13 May 2025 to preserve output log data that would otherwise have been deleted, including data users had asked to delete ([order, ECF 551](https://storage.courtlistener.com/recap/gov.uscourts.nysd.612697/gov.uscourts.nysd.612697.551.0.pdf)). On 5 January 2026 the district judge affirmed orders requiring production of a de-identified sample of 20 million ChatGPT conversation logs ([order, ECF 1021](https://storage.courtlistener.com/recap/gov.uscourts.nysd.640396/gov.uscourts.nysd.640396.1021.0.pdf)). Practice point: a provider's deletion setting is a default, not a guarantee. An order in someone else's case can suspend it, and retained logs can be produced.

### 4.4 How practitioners read *Heppner*

Two law firm commentaries read the ruling narrowly. Covington confines it to a public, nonconfidential tool used without counsel's direction and recommends that in-house teams adopt an acceptable use policy for legally sensitive work, approved enterprise tools, retention limits and training ([Inside Privacy](https://www.insideprivacy.com/artificial-intelligence/ai-and-legal-privilege-key-takeaways-from-us-v-heppner/)). Debevoise, writing before the memorandum, gives its authors' view that an enterprise tool that does not train on inputs should be treated differently, calls enterprise use no guarantee of privilege, though it should strengthen a claim, and recommends that a nonlawyer working at counsel's direction say so in the prompt ([Debevoise Data Blog](https://www.debevoisedatablog.com/2026/02/11/district-court-rules-ai-generated-documents-are-not-protected-by-privilege/)). My reading: neither changes the rule. Both turn its two failed elements, confidentiality and counsel's direction, into controls a legal function can design and evidence.

### 4.5 In-house counsel before the European Commission

In *Akzo Nobel Chemicals Ltd and Akcros Chemicals Ltd v European Commission*, Case C-550/07 P (14 September 2010), the Court of Justice held that in Commission competition investigations legal professional privilege covers communications with an independent lawyer, meaning one not bound to the client by employment, and not exchanges with in-house lawyers ([EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:62007CJ0550)). My inference: in such an investigation an in-house lawyer's AI-assisted analysis is no better protected than the in-house lawyer's own memo, whatever tool was used. Analysis that must stay protected goes through external counsel.

### 4.6 Practice points

- Classify tools by where the data goes: consumer, enterprise with contractual protections, or private deployment. Tie permitted data classes to each tier in the AI policy.
- Read the provider's terms and privacy policy for training, retention, human review, subprocessors and disclosure to authorities. *Heppner* turned on those terms.
- Tell Clients and employees in writing not to discuss a dispute, an investigation or legal advice with a consumer chatbot. The same instruction belongs in a litigation hold notice.
- Where AI-assisted analysis is needed on a legal matter, have counsel direct it and record the direction in writing and in the prompt, in a tool with confidentiality terms. This is the path *Heppner* left open, not a holding.
- Treat prompts, outputs and logs as documents for preservation and discovery, including vendor-side logs.

## 5. Agents in a law office

An AI system that can act (send, file, change records, move money) is the principal-agent problem at the speed of software. New York's Guideline 9E is the most specific professional text I have found on it. A lawyer who deploys such a system remains responsible for it, with oversight proportionate to its authority:

1. Define in advance the tasks it may perform and the matters and data it may reach.
2. Require a lawyer's approval before any consequential or not readily reversible action: filing or serving, substantive communications, transferring funds, executing an agreement, changing deadlines, changing records or permissions, conflict determinations and disclosing confidential information.
3. Keep a record of what it did, when and on whose instruction.
4. Monitor it, and suspend use when it acts outside its authority.
5. Test the safeguards periodically, including those against unauthorized instructions.

California's 2026 guidance makes the same point in its own words: the stronger the autonomy, the stronger the supervisory controls, and no AI system may file or speak to a court without a lawyer's review and approval.

Defining an agent's authority before it acts, with approval points and a stop, is **Informed Intent** applied to a law office.

## 6. Two working rules

I teach two rules of use. The strict one is for lawyers: own your mental model and your chain of reasoning and impose both on the model. The softer one, MODEL+R, is for everyone in the organization, because a deployed assistant does not tell the user at the keyboard what the organization's policy requires.

| Letter | Rule |
|---|---|
| M | Maintain ownership: the user's reasoning stays in charge. |
| O | Outline objectives: context, goal and constraints in every prompt. |
| D | Develop the prompt and iterate; keep sensitive data out. |
| E | Evaluate output: check facts, then accuracy, bias, tone and relevance. |
| L | Log key information: brief records of prompts, outputs and decisions. |
| +R | Review and manage risk: human review for important matters, escalation of high-risk uses. |

For lawyers, where accuracy carries more weight, structure each request as ABCDE: Audience, Background, Clear instructions, Detailed parameters and Evaluation criteria. Write standing requirements into the tool's custom instructions: review all output, verify sources, flag legal uncertainty and mark what needs human review.

Imposing the lawyer's own model on the tool is **Slow AI** at the scale of one user: output the lawyer cannot follow, explain or check is not ready to be used.

## 7. Four checklists

Each item is a practice point unless the section it cites states it as law.

### 7.1 Before an AI tool touches a matter

1. Place the tool in a tier by where data goes: consumer, enterprise with contractual protections or private deployment (4.6).
2. Read the terms of use and privacy policy for training, retention, human review, subprocessors and disclosure to third parties and authorities, or get a written summary from someone who has (2.1).
3. Decide whether information relating to the representation goes in. If it does and the tool learns from inputs, shares them or lacks adequate protections, obtain specific informed consent; boilerplate does not count (2.2). In California, from 1 January 2027, first confirm that access to the information in the system is restricted to the attorney and authorized persons bound to protect it; if it is not, the information does not go in (2.3).
4. Check the engagement terms and outside counsel guidelines for restrictions on AI and for disclosure duties (2.1, 2.3).
5. Decide whether disclosure to the Client is triggered (2.1, 2.5).
6. Decide how the work is billed: time actually spent, general tools as overhead (2.1, 2.3).
7. For a tool that can act, set its authority, the actions that need a lawyer's approval, the log and the stop before it starts (Section 5).
8. Record the tool, the task and these decisions in the matter file.

### 7.2 Before filing

1. Pull every cited authority from an authoritative source and read it (*Park*, 3.1).
2. Confirm that each quotation exists and that each authority supports the proposition it is cited for; a real case cited for the wrong point is also an error (*Ayinde*, 3.1; New York, 2.3).
3. Check citations supplied by the Client or co-counsel the same way (2.3).
4. On the filing date, check the court's rules and the judge's practices on AI, record the check and make any certification exactly as worded (3.2). In California, from 1 January 2027, disclose the use of generative AI to the court for every document submitted (2.3).
5. Every signer and every supervising lawyer confirms that the checks were done (*Johnson*, 3.1).
6. Do not let an agentic tool file, communicate with the court or make representations (California, Section 5).
7. If an error surfaces after filing, correct it at once, in full and truthfully (*Mata* and *Ayinde*, 3.1).

### 7.3 The legal function's own AI management system

1. A written policy: approved tools, data tiers, prohibited uses and when legal must be consulted (2.1, 2.3).
2. An inventory of tools and uses, including shadow use found by asking.
3. Training before access and on change, with MODEL+R as the user-level summary (Section 6).
4. Supervision rules for lawyers, staff and vendors, and controls for agentic tools (Section 5).
5. Billing rules (2.1, 2.3).
6. A preservation map for prompts, outputs, logs and note-taker recordings, including vendor-side logs (4.3).
7. An incident procedure for fabricated citations, data exposure and misdirected agent actions, with immediate correction (3.1).
8. Review of tools and policy on a fixed cycle and whenever a tool's model or terms change.
9. A named lawyer who owns each AI-assisted output. **Final Liability** at the level of practice means exactly that.

### 7.4 Instructions to Clients and employees in a dispute or investigation

1. Do not discuss the matter, the facts or counsel's advice with a consumer AI tool (4.2).
2. Do not paste counsel's communications into a consumer AI tool, or into any tool without confidentiality terms (4.2).
3. Preserve existing AI chats, prompts and outputs about the matter (4.3).
4. Use AI on the matter only at counsel's written direction, in a tool counsel has approved, and say in the prompt that the work is at counsel's direction (4.4).
5. Keep AI note-takers out of privileged meetings unless counsel has cleared recording law, consent and data flow (2.3).
6. Where European Commission competition proceedings are possible, send analysis that must stay protected through external counsel (4.5).

## Sources

Each was read on 17 December 2026 (KST) in the respects this unit relies on, at the link given unless a note says otherwise. Statements of law are as at that date, except the California statute and proposed rules, read on 28 December 2026.

- American Bar Association, Formal Opinion 512 (29 July 2024), read from a copy while the ABA website was offline.
- New York City Bar, Formal Opinion 2024-5; New York State Bar Association, *Legal Ethics Guidelines for Lawyers' Use of Artificial Intelligence* (2026); State Bar of California, *Practical Guidance* (2026); Florida Bar, Ethics Opinion 24-1. California SB 574 (Chapter 858 of 2026) and the State Bar's notice of proposed rule amendments, both read 28 December 2026.
- CCBE guide (2025) and technical guide (2026); Solicitors Regulation Authority, Risk Outlook (2023); Law Society, *Generative AI: the essentials*.
- *Mata v. Avianca*; *Park v. Kim*; *Johnson v. Dunn*; *Ayinde* [2025] EWHC 1383 (Admin); Fifth Circuit notice; New York AO/75/2026, read from a bar association copy.
- Advisory Committee on Evidence Rules, October 2026 agenda book; uscourts.gov, proposed amendments published for comment.
- Regulation (EU) 2024/1689, consolidated text of 27 July 2026, Annex III point 8(a), and Recital 61 in the Official Journal text.
- *Lorenzo v. SEC*; *Tremblay v. OpenAI*; *United States v. Heppner*; orders of 13 May 2025 and 5 January 2026 in *In re OpenAI* (S.D.N.Y.); *Akzo Nobel* (C-550/07 P).
- Debevoise commentary on *Heppner*. The Covington commentary was read in full earlier the same day; at the final link check its page served a browser check instead of the article.
- Magesh et al., *Journal of Empirical Legal Studies* (2025); OpenAI Services Agreement and Terms of Use.

The associate and the brief in the starting point are invented.

*Related Academy reading:* [*Sounds Good*](sounds-good.md) on how to characterize AI output; [*Using Claude for Legal with The Slow AI Kitchen*](using-claude-for-legal-with-the-slow-ai-kitchen.md) for a working setup; [*Slow AI for the Chief Legal Officer*](slow-ai-for-the-chief-legal-officer.md) for the general counsel's program; [*The Goalie and the Toolbox*](the-goalie-and-the-toolbox.md) for the in-house tools these duties sit inside.

---

*This document is provided for general informational and discussion purposes regarding the governance and use of AI. It does not constitute legal advice with respect to any specific matter, jurisdiction or engagement. Statements of law are made as at the dates and for the jurisdictions given beside them and should be confirmed with counsel before reliance.*

**Final Liability rests with the Human.**
