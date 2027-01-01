# The Goalie and the Toolbox

**All I knew before AI, brought up to date: a field guide for building governance, risk management and compliance where there is none, with AI to help do the work**

Son-U Michael Paik · Founder, GRC Solutions Korea

29 November 2026 · revised 16, 24 and 28 December 2026

Korean edition: [골키퍼와 공구함](the-goalie-and-the-toolbox-ko.md), a working translation, in review (검토 중인 번역본).

Vietnamese edition: [Thủ môn và Hộp đồ nghề](the-goalie-and-the-toolbox-vi.md), a working translation, in review (bản dịch tạm thời, đang được rà soát). Both were made by machine and sent to native readers for review on 16 December 2026. This English text is the text of record.

---

## Preface

Four short documents hold most of what I learned from work before AI. The first is a one-page slide from Palo Alto, made in 2003 for my first consulting firm, QEDasi, when I was representing startups and venture investors and needed a way to explain a venture-backed company on one balance sheet. The second is a handbook I wrote in 2008 after my time as General Counsel at STX, on how a group of companies that had grown without a legal function could build one. The third is *Ten Tools for In-House Lawyers*, which I wrote at SeAH to onboard the lawyers who joined my team. The fourth is the two-page *Toolbox* of strategy tools that I carried into almost every consulting engagement. Like all good toolboxes, it ended up holding a collection of useful tools and frameworks I picked up along the way: fit for purpose, and then some.

The context was always the same: firms, whether startups or conglomerates, that did not have adequate governance, risk management and compliance. Each document was written to help someone build it.

I am proud of them, and I used them a great deal. They are also dated. Some of the standards they cite have been replaced, one statement of law was wrong and every one of them was written for a world in which the scarce thing was information. That world has gone. A lawyer or consultant can now put AI to work on almost every task these documents describe, and the hard part of the work has moved.

This guide takes what I knew and improves it for that world. It keeps the tools, because they still work. It says what has changed about each one. It shows how to use AI to do the work faster and better, and what to watch for when you do. Where my other resources go deeper on using AI well, it points to them.

