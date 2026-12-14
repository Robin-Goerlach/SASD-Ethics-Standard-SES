# SASD Ethics Standard (SES)

**Ethical Foundations, Responsibilities and Boundaries for SASD**

[Deutsch](README.de.md) | [License](LICENSE)

> Not everything that is technically feasible, economically attractive and legally permitted is necessarily ethically justifiable.

**Project status:** Research and standard development (pre-draft). No normative version of the SES has yet been adopted.

## 1. Purpose

The SASD Ethics Standard (SES) is an initiative to establish a documented, coherent and eventually binding ethical framework for SASD research, software engineering, technology deployment and organizational decisions.

Its purpose is to define the responsibilities SASD is willing to assume, the principles by which it evaluates its own activities and the boundaries it is prepared to respect, even when doing so requires additional effort, restricts a technically attractive solution or means abandoning a project altogether.

The SES is primarily a commitment to examine our own conduct. It is not an attempt to judge other developers, organizations or individuals, nor a claim that SASD is inherently more ethical than others.

## 2. Why an ethics standard?

Technical development involves choices that can affect people, organizations, society and the environment. Software can protect privacy or undermine it, increase autonomy or create dependence, improve security or facilitate abuse. Decisions about architecture, data collection, automation, hardware requirements and business models can have consequences beyond the original technical objective.

Technical feasibility, legal compliance and economic viability are necessary considerations, but they do not settle every ethical question. A lawful feature may still be manipulative, an efficient system may create unacceptable risks, and a useful technology may have serious foreseeable misuse potential.

Ethical questions are also easy to overlook when development is driven by deadlines, enthusiasm for a technical idea or the desire to solve an immediate problem. Relying on memory, intuition or occasional discussions alone makes consistent consideration difficult.

The SES is intended to institutionalize ethical reflection: to make it an explicit, repeatable and documented part of how SASD works, without replacing individual conscience or responsible human judgment.

## 3. What we want to achieve

- Consider ethical implications before substantial design and implementation decisions are made.
- Identify affected people, foreseeable harm, competing interests and relevant uncertainty.
- Establish meaningful minimum requirements and clearly justified ethical boundaries.
- Develop a reusable body of knowledge rather than rediscovering the same questions in every project.
- Make decisions traceable and open to constructive criticism.
- Provide a basis for proportionate project assessments, including ecological implications.
- Reconsider decisions when new evidence, changed circumstances or previously overlooked risks arise.
- Make it possible to modify, restrict, suspend or discontinue a project when its ethical implications cannot be adequately addressed.

The objective is not to eliminate every risk or guarantee ethical perfection. It is to recognize responsibility, make reasoned decisions and act on them.

## 4. Proposed scope

The intended scope extends beyond writing source code. Subject to refinement during standard development, it includes research and experimentation, requirements engineering, software and hardware design, infrastructure, deployment, operation, maintenance, security research, artificial intelligence, data processing, documentation, licensing, commercialization and project retirement.

The SES is intended to apply across SASD projects, including internal tools and prototypes. The depth of assessment should be proportionate to the nature, scale and potential consequences of the activity. A small local utility should not require the same investigation as a system handling sensitive personal information or making consequential automated decisions.

Where SASD cannot control how third parties use a technology, the proposed framework should distinguish direct responsibility, reasonable influence and foreseeable misuse from consequences that cannot reasonably be predicted or prevented.

## 5. Ethical foundations and boundaries

Before adopting specific requirements, we need to examine the foundations on which those requirements depend.

What is responsibility, and to whom do we owe it? How should intentions, means and consequences be weighed? What role do human dignity, autonomy, conscience, justice and the protection of life play? How should we respond when obligations conflict or the consequences of an action are uncertain? Where does our responsibility end after publication or deployment?

The development of these foundations is an essential part of this repository, not a preliminary formality.

Three categories of ethical provisions are proposed:

| Category | Intended meaning |
| --- | --- |
| Minimum requirements | Obligations that applicable SASD activities are expected to satisfy. |
| Areas of ethical deliberation | Situations requiring reasoned consideration of competing legitimate interests and context. |
| Ethical red lines | Clearly defined objectives or conduct that SASD would reject regardless of technical or economic benefit. |

The precise content of these categories remains to be developed and explicitly adopted. A favorable overall assessment should not be used to cancel an applicable red line.

## 6. Proposed research domains

The following agenda identifies topics for investigation. It is not yet a catalogue of binding requirements.

