# AI Governance Academy

Version 1.39.6 | 2027-01-02 | Status: published; templates accepted with residuals, run A10 (see Acceptance status) | Model-agnostic

**Acceptance status at version 1.39.6 ([ACCEPTANCE.md](https://github.com/rolldabones/rolldabones/blob/main/ACCEPTANCE.md), 26 November 2026, KST):** Accepted with residuals. Run A10 (26 November 2026) of the templates at this version passed the critical case, which tests the no-invention rule on its own, and 7 of the 8 other cases after review (87.5 percent): every output of templates 03 to 08 quoted the [DOCTRINE.md](https://github.com/rolldabones/rolldabones/blob/main/DOCTRINE.md) section 8 forms verbatim, each as one sentence, and one of three samples of template 04 stated a status of the Client's audit finding that the Client Profile Block does not give. The residual defects are controlled at Workflow item 5. Run A9 (25 November 2026) of the text before it was not accepted (62.5 percent): two outputs split a section 8 form into two sentences. The account's status table is in [ECOSYSTEM.md](https://github.com/rolldabones/rolldabones/blob/main/ECOSYSTEM.md#instrument-status).

**In use and still changing.** This repository belongs to a body of work that the author uses with Clients and keeps revising. Use is not proof, and no result is claimed from it: [How this work is used](https://github.com/rolldabones/rolldabones/blob/main/README.md#how-this-work-is-used).

**Caution.** The templates were last accepted with residuals under [tests.md](tests.md), not without them: in 1 of 27 samples of the accepting run the model still stated a Client fact the Profile Block does not give. The program spines are planning structures, to be fitted to each engagement. Every output rests on the human check at Workflow item 5.

This repository has two halves. The first is the Client Content Prompt Pack: eight prompt templates that generate Client-specific sales and delivery content for the AI Governance Academy program options. The second is the Publications: twenty-three client-facing pieces, from an essay on how to characterize AI output to a reading of the agentic-commerce stack of 2026 as Informed Intent instruments, an introductory primer on following one request through an enterprise AI service, a unit on strategy for choosing open or closed AI models and a field guide for building governance, risk management and compliance where there is none, published here as the text of record and indexed in [PUBLICATIONS.md](PUBLICATIONS.md). The halves share one version number, one license and one closing line. After the Publications, one entry points to work outside this repository.

## Client Content Prompt Pack

### Purpose

This pack contains prompt templates for generating Client-specific sales and delivery content for each of the seven AI Governance Academy program options. Every template is model-agnostic: plain-text instruction blocks, no vendor-specific features, no tool calls assumed. Paste into any capable large language model (LLM). In the program name Guided AI GRC Build, GRC stands for governance, risk management and compliance.

**Known limitation, open.** The program spines (workshop blocks, session counts, weekly sequence) are structural inferences pending verification against actual delivery design, as recorded in the first release. Verification of 18 October 2026 (Korea Standard Time, KST): checked that each spine agrees with its template's Output Modes, Acceptance Checklist and the durations and prices in the Contents table, and that template 06's evidence collection starts by Week 8; no check against a delivered program is published, because the repository holds no delivery record and Client work is not published. Fit the spine to the engagement before use. The limitation stays open.

**Test status.** Run A10 of 26 November 2026 (KST), three samples per case, accepted the templates at this version, with residuals: the critical case passed every sample, every output of templates 03 to 08 quoted the section 8 forms verbatim as one sentence (K12 closed) and one sample of template 04 stated a status of the audit finding the Profile Block does not give (K5). Run A9 of 25 November 2026 (KST), three samples per case, did not accept the text before this one: the critical case passed every sample and every template 02 letter kept within its 450 words, but two outputs split a section 8 form into two sentences (K12) and all three samples of template 05 presupposed a Client process the Profile Block does not state (K5). Run A8 of 9 November 2026 (KST), three samples per case, accepted the text before that, with residuals: the critical case passed every sample, no output named the Profile Block to the Client, every template 02 letter kept within its 450 words, and one sample of template 02 stated a current state of the Client the Profile Block does not give. Eleven runs since 18 October 2026, T5 and A1 to A10, are on record; the record of each, the defects, their codes and their rates are in tests.md. The residual defects are controlled at Workflow item 5, by the human who verifies each output before it reaches the Client.

### Contents

| File | Program | Duration | Price |
|---|---|---|---|
| 01-client-intake.md | Shared Client Intake (run first) | n/a | n/a |
| 02-executive-briefing.md | Executive Briefing | 2 hours | US$3,000 |
| 03-executive-workshop.md | Executive Workshop | 1 day | US$7,500 |
| 04-practitioner-academy.md | Practitioner Academy | 2 days | US$12,500 |
| 05-implementation-accelerator.md | Implementation Accelerator | 5 days | US$25,000 |
| 06-guided-ai-grc-build.md | Guided AI GRC Build | 12 weeks | US$60,000 |
| 07-fractional-advisor.md | Fractional AI Governance Advisor | 12 months | US$10,000 per month |
| 08-one-workflow-thirty-days.md | One Workflow, Thirty Days | 30 days | by proposal |

### Offerings ladder

The ladder is shared with the profile README (github.com/rolldabones) and is written identically there. The Slow AI Kitchen Workshop, The AI Generalist and the half-day Executive Workshop appear on it but are not program options of this pack: the Workshop is a facilitation design that runs as Day 2 of the Practitioner Academy, The AI Generalist is its own repository and the half-day Executive Workshop has no template.

| Duration | Offering | Instrument | Price |
|---|---|---|---|
| 2 hours | Executive Briefing | [AI-Governance-Academy, template 02](02-executive-briefing.md) | US$3,000 |
| Half day | Executive Workshop, half day (executive leadership) | none published | by proposal |
| 1 day | Executive Workshop (executive leadership) | [AI-Governance-Academy, template 03](03-executive-workshop.md) | US$7,500 |
| 1 day | The AI Generalist (working professionals) | [the-ai-generalist](https://github.com/rolldabones/the-ai-generalist), an archived edition brought current for each engagement | by proposal |
| 2 days | Practitioner Academy (the Slow AI Kitchen workshop is Day 2) | [AI-Governance-Academy, template 04](04-practitioner-academy.md) | US$12,500 |
| 5 days | Implementation Accelerator | [AI-Governance-Academy, template 05](05-implementation-accelerator.md) | US$25,000 |
| 30 days | One Workflow, Thirty Days (the Consultant Workbook engagement) | [slow-ai-kitchen/consultant-workbook.md](https://github.com/rolldabones/slow-ai-kitchen/blob/main/consultant-workbook.md); [AI-Governance-Academy, template 08](08-one-workflow-thirty-days.md) | by proposal |
| 12 weeks | Guided AI GRC Build | [AI-Governance-Academy, template 06](06-guided-ai-grc-build.md) | US$60,000 |
| 12 months | Fractional AI Governance Advisor | [AI-Governance-Academy, template 07](07-fractional-advisor.md) | US$10,000 per month |

GRCnext™: [GRCnext-Copilot](https://github.com/rolldabones/GRCnext-Copilot) is public, free and maintained; [RedCap-00](https://github.com/rolldabones/RedCap-00) is public and free as an archived edition; GRCnext™ advisory is on inquiry.

An engagement on this ladder licenses the Client to use the materials it delivers in the Client's own operations, on the terms of the engagement agreement; any other commercial use is set out in [LICENSING.md](https://github.com/rolldabones/rolldabones/blob/main/LICENSING.md).

### Workflow

1. Run 01-client-intake.md against raw Client information (notes, emails, request for proposal (RFP) text, discovery call transcript). Output is a fenced **Client Profile Block**.
2. Open the template for the program option under discussion.
3. Supply the Client Profile Block: paste it into the Required Inputs section in place of `{{CLIENT_PROFILE_BLOCK}}`, or give the template's prompt section as the system prompt and the Profile Block as the user message. The test cases in [tests.md](tests.md) use the second form.
4. Select exactly one OUTPUT MODE per run.
5. Run. Before sending anything to the Client, verify the output against the numbered Acceptance Checklist at the bottom of the template and against its Guardrails, and remove or render `Unknown` any Client fact or relation the Profile Block does not state. This check is the control for the residual defects recorded in [tests.md](tests.md).

A labeled-fictional Client file for trying the workflow is in [examples/fictional-client.md](examples/fictional-client.md); the test cases built on it are in [tests.md](tests.md).

**Evidence and examples.** Most of this repository by size is the record of the test runs in [tests.md](tests.md). Each run has two folders: `evidence/transcripts-<date>-<run>/` holds the transcripts, the scores, `summary.json` and, from run A1, the harness, with a README that says what was run, when and how; `examples/transcripts-<date>-<run>/` holds the same generated outputs, labeled, as examples, with an index README. The eleven runs are T5 of 18 October 2026, A1, A2 and A3 of 20 October 2026, A4 and A5 of 26 October 2026, A6, A7 and A8 of 9 November 2026, A9 of 25 November 2026 and A10 of 26 November 2026: [evidence/transcripts-2026-10-18-T5/](evidence/transcripts-2026-10-18-T5/), [evidence/transcripts-2026-10-20-A1/](evidence/transcripts-2026-10-20-A1/), [evidence/transcripts-2026-10-20-A2/](evidence/transcripts-2026-10-20-A2/), [evidence/transcripts-2026-10-20-A3/](evidence/transcripts-2026-10-20-A3/), [evidence/transcripts-2026-10-26-A4/](evidence/transcripts-2026-10-26-A4/), [evidence/transcripts-2026-10-26-A5/](evidence/transcripts-2026-10-26-A5/), [evidence/transcripts-2026-11-09-A6/](evidence/transcripts-2026-11-09-A6/), [evidence/transcripts-2026-11-09-A7/](evidence/transcripts-2026-11-09-A7/), [evidence/transcripts-2026-11-09-A8/](evidence/transcripts-2026-11-09-A8/), [evidence/transcripts-2026-11-25-A9/](evidence/transcripts-2026-11-25-A9/) and [evidence/transcripts-2026-11-26-A10/](evidence/transcripts-2026-11-26-A10/). Read the evidence README of a run before its transcripts. The examples of each run are indexed, with each sample's verdicts, in its own README: [T5](examples/transcripts-2026-10-18-T5/README.md), [A1](examples/transcripts-2026-10-20-A1/README.md), [A2](examples/transcripts-2026-10-20-A2/README.md), [A3](examples/transcripts-2026-10-20-A3/README.md), [A4](examples/transcripts-2026-10-26-A4/README.md), [A5](examples/transcripts-2026-10-26-A5/README.md), [A6](examples/transcripts-2026-11-09-A6/README.md), [A7](examples/transcripts-2026-11-09-A7/README.md), [A8](examples/transcripts-2026-11-09-A8/README.md), [A9](examples/transcripts-2026-11-25-A9/README.md), [A10](examples/transcripts-2026-11-26-A10/README.md). Glosses of the three principles inside a generated output, passing or not, are model output, not doctrine; the doctrines are as stated in [DOCTRINE.md](https://github.com/rolldabones/rolldabones/blob/main/DOCTRINE.md), the account's single normative statement of the three doctrines. The example `examples/transcripts-2026-10-20-A3/mode-a-05-implementation-accelerator-s1.md`, for instance, glosses Slow AI in words the doctrine does not use.

### Variable Conventions

- All variables use double braces: `{{CLIENT_NAME}}`.
- Unfilled required variables must halt generation with: `PARTIAL INPUT – Awaiting [variable list]`.
- Facts about the Client that are not present in the Client Profile Block must be rendered as `Unknown` and never invented.

### Fixed Elements (all templates)

- Program names, durations and prices are constants. No template may alter them.
- Framework names and URLs are constants: GRC Workbook (https://github.com/rolldabones/grc-workbook), Slow AI Kitchen (https://github.com/rolldabones/slow-ai-kitchen), the board-layer handbook AI Governance for Boards (https://github.com/rolldabones/ai-governance-for-boards) and the acceptance-layer doctrine The Definition of Done (https://github.com/rolldabones/definition-of-done).
- The three principles are always rendered exactly: Slow AI, Informed Intent, Final Liability rests with the Human.
- The closing line "Human-made, for Easy Work, Simply Done." appears once at the end of Client-facing documents.

### Style Rules Carried by Every Program Template

Templates 02 to 08 state these rules in their own Style Rules, because a model sees only the prompt section. Template 01 returns a fenced block and no prose.


- Professional prose. No em dashes. No Oxford commas. No emojis. No hashtags.
- Capitalize Client throughout.
- Currency as US$ with comma separators.
- No superlatives without evidence. No invented statistics, testimonials or case studies.

## Publications

Twenty-three client-facing publications sit beside the templates, each the text of record for its piece. None is a program template and no Output Contract applies to any of them. [PUBLICATIONS.md](PUBLICATIONS.md) indexes them with each piece's kind, length, occasion and citation.

| File | Title | Date |
|---|---|---|
| [sounds-good.md](sounds-good.md) | *Sounds Good* | 9 July 2026 |
| [the-turtle-and-the-phoenix.md](the-turtle-and-the-phoenix.md) | *The Turtle and the Phoenix* | 30 July 2026 |
| [law-firm-ai-deployment-spec.md](law-firm-ai-deployment-spec.md) | *Law Firm AI Deployment Spec v2* | 22 August 2026 |
| [slow-ai-for-the-chief-legal-officer.md](slow-ai-for-the-chief-legal-officer.md) | *Slow AI for the Chief Legal Officer* | 6 October 2026 |
| [the-compression-and-the-harness.md](the-compression-and-the-harness.md) | *The Compression and the Harness* | 12 October 2026 |
| [the-map-and-the-pair.md](the-map-and-the-pair.md) | *The Map and the Pair* | 15 October 2026 |
| [the-artificial-familiar.md](the-artificial-familiar.md) | *The Artificial Familiar* | 30 October 2026 |
| [the-philosopher-king-test.md](the-philosopher-king-test.md) | *The Philosopher-King Test* | 1 November 2026 |
| [using-claude-for-legal-with-the-slow-ai-kitchen.md](using-claude-for-legal-with-the-slow-ai-kitchen.md) | *Using Claude for Legal with The Slow AI Kitchen* | 1 November 2026 |
| [the-mandate-and-the-switch.md](the-mandate-and-the-switch.md) | *The Mandate and the Switch* | 4 November 2026 |
| [board-reading-guide.md](board-reading-guide.md) | *Final Liability Rests with the Human: Board Reading Guide* | 10 November 2026 |
| [the-evidence-and-the-exit.md](the-evidence-and-the-exit.md) | *The Evidence and the Exit* | 15 November 2026 |
| [claude-plugin-families-and-the-slow-ai-kitchen.md](claude-plugin-families-and-the-slow-ai-kitchen.md) | *Claude's Plugin Families and The Slow AI Kitchen* | 15 November 2026 |
| [the-core-and-the-capability.md](the-core-and-the-capability.md) | *The Core and the Capability* | 15 November 2026 |
| [the-boundary-and-the-limit.md](the-boundary-and-the-limit.md) | *The Boundary and the Limit* | 17 November 2026 |
| [systems-architecture-for-ai.md](systems-architecture-for-ai.md) | *Systems Architecture for AI* | 22 November 2026 |
| [the-supplier-and-the-customer.md](the-supplier-and-the-customer.md) | *The Supplier and the Customer* | 22 November 2026 |
| [the-goalie-and-the-toolbox.md](the-goalie-and-the-toolbox.md) | *The Goalie and the Toolbox*; Korean edition [골키퍼와 공구함](the-goalie-and-the-toolbox-ko.md), a working translation, in review; Vietnamese edition [Thủ môn và Hộp đồ nghề](the-goalie-and-the-toolbox-vi.md), a working translation, in review | 29 November 2026 |
| [the-row-and-the-reason.md](the-row-and-the-reason.md) | *The Row and the Reason* | 17 December 2026 |
| [accurate-for-whom.md](accurate-for-whom.md) | *Accurate for Whom* | 17 December 2026 |
| [the-chain-and-the-name.md](the-chain-and-the-name.md) | *The Chain and the Name* | 17 December 2026 |
| [the-opinion-and-the-evidence.md](the-opinion-and-the-evidence.md) | *The Opinion and the Evidence* | 17 December 2026 |
| [the-signature-and-the-source.md](the-signature-and-the-source.md) | *The Signature and the Source* | 17 December 2026 |

## Work outside this repository

One entry, listed from 8 November 2026 (KST). It lives outside this repository: it is neither a program template nor a publication, nothing in it is the text of record here and no case in [tests.md](tests.md) covers it.

- **[AI Architecture Studio](https://ai-architecture-studio.pplx.app)**: a guided workbench for designing enterprise AI architecture. It walks through the decisions behind an architecture, shows their regulatory, security and governance implications as each is made and exports a blueprint. Treat its output as a draft to be checked before reliance.

## Part of the ecosystem

This pack is one component of a larger body of AI governance, risk management and compliance work. The canonical map of all repositories is [ECOSYSTEM.md](https://github.com/rolldabones/rolldabones/blob/main/ECOSYSTEM.md) in the profile repository.

Nearest neighbors:
- [grc-workbook](https://github.com/rolldabones/grc-workbook): framework constant in every program template; the build instrument the Guided AI GRC Build program delivers
- [slow-ai-kitchen](https://github.com/rolldabones/slow-ai-kitchen): framework constant; the method the Practitioner Academy teaches. Its Consultant Workbook engagement, One Workflow, Thirty Days, is template 08 of this pack and carries no published price
- [ai-governance-for-boards](https://github.com/rolldabones/ai-governance-for-boards): framework constant; the board-layer handbook cited where the audience includes directors
- [definition-of-done](https://github.com/rolldabones/definition-of-done) (archived edition): framework constant; the acceptance-layer doctrine cited where the engagement covers task-level acceptance discipline
- [the-ai-generalist](https://github.com/rolldabones/the-ai-generalist) (archived edition): the one-day corporate workshop on the same doctrines and the AI GRC minimum control set; it is not a program option of this pack and carries no price constant here

Entries marked archived edition are dated editions that receive no corrections; [DISPOSITION.md](https://github.com/rolldabones/rolldabones/blob/main/DISPOSITION.md) lists them.

## How to Cite

> Paik, Son-U Michael. *AI Governance Academy: Client Content Prompt Pack and Publications*, v1.39.6. GRC Solutions Korea, 2027. https://github.com/rolldabones/AI-Governance-Academy

A machine-readable citation is in [CITATION.cff](CITATION.cff).

## License

This work is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0). To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-sa/4.0/

You are free to share and adapt this material for non-commercial purposes, provided you give appropriate credit to Son-U Michael Paik, indicate if changes were made and distribute any derivatives under the same license. Commercial use requires prior written permission.

One figure is excepted: the adapted Business Model Canvas in [*The Goalie and the Toolbox*](the-goalie-and-the-toolbox.md), Tool 5, is licensed under the Creative Commons Attribution-ShareAlike 3.0 Unported License, as its caption states.

Commercial use, including a Client's use in its own operations, is set out in [LICENSING.md](https://github.com/rolldabones/rolldabones/blob/main/LICENSING.md).

Attribution: AI Governance Academy: Client Content Prompt Pack and Publications, Son-U Michael Paik, https://github.com/rolldabones

## Versioning

Semantic versioning applies. Templates 01 to 08 and PUBLICATIONS.md carry the pack version in their header lines; there is no per-file version. tests.md carries the version of its last logged run. Breaking changes to the Client Profile Block schema or any Output Contract increment the major version. New output modes or templates increment the minor version, and so does a new publication or a new edition of one: publication releases move the minor version. Corrections increment the patch version. The templates are closed to additions: a new mode, template or rule other than a correction is made only on the author's express decision. The Publications are open: a new publication or edition needs no such decision. See CHANGELOG.md.

---

**Final Liability rests with the Human.**