It is also an origin story. Almost everything else I have published on GitHub grew out of these four documents. "Yes, if" became the doctrine I call **Informed Intent**. The memo to file, a named person signing for a risk, became **Final Liability**. The legal service systems of *Ten Tools* became the **Slow AI Kitchen**, a method for doing professional work with AI. The 2008 department became a workbook for building governance, risk management and compliance. When the tools met AI, each of them needed a fuller answer than a paragraph, and those answers are the rest of the account. [Section 25](#25-origin-story-from-these-tools-to-the-rest-of-the-account) maps the tools to what they became.

Son-U Michael Paik

---

**What this guide does.** It does three things with each tool. It states the tool as it was taught, because the method is the part that lasts. It says what changes now that information, drafts and analysis are cheap. And it shows how to use AI to help do the work, with the controls that make the result safe to rely on. The resources for learning to use AI well are gathered in [Section 25](#25-origin-story-from-these-tools-to-the-rest-of-the-account) and linked where they apply.

**How to read it.** In thirty minutes: Sections 1, 2, 21 and 24, which give the argument, the role, the first ninety days and the two forms. In full: Parts I to V in order. For teaching: the questions for discussion that close each Part, with the sections they draw on.

**For:** the lawyer who arrives in a startup, a mid-sized company or a group of companies and finds work but no system: no intake, no contract register, no risk register, no reporting line that can stop a bad decision and, in most cases now, AI in use somewhere that nobody has authorized. It is also for the General Counsel or Chief Legal Officer (CLO) who has to build that system with the people and budget actually available, for the consultant brought in to help and for the student who wants to learn how this work is done. It does not teach law. It assumes the reader knows the law of his or her own specialty and supplies the method for the rest.

**How each tool is laid out.** Every tool in Parts II and III has four parts:

- **The tool**: the method as it was taught.
- **What changes**: what AI does to the work the tool was built for.
- **Using AI for it**: practical ways to put AI to work on the task.
- **Watch for**: the controls that keep the result reliable and the firm safe.

Each Part ends with questions for discussion, for use in a class, a workshop or a team meeting.

**How it relates to the rest of this account.** [*Slow AI for the Chief Legal Officer*](slow-ai-for-the-chief-legal-officer.md) governs AI at CLO altitude; this guide is the legal function underneath it. The method for using AI in professional work is the [Slow AI Kitchen](https://github.com/rolldabones/slow-ai-kitchen). The doctrine is [DOCTRINE.md](https://github.com/rolldabones/rolldabones/blob/main/DOCTRINE.md). The workbook an engagement builds from is [grc-workbook](https://github.com/rolldabones/grc-workbook). The maintained statement of AI law for the European Union, the United States and Korea is [ai-governance-for-boards](https://github.com/rolldabones/ai-governance-for-boards), and this guide does not restate it. An earlier reading of *Ten Tools* as an incoming General Counsel's entry kit, mapped onto that repository's method, is in [grc, `01-method/ten-tools.md`](https://github.com/rolldabones/grc/blob/main/01-method/ten-tools.md), an archived edition.

**Durability.** The tools are older than any model and will outlast the current ones. The statements of law and of standards are dated in the source note at the end and must be checked against a current primary source before they are relied on. The ways of using AI described here name no model or vendor, because whatever is current when you read this will have been replaced. The one vendor-specific guide this guide points to, [*Using Claude for Legal with The Slow AI Kitchen*](using-claude-for-legal-with-the-slow-ai-kitchen.md), is a dated snapshot and says so.

---

## Contents

**Part I. The job and the shift**
- [1. What AI changes, and what it does not](#1-what-ai-changes-and-what-it-does-not)
- [2. The goalie](#2-the-goalie)
- [3. Three problems of in-house practice](#3-three-problems-of-in-house-practice)

**Part II. The ten tools**
- [4. Tool 1: Who, what, when, where, why and how](#4-tool-1-who-what-when-where-why-and-how)
- [5. Tool 2: Risk categorization, systems, communications and capacities](#5-tool-2-risk-categorization-systems-communications-and-capacities)
- [6. Tool 3: Speed-learning](#6-tool-3-speed-learning)
- [7. Tool 4: Mapping people, real and unreal](#7-tool-4-mapping-people-real-and-unreal)
- [8. Tool 5: Business mapping](#8-tool-5-business-mapping)
- [9. Tool 6: Legal service systems](#9-tool-6-legal-service-systems)
- [10. Tool 7: Contracts](#10-tool-7-contracts)
- [11. Tool 8: Training and education](#11-tool-8-training-and-education)
- [12. Tool 9: Advisory and transactions](#12-tool-9-advisory-and-transactions)
- [13. Tool 10: Litigation support and management](#13-tool-10-litigation-support-and-management)

**Part III. The strategist's toolbox**
- [14. Questions and more questions](#14-questions-and-more-questions)
- [15. The reality check and the project plan](#15-the-reality-check-and-the-project-plan)
- [16. Position: SWOT, the portfolio and the five forces](#16-position-swot-the-portfolio-and-the-five-forces)
- [17. The customer's view of the marketing mix](#17-the-customers-view-of-the-marketing-mix)
- [18. Change](#18-change)

**Part IV. The department**
- [19. Building the legal function from nothing](#19-building-the-legal-function-from-nothing)
- [20. Measuring the legal function](#20-measuring-the-legal-function)
- [21. The first ninety days](#21-the-first-ninety-days)

**Part V. Reference**
- [22. What changed between the originals and now](#22-what-changed-between-the-originals-and-now)
- [23. Working lists](#23-working-lists)
- [24. Two forms](#24-two-forms)
- [25. Origin story: from these tools to the rest of the account](#25-origin-story-from-these-tools-to-the-rest-of-the-account)
- [Source basis and checks](#source-basis-and-checks)

---

## Part I. The job and the shift

## 1. What AI changes, and what it does not

**The old constraint.** Every tool in the four originals answers one problem: in a firm without governance, risk management and compliance, the lawyer does not know enough. The business knows more than the lawyer does, the risks are hidden in silos, the contracts are scattered and nobody has written down how anything works. So the tools are ways of gathering information quickly and turning it into something the firm can act on: ask, look and listen; map the people and the entities; read the contracts; sort the risks; build the systems.

**The new constraint.** AI has made information, drafts and analysis cheap. A model will summarize a data room in minutes, draft a contract in seconds, map an industry from public sources and produce a risk register from a folder of documents. What it will not do is tell you which of its outputs are wrong, decide whether the firm should act on them or answer for the consequences. The scarce things are now different. What was scarce was information about the business, time to draft and analyze, lawyers to do the work and knowledge of the law in an unfamiliar area. Four other things are scarce now:

- **Verification**: knowing which of the abundant information is true.
- **Judgment**: deciding what the analysis means and whether to act.
- **Authorization**: someone with the standing to say yes, on what terms and with what way out.
- **The stop**: someone able and willing to halt a process that is going wrong.

**Three shifts follow, and they run through every tool in this guide.**

1. **From gathering to verifying.** The lawyer used to spend most of the effort finding things out. Now much of the finding can be delegated, and the effort goes into checking what was found against primary sources and against the people who know.
2. **From advising to authorizing.** The lawyer used to advise and leave the decision to the business. Now the business is deploying AI that acts, and somebody has to authorize each use: what it is for, what it may do, where its limits are and how it is stopped. That authorization is legal work.
3. **From doing to supervising.** The lawyer used to do the work, or have juniors do it. Now a model can do a first version of most of it, and the lawyer's work is to set the task, check the output and sign for the result. Supervising a model well is a skill, and so is training people who will supervise.

**What does not change.** The questions are the same, and asking them is still the lawyer's job. The business is still the point of the work. A firm without governance, risk management and compliance still lacks a system, and AI does not supply one: it makes the gap wider, because the firm can now do more, faster, with nobody accountable. And the outcome still attaches to a person.

**Two uses of AI in this guide.** AI appears here in two roles. It is a tool the reader can use to do the work: each tool's *Using AI for it* paragraph shows how. And it is a subject the firm must govern: each tool's *Watch for* paragraph says what to control. The two are the same discipline seen from two sides. The [Slow AI Kitchen](https://github.com/rolldabones/slow-ai-kitchen), the method this account offers for using AI in professional work, puts that discipline in five operating rules:

1. Think before prompting.
2. Define success before producing output.
3. Use AI inside a bounded frame.
4. Verify before reliance.
5. Keep responsibility human.

**The three doctrines.** The account states the discipline in three doctrines, each with a sanctioned short form.

- **Slow AI**: *Slow AI: AI that cannot be governed, explained and audited is not deployed; the three tests are conjunctive, and the doctrine is a precondition, not a speed limit.*
- **Informed Intent**: *Informed Intent: no AI system acts without prior authorization stating its purpose, authority, boundaries and exit, given by a human who meets the five authorizer conditions.*
- **Final Liability**: *Final Liability rests with the Human: every material outcome attaches to a named human owner with decision rights, oversight and the power to intervene.* Its vernacular form is AOTL, ass on the line.

Between them the doctrines answer the four scarcities. Slow AI answers verification, by its three tests: governed, explained, audited. Informed Intent answers authorization, by its four elements: purpose, authority, boundaries, exit. Final Liability answers judgment and the stop, by its three attributes: decision rights, oversight, the power to intervene.

## 2. The goalie

The 2008 handbook opened with one image: the legal department is the company's goalie, and nobody sensible plays the game without one. The image holds, and it carries three claims that a lawyer arriving in a firm without governance, risk management and compliance has to make good.

**The legal function is part of management.** Its primary function is protection against the downside, but it is management all the same. A lawyer does not have to make the final decision to be part of how the decision is made. In a firm where responsibility is pushed upward until one person decides everything, most of the people called managers are in fact advisors who report up the line with a recommendation. The lawyer is one of them and should claim the seat.

**The default answer is "Yes, if".** A business Client hears "No" and "Wait" as non-answers. "Yes, if" tells the Client what has to be true for the thing to go ahead and makes the lawyer part of getting there. A "No" is still available, and it is stronger for being rare.

**The lawyer plays every position the Client needs and teaches the Client which one matters.** The handbook named three. Some internal Clients want a Cheerleader, someone to bless what has already been decided. Some want a Waterboy, a helper who drafts and files. A few understand the Goalie, the lawyer as part of the company's system of control. The Waterboy role is a good start, because it gets the lawyer into the business unit, where trust and knowledge are earned. The Cheerleader role is a cost unless the person asking is the one whose support the function needs to survive. The Goalie role is the job, and since a firm that never had a legal function has no history of one, the lawyer explains the role while playing it.

**What changes.** "Yes, if" has become the most important sentence in the lawyer's vocabulary, because an AI authorization is a "Yes, if" in writing. Yes, this system may be used, if it serves this purpose, acts within this authority, stays inside these boundaries and can be stopped this way. Those four conditions are the four elements of an Informed Intent authorization. The lawyer who has always answered "Yes, if" already knows how to write one; the form is in [Section 24](#24-two-forms).

The goalie also has more to stop now. AI systems in the firm draft, summarize, recommend and, increasingly, act, and none of them can answer for what it produces. A firm without governance, risk management and compliance usually has no named owner for any of its AI use. The goalie's first act in the age of AI is to find out where AI is in use and to get a name, a decision right and a stop attached to each use.

**Using AI for it.** The goalie can use AI to see more of the field. Ask a model to read the firm's software subscriptions, expense records and vendor list for AI services; to draft the "Yes, if" conditions for a proposed use from a description of it; or to argue the case against a proposal so that the lawyer hears the objections before the meeting does.

**Watch for.** The Cheerleader problem in a new form. A business unit that has already decided to deploy a tool will ask the lawyer to bless it, and a model will cheerfully write the blessing. The lawyer's value is the "if".

## 3. Three problems of in-house practice

*Ten Tools* began from three problems that make in-house work different from practice in a law firm. None is solved by knowing more law. Each is solved by a way of working, and each has changed.

| Problem | What it is | How the tools answer it | What changes |
|---|---|---|---|
| Information | The internal Client knows the subject far better than the lawyer, because the Client lives in it every day, and the lawyer has no portfolio of similar matters to lean on | Ask, look and listen (Tool 1), learn fast (Tool 3), map the business (Tools 4 and 5) | AI narrows the gap in general knowledge in hours. It does not narrow the gap in knowledge of this business, which still lives in people. And the Client now arrives with a model's answer and asks the lawyer to confirm it; fluency is not knowledge (see [*Sounds Good*](sounds-good.md)) |
| Baggage | The lawyer sees the same Clients again and again, and the history with each becomes an asset or a weight that cannot be set down | Treat every matter as an engagement with a clear start, scope and close, so that the history accumulates as an asset | Much of the history is now drafted by machines. A memo a model wrote and a person signed looks exactly like one a person reasoned through. Unless the record shows which is which and who checked it, the baggage includes decisions nobody actually made |
| Swiss Army knife | The lawyer is expected to handle alone what a firm would distribute across its practice groups | Build systems (Tool 6) and a network of outside specialists before they are needed ([Section 19](#19-building-the-legal-function-from-nothing)) | AI widens the lawyer's reach, and management will expect it to make one lawyer a whole firm. It widens reach, not judgment. The gap between the two is where the risk sits, and the lawyer has to say so before management finds out the hard way |

One more point from *Ten Tools* applies with particular force where nothing has been designed. In a law firm, the work comes to the lawyer. In-house, the lawyer is largely responsible for finding the problems before they become matters. *Ten Tools* put it as test-taking: a good student answers the questions well, and an in-house lawyer has to write the questions. A lawyer who waits for work in a firm without governance, risk management and compliance will wait until the first crisis, and that crisis will be the first matter. AI does not change this. A model answers the questions it is asked. Writing the questions is still the job.

### Questions for discussion: Part I

1. Of the four scarcities in Section 1, which is scarcest in your organization today, and who, by name, supplies it?
2. Write the "Yes, if" for an AI use your organization already has. Which of the four conditions could you not fill in?
3. Which role do your internal Clients expect from you: Cheerleader, Waterboy or Goalie? What would change their expectation?
4. Pick one memo or decision from the past year. Could you tell from the record whether a person or a machine did the reasoning?

---

## Part II. The ten tools

The tools are used together. In the sequence *Ten Tools* gave them: the lawyer develops an evolving understanding of the business (Tool 1) and of the legal and other risks it faces (Tool 2), by speed-learning (Tool 3), by asking, looking and listening to people both real and unreal (Tool 4) and by mapping and modeling the business and its functions (Tool 5), so that it can be served through systems (Tool 6) for contracts (Tool 7), training and education (Tool 8), advisory work (Tool 9) and litigation (Tool 10). *Ten Tools* was designed to be taught in a workshop of a couple of hours, with the rest assigned for reading and then deployed across a year. That design still works, and AI now shortens the reading and the deployment.

## 4. Tool 1: Who, what, when, where, why and how

**The tool.** Before advising the business, interrogate it. Ask who does what, when and where and how, and above all why, at every meeting, call and email, without apology for not knowing. The question asked most often of an in-house lawyer will be how: how can we do this within the law, and what has to change so that it is? The how cannot be answered until the other five are. And if an activity cannot be tied to how the business creates and captures value, the next question is why the business is doing it at all.

The six questions overcome the information problem faster than any treatise, because a Client who has never been asked why will often learn something from answering. Asked across many matters and many people, they also leave the lawyer with a web of information and contacts across the organization. That web is what turns the baggage into an asset.

**What changes.** The six questions now have two targets: the business, as before, and every AI use in it. Asked of an AI use, each question maps to a control that a firm without governance, risk management and compliance does not yet have.

| Question | Asked of an AI use | What the answer becomes |
|---|---|---|
| Who | Who decided to use it, and who answers for what it produces? | The named human owner |
| What | What task does it do, and what may it not do? | The scope and the boundaries |
| When | When does it run, and when is its output relied on? | The point at which the owner confirms it, and how long accountability holds |
| Where | Where does the data go, and where does the provider process it? | Data protection, confidentiality and residency review |
| Why | Why this task, and what business objective does it serve? | The stated purpose |
| How | Which model, which tools and which permissions, and how is it stopped? | The authority and the exit |

The What, Why and How rows supply the four elements of an Informed Intent authorization. Asked of every use, the six questions become the columns of an AI use register, the first form in [Section 24](#24-two-forms).

**Using AI for it.**
- Before a meeting, ask a model to read what is public about the business unit or the counterparty and to draft the six questions specific to it. You arrive with better questions.
- After a meeting, give the model your notes (in an approved tool) and ask it to sort what you learned into the six questions and to list what is still unanswered. Take the gaps to your next meeting.
- Use the expanded grid in [Section 14](#14-questions-and-more-questions) as a prompt: ask the model to generate the "should" and "else" questions for a process you are reviewing.

**Watch for.** The model can draft questions; it cannot attend the meeting. The why lives in people, and some of it is not written down anywhere a model can read. Do not paste meeting notes, personnel matters or Client confidences into a tool the firm has not approved for that data.

## 5. Tool 2: Risk categorization, systems, communications and capacities

**The tool.** Sort the organization's risks on the known-knowns grid and route each quadrant to the response that fits it.

| Quadrant | What it is | Response |
|---|---|---|
| Known knowns | Risks the legal team knows about and understands | Systems: contracts (including insurance), projects, litigation management, training and education, dealt with one by one |
| Unknown knowns | Risks someone in the organization knows about and the legal team does not | Communications: dig into the silos, ask informed questions, run an inward-facing due diligence |
| Known unknowns | Gaps the legal team knows it has | Training for the lawyers and education for the internal Clients, until the gap is closed and the risk is a known known |
| Unknown unknowns | What nobody can foresee | No system answers it. Keep slack capacity in reserve by letting "good enough is good enough" govern the work that does not need perfection |

The work of the middle two rows is to move risks into the first. The last row is a discipline of capacity, not a failure of planning: a legal team running at full output has nothing left for the day no one foresaw.

A mergers and acquisitions workshop of 2016 added a fifth state the grid does not show, the *wrongly "known"*: a risk the organization treats as a known known that is not one. In a deal it is carried by warranties and the post-closing memo. In a firm without governance, risk management and compliance it is the most dangerous state of all, because nobody is looking.

*Ten Tools* read legal risk through the definition in ISO 31000, the risk management guidelines of the International Organization for Standardization (ISO), under which risk is the effect of uncertainty on objectives, and sorted legal uncertainty into four kinds:

- **Litigation risk** is the easiest to see and the most expensive to meet late. By the time management asks the odds of winning a case, the work of risk management is over and damage control has begun. The investment is in prevention: compliance, education, contracts and systems.
- **Contract risk** is the most pernicious and the hardest to track, because it lives less in any single contract than in the portfolio as a whole. Unmanaged contracts leak expense and miss revenue. The minimum answer is a register and a named person who watches each contract from signature to termination.
- **Regulatory risk** is the uncertainty in what an agency will do or fail to do. Identification is hard; the effect, once identified, can be measured.
- **Structural risk** is rare and large: a change in the legal underpinnings of an industry, by legislation, by antitrust action or by enforcement that makes a business model unacceptable. It can help one firm and harm another.

*Ten Tools* set a second model beside it: the internal control framework of the Committee of Sponsoring Organizations of the Treadway Commission (COSO), in which risk assessment is one of five components, with the control environment, control activities, information and communication and monitoring, and in which risk is assessed against objectives the organization has already set. For legal work it recommended ISO 31000, because the standard was more recent and easier to obtain and because its definition lets a lawyer state a legal uncertainty and its effect in terms that can be measured, if not with mathematical precision. The current editions of both are in [Section 22](#22-what-changed-between-the-originals-and-now).

**The cost of compliance, stated in the Client's language.** A law firm's opinion arrives in Issue, Rule, Application and Conclusion (IRAC) form with its authorities, and the business Client's response is "So what?" Translate the analysis into the costs of compliance and of non-compliance, in writing where necessary. Where the business decides to take a risk, have the decision maker acknowledge it in writing, with a memo to file where needed, so that the risk is owned rather than swept under the rug. That instinct, a named person on the record carrying the consequence, is the one Final Liability later states as a rule.

**What changes.** AI risks enter the grid in the rows where the firm is not looking. Unknown knowns dominate: some team is already using a tool the legal team has not heard of. The wrongly "known" becomes the characteristic risk, because a model's output is fluent enough to be believed: the analysis that looks complete and is not. And the unknown unknowns row needs one addition to slack capacity: an exit, a way to stop or withdraw an AI use that is already running, decided before it is needed.

**Using AI for it.**
- Give a model the firm's policies, the top contracts and the last year's incident and complaint records, and ask it to draft a first risk register sorted on the grid, with the source document for every entry. You correct a draft instead of starting from a blank page.
- Use it to look for unknown knowns: ask it to search the document stores you are permitted to search for terms that suggest unreported problems (complaints, recalls, threatened claims, regulator letters).
- For the unknown unknowns, ask it to play the adversary: "Describe five ways this business could be badly surprised in the next two years." Most answers will be generic; one may be worth a project.
- Ask it to translate a law firm opinion into a one-page cost of compliance and non-compliance for the business, then check every number.

**Watch for.** Every register entry a model drafts carries its source, and someone who knows the business confirms it before it is relied on. A register that is fluent and unsourced is itself a wrongly "known". Searching document stores is a data protection and confidentiality question before it is a technical one; settle it first.

## 6. Tool 3: Speed-learning

**The tool.** Build an evolving, deliberately partial model of an unfamiliar subject, fast. No map is as accurate as the territory, or it would be the size of the territory, so aim at the essentials, the 20 percent of causes that carry 80 percent of the effects, and adapt as new information arrives. *Ten Tools* named three aspects:

1. fast, iterative search using the subject's own jargon to model the knowledge space;
2. a beginner's mind that lets the lawyer ask, look and listen without embarrassment; and
3. using the evolving understanding carefully, never stepping beyond what has actually been understood, because the 20 percent the lawyer has not yet learned may contain the detail that changes the answer.

The search pattern still works: search in one sitting with tabs open; look for the picture someone has already drawn; draw your own by hand; look for documents that have already packaged the subject; and learn the business databases. The United States Securities and Exchange Commission's EDGAR system remains the richest free library of how real companies describe their business, their risks (Item 1A of Form 10-K), their legal proceedings (Item 3) and their material contracts, filed as exhibits. Then go to a human expert with your model in hand and ask what questions you should be asking. A good test of when to stop is whether you could teach the subject to someone else without the jargon. *Ten Tools* added two habits. Be honest, with the Client and with yourself, about what you do not know: if a matter is the first of its kind for you, say so, say how you will handle it and then do. And keep a practice guide from a legal publisher at hand; its overviews, standard documents and checklists start a lawyer in an unfamiliar area faster than a treatise, and a checklist read against finished work catches the basic point forgotten.

**What changes.** AI has made the first aspect almost free. A model will produce a plausible map of any subject in seconds, in the right jargon. The second aspect, the beginner's mind, is easier too, because a model never tires of basic questions. The third aspect is now the whole discipline. The model will not tell you where its map is wrong, and its knowledge stops at a date it may not mention.

**Using AI for it.** A sequence that works:

1. Ask the model for the map: the main concepts, the jargon, the leading authorities and the open questions in the area.
2. Ask it for the primary sources: the statutes, regulations, standards and leading cases a specialist would read first. Then read them yourself, at the source.
3. Ask it what a specialist would ask that you have not.
4. Draw your own map by hand from what you have read, not from what the model wrote.
5. Teach it back: explain the subject to the model as if it were a junior, and ask it to find the gaps in your explanation.
6. Take your map to a human expert.

**Watch for.** Every statement of law, every figure and every citation you will act on is checked against the primary source: the statute, the regulation, the filing, the judgment. In 2023 a court sanctioned lawyers for filing a brief that cited judicial opinions a chatbot had invented, and then standing by them when questioned (*Mata v. Avianca, Inc.*, No. 22-cv-1461 (PKC) (S.D.N.Y. June 22, 2023)). It was not the last such case: by February 2026 a federal judge could write that most published decisions involving generative AI had concerned lawyers' misuse of it (*United States v. Heppner*, note 1 of the memorandum discussed in [Section 13](#13-tool-10-litigation-support-and-management)). Speed-learning with AI is faster than it was. Skipping step 2 is faster still, and it is the step that matters.

## 7. Tool 4: Mapping people, real and unreal

**The tool.** Model two kinds of person: the real ones with beating hearts, and the legal entities without them.

For the real people, get the organization chart and ask the six questions of it. Find out whether each function runs on a system or on the wishes of a key individual. Where work bends around an owner, a manager or an entrenched personality, the organization faces that person and leaves its back to the market. Human resources, operations (especially quality assurance), accounting and finance usually hold the documents that show how the units really interact; ask whether the value chain has ever been drawn.

For the entities, draw the structure from first principles of accounting: assets equal liabilities plus equity. The **Ten Step Method for mapping corporate entities, single or group**, from *Ten Tools*:

| Pass | Steps | What you draw |
|---|---|---|
| The statements | 1 to 2 | A simple balance sheet for each entity at Time 0 and Time 1, left to right, with an income statement between them broken out by business line |
| Who controls | 3 to 6 | Each class of equity (common, preferred, options); how the board is selected on those voting powers; the management the board appoints, at the top of the organization chart; each class of debt, secured or unsecured, tied to the assets that secure it |
| How they connect | 7 to 10 | Relationships between entities (shareholders, management, assets, liabilities, contracts), then workflows and operations, then income and cash flows, then internal and external contracts, each mapped onto the entities |

The map surfaces conflicts of interest, related-party dealings, acts beyond authority and transfer-pricing exposure quickly, and it is the base for every transaction, antitrust and governance analysis that follows.

**Reading the four financial statements together.** The map rests on the financial statements, and *Ten Tools* insisted they be read as one system, not four documents. The balance sheet, the income statement, the statement of shareholders' equity and the statement of cash flows are drawn from the same transactions. Each shows a different side of them, and each ties to the others at eight points. The diagram numbers the eight links, and its two unnumbered arrows carry the opening balances forward; the Ten Step Method draws the same picture, with the balance sheet at Time 0 on the left, the balance sheet at Time 1 on the right and the period between them in the middle.

```mermaid
flowchart LR
  BS0["<b>Balance sheet, Time 0</b><br/>Assets = Liabilities + Equity"]
  IS["<b>Income statement</b><br/>Revenues minus expenses<br/>= Net income"]
  SE["<b>Statement of shareholders' equity</b><br/>Contributed equity<br/>Retained earnings"]
  CF["<b>Statement of cash flows</b><br/>Operating, investing, financing"]
  BS1["<b>Balance sheet, Time 1</b><br/>Assets = Liabilities + Equity"]
  BS0 -->|opening balances| SE
  BS0 -->|opening cash| CF
  IS -->|"(1) Revenues and expenses change<br/>assets and liabilities"| BS1
  IS -->|"(2) Net income adds to<br/>retained earnings"| SE
  IS -->|"(6) Net income reconciled<br/>to operating cash flow"| CF
  SE -->|"(3) Contributed equity<br/>(4) Retained earnings"| BS1
  CF -->|"(5) Ending cash<br/>(7) Investing: long-term assets<br/>(8) Financing: debt and equity"| BS1
```

1. Revenues and expenses, reported on the income statement, change assets and liabilities on the balance sheet.
2. Net income flows into the statement of shareholders' equity and largely determines the ending retained earnings.
3. The ending balance of contributed equity in the statement of shareholders' equity matches contributed equity on the balance sheet.
4. The ending retained earnings in the statement of shareholders' equity match retained earnings on the balance sheet.
5. The ending cash on the statement of cash flows matches cash on the balance sheet.
6. Cash flows from operating activities reflect the cash effect of the transactions behind net income, and the statement reconciles the two.
7. Cash flows from investing activities reflect changes in the long-term assets on the balance sheet.
8. Cash flows from financing activities reflect changes in debt and equity, whose ending balances are on the balance sheet.

Where a link does not tie out, something is wrong or something is hidden, and either is a finding. The lawyer does not need to be an accountant to see that, but he or she does need to know the eight places to look.

**Worked example: the venture-backed startup, then and now.** The 2003 slide drew a venture-backed company as one balance sheet. It remains the fastest way to explain such a company to a lawyer who has only seen operating businesses, and in 2026 it needs three more lines.

| Side | Line | What the lawyer checks |
|---|---|---|
| Assets | Cash | Where it came from (which round) and what it is committed to |
| Assets | People | That each founder and employee has signed the documents that move their work into the company: a proprietary information and invention assignment agreement, a confidentiality agreement, a restricted stock purchase agreement for founders, an option agreement and, in some cases, an employment agreement |
| Assets | Idea | That the idea is actually owned by the company, which is what the documents under People are for |
| Assets, new | Data | That the company has the right to collect, keep and use each dataset it depends on, including for training or tuning models, and that the consents and licenses behind that right are on file |
| Assets, new | Models | Who owns what the company built on top of a model: fine-tuned versions, prompts, evaluation sets and the outputs; and what the license of any open model it uses permits |
| Commitments, new | Compute and AI services | What the company has committed to spend on models and compute and on what terms, and what happens to the product if a provider changes price or terms or withdraws a model |
| Liabilities | Wages, rent and trade payables; secured debt; unsecured debt | Priority on liquidation, and whether any lender holds security over the intellectual property |
| Equity | Series B preferred, Series A preferred, warrants into the next series | The preferences, conversion rights into common and voting rights of each series; preferred stock is common stock "plus alpha", and the alpha is what was negotiated |
| Equity | Common stock, restricted for founders; the option pool, exercisable into common | Vesting and repurchase rights on founder stock, the size of the pool and who holds it |
| Equity | Net asset value | Valuation, which the slide called art, not science |

A startup without governance, risk management and compliance used to be missing something in the People row. Now it is as likely to be missing something in the Data row, and an investor's diligence will look there.

**What changes.** There is now a third kind of actor on the map, neither a person nor an entity: the AI system or agent that acts for the firm. It answers for nothing, and it does have reach. It can send, sign, buy and commit if it has been given the tools to do so. Map it the way the Ten Step Method maps an entity: who authorized it, what authority it holds, which systems and data it touches, which contracts it can affect and which named human answers for it. An agent that appears nowhere on the map is an unknown known on Tool 2's grid.

**Using AI for it.**
- Give a model the capitalization table, the charter documents, the group structure chart and the financial statements, and ask it to draft the Ten Step map as a table and a diagram. Then ask it to list every inconsistency between the documents. Treat each inconsistency as a possible finding.
- Give it the four statements and ask it to test the eight links: does each one tie out, and if not, by how much and where? Then check the arithmetic yourself, or have the model do it in a spreadsheet or in code you can inspect, because arithmetic a model produces as text, without running a calculation, is not reliable.
- Ask it to extract every related-party transaction and intra-group agreement from the contracts you give it.
- For a startup, ask it to draft the new Data, Models and Compute rows from the data inventory, the provider agreements and the model licenses.

**Watch for.** Every number on the map is checked against its source document, because a model will happily fill a missing figure with a plausible one. The map is yours: if you cannot explain it without the model, you do not yet understand the company.

## 8. Tool 5: Business mapping

**The tool.** Model the whole business on the Business Model Canvas of Alexander Osterwalder and Yves Pigneur (*Business Model Generation*), reading its nine blocks with the internal Client: customer segments, value propositions, channels, customer relationships, revenue streams, key activities, key resources, key partnerships and cost structure. Taken with basic financials, the canvas is the backbone of a business plan, and it tells the lawyer where the legal work that matters sits. Where the business sells through third parties, the channel agreements and their conflicts are probably the most valuable project the legal team can take on. *Ten Tools* closed the canvas with three questions, and they are still the right three: does it make sense, could it be better and how can legal help?

The nine blocks sit on one page in a fixed layout, with the business's infrastructure on the left, the value proposition in the center, the customer on the right and the money along the bottom. The question in each block is the one *Ten Tools* asked of it.

<table>
<tr>
<td colspan="2" rowspan="2" valign="top"><b>Key partnerships</b><br>What can the company not do, so that it can focus on its key activities?</td>
<td colspan="2" valign="top"><b>Key activities</b><br>What uniquely strategic things does the business do to deliver its proposition?</td>
<td colspan="2" rowspan="2" valign="top"><b>Value propositions</b><br>What is compelling about the proposition? Why do customers buy and use it?</td>
<td colspan="2" valign="top"><b>Customer relationships</b><br>How does the business interact with the customer through the customer's journey?</td>
<td colspan="2" rowspan="2" valign="top"><b>Customer segments</b><br>Who are the customers? What do they think, see, feel and do?</td>
</tr>
<tr>
<td colspan="2" valign="top"><b>Key resources</b><br>What unique strategic assets must the business have to compete?</td>
<td colspan="2" valign="top"><b>Channels</b><br>How are the propositions promoted, sold and delivered? Is it working?</td>
</tr>
<tr>
<td colspan="5" valign="top"><b>Cost structure</b><br>What are the business's major cost drivers, and how are they linked to revenue?</td>
<td colspan="5" valign="top"><b>Revenue streams</b><br>How does the business earn revenue from its value propositions?</td>
</tr>
</table>

*The Business Model Canvas: [Strategyzer.com](https://www.strategyzer.com/). Adapted from the canvas designed by Strategyzer AG, licensed under the [Creative Commons Attribution-ShareAlike 3.0 Unported License](https://creativecommons.org/licenses/by-sa/3.0/); this adaptation, with the author's question in each block, is shared under the same license.*

**Filling it in.** *Ten Tools* worked through the canvas in order, and each block yields an output the lawyer can check. Start with the customers. Is the market one-sided or multi-sided? A multi-sided market has at least one segment for each side. Describe each kind of customer as a persona: what the customer is trying to do, the need or problem and the alternative the customer uses today; if you are not sure, go out and talk to some. Rank the value propositions against those needs, and say why a customer would choose this one over the current alternative. Tie each channel, customer relationship and revenue stream to the segments it serves. Then tie the key resources, key partnerships and cost structure to the key activities: a partnership that supports no key activity, or a major cost that maps to none, is a question for the Client. Close with the three questions.

**What changes.** Two blocks have new contents. Key partnerships now include the providers of models and compute, on whom the business may depend in ways no contract has addressed. Key activities now raise a question the canvas did not ask: which of them is the firm's core, the thing it must keep doing itself however capable the tools become? See [*The Supplier and the Customer*](the-supplier-and-the-customer.md) on choosing open or closed models and [*The Core and the Capability*](the-core-and-the-capability.md) on the core.

**Using AI for it.**
- Ask a model to draft the canvas from the company's public materials and the notes of your interviews, then take the draft to the Client and correct it together. Correcting a draft is faster than filling a blank canvas, and the corrections teach you the business.
- Ask it to mark, block by block, where the legal work sits: the contracts behind each channel and partnership, the regulation behind each customer segment, the intellectual property behind each resource.
- Ask it where AI already sits in each block, and where a competitor's use of AI threatens it.
- Ask it to draft the personas from the firm's reviews, complaints and sales notes. Each is a hypothesis until someone has spoken with customers who fit it.

**Watch for.** A canvas drawn from public materials is the company's marketing, not its reality. Only the people who run the business can tell you which it is.

## 9. Tool 6: Legal service systems

**The tool.** Run the legal function as five systems rather than as ad hoc work: contracts; advisory and project work; litigation support and management; training (for the legal team); and education (for the internal Clients). *Ten Tools* had a name for the alternative, a function that is ad hoc, amateur and run backwards, and the aim is to replace it with one that is systematic, professional and institutional, organized around the work rather than around personalities and politics. The approach is the one manufacturing uses for quality, and the quality management standard of the International Organization for Standardization, ISO 9001, is a reasonable place to start.

Build each system in three stages:

1. **How the work comes in.** Every request through one recorded channel, not by telephone, message or walk-in. The request carries the context, the specific question, the documents and the counterparty's drafts, is signed off by the head of the requesting unit and is received by the legal team leader, who assigns it. The system allows rejection as well as acceptance, so the legal team manages its own flow.
2. **How it is processed.** The system records who on the legal team did what, when, where, how and why.
3. **How it goes out.** The answer is sent and recorded, so that it can be found and reused, including outside counsel's opinions.

Recording each stage is what makes improvement, in the phrase *Ten Tools* used, forced to occur. Two further structures reinforce it: assigning lawyers to business units, so that their knowledge of each unit accumulates, and assigning them to issues, so that each becomes the internal expert on an area of law or type of transaction.

**What changes.** The three stages are where AI does the most good in a legal function, and where it needs the most control. A firm that is building its legal function now can build AI into it from the start, instead of bolting it onto a system that was designed without it.

| Stage | What AI can do | Control |
|---|---|---|
| In | Triage requests, extract the terms and the deadline from the counterparty's draft, route the matter, flag missing information | A human assigns the matter; nothing is rejected or closed by the system alone |
| Processing | Draft, research, review against a playbook, compare versions, find the precedent the team wrote last year | The lawyer who signs is the lawyer who checked; sources are verified against primary text |
| Out | Draft the answer in the Client's language, file it and index it for reuse | The record shows what was AI-assisted and who approved it |

The record matters for a second reason. Slow AI sets a precondition for any AI use: it must be governed, explained and audited. A legal function that records its intake, processing and output can show that its own AI use meets that test. One that does not record them cannot, whatever tool it buys.

**Using AI for it.** Build one workflow at a time, not the whole function at once. The [Slow AI Kitchen](https://github.com/rolldabones/slow-ai-kitchen) is a twelve-step method for this: define the task and what "done" means, do it once by hand, then bound the AI's part, name the owner, verify before release and record the result. The [Consultant Workbook](https://github.com/rolldabones/slow-ai-kitchen/blob/main/consultant-workbook.md) runs one workflow through it in thirty days and ends in a decision on evidence. Contract review intake is a good first workflow: high volume, clear standards, easy to check. For a legal team starting with one vendor's tools, [*Using Claude for Legal with The Slow AI Kitchen*](using-claude-for-legal-with-the-slow-ai-kitchen.md) is a first-time guide. To understand what sits behind an AI service the team buys, read [*Systems Architecture for AI*](systems-architecture-for-ai.md).

**Watch for.** Two failures. The first is buying a tool before the system exists: AI applied to an ad hoc function produces ad hoc work faster. The second is losing the record: if nobody can tell which output a model drafted and who checked it, the function can no longer show that it is governed.

## 10. Tool 7: Contracts

**The tool.** Contracts are not used in business the way they are taught in law school, and the internal Client's view of them is simple: a painful process with lawyers that company policy requires and that keeps the Client from the real work. Reorient your thinking to read each contract in five ways at once:

1. as a business plan;
2. as an agreement about the future;
3. as an agreement about risks;
4. as a puzzle solved with limited information and some misinformation; and
5. as an integration of at least two parties' risk matrices with their business needs, where each side's known knowns and known unknowns can be clarified, or deliberately left uncertain, to shape the deal.

The 2008 handbook made the first view its argument. A contract is a business plan packaged so that the parties can rely on each other's promises across the time between promise and performance. In a spot transaction there is no gap and little need for a contract. Over time and distance, uncertainty about changed conditions, better opportunities, default and cost has to be met by promises made in advance, and the contract is where that happens.

**The analysis in order.** *Ten Tools* gave a decision tree for analyzing a contract, drawn in the terms of United States common law. Its order prevents the commonest mistake, arguing breach before settling what was agreed.

1. Is there a valid contract: offer, acceptance and consideration, agreement on the essential terms, an intent to be bound and parties with capacity?
2. If so, what are its terms: those expressed, those implied (such as a duty of good faith), any modification and any conflicting or additional terms, as when each side's forms say something different?
3. Is it enforceable on those terms, or is there a defense: fraud, duress, illegality, unconscionability, mistake, incapacity or the lack of a writing where one is required?
4. Was there a breach, and is it excused?
5. What remedy follows: damages measured by the expectation, by reliance or by restitution, or, exceptionally, performance itself?

Where there may be no contract, the tree goes on. A preliminary agreement may bind if the parties meant to be bound and its terms are definite enough, and the negotiation itself may give rise to liability. A promise reasonably relied on may support recovery of what the reliance cost, and a benefit received without payment may have to be given back. These are the questions, not the law: the answers, and some of the categories, differ by jurisdiction and are a question for counsel there. The order travels better than the answers.

**Process points.** Get into the contracting process as early as possible, because fixing later what was agreed earlier is the most expensive work there is. Aim for a policy that the legal team reviews every contract; if that cannot be achieved at once, start with cross-border contracts and extend it. For each contract, identify the one thing the company must have, even if it is only the right to reject terms printed on a purchase order, then secure it and build the rest around it.

**Questions for one contract and for the portfolio.** The 2008 handbook asked two sets of questions, and they remain the core of any contract review where nothing has been reviewed before.

| For each contract | For the portfolio |
|---|---|
| Are delivery, title and risk of loss stated accurately? | What kinds of contracts does the company make, and why? Is there a form for each? |
| What happens on termination, and on automatic renewal? Run the scenario | What are the key terms of each type, summarized for executives? |
| Are the intellectual property questions, brand included, addressed? | What are the exposures of each type, and how are they managed? |
| What warranties apply, and is there one warranty policy? | What obligations, warranties and indemnities does each type contain? |
| Are the indemnities and limits of liability enforceable where it matters? | What system ensures performance, or limits the loss from non-performance? |
| Is the governing law the right one for this type of contract? | Do the contracts provide for changed conditions, amendment, termination and renewal? |
| Can it be assigned, and whose consent is needed? | Who holds the register, and who is told before each renewal date? |
| Who controls the draft? Usually it is better to control it | Which contracts are AI services, and has anyone in legal read their terms? |
| Does the signatory actually have authority to sign? | Which agents, if any, can accept terms on the company's behalf? |
| Who owns the contract after signature, and who monitors compliance and notices? | |

**Five habits that fail, and what replaces them.** The firms the originals were written for had the same habits, startups and conglomerates alike.

- *The memorandum of understanding (MOU) in place of a contract.* An MOU is quick and leaves options open. It does not cover problems, and a gentlemen's agreement does not cover ungentlemanly conduct. Its most useful function is to record that the parties do not yet intend to be bound. Offer the business speed to a real contract instead; AI makes that offer easier to keep.
- *Renegotiation at the moment of breach.* Without an agreed framework, renegotiation favors whichever party holds the stronger position at the worst moment. Hard-wire the review and amendment mechanism into the contract at signature.
- *Apparent authority in place of actual authority.* Many contracts in such firms are signed by the wrong person. Set up a written grant of signing authority and check it at signature.
- *Lost renewals.* Automatic renewals cause trouble when the responsible person is transferred and the contract is forgotten. Build a contract database with the parties, notice addresses, value, termination and assignment terms, renewal dates and every clause that departs from the company's standards. Consider a rule that accounting makes no payment, and sales earns no commission, under a contract the legal team has not seen.
- *Undocumented intra-group dealings.* Transactions between companies of the same group are often never papered, which leaves no evidence for a transfer-pricing audit. Paper them.

**Drafting pointers.** Selected and updated from *100 Contract Pointers*, which closed the 2008 handbook:

1. The thinner the contract, the more welcome it will be, provided it is long enough to cover what can go wrong.
2. Stay with standard forms and terms where you can, because the counterparty reviews them faster. Do not keep a clause only because it has always been there.
3. Anticipate the problems of performance and draft the exits in advance.
4. Where a calculation is complex, include a worked example with hypothetical numbers.
5. Prefer tables and charts to long sentences.
6. Where a clause is unusual, record why it was drafted that way. The record helps the next negotiator and may become evidence.
7. Where the parties cannot yet state the result they want, state the decision process instead: who decides what, and by when. Vague cooperation clauses breed blame.
8. Date every draft on every page, and never use date fields that update themselves.
9. Mark every change, and explain the significant ones to the counterparty in a note. It shortens the negotiation.
10. Keep forms out of individual salespeople's files, where outdated versions survive and get signed.
11. Be wary of most-favored-customer clauses, exclusivity, non-competition and non-solicitation, and of any assignment clause, from either side of the table.
12. Insurance is obtained by contract. Read the policy's exclusions, know when it expires and get to know the outside insurance representative.
13. Read the contract. Read it again. Then read it once more.
14. Remember the two executives who agreed to leave the details out because they trusted each other, signed and were hit by a truck on the way to dinner. Their successors hated each other. Draft for the successors.

**What changes.** Three things. First, AI services are now among the contracts the firm signs most often and reads least, frequently on click-through terms that no one in legal has seen. Second, an AI agent with the right tools can accept terms, place orders and send commitments, so the signing-authority rule has to reach it: no agent accepts terms or commits the firm unless a named human has authorized that class of action in advance and can stop it. In United States federal law the firm cannot count on the agent's part in a deal to undo it: a contract in interstate or foreign commerce may not be denied legal effect solely because an electronic agent took part in forming it, so long as the agent's action is legally attributable to the person to be bound (15 U.S.C. § 7001(h)). The statute dates from 2000, and how its definition of an electronic agent and its test of attribution apply to an AI agent is a question for counsel, there and wherever else the firm contracts. The signing-authority rule is how the firm decides in advance which of an agent's actions it is prepared to have attributed to it. Third, AI has made the first pass of review fast and cheap, which makes the second and third readings, the ones pointer 13 insists on, the lawyer's real work.

**Using AI for it.**
- **Read it as a business plan.** Ask a model to restate the contract as the plan it describes: who does what, by when and for what, and what happens if it goes wrong. The gaps in the restated plan are the gaps in the contract.
- **Review against a playbook.** Write the firm's positions and must-haves once, then have the model mark every departure in a counterparty draft. The lawyer reviews the departures, not the whole text.
- **Build the register.** Have the model extract the parties, value, term, renewal date, notice address, termination and assignment terms and non-standard clauses from every contract into the database, then sample the extractions against the originals.
- **Run the scenarios.** Ask it to walk through a termination, an automatic renewal and a default under the contract, step by step, citing the clauses.
- **Draft from specifications.** For contracts that will be performed by systems, such as service levels or data terms, draft the obligation as a specification that can be tested; [Computational Drafting](https://github.com/rolldabones/computational-drafting) sets out the discipline.
- **Read the AI services contracts.** Ask the model to extract, from each provider's terms, what the provider may do with the firm's data and outputs, who owns the outputs, the service levels, the provider's right to change the model or the terms and what happens on exit. Then read those clauses yourself.
- **Run the tree.** Ask it to take a dispute through the five questions in order, citing the clause or the correspondence behind each answer, then check every citation.

**Watch for.** A model's review is a first pass. It misses what is absent as easily as it finds what is present, and it will not know the business deal behind the words. Never send counterparty drafts or confidential terms to a tool the firm has not approved for them. And the lawyer who signs off still reads the contract, three times.

## 11. Tool 8: Training and education

**The tool.** Training is for the legal team; education is for the internal Clients. Education pays because the business units are the issue-spotters: they meet a legal problem first and decide whether to raise it. The better they spot issues, the better the outcomes. Use outside counsel for both: writing training and education into the terms on which a firm is retained is easy, and firms welcome it as a way to show their expertise ([Section 19](#19-building-the-legal-function-from-nothing) sets out the terms). An annual all-day legal workshop, monthly small-group sessions and short alerts on live issues complete the program. An alert can be a paragraph saying why the issue matters and to whom, with the law firm's own update attached and the name of the lawyer to call.

**What changes.** Two things, one for each half. The internal Clients have a new issue to spot: the use of AI itself. And the legal team has a new training problem, one that *Ten Tools*, written to onboard lawyers, would have had to answer first.

**Training the next lawyer when the machine writes the first draft.** Lawyers have always learned by drafting: the junior writes the first draft, the senior marks it up and the junior learns from the marks. If a model writes the first draft, the junior reviews instead of drafting, and a reviewer who has never drafted does not know what to look for. A legal team that lets this happen will in time have lawyers who can operate tools and cannot judge their output. Five practices prevent it.

1. **Draft by hand on purpose.** Designate a share of each junior's matters, early in their training, to be drafted without AI and reviewed as before. The Slow AI Kitchen makes the same point as a gate: a manual first pass comes before AI is applied to a task.
2. **Review with reasons.** When a senior corrects a draft, whoever or whatever wrote it, the senior explains why. The junior learns from the explanation, not from the correction alone.
3. **Train verification as a skill.** Give juniors model output to check against primary sources, and keep a log of the errors they catch. Catching a model's confident mistake is a skill, and it improves with practice and feedback.
4. **Keep the questions human.** Juniors run interviews and ask the six questions themselves. A model can prepare them; it cannot replace the meeting.
5. **Teach back.** A junior who can explain a matter to a senior, without notes and without the tool, has learned it.

**Using AI for it.**
- **A patient tutor.** A junior can ask a model the basic questions they would hesitate to ask a partner. Pair it with step 2 of speed-learning: the tutor points to the sources, and the junior reads them.
- **Scenarios for training.** Ask a model to write realistic practice problems from the firm's own (anonymized) matters, with the issues hidden, and have juniors find them.
- **Education materials.** Ask it to turn a law firm's update into a one-paragraph alert for a named business unit, saying why the issue matters to them and whom to call. Check it, then send it.
- **Teaching by story.** For teaching the governance of AI to people who will never read a policy, [*The Turtle and the Phoenix*](the-turtle-and-the-phoenix.md) is a fable with a facilitation kit.

**Watch for.** Deskilling is slow and invisible until a matter goes wrong. Educate the business units to raise a new AI use the way they would raise a new contract, before it is in production, and educate the legal team that a model's fluency is not evidence that it is right.

## 12. Tool 9: Advisory and transactions

**The tool.** Due diligence, valuation and integration are one activity, not three. For the promised synergies to appear, the same people, or people in close communication, run all three together, so that the information the lawyers earn in diligence is used in the price and in the integration plan rather than filed. Start early and stay late. Be in the transaction before it gathers enough momentum to roll over concerns that have not been resolved, and make sure the integration team uses what diligence found. A risk may be accepted; the lawyer's job is to see that the acceptance is informed, not accidental.

The diligence runs on the knowledge ladder from the 2016 workshop. What a buyer holds about a target falls into four states, each carried by a different mechanism from closing to the period after it: knowns, by disclosures and representations; knowables, by diligence and covenants; the wrongly "known", by warranties and the post-closing memo; and unknowns, by escrow and guarantees.

**The process, from both sides.** *Ten Tools* drew a transaction in five stages, with the work on each side of the table.

| Stage | Advising the buyer | Advising the seller |
|---|---|---|
| 1. Strategy and approach | Strategic analysis from the investor's point of view; define the acquisition concept; confirm the targets and the first approach | Plan the sale; strategic analysis from a buyer's point of view; state the valuation |
| 2. Selection, preparation and structuring | Negotiate between the parties; define the deal structure; submit a letter of intent | Settle the deal structure; identify potential investors; prepare the sale documents |
| 3. Diligence and access | Carry out and evaluate due diligence; revise the offer; draft the agreement | Approach potential buyers; receive letters of intent; give management presentations and open the data room |
| 4. Negotiation | Set the negotiating strategy; negotiate the agreement; sign | Invite binding offers; evaluate them; sign |
| 5. Post-merger integration | Transfer the assets; sort the post-closing issues; make an effective plan for execution | Transfer the assets; sort the post-closing issues; document the transaction for the seller |

The lawyer's point is the one above: what stage 3 finds has to reach stages 4 and 5.

**Inverse due diligence.** The 2008 handbook's most useful method for a firm without governance, risk management and compliance is diligence turned inward. Run on the company itself the review a buyer would run on it: interviews with senior and working-level people, and a document review against a short-form diligence checklist (corporate records, equity records, financial records and financing, material contracts, personnel, intellectual property, property, insurance, legal matters, compliance with laws, business information). Read it with the representations and warranties the company gives in its own contracts in mind. The output is not a report but a list of to-do items for the legal team, triaged into what the legal team handles itself, what goes to outside counsel and what is better transferred to insurers. Insurance is another contract and has to be read as one. The questions to start with are in [Section 23](#23-working-lists).

*A note from the author.* The 2008 handbook was my first attempt to design a legal risk management system for a conglomerate, and I started with what I knew: the due diligence checklists of mergers and acquisitions and of initial public offerings. Working outward from them, I ended up reinventing for myself much of what the International Organization for Standardization published in November 2009, a year after the handbook, as ISO 31000, its first general standard on risk management. Imagine my shock when I ran into it. The lesson holds better now than it did then: before building a method from scratch, look for the standard that already exists. A model will now find it for you in seconds (Tool 3), and you still have to read it.

**What changes.** AI has changed the cost of diligence more than any other legal task. A data room that took a team weeks can be read, summarized and indexed in days. The cost of reading has fallen; the cost of being wrong about what was read has not. And a buyer will now ask about the target's own AI: what it uses, on what data and under what authority.

**Using AI for it.**
- **Read the data room.** Have a model summarize each document against the diligence checklist and flag what is missing. A document that should be there and is not is often a finding.
- **Sort onto the ladder.** Ask it to place each finding on the knowledge ladder, with the deal mechanism that should carry it.
- **Draft the disclosure schedule and the integration memo** from the findings, so that what diligence learned reaches the people who will integrate.
- **Run inverse due diligence on your own firm** the same way, with the firm's own documents, as a first pass before the interviews.
- **Add the AI questions.** Ask for an inventory of AI systems in use and in development; the providers and their terms; the data each system was trained or tuned on and the right to use it; the authorization behind each system that acts; incidents and complaints; and the evidence that each system is governed.

**Watch for.** A summary is not a reading. Sample the summaries against the documents, and read in full every document that carries a material finding. Confirm that the data room's terms and the confidentiality agreement permit the documents to go into the tool you use.

## 13. Tool 10: Litigation support and management

**The tool.** The legal team does not run litigation itself. Litigation keeps its own schedule, which matches neither the legal team's nor the business's, so it is outsourced and then managed actively on the Client's behalf. Three rules:

1. the litigation is managed by the Client, which means by the in-house lawyer;
2. management is kept informed that the litigation is one option among several for resolving the matter, at every stage of it; and
3. the cause and context of the dispute are addressed, so that the next one is avoided or better met.

Choose litigators from the network built before it was needed ([Section 19](#19-building-the-legal-function-from-nothing)). Before suing, build a decision tree of the chances of prevailing, the costs and the recovery. When sued, never ignore the complaint and preserve the evidence at once, then ask why the plaintiff sued: a negotiation that broke down, a negotiator with the wrong tactics, an uncorrected employment practice. Consider settlement, mediation or arbitration early, and sometimes an apology. Litigation, like war in Clausewitz's account of it, does not suspend the relationship between the parties, who often go on doing business with each other. Holmes's bad man (Oliver Wendell Holmes Jr., "The Path of the Law", 1897), who cares only for what a court will actually do to him, is a useful model of how the other side will read the company's position.

**The course of a case.** *Ten Tools* drew a civil case in the United States as a sequence of stages: investigation, pleadings, discovery (usually the longest), pretrial motions, trial and appeal, with settlement possible before or after any of them. The decision tree is therefore revisited at each stage rather than drawn once. As plaintiff, choose the claims most likely to succeed: after notice and a reasonable opportunity to respond, a federal court may sanction a party or its lawyers for a claim not warranted by existing law or by a nonfrivolous argument for changing it, or for factual contentions that lack evidentiary support and are not identified as likely to have it after further investigation or discovery (Federal Rule of Civil Procedure 11(b) and (c)). Choose the forum on practical grounds: where the witnesses and documents are, where trial counsel is, the reputation and size of each side there and the likelihood of press attention, favorable or not. On either side, name one employee with real authority as outside counsel's point of contact; tell the business at once to destroy nothing and not to discuss the case; and set a budget that counts the hidden costs, management's time, morale and the disruption of the business, as well as the fees.

**The United States as a forum.** The 2008 handbook warned firms entering the United States that it is a litigation minefield, and the reasons it gave still hold. Each party ordinarily pays its own lawyers unless a statute or contract provides otherwise, so a losing plaintiff does not pay the defendant's fees (*Alyeska Pipeline Service Co. v. Wilderness Society*, 421 U.S. 240 (1975)). Plaintiffs' lawyers commonly work on contingency, which removes the cost barrier to suing. A jury may be demanded in most civil cases for damages. Punitive damages may be claimed in what are basically business disputes, within the due process limits the Supreme Court has set, under which few awards that exceed a single-digit ratio to compensatory damages to a significant degree will satisfy due process (*State Farm Mutual Automobile Insurance Co. v. Campbell*, 538 U.S. 408 (2003)). Class actions make small claims worth bringing together. And pre-trial discovery reaches far into the other side's documents and witnesses.

Discovery is where firms without governance, risk management and compliance are most exposed. Where decisions are pushed upward through written reports, the reports are the documents discovery is designed to find. Where people are unused to being questioned under oath, depositions go badly. Ask now whether the company would be comfortable having its hard drives imaged and read by opposing counsel. If it would not, the time to change how it writes is before the dispute, not during it.

**What changes.** AI creates new evidence and new risks to old protections.

- **Preservation.** Prompts, outputs, agent logs and AI-generated documents are electronically stored information. Under Federal Rule of Civil Procedure 37(e), where such information that should have been preserved in the anticipation or conduct of litigation is lost because a party failed to take reasonable steps to preserve it and cannot be restored or replaced through additional discovery, a court that finds prejudice may order measures no greater than necessary to cure it, and only on a finding of intent to deprive may presume the information unfavorable, so instruct the jury or dismiss the action or enter a default judgment. A legal hold must reach the AI tools and their logs, and the firm must know where those logs are.
- **Privilege.** In United States federal courts, the attorney-client privilege can protect communications that employees outside senior management make to counsel at the direction of corporate superiors in order to secure legal advice; the Supreme Court rejected the narrower "control group" test in *Upjohn Co. v. United States*, 449 U.S. 383 (1981). Privilege can be lost by careless disclosure, and pasting privileged material into an AI service whose terms permit the provider to retain or review it is a disclosure risk to be assessed before it happens. Whether, and how far, a privilege of this kind applies in other jurisdictions where the firm operates, Korea among them, is a question for counsel in each jurisdiction, not one to assume from United States practice. Until counsel there has said otherwise in writing, work on the assumption that the firm's communications with its lawyers, in-house ones included, may not be protected. ⚠
- **Privilege and AI tools.** The first federal rulings show how the risk materializes. In *United States v. Heppner*, No. 25 Cr. 503 (JSR) (S.D.N.Y. Feb. 17, 2026), a defendant who knew he was the target of an investigation used a publicly available AI service, without direction from his lawyers, to prepare reports on his defense, and later shared them with counsel. The court, which took the question to be one of first impression nationwide, held the exchanges protected by neither the attorney-client privilege nor the work product doctrine. The service was not a lawyer. Its privacy policy, under which the provider collected inputs and outputs, used them for training and reserved the right to disclose them to third parties, left no reasonable expectation of confidentiality. He had not consulted it at counsel's direction, and the service itself disclaims giving legal advice. Material that is not privileged does not become so by being sent to a lawyer afterwards, and the court added that any privileged information he had put in was waived by putting it in. It noted that the analysis might differ had counsel directed the use. The same month a magistrate judge in another district refused to order a self-represented plaintiff to hand over the record of her use of AI tools in the lawsuit, treating it as protected work product: a generative AI program is a tool and not a person, and work product is waived only by disclosure to an adversary or in a way likely to reach one (*Warner v. Gilbarco, Inc.*, No. 2:24-cv-12333 (E.D. Mich. Feb. 10, 2026)). In March 2026 a magistrate judge in Colorado took the same view of work product for a self-represented plaintiff, holding that using a consumer AI tool does not by itself waive it and distinguishing *Heppner* as a criminal case in which the defendant acted apart from his lawyer. The same order required the plaintiff to name the AI platform into which he had put material the other side had designated confidential, and amended the protective order: no party may put confidential material into an AI tool unless the provider is contractually barred from storing the inputs or using them to train its model and from disclosing them except as delivery of the service requires, and must allow the material to be deleted (*Morgan v. V2X, Inc.*, No. 1:25-cv-01991 (D. Colo. Mar. 30, 2026)). Those conditions are a usable test for the firm's own terms with AI providers. These are trial-level rulings on their facts, and the law is not settled. The working rule does not wait for it: privileged material goes into an AI tool only at counsel's direction and under terms that keep it confidential, with a record that shows both, and the business is told, as part of its education (Tool 8), that a conversation with a public chatbot about a dispute is a document the other side may come to read.
- **Information to counsel.** The handbook's rule for working with outside counsel was garbage in, garbage out: advice is only as good as the information given. It now applies twice, to the information given to outside counsel and to the information given to a model.

**Using AI for it.**
- **Build the chronology.** Have a model draft a chronology from the documents, each entry linked to its source, and check the entries that matter.
- **Build the decision tree.** Ask it to lay out the branches, then put your own and outside counsel's estimates on them. The model structures the decision; it does not supply the probabilities.
- **Find the cause.** After a dispute, ask it to analyze the matter's documents for the cause and context, and draft the change to the system that would have prevented it.
- **Manage outside counsel.** Ask it to compare invoices against the agreed budget and staffing, and to summarize the status of every matter for management in one page.

**Watch for.** Anything filed in a court is checked line by line by a lawyer against the sources; see the sanctions in *Mata v. Avianca* (Section 6). Privileged material goes only into tools whose terms and settings protect it. And the legal hold names the AI tools explicitly, because nobody else will think to. Check what your own bar or law society has said about lawyers' use of AI; this guide states none of it.

**Crisis response.** A firm without governance, risk management and compliance meets its first crisis with paralysis: decisions wait on the one person who decides, meetings distribute blame and the managers turn out not to manage. Whatever else stays undesigned, the crisis response cannot. The task list is in [Section 23](#23-working-lists); a model can draft the statements on it in minutes, and a named person approves each one before it goes out.

### Questions for discussion: Part II

1. Run the six questions on one AI use in your organization. Which answer took longest to find, and why?
2. Draft a risk register for one business unit with a model's help. How many entries did you have to correct, and in which quadrant were the errors?
3. Pick a contract. Ask a model to restate it as a business plan, then compare the plan with what the business actually intends. What does the contract miss?
4. How does your team train a junior lawyer today? What would you change if models wrote every first draft?
5. If your organization were sued tomorrow, which AI tools would your legal hold have to reach, and does anyone know where their logs are kept?

---

## Part III. The strategist's toolbox

The *Toolbox* was the two-page set of tools carried into consulting engagements. The lawyer's tools in Part II ask how the business works and what can go wrong. The strategist's tools ask where the business is, where it should go and how it gets there. A legal function that is to sit at the inception of important decisions ([Section 19](#19-building-the-legal-function-from-nothing)) has to be able to read a strategy as fluently as a contract, and in a firm without governance, risk management and compliance the lawyer is often the only person in the room trained to question one. The strategist's tools also feed the lawyer's: the cascade and the 3M check supply the interview questions for inverse due diligence (Tool 9), and the analysis of strengths, weaknesses, opportunities and threats (SWOT) and the five forces show where the legal risk of a strategy sits (Tool 2). The frameworks the *Toolbox* drew on are the work of others and are named where they are used; the arrangement and the modifications are its own.

**What changes for all of them.** A model will produce a competent SWOT, a five forces analysis or a project plan in seconds, for any company, from public information. That makes the frameworks more useful as a starting point and less valuable as a product. Anyone can now produce the generic version, so the value has moved to the parts a model cannot supply: what the people in the business know, the judgment about what matters and the decision to act.

## 14. Questions and more questions

**The tool: the cascade.** The *Toolbox* opened with a single page that runs from "Why?" to implementation and answers three questions in turn: where are we now, where should we go and how do we get there.

| Stage | What it covers | The questions it asks |
|---|---|---|
| Evaluate current performance | Mission, goals, objectives, strategies | Why are we doing this, and is it working? |
| Environmental analysis | Economic, socio-cultural, technological and political conditions; the opportunities and threats they create | What is changing around us? |
| Industry analysis | How the industry is evolving, the competition and the competitors' objectives and strategies | Who are we up against, and where is the industry going? |
| Company analysis | Structure, resources, processes, staffing, culture, strengths and weaknesses | What do we do, and how? What do we do well or poorly? What don't we do, and could we? Whom do we serve and with what, and how do we find and keep them? |
| SWOT | The four analyses above, sorted | Where are we now? |
| Strategy options | Business unit and corporate options | Where should we go? |
| Evaluation | Resource requirements, risk and return | Can we afford it, and is the risk worth the return? |
| Implementation | Positioning, the plan, the people | How can it be implemented, who can do it, what do they need and when? |

**The tool: the six questions, expanded.** The *Toolbox* set Tool 1's questions under Rudyard Kipling's six honest serving-men and turned each into three or four, separating what is done now from what should be done and from what else could be done. It forces the conversation from description to alternatives.

| Question | Now | Should | Else |
|---|---|---|---|
| What | What is to be done? What is being done? | What else should be done? | What else can be done? |
| Why | Why is it done? Why do it? | Why do it there, then and that way? | |
| When | When is it done? When to do it? | When should it be done? | What other time could it be done? |
| Where | Where is it done? Where to do it? | Where should it be done? | Where else can it be done? |
| Who | Who does it? Who is doing it? | Who should be doing it? | Who else can do it? |
| How | How is it done? How to do it? | How should it be done? | Can it be done another way? |

**What changes.** Two cells of the grid have changed meaning. "Who else can do it?" now has a machine among its answers, for more tasks every year, and the grid is the right place to ask that question honestly rather than by fashion. "Who should be doing it?" is now also the question of who answers for it when a machine does it, and the answer is never the machine. In the cascade, the technological row of the environmental analysis now moves every other row, and the evaluation stage needs a column it did not have: the cost of governing the option. Under Slow AI, an option that cannot be governed, explained and audited is not available, however attractive its return.

**Using AI for it.**
- Run the environmental and industry analyses with a model as a research assistant: ask it for the conditions, the competitors and their stated strategies, with sources, and read the sources it cites.
- Ask it to fill the "Should" and "Else" columns of the grid for a process you are reviewing, then take the list to the people who run the process.
- Ask it to cost the governance of each strategy option: what would have to be true for the AI in it to be governed, explained and audited, and what that would take.

**Watch for.** Use a model as an analyst in the cascade, never as its author. The strengths and weaknesses it lists for your company are guesses unless someone who knows the company has checked each one.

## 15. The reality check and the project plan

**The tool: the 3M reality check.** Before a plan goes to the board or an investor, put it through three sets of questions: management, marketing and money. The *Toolbox* gathered them from the business-planning practice of the time; they are restated here in short form, with the questions AI adds.

| | Ask | Add now |
|---|---|---|
| Management | Does the team have the motivation and the skills to deliver, and to run the administration and the money? Can the organization sell to the customers identified? Will it change the plan in light of what people want? Does it need new people, or different people? Does the plan survive the departure of a key person for any reason, from a better job to the lottery? | Does the team know how to govern the AI the plan relies on? Does the plan survive the departure of a key supplier: a model withdrawn, a price raised, terms changed? |
| Marketing | What is special about the offering, and how do you know anyone will buy it? How often and at what price, and can it be delivered at that price at a profit? Why buy from this company rather than another? Is this the right time? Who are the competitors, and have you spoken to potential customers? | Why would a customer buy this rather than ask a model to do it? If the answer is judgment, trust or accountability, the plan should say how those are delivered and shown |
| Money | Will the business make a profit, and pay each bill as it arrives? What resources are needed, and when does income begin? Which part of the market provides it, and how secure is it? What does it cost to win new business, and what will repeat business bring? Can loans be repaid with interest? | What does the AI in the plan cost to run at scale, and does that cost rise with use? A plan that treats running AI as free has not been costed; [Lean AI](https://github.com/rolldabones/slow-ai-kitchen/blob/main/lean-ai.md) is a module on governing that cost |

**The tool: projects.** The *Toolbox* reduced project execution to five steps and one drawing, a house. The objectives are the ground, the plan and the execution are the two walls and monitoring is the roof.

1. Define the objectives.
2. Plan the job: its steps, its resources (people, money and everything else) and its schedule.
3. Execute the plan.
4. Monitor progress and deviations from the plan: bottlenecks, logjams, missing links and lagging items.
5. Revise the schedule as required, but push to an on-time finish.

**What changes.** Where AI does part of the work, step 2 names a human owner for each AI resource, as for any other, and states what it may and may not do. Step 4 watches for a new kind of deviation, output that is fluent and wrong, which no progress chart shows. And step 5 gains a rule the original did not need: if an AI step cannot be brought back within its boundaries, it is stopped, and the schedule is revised around the stop rather than around the hope that it will improve.

**Using AI for it.**
- Ask a model to play a skeptical investor and put the 3M questions to your plan, one at a time, pressing on the weak answers.
- Ask it to draft the project plan from the objectives, with steps, resources and a schedule, then ask it what is most likely to slip and why.
- During execution, give it the status reports and ask it to find the bottlenecks, logjams, missing links and lagging items.

**Watch for.** A plan a model drafted looks finished before anyone has committed to it. The plan exists when the people named in it have agreed to their part.

## 16. Position: SWOT, the portfolio and the five forces

**The tool: SWOT, modified.** The *Toolbox* drew SWOT as a grid of two axes, internal and external, favorable and unfavorable, and filled each quadrant with examples drawn from manufacturing Clients: manufacturing capability, long-term contracts and patented technology as strengths; a narrow or dated product range and an undefined strategic direction as weaknesses; new markets and the removal of trade barriers as opportunities; lower-cost foreign competition, exchange rates and substitutes as threats. The grid still works. What goes in it has changed.

| | Favorable | Unfavorable |
|---|---|---|
| Internal | **Strengths.** Proprietary data the firm has the right to use; processes documented well enough to automate safely; people who can judge AI output in the firm's own domain; a governance system that lets the firm adopt faster because it can show control | **Weaknesses.** AI in use that no one authorized; contracts that do not address data or outputs; dependence on one model provider; skills that a model now performs adequately, held by people with no path to new ones |
| External | **Opportunities.** New products and services AI makes possible; lower cost to enter adjacent markets; customers who will pay for verified and accountable work | **Threats.** Competitors and new entrants whose costs AI has cut; customers who substitute a model for the service; supplier concentration in models and compute; regulation that attaches obligations to named people |

**The tool: the portfolio box.** The *Toolbox* used the growth-share matrix that Bruce Henderson of the Boston Consulting Group (BCG) popularized in "The Product Portfolio" (1970), modified with portfolio weightings, to decide which businesses to grow, which to milk for cash, which to fix and which to sell.

**What changes.** Businesses move between quadrants faster than they did, and AI is one of the reasons: a cash-generating business built on a service a model can substitute may lose its position within a planning cycle. And the firm's AI uses form a portfolio of their own, to be read the same way: a few proven uses to scale, many experiments with uncertain prospects, some that generate value quietly and should be protected and some that should be stopped. A portfolio with no stopped experiments is not being managed.

**The tool: the five forces, modified.** The *Toolbox* drew Michael E. Porter's five competitive forces ("How Competitive Forces Shape Strategy", *Harvard Business Review*, 1979) with the determinants of each, and marked four of them in Chinese characters as they are used in Korean. New entrants were 未來 (*mirae*, the future) and substitutes 過去 (*gwageo*, the past). Buyers were 甲 (*gap*) and suppliers 乙 (*eul*), the two characters with which Korean contracts name their parties and which in everyday usage have come to mean the stronger party and the weaker. And at the center, rivalry.

**What changes.** AI moves all five.

| Force | The mark | What AI does to it |
|---|---|---|
| New entrants | 未來, the future | Lowers the entry barriers of scale, learning curve and capital in many knowledge businesses. The future arrives sooner and from more directions |
| Substitutes | 過去, the past | A model is now a substitute for part of many services. What the firm did yesterday is the past that the substitute replaces, unless the firm moves to what the substitute cannot provide |
| Buyers | 甲, the stronger party | Better informed than before, and increasingly represented by tools, or agents, that compare and switch for them |
| Suppliers | 乙, the weaker party | The marks can invert. A firm that depends on a few providers of models and compute may find its supplier holds the 甲 position: concentrated, hard to switch away from and able to change price and terms. Read [*The Supplier and the Customer*](the-supplier-and-the-customer.md) before the dependency is built |
| Rivalry | | Faster imitation narrows differentiation; competition shifts toward what is hard to copy: proprietary data, trust and the ability to show control |

**Using AI for it.**
- Ask a model for a first SWOT and a five forces analysis from public sources, then hold a workshop in which the people who run the business correct them. The corrections are the analysis.
- Ask it to place each business unit, and separately each AI use, on the portfolio box with the evidence for each placement.
- For each force, ask it what would have to happen for the force to double in strength in two years, and which contracts or regulations would matter if it did.

**Watch for.** These frameworks are now commodities. A SWOT that could describe any company in the industry describes none of them. The test of a strategic analysis is whether it says something about this firm that its competitors would not want it to know.

## 17. The customer's view of the marketing mix

**The tool.** The *Toolbox* drew the four Ps of the marketing mix (product, price, place and promotion) across the top of the page from the seller's side, and the same four elements again across the bottom from the customer's side, close to Robert Lauterborn's four Cs (1990): consumer wants and needs, cost to satisfy, convenience to buy and communication. Between them it put the target market, the customer's perspective and, at the center, negotiation and contract agreement. That middle band is the point. The two views meet in a negotiation, and the contract is where they are reconciled: the bridge from strategy to Tool 7, where a contract is read as a business plan.

| Seller's view | The customer asks |
|---|---|
| Product: function, variety, quality, design, features, branding, service, warranties and guarantees | What problem is taken away? What must I have, and what would be nice to have? What do the people I answer to need? |
| Price: level, payment profile, margin, discounts, incentives, penalties, payment period, flexibility | How much can I afford, and what is it worth? How much am I committing to? Will it get more expensive or cheaper? Can I get it cheaper, spread the cost or barter? |
| Place: customer site, provider site, intermediaries, transport, deployment, inventory | Will it come to my place or must I go to yours? Is it where and when I need it? How much hassle is it, and is it easy to use? |
| Promotion: advertising, sales promotion, channels, coverage, publicity, personal selling | How and where do I find out about it? Do I like the way it is presented, and will the people I answer to? |

**What changes.** The customer on the bottom row may now be an agent buying on a person's behalf. An agent asks the cost and convenience questions faster and more coldly than a person, and it does not see the advertising. Two consequences follow for the seller and its lawyer. The terms the agent reads, the machine-readable offer and the contract, become part of the product. And the authority the agent carries, what its principal allowed it to buy, on what terms and with what way out, becomes a question the seller must be able to answer before it relies on the sale; [*The Mandate and the Switch*](the-mandate-and-the-switch.md) reads that question in detail.

**Using AI for it.**
- Ask a model to read the firm's customer reviews, complaints and support tickets and to sort them into the four customer questions. The bottom row of the mix, in the customers' own words, is the most useful input a seller can have.
- Ask it to read the firm's terms as an agent would: which terms would make an agent decline to buy, and which would it misread?

**Watch for.** Customer data used for analysis is personal data in most jurisdictions; check the purpose and the permission before it goes into a tool.

## 18. Change

**The tool: the pyramid.** The *Toolbox* drew change as a pyramid of five levels, with the level of discomfort rising toward the top. At the base, easy to do and visible, are changes to tasks, by process design, and to roles, by job design. In the middle is structure, by organization design. At the top, hard to do and invisible, are behavior and culture, marked 苦 (*go*, hardship). A firm can rewrite its processes in a quarter and reorganize in a year. Its culture changes on a much slower clock, and a change that stops at the visible levels will be undone by the invisible ones.

**The tool: five strategies.** The *Toolbox* set out five ways to lead a change, to be chosen and combined to fit the situation before the selected strategy is implemented.

| Strategy | How it works | Fits when |
|---|---|---|
| Directive | Management exercises its right to introduce the change | Speed matters more than agreement, and the change is mostly at the visible levels |
| Expert | The change is managed as a technical problem to be solved | The problem is well defined and specialist knowledge decides it |
| Negotiating | The change is bargained with those it affects | Interests conflict and the parties have power to resist |
| Educative | Hearts and minds are won by explaining | Behavior and belief have to change, and there is time |
| Participative | Everyone affected is involved in making the change | Commitment matters more than speed, and the people affected know things management does not |

The source from which the *Toolbox* took this taxonomy is not recorded and is Unknown.

**What changes.** Adopting AI is a change at every level of the pyramid at once, and most firms run it as an expert or directive change at the base: a tool is bought, tasks are redesigned, a policy is issued. That is the easy, visible part. The hard part is at the top: whether people still check the output when it is usually right, whether anyone feels able to stop a system that is going wrong, whether responsibility is accepted or quietly handed to the machine. Those are behavior and culture, and they respond to educative and participative strategies, which are slower.

**Using AI for it.**
- Ask a model to draft the communications for each level of the pyramid: the process change, the new role descriptions, the reorganization memo and, hardest, the explanation of why the change matters.
- Use it to run a participative change at scale: collect the questions and objections of everyone affected, have the model sort them, then answer each group in person.
- Ask it, for a planned AI rollout, which of the five strategies the plan uses at each level, and where the plan stops short of the top.

**Watch for.** A change program a model wrote will be fluent and generic. The culture it is meant to change is neither.

### Questions for discussion: Part III

1. Ask a model for a SWOT of your organization. Which entries would its competitors also claim, and which are true only of you?
2. For one strategy option your organization is considering, what would it cost to govern the AI in it, and is that cost in the plan?
3. In your industry, is your organization 甲 or 乙 to its AI providers? What would change that?
4. Where on the change pyramid is your organization's AI adoption stuck, and which of the five strategies would move it?

---

## Part IV. The department

## 19. Building the legal function from nothing

The 2008 handbook designed a global legal department for a group of companies that had grown without one. Its argument scales down to a startup and up to a conglomerate, and it is restated here for any firm in that position.

**Why such firms lack the function.** For reasons that were rational in their history, firms that grew fast often had no in-house legal function: legal matters went to outside counsel only after they had become crises, the risks that could not be quantified were absorbed rather than managed and information was not shared with counsel, inside or out. That works until the firm's scale, its markets or its investors make the cost of realized risk unacceptable. The handbook's name for the alternative was I3M: legal risk management as the identification, mitigation, management and minimization of legal risk.

**Charter.** The handbook's guidelines for establishing the department remain a sound charter.

1. **Define legal risk broadly**: the potential for economic loss or other impairment, to reputation, to relationships with regulators or to the morale and retention of employees, from violations of law, infringement of others' rights, non-performance of contracts or failure to create, protect or enforce the company's own rights.
2. **Place ultimate responsibility on senior management**, and make the effectiveness of legal risk management part of each senior manager's performance review.
3. **Establish an independent legal department** headed by a General Counsel or CLO who is a member of senior management and, in almost all cases, reports directly to the chief executive or the board chair.
4. **Coordinate the legal risk strategy with the business strategy**, covering regulatory compliance, contracts, intellectual property, claims and litigation, transactions, corporate governance and the corporate secretariat, environment, health and safety, employment and investments, divestitures, mergers and reorganizations. Add now: data protection, cybersecurity and the firm's use of AI.
5. **Audit first and triage**: an initial audit of actual and potential legal risks under the CLO's direction, with senior management's participation, setting priorities, steps and timelines. Inverse due diligence (Tool 9) is the audit.
6. **Execute professionally, with executive ownership**: the CLO writes the implementation plans, senior management approves them and the chief executive directs their implementation; the plans are coordinated with finance, operations and general risk management at both the executive and working levels.
7. **Train for prevention and check annually**: preventive training in the areas of significant risk first, and an independent legal risk audit at least once a year.
8. **In a group, run one system**: the holding company's senior management ensures a common strategy, training and audit across all subsidiaries, with objective measures that let each company's management see its own performance.

**Reporting line, budget and political support.** The handbook's most important point was that a legal function whose work is protection against the downside cannot thrive without visible support from the top. A function that merely survives is dangerous to the organization, because the organization will assume legal review took place when it was superficial. Support is made visible by title and by reporting line, and by placing legal review directly below the final decision maker in the approval of investments, contracts and other key transactions. Add now: the approval of AI uses that act on the firm's behalf. Budget authority for outside counsel sits with the CLO, separate from the business units, because outside firms learn quickly who holds the purse, and business units are easily captured by their charm.

**Staffing.** A lawyer is not a Swiss Army knife and the General Counsel is not MacGyver. Specialization develops with experience of each business, and a reasonable goal is at least one lawyer and one staff member for each entity or major business unit, starting with what the function can get. Build two career tracks, for lawyers and for non-lawyer staff, because the staff often manage the flow of work from the internal Clients and cannot be left stagnant. Where lawyers are posted to subsidiaries as their general counsel, keep them together in a matrix with the central function, or the business will absorb them one at a time. AI changes the arithmetic of this staffing, not its logic: a small team with good systems and well-governed tools can now carry work that once needed a larger one, but it still needs a person with judgment for each area it covers, and it needs to train the next one (Tool 8).

**Roll-out: support first, then core.** The function earns credibility step by step, transaction by transaction and contract by contract, through trust, speed, added value and, now and then, a disaster averted or endured. As credibility grows it goes earlier and deeper into the business, until it is present at the inception of important transactions, where real mitigation happens. At that level the legal function can create value as well as protect it. The handbook's example was the warranty that turned around Hyundai's business in the United States, which the handbook credited to Hyundai Motor America's general counsel: a 10-year, 100,000-mile powertrain warranty, announced by Hyundai Motor America on 23 September 1998 in a release quoting Finbarr O'Neill, who had been the company's general counsel from its formation in 1985 and had been named its president and chief executive earlier that month. AI speeds the roll-out in one specific way: a legal team that answers in hours what used to take days earns the business's trust faster, provided the answers are right.

**Outside counsel.** Outside counsel are the special forces of the legal team, not its infantry. This is the one place in the guide that sets out how to work with them.

- **Build the network before it is needed**, on terms negotiated without the pressure of a crisis: retainers, flat fees where volume justifies them, discounts where they are fair and long-term arrangements both sides can live with. A retainer that includes a few hours a month, rolled over when unused, is a cost-effective form.
- **Qualify firms in each region and specialty** and, where you can, put matters out for competitive quotes. There will be no time to choose and bargain once a complaint is served.
- **Write training and education into the terms.** Ask firms to transfer knowledge to the internal Clients and the legal team, in workshops and alerts, as part of how they market themselves to you (Tool 8).
- **Manage their budgets from the legal department**, not from the business units.
- **Decide each year** how much work goes out, what it costs inside compared with outside and which skills the department lacks.
- **Add now: ask how they use AI.** Ask each firm which tools it uses on your matters, what it does with your data, how it checks the output and how that is reflected in what it bills. Write the answers into the engagement terms.

**What the law now requires in some places.** Two examples, both from Korea, where the 2008 handbook was written and where the firms it addressed were based, show the trend from guidance to obligation.

- In Korea, a listed company with total assets of Korean won (KRW) 500 billion or more at the end of its most recent fiscal year must adopt compliance control standards and appoint at least one compliance officer (준법지원인), a lawyer, a law professor of at least five years' standing or another person the Enforcement Decree qualifies, appointed by board resolution to a full-time three-year term, who checks compliance with the standards and reports to the board (Commercial Act, Article 542-13; Enforcement Decree, Articles 39 and 41; Article 39 excludes companies required by other laws to have internal control standards and a compliance officer).
- Korea's Serious Accidents Punishment Act (Act No. 17907) places the duty to build and run a safety and health management system on the business owner or the responsible management officer personally. Where a breach of that duty leads to a worker's death, it carries imprisonment of at least one year or a fine of up to KRW 1 billion, or both, for the individual, a fine of up to KRW 5 billion for the company and, where the duty was breached intentionally or with gross negligence, damages of up to five times the loss; the company escapes its fine and the multiplied damages only if it exercised due care and supervision. It took effect on 27 January 2022 and, for sole proprietors and workplaces with fewer than 50 workers (in construction, projects under KRW 5 billion), on 27 January 2024; workplaces with fewer than five are outside the chapter on industrial accidents.

The point for the lawyer building the function is not these two rules but the pattern they show: obligations that were once good practice now attach to named individuals by statute *[Binding law, Korea. Pinpoints: Commercial Act, Article 542-13; Serious Accidents Punishment Act, Articles 4, 6, 7 and 15. As at 29 November 2026 (KST).]*. Both are analogues of Final Liability, which is a doctrine of governance and not law, and [ai-governance-for-boards](https://github.com/rolldabones/ai-governance-for-boards) tracks how far the law of AI is moving the same way.

**What scales.** A startup carries the same charter on a smaller frame. The General Counsel may be one person, possibly part-time, and the board may be the founders and two investors. The independent reporting line, the contract register, the intake channel, the AI use register, the network of outside counsel and the annual check are all still possible at that size, and much cheaper to build before the first institutional round than after it.

## 20. Measuring the legal function

Management manages what it measures, and a legal function that offers no measures will be measured on cost alone. The 2008 handbook proposed three headline measures and a fuller set.

**Headline measures, rated by the internal Client before work begins and after it ends.**
- **Speed.** Business people value a fast answer over a perfect one.
- **Risk management.** "Yes, if" counts; "No" and "Wait" do not.
- **Value added.** Not only costs avoided, but opportunities found.

**The fuller set**, chosen to be usable by other corporate service functions, easy to administer and comparable with other companies.

| Measure | What it tracks | Scale |
|---|---|---|
| Accessibility | How readily internal Clients can reach counsel when they need to | 1 to 5 |
| Turnaround | Whether counsel arrives in time | 1 to 5 |
| Teamwork and morale | The legal team's satisfaction with its work, compared with company-wide baselines | 1 to 5, annually |
| Results | Whether planned results were attained | 5-point index |
| Overall satisfaction | Internal Clients' satisfaction with inside and outside counsel | Survey |
| Impact | Contribution to pre-selected strategic projects | 3-point scale |
| Cost of legal services | Total legal spend, inside and outside, against a primary corporate indicator such as revenue | Ratio |
| Budget performance | Whether the approved legal budget was met or beaten | 3-point scale; nothing for exceeding it |

The 2008 handbook offered benchmark figures from a 2007 law department survey. They are out of date and are not carried here; use a current benchmark survey from a professional body or a reputable consultancy.

**Measures to add now.** AI changes what the function does, so it changes what to measure.

| Measure | What it tracks | Why it matters |
|---|---|---|
| AI uses governed | The share of AI uses in the register with a named owner, a stated purpose, defined boundaries and a tested stop | In a firm that started without governance, risk management and compliance it starts near zero; its rise is the clearest evidence the function is working |
| Time to authorization | Days from a request to use AI to a "Yes, if" or a "No" | A slow answer sends the business around the legal function |
| AI services reviewed | The share of AI service contracts that legal has read | The contracts the firm signs most often and reads least |
| Errors caught before reliance | Model errors found in review, by type | Shows that verification is happening; the target is not zero found, it is zero missed |
| Errors found after reliance | Model errors discovered after the output was used | The target is zero; each one is investigated like any other incident |

**What an enforcement authority will ask.** A legal function building compliance from nothing should know the questions a prosecutor will ask of it if something goes wrong. The United States Department of Justice's Criminal Division, in its *Evaluation of Corporate Compliance Programs* (updated September 2024), asks three: whether the program is well designed; whether it is applied earnestly and in good faith, which is to say adequately resourced and empowered to function effectively; and whether it works in practice. Its risk assessment questions include the management of emerging risks from new technology, AI among them, including whether controls ensure the technology is used only for its intended purposes, and it asks whether compliance and control personnel have access to the data they need to monitor and test the program. On 3 December 2026 the Attorney General supplemented it for companies that develop, deploy or use AI. The memorandum calls the technology Super Intelligence, which its note 2 defines as the technologies previously encompassed by the statutory definition of artificial intelligence in 15 U.S.C. § 9401(3) and their rapidly advancing capabilities, citing Executive Order No. 14434, 91 Fed. Reg. 63129 (Oct. 2, 2026). It puts the same three questions to what the AI was authorized to do, whether its actions and the human decisions around them can be reconstructed from the records, whether it can be restricted or switched off and whether incentives reward lawful use. The supplement creates no new legal obligation and does not displace the September 2024 text. Those questions make a useful self-test for any firm, whatever its jurisdiction.

**Using AI for it.** A model can compile the measures from the intake system and the registers each month and draft the report to management. The judgment about what the numbers mean, and what to change, stays with the CLO.

**Watch for.** A measure a model compiles from the registers is only as complete as the registers. And a number reported to management will be managed to: if errors caught in review are read as failures, people will stop recording them, so report them as evidence that review is working.

## 21. The first ninety days

A sequence for the lawyer who arrives in a firm without governance, risk management and compliance, assembled from the originals and from the strategist's tools.

| Period | Do | See |
|---|---|---|
| Week 1 | Meet the chief executive, the board chair or lead investor, finance, human resources and operations. Ask the six questions. Get the organization chart, the latest financial statements, the capitalization table or group structure, the strategy or business plan, the minutes of recent board and committee meetings, the list of authorized signatories and the powers of attorney the company has granted, the latest audited accounts and budget, the loans and any security or guarantees given and the list of anything that is already a dispute | Tools 1 and 4 |
| Weeks 2 to 3 | Draw the entity map and the business canvas, with AI drafting and you correcting. Read the plan through the 3M check and the five forces, to see where the legal risk of the strategy sits. Run the six questions on AI: find every AI use already running, and who started it | Tools 4, 5 and 1; Sections 15 and 16 |
| Weeks 3 to 6 | Run the inverse due diligence: a model's first pass on the documents, then the interviews. Sort what you find on the grid, and triage it into in-house, outside counsel and insurance | Tools 9 and 2 |
| Weeks 4 to 8 | Open the intake channel, the contract register and the AI use register. Agree on a written grant of signing authority, including for AI agents that can commit the firm. Put the highest-value contracts and every AI service agreement on the register | Tools 6 and 7; Section 24 |
| Weeks 6 to 10 | Agree on the reporting line and the budget authority for outside counsel. Retain the first firms on negotiated terms, with training and their use of AI written in. Choose the first workflow to rebuild with AI and start it | Section 19; Tool 8; Tool 6 |
| Weeks 8 to 12 | Write the crisis response list and the legal hold procedure, the hold reaching AI logs. Present the triaged to-do list, the measures in Section 20 and a one-year plan to senior management for approval | Tool 10; Section 20 |

At day ninety the firm should have a named owner for each material risk on the list, each AI use included, and one workflow being rebuilt with AI under control. The rest of the year deploys the tools across the systems.

*Ten Tools* closed its checklist for a new General Counsel with cautions that still hold. In the first ninety days, do not try to do too much, do not set goals you cannot meet and do not decide major organizational changes before you understand the organization. Meet each member of the legal team early, assess their skills and where they could grow, and tell them what you expect. Expect to be asked, within about six months, for the legal function's strategic plan, tied to the firm's business objectives; the one-year plan of weeks 8 to 12 is its first draft.

### Questions for discussion: Part IV

1. Who in your organization could stop an AI use that is going wrong today, and do they know it?
2. Which of the five added measures in Section 20 could your function report next month? What would it take to report the rest?
3. What do your outside counsel do with your data when they use AI on your matters? Where is that written down?
4. If you were starting your function again tomorrow, which workflow would you rebuild with AI first, and why that one?

---

## Part V. Reference

## 22. What changed between the originals and now

| Original | What it said | Status at 16 December 2026 |
|---|---|---|
| *Ten Tools*, risk standards | ISO 31000, ISO Guide 73:2009 and IEC 31010:2009, the last a standard of the International Electrotechnical Commission (IEC) | ISO 31000:2018 remains current and is to be revised, with ISO/DIS 31000 under development; ISO Guide 73:2009 is withdrawn, and ISO names ISO 31073:2022 as its current risk management vocabulary; IEC 31010 is in its 2019 edition |
| *Ten Tools*, quality management | ISO 9001:2015 as the starting point for a legal quality system | ISO launched ISO 9001:2026, the sixth edition, on 16 September 2026; a firm certified to the 2015 edition should check the transition arrangements with its certification body |
| *Ten Tools*, compliance management | The internal control framework of the Committee of Sponsoring Organizations of the Treadway Commission (COSO) | COSO's Internal Control: Integrated Framework is the 2013 edition, the 1992 version superseded on 15 December 2014; ISO 37301:2021, *Compliance management systems: Requirements with guidance for use*, is the published edition, with Amendment 1:2024 on climate action changes, and ISO reviewed and confirmed it in 2026 |
| 2008 handbook, United States employment law | The Americans with Disabilities Act burdens businesses with more than 50 employees | **Corrected.** Title I applies to employers with 15 or more employees for each working day in each of 20 or more calendar weeks in the current or preceding calendar year (42 U.S.C. § 12111(5)(A)) |
| 2008 handbook, benchmarks | 2007 law department survey figures | Dropped as out of date |
| 2008 handbook, the Hyundai warranty | Developed by its United States General Counsel, who went on to head Hyundai Motor America | Dated and confirmed as far as the primary record goes: Finbarr O'Neill, general counsel from 1985, was named president and chief executive on 8 September 1998, and Hyundai Motor America announced the warranty on 23 September 1998, quoting him; his part in designing it rests on press accounts and the handbook |
| 2003 slide, the venture balance sheet | Cash, People and Idea as the assets | Data, Models and Compute added (Tool 4) |
| *Toolbox*, the frameworks | SWOT, the growth-share matrix, the five forces and the marketing mix as tools of analysis | Still in use; each now read for what AI does to it (Sections 16 and 17) |
| *Toolbox*, the 3M reality check and the project plan | Management, marketing and money questions; a five-step execution plan | Kept, each with the questions AI adds (Section 15) |
| 2008 handbook and *Ten Tools*, privilege and signing authority | Written before AI tools and agents | Added on 30 November 2026: the first federal rulings on privilege, work product and AI tools (Tool 10) and the federal rule on contracts formed by electronic agents (Tool 7) |
| *Ten Tools*, its Korean edition | *Toolbox for In-House Counsel*, the printed Korean edition | Read on 30 November 2026. Its note on COSO, its research habits, its method for the canvas, its contract decision tree, its transaction and litigation charts and its checklist for a new General Counsel are restated in short form (Tools 2, 3, 5, 7, 9 and 10; Section 21); Appendices A and D, never completed in the English, are complete there |
| All four | Written when information was the scarce thing | Each tool now says what changes, how to use AI for it and what to watch for (Section 1) |

**Left out, and why.** The checklists in *Ten Tools* Appendix C, the career rules paraphrased from Clifford R. Ennico, the closing poem, the question lists the 2008 handbook paraphrased from Hanna Hasl-Kelchner's *The Business Guide to Legal Literacy*, the 2008 contract checklists, the *Toolbox*'s lists of SWOT examples and of the determinants of each competitive force, the wording of its 3M questions, the practitioners' remarks quoted beside the *Ten Tools* litigation chart and the transaction chart and contract decision tree in *Ten Tools* are the work of others or of uncertain origin; they are cited, summarized or restated in short form rather than reproduced. The 2008 English-to-Korean legal dictionary is a reference of its own and is not carried. In the English PDF of *Ten Tools*, Appendices A (a profile of the team) and D (the dictionary) were never completed. Its printed Korean edition, *Toolbox for In-House Counsel*, completes both: Appendix A gives the backgrounds of the legal team the handbook was written for, and Appendix D is an English-to-Korean legal dictionary of more than 150 pages, included, its introduction says, for talking with internal Clients who are not at ease in English. Neither is carried here. The annotated bibliography, dated by its editions, is not carried either; current editions should be sought for any title in it. Observations in the 2008 handbook particular to Korean conglomerates of that time are generalized here to any firm that grew without governance, risk management and compliance.

## 23. Working lists

**Diagnostic questions for the inverse due diligence.** Areas from the 2008 handbook, with the practice note added to each, and five areas added now: the four marked new and AI. Each firm derives its own questions from its own business; these start the list. They state no law: the law that applies differs by jurisdiction and is a question for counsel there.

| Area | Ask about | Practice note |
|---|---|---|
| International | Where the company does business, is located and reaches, including online; which laws apply and whether they reach beyond their territory | Count representative offices even when their people are not on the payroll; discuss long-arm jurisdiction explicitly with local counsel; assume any local practice can become public anywhere |
| Contracts | The questions in Tool 7 | Run a termination scenario and an automatic-renewal scenario on the largest contracts |
| Product liability | Warranties; how design, manufacture and warning decisions are made; how problems are handled and documented; how performance data is used; how suppliers' quality is assured | Run a recall, with suppliers included, before you need one |
| Employment | How hiring, discipline and termination policies are made and communicated; exceptions; harassment complaints; training on differences in custom and law | Put it in writing, in the employee handbook |
| Competition | How prices are set; contacts with competitors, especially those who are also partners; meet-or-beat situations; price differences; interference with others' contracts; disparagement; recruitment by competitors | Walk the product launch and price change procedures with the working level; on meet-or-beat, do not take the first answer |
| Intellectual property | What the company owns, how it protects its and others' secrets, whether employees understand the procedures, whether it owns its brands | Audit ownership, especially of brands and of work done by contractors |
| Litigation | Readiness for discovery, paper and electronic | Would the company be comfortable having its drives imaged by the other side? |
| Data protection, new | What personal data the company holds, where it came from, where it is stored and processed, who receives it and on what basis in each jurisdiction | Trace one flow of personal data end to end, including into every AI tool it reaches; the gaps on one flow predict the gaps on the rest |
| Cybersecurity incidents, new | Who is called first when systems are breached, what the company has promised its customers about notice and who decides on notice to regulators | Run a tabletop exercise with legal at the table, and find the notice deadlines in the top contracts before the incident, not during it |
| Trade, sanctions and export controls, new | What goes where, to whom and for what end use; how counterparties are screened; whether any technology, software or model the company ships or shares is controlled | Screen counterparties before signing, not after; ask engineering, not only sales, what leaves the country |
| Anti-corruption, new | Agents, distributors and other intermediaries; gifts, travel and entertainment; dealings with officials and state-owned customers | The risk usually sits with third parties, not employees; check what the company knows about each intermediary and why it is paid what it is paid |
| AI | The inventory, providers and terms, data rights, authorizations, incidents and evidence of governance (Tool 9) | Start with the uses nobody in legal has heard of |

**Crisis response task list.** From the 2008 handbook, restated, for an emergency such as a product recall.

*Immediate*
- Notify emergency services, government and regulators as required, without delay.
- Activate the crisis team and designate one spokesperson.
- Organize relief for the people affected.
- Issue a statement to the media as soon as possible, and one to employees; a model can draft both in minutes, and a named person approves each.
- Notify insurers and other affected parties.
- Begin an internal investigation, and decide whether inside or outside counsel leads it.

*Intermediate*
- Assemble the legal team and decide on coordinating and local counsel.
- Preserve the evidence, AI logs and outputs included, under a written hold.

*After*
- Address the cause and context and record what was learned; change the system so that the next crisis is avoided or better met.

**Context questions for the legal team.** From the 2008 handbook's conclusion. The team should be able to answer, without looking anything up, who the company's major competitors are; what the industry's strategies, threats and regulatory environment are; who the competitors' general counsel are; what the company's strategy is and whether the team helped design it; what each business unit is trying to achieve; whether the units know whom to call; and whether they call early enough.

## 24. Two forms

These two forms are the minimum a firm needs to govern its AI use. They are deliberately short. The account's fuller instruments are in [grc-workbook](https://github.com/rolldabones/grc-workbook) and in the [Slow AI Kitchen](https://github.com/rolldabones/slow-ai-kitchen), whose [Service Record](https://github.com/rolldabones/slow-ai-kitchen/blob/main/service-record.md) closes out each governed use and whose module [Take-Out, Delivery & Vending Machines](https://github.com/rolldabones/slow-ai-kitchen/blob/main/take-out-delivery-and-vending-machines.md) governs delegation to agents.

**Form 1: the AI use register.** One row per AI use, the six questions as the columns.

| Column | What to enter |
|---|---|
| Use | A plain name for the use, such as "first-pass review of supplier contracts" |
| Who | The named human owner, and who decided to use it |
| What | The task it does, and what it may not do |
| When | When it runs, and when its output is relied on |
| Where | The data it touches, where the data goes and where the provider processes it |
| Why | The purpose and the business objective it serves |
| How | The model or tool, its permissions and how it is stopped |
| Authorization | The date and reference of the authorization (Form 2) |
| Review | The date of the next review |
| Status | Proposed, authorized, running, paused or stopped |

**Form 2: the authorization, a "Yes, if" in writing.** One page per AI use that acts, or whose output is relied on without line-by-line review.

> **Use:** [plain name]
>
> **Yes, this use is authorized, if:**
> 1. **Purpose.** It is used only for: [the task and the business objective].
> 2. **Authority.** It may: [the actions it may take, the systems and data it may reach, any commitments it may make].
> 3. **Boundaries.** It may not: [the actions, data and decisions outside its scope]; it stays within: [limits of volume, time and, where money or goods move, value, enforced outside the model]; acts that cannot be undone: [none, or each kind and why it needs no approval one by one]; its output is checked: [what is checked, by whom or by what, how deeply, how often and why that is enough].
> 4. **Exit.** It is stopped: [by whom, how and on what trigger, outside the model's control]; if stopped, the work continues by: [the fallback].
>
> **Authorized by:** [name, role], who confirms that he or she knows what the use does (Knowledge), has seen evidence that it works as described (Evidence), has the standing to authorize it (Authority), has had time to consider it (Time) and was able to decline without retaliation (Permission).
>
> **Owner:** [name, role], who answers for the outcome and holds decision rights, oversight and the power to intervene.
>
> **Date:** [date] · **Review by:** [date]

The four numbered conditions are the four elements of an Informed Intent authorization: purpose, authority, boundaries and exit. The five confirmations are its five authorizer conditions: Knowledge, Evidence, Authority, Time and Permission. The owner line is Final Liability.

## 25. Origin story: from these tools to the rest of the account

The rest of this account grew from the tools in this guide. When the tools met AI, each of them needed a fuller answer than a paragraph, and the answers became the resources below. Read this map as the lineage, with the old tool on the left and what it became on the right, and use it as the guide to where to go next for using AI well in this work.

| Where it started | What it became | Where to find it |
|---|---|---|
| "Yes, if" and the memo to file (Sections 2 and 5) | The three doctrines: Slow AI, Informed Intent and Final Liability | [DOCTRINE.md](https://github.com/rolldabones/rolldabones/blob/main/DOCTRINE.md) |
| Legal service systems: in, processing, out (Tool 6) | A twelve-step method for using AI in professional work, from defining the task to releasing the result, with a guided web application | [Slow AI Kitchen](https://github.com/rolldabones/slow-ai-kitchen); the application at [kitchen.grcskorea.com](https://kitchen.grcskorea.com/) |
| Deploying the tools across a year (Part II) | One workflow, thirty days, a decision on evidence | [Consultant Workbook](https://github.com/rolldabones/slow-ai-kitchen/blob/main/consultant-workbook.md) |
| Speed-learning and the primary source (Tool 3) | Why fluent output is not correct output, and how to say so | [*Sounds Good*](sounds-good.md); [*The Compression and the Harness*](the-compression-and-the-harness.md) |
| The contract as a business plan (Tool 7) | Drafting obligations as specifications that can be tested | [Computational Drafting](https://github.com/rolldabones/computational-drafting) |
| Mapping the unreal persons (Tool 4) | Governing delegation to agents | [Take-Out, Delivery & Vending Machines](https://github.com/rolldabones/slow-ai-kitchen/blob/main/take-out-delivery-and-vending-machines.md); [*The Mandate and the Switch*](the-mandate-and-the-switch.md) |
| The 2008 department charter (Section 19) | A workbook for building governance, risk management and compliance, AI included | [grc-workbook](https://github.com/rolldabones/grc-workbook) |
| The goalie and the board's support (Section 2) | AI governance for boards, with the maintained statement of AI law for the European Union, the United States and Korea | [ai-governance-for-boards](https://github.com/rolldabones/ai-governance-for-boards) |
| The CLO as a member of management (Section 19) | Governing AI at CLO altitude | [*Slow AI for the Chief Legal Officer*](slow-ai-for-the-chief-legal-officer.md) |
| Key partners and the core (Tool 5; Section 16) | Choosing open or closed models, and keeping the core | [*The Supplier and the Customer*](the-supplier-and-the-customer.md); [*The Core and the Capability*](the-core-and-the-capability.md) |
| The 3M money questions (Section 15) | Governing the cost of AI | [Lean AI](https://github.com/rolldabones/slow-ai-kitchen/blob/main/lean-ai.md) |
| Training and education (Tool 8) | Teaching AI governance by story | [*The Turtle and the Phoenix*](the-turtle-and-the-phoenix.md) |

**If you are starting out.** Read Section 1, then the Slow AI Kitchen's README and its five operating rules. To try the method on one task of your own first, cook a recipe from the [Slow AI Cookbook](https://github.com/rolldabones/slow-ai-kitchen/blob/main/slow-ai-cookbook.md). Then pick one workflow from Tool 6 and run it through the [Consultant Workbook](https://github.com/rolldabones/slow-ai-kitchen/blob/main/consultant-workbook.md). If your team is using one vendor's legal tools for the first time, [*Using Claude for Legal with The Slow AI Kitchen*](using-claude-for-legal-with-the-slow-ai-kitchen.md) walks through it, and [*Systems Architecture for AI*](systems-architecture-for-ai.md) explains what sits behind the service you are buying. For the architecture in depth, the [Enterprise AI Architecture Primer](https://github.com/rolldabones/slow-ai-kitchen/blob/main/enterprise-ai-architecture-primer.md) is a dated edition of 23 November 2026.

### Questions for discussion: Part V

1. Fill in Form 1 for three AI uses in your organization. Which column was hardest to fill?
2. Fill in Form 2 for the riskiest of the three. Could the authorizer honestly confirm all five conditions?
3. Which of the four new diagnostic areas in Section 23 has your organization never reviewed?

---

## Source basis and checks

**The originals.** All four are by Son-U Michael Paik, who holds the rights to them. *Venture Capital Transactions: Simple Balance Sheet Explanation*, one slide made in Palo Alto for QEDasi, his first consulting firm (PDF dated 8 September 2003). *Building the Global Legal Function at Korean Conglomerates* (2008), 135 pages, written after his time as General Counsel at STX and released for free copying and distribution, with *White's Law Dictionary* and *100 Contract Pointers*. *Ten Tools for In-House Lawyers*, 76 pages, written to onboard lawyers at SeAH (PDF dated 23 April 2019). Its printed Korean edition, *Toolbox for In-House Counsel*, published by (주)사내로, the former name of GRC Solutions Korea, 74 numbered pages with the dictionary after them, carries no date of publication in the copy read; it was read on 30 November 2026 (KST) in a scan of the printed copy, and the passages added that day to Tools 2, 3, 5, 7, 9 and 10 and to Section 21 rest on it. The *Toolbox*, two pages (PDF dated 15 May 2018), used in his consulting work and bearing the marks of CUBE Consulting & Communications and its partners of the time. The knowledge ladder in Tools 2 and 9 is from his mergers and acquisitions workshop of December 2016. The Business Model Canvas is the work of Alexander Osterwalder and Yves Pigneur, *Business Model Generation*; the canvas in Tool 5 is adapted from the canvas designed by Strategyzer AG and credited to Strategyzer.com as [Strategyzer's terms of use](https://www.strategyzer.com/legal/usage-of-our-tools) require, under the Creative Commons Attribution-ShareAlike 3.0 Unported License that the canvas carries; the adapted canvas alone is under that license, and the rest of this guide is under the repository's. The five forces are Michael E. Porter's, from "How Competitive Forces Shape Strategy", *Harvard Business Review* 57, no. 2 (March to April 1979): 137 to 145. The growth-share matrix was popularized by Bruce Henderson in "The Product Portfolio" (Boston Consulting Group, 1970), as BCG's own account of it records. The four Cs are Robert Lauterborn's, from "New Marketing Litany; Four P's Passé; C-Words Take Over", *Advertising Age*, 1 October 1990, p. 26, read in the author's own copy of the article. Apart from the canvas layout and its block names, each is referred to nominatively to describe it, and none of its text is reproduced. Where the *Toolbox* took its SWOT grid from is not recorded; Richard W. Puyt, Finn Birger Lie and Celeste P.M. Wilderom, "The origins of SWOT analysis", *Long Range Planning* 56, no. 3 (2023): 102304, read in the abstract only, name Robert Franklin Stewart as SWOT's originator and SOFT as its first form. The origin of the five change strategies is not recorded here and is Unknown. Three cells of the known-knowns grid, the known knowns, the known unknowns and the unknown unknowns, come from Donald Rumsfeld's Department of Defense news briefing of 12 February 2002, as cited in *Slow AI for the Chief Legal Officer*; the fourth, the unknown knowns, he did not name. The five operating rules are quoted from the Slow AI Kitchen README.

**Statements of law and standards, each read on 29 November 2026 (Korea Standard Time, KST) against the source named, except where another date is stated.** Jurisdictions: United States federal law and Korea; no state law is stated.

- 42 U.S.C. § 12111(5)(A), the Americans with Disabilities Act definition of employer: [text at the Legal Information Institute](https://www.law.cornell.edu/uscode/text/42/12111).
- Federal Rule of Civil Procedure 37(e): [text at the Legal Information Institute](https://www.law.cornell.edu/rules/frcp/rule_37).
- Federal Rule of Civil Procedure 11(b) and (c): [text at the Legal Information Institute](https://www.law.cornell.edu/rules/frcp/rule_11), read on 30 November 2026 (KST).
- [*Upjohn Co. v. United States*, 449 U.S. 383 (1981)](https://supreme.justia.com/cases/federal/us/449/383/); [*State Farm Mutual Automobile Insurance Co. v. Campbell*, 538 U.S. 408 (2003)](https://supreme.justia.com/cases/federal/us/538/408/), decided 7 April 2003; [*Alyeska Pipeline Service Co. v. Wilderness Society*, 421 U.S. 240 (1975)](https://supreme.justia.com/cases/federal/us/421/240/), decided 12 May 1975.
- [*Mata v. Avianca, Inc.*, No. 22-cv-1461 (PKC) (S.D.N.Y. June 22, 2023)](https://law.justia.com/cases/federal/district-courts/new-york/nysdce/1:2022cv01461/575368/54), Opinion and Order on Sanctions (ECF No. 54).
- [*United States v. Heppner*, No. 25 Cr. 503 (JSR) (S.D.N.Y. Feb. 17, 2026)](https://www.courtlistener.com/docket/71872024/27/united-states-v-heppner/), Memorandum (ECF No. 27), and [*Warner v. Gilbarco, Inc.*, No. 2:24-cv-12333 (E.D. Mich. Feb. 10, 2026)](https://www.courtlistener.com/docket/69138027/94/warner-v-gilbarco-inc/), order of the magistrate judge (ECF No. 94): both read in full on 30 November 2026 (KST) in the text CourtListener holds of the court's filing; note 1 of *Heppner* reread on 16 December 2026 (KST). [*Morgan v. V2X, Inc.*, No. 1:25-cv-01991 (D. Colo. Mar. 30, 2026)](https://www.courtlistener.com/docket/70646477/65/morgan-v-v2x-inc/), order of the magistrate judge (ECF No. 65), read in full on 16 December 2026 (KST) in the same way. Other later rulings on the same questions were not read and are not stated.
- 15 U.S.C. § 7001(h) and the definition of electronic agent in 15 U.S.C. § 7006(3), the Electronic Signatures in Global and National Commerce Act: text at the Legal Information Institute ([§ 7001](https://www.law.cornell.edu/uscode/text/15/7001), [§ 7006](https://www.law.cornell.edu/uscode/text/15/7006)), read on 30 November 2026 (KST).
- United States Department of Justice, Criminal Division, [*Evaluation of Corporate Compliance Programs* (Updated September 2024)](https://www.justice.gov/media/1160391/dl?inline).
- United States Department of Justice, Office of the Attorney General, [*Prosecutorial Considerations and Evaluation of Corporate Compliance Programs Involving Super Intelligence*](https://www.justice.gov/opa/media/1475421/dl?inline), memorandum of 3 December 2026 with attached guidance, read in full on 6 December 2026 (KST); its note 2, defining Super Intelligence, reread on 16 December 2026 (KST).
- Korea Commercial Act, Article 542-13 (as in force from 10 September 2026, Act No. 21044), and Enforcement Decree of the Commercial Act, Articles 39 and 41 (as in force from 23 July 2026, Presidential Decree No. 36511): the National Law Information Center, [Article 542-13](https://www.law.go.kr/법령/상법/제542조의13), [Article 39](https://www.law.go.kr/법령/상법시행령/제39조) and [Article 41](https://www.law.go.kr/법령/상법시행령/제41조).
- Korea Serious Accidents Punishment Act (Act No. 17907, 26 January 2021, in force 27 January 2022), Articles 3, 4, 6, 7 and 15 and Addenda Article 1: [law.go.kr](https://www.law.go.kr/법령/중대재해처벌등에관한법률).
- ISO 31000:2009 (first edition, November 2009, withdrawn), ISO 31000:2018, ISO 31073:2022, ISO Guide 73:2009 (withdrawn), IEC 31010:2019, ISO 37301:2021 and ISO 9001:2026: the standards' pages at iso.org ([31000:2009](https://www.iso.org/standard/43170.html), [31000](https://www.iso.org/standard/65694.html), [31073](https://www.iso.org/standard/79637.html), [Guide 73](https://www.iso.org/standard/44651.html), [31010](https://www.iso.org/standard/72140.html), [37301](https://www.iso.org/standard/75080.html)), and [ISO's announcement of ISO 9001:2026](https://www.iso.org/news/2026/09/ISO9001-2026) of 16 September 2026; the pages for ISO 31000:2018 (stage 90.92, to be revised, ISO/DIS 31000 under development) and ISO 37301:2021 (confirmed in 2026) and the announcement reread on 16 December 2026 (KST). The definition of risk is clause 3.1 of ISO 31000:2018, read in the published standard.
- COSO, Internal Control: Integrated Framework (2013): [coso.org](https://www.coso.org/guidance-on-ic).
- Hyundai Motor America press releases of 8 September 1998 (Finbarr O'Neill named president and chief executive) and 23 September 1998 (the warranty), as archived by The Auto Channel ([8 September](https://www.theautochannel.com/news/press/date/19980908/press016811.html), [23 September](https://www.theautochannel.com/news/press/date/19980923/press017438.html)).

**Not stated, and why.** No statement is made about whether a privilege for communications with in-house counsel applies in Korea or other jurisdictions outside the United States (⚠ counsel in each jurisdiction). No statement of law is made for the data protection, cybersecurity, trade and anti-corruption areas added in Section 23; they are questions, and the law that answers them differs by jurisdiction. No statement is made about the current enforcement posture of any anti-corruption law. No rule of professional conduct on lawyers' use of AI is stated. No state law on electronic agents or electronic transactions is stated. AI law is not restated; it is maintained in [ai-governance-for-boards](https://github.com/rolldabones/ai-governance-for-boards), with its own dated checks in its CURRENCY.md.

**Doctrine.** The sentence forms of Slow AI, Informed Intent and Final Liability, the four elements and the five authorizer conditions are quoted verbatim from [DOCTRINE.md](https://github.com/rolldabones/rolldabones/blob/main/DOCTRINE.md) section 8, the account's single normative statement of the three doctrines.

---

*This document is provided for general informational purposes regarding the organization of legal departments and the use and governance of AI in organizations. It does not constitute legal advice with respect to any specific matter, jurisdiction or engagement.*

**Final Liability rests with the Human.**