| ID | Domain | Guiding question |
| --- | --- | --- |
| SES-D01 | Human dignity | Does our work respect people as individuals? |
| SES-D02 | Protection of human life | What risks to human life and physical integrity are unacceptable? |
| SES-D03 | Prevention of harm | What direct and indirect harm can reasonably be anticipated? |
| SES-D04 | Autonomy and self-determination | Do people retain meaningful freedom of choice? |
| SES-D05 | Privacy | What personal information may legitimately be collected and processed? |
| SES-D06 | Honesty and transparency | Are our claims, disclosures and representations truthful? |
| SES-D07 | Justice and fairness | Are people unfairly disadvantaged or excluded? |
| SES-D08 | Security | Are users and affected third parties adequately protected? |
| SES-D09 | Misuse and dual use | What foreseeable misuse should influence design or publication? |
| SES-D10 | Environmental responsibility | Are energy, hardware and other resource requirements justified? |
| SES-D11 | Economic responsibility | Are our business practices and incentives fair? |
| SES-D12 | Intellectual property | Do we respect the rights and contributions of others? |
| SES-D13 | Scientific integrity | Are evidence, sources, limitations and uncertainty represented accurately? |
| SES-D14 | Artificial intelligence | What decisions may be delegated to machines, and under what safeguards? |
| SES-D15 | Societal responsibility | What broader effects may our work have on society? |
| SES-D16 | Vulnerability and protection | How do we protect children and other particularly vulnerable people? |
| SES-D17 | Long-term responsibility | What responsibilities remain during maintenance, retirement and after publication? |
| SES-D18 | Accessibility | Can avoidable barriers to participation and use be reduced? |
| SES-D19 | Responsible collaboration | Which partnerships, assignments and customer relationships are acceptable? |
| SES-D20 | Personal accountability | Who makes decisions, assumes responsibility and responds to concerns? |

These domains are neither mutually exclusive nor exhaustive. Their identifiers are provisional.

## 7. Relationship to existing standards and research

SASD does not need to start from scratch. Existing professional codes, ethical theories, scientific research and technical guidance offer valuable perspectives and experience.

Candidate references for comparative study include:

- The ethical guidelines of the German Informatics Society (Gesellschaft für Informatik, GI).
- The ACM Code of Ethics and Professional Conduct.
- The joint IEEE-CS/ACM Software Engineering Code of Ethics and Professional Practice.
- ISO 26000, Guidance on social responsibility.
- The UNESCO Recommendation on the Ethics of Artificial Intelligence.
- The OECD work on responsible AI and due diligence.
- W3C Ethical Web Principles and Web Sustainability Guidelines.

These references are starting points, not automatically incorporated requirements or claims of compliance. Their scope, version, assumptions, strengths and limitations should be examined and documented before their principles are adopted or adapted. The SES should also engage with different philosophical perspectives and well-founded counterarguments, including positions SASD may ultimately reject.

## 8. From principles to practice

The standard and the instruments used to apply it should remain conceptually separate.

| Component | Purpose |
| --- | --- |
| SASD Ethics Standard (SES) | Defines the ethical commitments, requirements and boundaries. |
| Ethics assessment process | Defines how projects are evaluated and how concerns are escalated. |
| Checklists | Help identify relevant questions consistently. |
| Prompt library | Supports structured, AI-assisted critical reflection. |
| Ethical Decision Records (EDRs) | Document decisions, alternatives, reasons and unresolved concerns. |
| Case studies | Test principles against realistic conflicts and counterexamples. |
| Reference library | Preserves sources, research and comparative analysis. |

These are proposed components of the wider SASD Ethics initiative, not completed tools or separate established repositories.

An assessment should begin early enough to influence the decision to pursue a project. It should be revisited when its purpose, target audience, architecture, data use, distribution or risk profile changes materially.

Possible outcomes include proceeding, proceeding subject to specific safeguards, revising the project, deferring it pending further investigation, or deciding not to pursue it. An ethical assessment is not merely a checkbox before release.

AI can assist by identifying overlooked considerations, researching sources and generating counterarguments. It cannot adopt the standard, give final ethical approval or take responsibility on behalf of SASD.

## 9. Illustrative questions from SASD projects

The following examples are starting points for future case studies, not completed assessments or findings of misconduct.

| Area | Example questions |
| --- | --- |
| Security and administration | When does legitimate technical monitoring become disproportionate surveillance? |
| Controlled remediation | Which automated interventions require human authorization, reliable limits or recovery mechanisms? |
| Health-related software | How can sensitive data, uncertainty and the risk of misleading guidance be addressed? |
| Education management | What safeguards are appropriate for student data and children? |
| Research notebooks | How can source quality, interpretive assumptions and uncertainty be made visible? |
| Document sanitization | How can privacy-preserving features be designed with foreseeable misuse in mind? |
| Infrastructure and software efficiency | When do redundancy, cloud services or increased hardware requirements justify their environmental costs? |

Such cases should also test whether proposed rules are practical, proportionate and sufficiently precise. We should consider the harm of inaction as well as the risks of action, and avoid treating technology as inherently acceptable or unacceptable without examining its purpose and context.

## 10. Requirements for the standard itself

The SES should be understandable, internally coherent, technologically neutral, practical, transparent, open to revision and sufficiently precise to support meaningful assessment. Its application should be proportionate and should not be subordinate to convenience or commercial interests.

Proposed requirements should be distinguishable from explanatory material. A future normative text may use MUST, MUST NOT, SHOULD, SHOULD NOT and MAY with explicitly defined meanings, stable identifiers and documented applicability.

Public availability alone does not establish credibility. Credibility depends on whether SASD applies the standard in practice, acknowledges limitations, documents difficult decisions and responds to evidence of shortcomings.

## 11. Development roadmap

The following milestones are proposed, without fixed deadlines:

| Milestone | Work package |
| --- | --- |
| M0 | Establish the repository and documentation conventions. |
| M1 | Define requirements for the ethics standard itself. |
| M2 | Research and compare existing ethical frameworks. |
| M3 | Investigate philosophical and ethical foundations. |
| M4 | Clarify the meaning and extent of responsibility. |
| M5 | Define the scope and applicability of the SES. |
| M6 | Investigate individual ethical domains. |
| M7 | Formulate minimum requirements and ethical boundaries. |
| M8 | Examine conflicts, uncertainty and difficult case studies. |
| M9 | Formulate candidate normative requirements. |
| M10 | Prepare SES 0.1.0 Draft. |
| M11 | Test the draft against existing and planned SASD projects. |
| M12 | Revise the draft and seek critical review, including external perspectives where feasible. |
| M13 | Explicitly adopt and publish SES 1.0.0 once it is ready. |

The first proposed working documents will cover the standard development process, requirements for the standard itself and the research agenda. The roadmap may change as the work progresses.

## 12. Documentation, governance and participation

GitHub is used to preserve the development history, enable traceable revisions and record open questions. English is the proposed primary documentation language; German translations are maintained alongside the English files using the suffix .de.md.

Research notes, working papers, proposed principles and case studies must be distinguishable from adopted requirements. A proposal does not become normative merely because it is committed to this repository. Adoption, applicability and subsequent changes should be explicitly documented.

An Ethical Decision Record should capture the context, affected parties, alternatives, supporting and opposing arguments, references, decision, rationale, consequences, remaining concerns and conditions for reassessment.

Constructive criticism is welcome. GitHub Issues and pull requests can be used to identify gaps, offer sources, challenge assumptions and propose revisions. Disagreement should be addressed through reasoned discussion rather than personal judgment. Sensitive personal information, confidential project details and exploitable security information should not be published in ethical case records.

## 13. Status and limitations

This README describes the motivation, intended direction and proposed development approach. It is not the adopted SES and should not be treated as a normative policy, legal opinion, certification scheme or guarantee of ethical acceptability.

No claim of independent certification, external endorsement or completed project compliance is made. Any future claim of conformance should identify the applicable SES version, assessment scope, evidence and known limitations.

The standard is meant to support human judgment, not replace it. The responsibility for decisions remains with the responsible people.

## 14. License

See [LICENSE](LICENSE) for the repository's existing license. The license of third-party references and materials remains subject to their respective terms.

---

**The purpose of the SES is not to declare ourselves ethical, but to establish a framework by which we are willing to examine, question and measure our own conduct.**

## Working documents (pre-draft)

- [Development procedure](governance/standard-development.md)
- [Requirements for SES itself](governance/standard-requirements.md)
- [Research agenda](research/research-agenda.md)
- [Initial reference register](research/reference-register.md)
- [Working paper 01: Responsibility and boundaries](foundations/responsibility-and-boundaries.md)
- [Working paper 02: The duty to know](foundations/knowledge-and-responsibility.md)
- [Working paper 03: To whom do we owe responsibility?](foundations/affected-parties.md)
- [Working paper 04: Ethical boundaries and conflicting duties](foundations/ethical-boundaries.md)
- [Working paper 05: Human dignity and the protection of life](foundations/human-dignity-and-life.md)
- [Working paper 06: Personal conscience and institutional responsibility](foundations/conscience-and-accountability.md)
- [Working paper 07: Intention, means and consequences](foundations/intention-means-consequences.md)
- [Working paper 08: Self-determination, freedom and manipulation](foundations/autonomy-and-manipulation.md)
- [Working paper 09: Ethical uncertainty, precaution and responsible action](foundations/ethical-uncertainty.md)
- [Comparative review: ACM and IEEE/ACM professional codes](research/comparative-analysis/professional-codes.md)
- [Comparative review: GI Ethical Guidelines](research/comparative-analysis/gi-2018.md)
- [Ethical Decision Record template](templates/ethical-decision-record.md)

All are proposals or research; no adoption is implied. Merging working documents into main consolidates the research baseline; it does not adopt SES or authorize a project.
