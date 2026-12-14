# Working paper 09 — Ethical uncertainty, precaution and responsible action

[Deutsch](ethical-uncertainty.de.md) | [Working paper 08](autonomy-and-manipulation.md) | [Research agenda](../research/research-agenda.md)

Status: discussion proposal, 2026-12-14. SES-Q03, Q04, Q06 and Q08; D02, D03, D08, D09, D10, D13, D14 and D20. No adopted standard, risk threshold or project approval.

## 1. The problem

Ethical uncertainty is neither automatic permission nor an automatic prohibition. SASD should distinguish a credible warning from a merely imaginable harm, a missing fact from a disputed moral principle, and a reversible investigation from a deployment whose consequences cannot be recalled.

Perfect knowledge is unavailable. The responsibility to investigate (WP02) must be proportionate, but ignorance is not evidence of safety. Neither a favorable risk estimate nor lack of recorded incidents establishes that an applicable ethical boundary is respected. Conversely, an indefinite pause can preserve an existing danger or impose new burdens.

## 2. Research basis and source limits

| Source | Contribution | Limitation |
| --- | --- | --- |
| REF-27, [SEP: Moral Decision-Making Under Uncertainty](https://plato.stanford.edu/entries/moral-decision-uncertainty/), §§1–6 | Evidence-relative judgment, deep uncertainty, moral constraints, uncertainty about moral principles and small-probability extreme stakes | Philosophical survey, no consensus or universal decision formula |
| REF-28, European Commission, [Communication on the precautionary principle, COM(2000) 1 final](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52000DC0001), 2000-02-02 | Precaution in risk management under scientific uncertainty; proportionality, evidence, consistency, consequences of action and inaction, review | Public-policy context concerning health and environment; official indexed text and summary consulted, direct retrieval blocked by access verification; not a legal rule for all SASD projects |
| REF-29, NIST, [AI RMF 1.0, framing risk](https://airc.nist.gov/airmf-resources/airmf/1-sec-risk/), 2023 | Limits of measurement, context-dependent risk tolerance, prioritization and safe cessation | AI-specific voluntary framework; cited HTML excerpt, not full framework review; revision in progress at access date |

REF-27 and REF-29 HTML were directly consulted on 2026-12-14. See the [register](../research/reference-register.md). The following model is SASD research, not a verbatim adoption of any source. A source may be relevant without resolving moral questions or authorizing risk.

## 3. Types of uncertainty

| Type | Example | Suitable inquiry |
| --- | --- | --- |
| Factual | Is a backup complete? | Verify integrity and perform a restore test |
| Predictive | Will a new dependency fail under load? | Test representative scenarios, record limits |
| Causal | Does a feature actually cause harm? | Examine competing explanations and plausible mechanisms |
| Scope and exposure | Who will receive the data after deployment? | Trace data flow, access and downstream uses |
| Normative | Is a particular protective restriction justified? | Compare reasons, duties, boundaries and affected perspectives |
| Deep or model uncertainty | Effects of a novel system cannot be estimated reliably | Use scenarios, bounded exposure and robust alternatives rather than invented probabilities |

Several types may coexist. A missing measurement may require testing, while an unresolved conflict between rights requires deliberation; testing alone cannot settle it. Legal uncertainty is an additional separate question for qualified review.

Distinguish a known risk with a defensible estimate, a plausible risk with unknown probability, an unsupported conjecture, and consequences not reasonably discoverable at the time. Reconsider conjectures if evidence or a plausible causal pathway emerges. Do not equate absence of evidence with evidence of absence; strong negative evidence from appropriate tests can nevertheless reduce uncertainty. Avoid retrospective claims that every harm was predictable.

## 4. Precaution without paralysis

A precautionary response should address a credible pathway to serious harm, even when its probability cannot yet be reliably quantified. Consider severity, irreversibility, scale, duration, distribution, involuntary exposure, evidence quality and capacity to contain the harm. A catastrophic label without a plausible mechanism is not sufficient to block all action; a credible catastrophic pathway is not dismissed simply because frequency is unknown.

Use proportionality in three proposed senses: suitability (can the safeguard plausibly reduce the concern?), necessity (is a comparably effective, less burdensome option available?), and justified balance (are the remaining burdens proportionate within applicable boundaries?). Also compare harms of inaction. These are ethical research criteria, not a legal proportionality test.

No estimated risk or aggregate benefit cancels a red line. Precaution does not mean proof of zero harm. Do not shift the burden of demonstrating harm entirely to people exposed without choice. For material risk, the proponent should explain the basis for proceeding, including unresolved uncertainty and controls; stronger evidence is appropriate for more serious or irreversible exposure. The exact burden and thresholds remain to be decided.

## 5. Conditional action and its limits

| Situation | Candidate response | Evidence or condition |
| --- | --- | --- |
| Low impact, bounded and reversible | Proceed with proportionate checks | Intended scope and basic verification |
| Material uncertainty that can be resolved | Investigate or redesign | Explicit question, evidence needed and next review |
| Serious risk, but limited safe investigation feasible | Controlled experiment only | Isolation, synthetic or appropriately protected data, exposure limits and stop criteria |
| Serious plausible harm that cannot be contained | Defer, restrict or decline deployment | Qualified review and credible evidence of effective protection before reconsideration |
| Delay would prolong a credible serious harm | Consider a bounded protective intervention | Appropriate authority, minimum exposure, monitoring, recovery and documented comparison with inaction |
| Apparent conflict with an adopted prohibition | Do not treat experimentation or urgency as a waiver | Clarify applicability, seek alternatives and human review |

These are illustrative options, not an automatic decision matrix or the SASD Ethics Assessment Process. A lab environment does not necessarily eliminate privacy, publication, environmental or downstream risk. Rollback must be demonstrated where relied upon; restoring software does not erase disclosed data, physical injury or irreversible publication. A pilot is not authorization for broader release.

For provisional decisions, specify scope, accountable human, assumptions, safeguards, evidence sought, review date or trigger, stop conditions, and action if conditions fail. A review date is not a license to wait when new credible evidence arises. If no safe investigation is feasible, record the limitation rather than pretending certainty. No universal thresholds or mandatory time limits are proposed.

## 6. Candidate propositions

| ID | Proposal | Challenge |
| --- | --- | --- |
| SES-P46 | State material factual and normative uncertainties and their relevance to the decision. | How prevent trivial unknowns from producing excessive documentation? |
| SES-P47 | Do not interpret inability to estimate risk or lack of observed harm as proof of safety. | What quality of negative evidence is sufficient? |
| SES-P48 | Require proportionately stronger justification and safeguards for credible serious or irreversible risks. | How avoid treating all remote imagined harms as equally credible? |
| SES-P49 | Prefer bounded, reversible and informative alternatives where they reduce risk without shifting unacceptable harm to others. | Can reversibility actually be demonstrated? |
| SES-P50 | Compare the foreseeable harms of delay and omission with the harms of action, without creating an emergency exemption to applicable red lines. | Who can authorize urgent protective measures? |
| SES-P51 | Attach explicit limits, reassessment triggers and stop conditions to provisional decisions; respond to credible new evidence. | How can a small project maintain this discipline without bureaucracy? |

All are proposals. P46–P51 overlap and refine P04, P07–P10, P21, P24, P27, P32 and P36–P38. Consolidation is necessary; no change in adopted status is implied.

## 7. Fictional stress tests

| ID | Scenario | Question |
| --- | --- | --- |
| SES-T1 | An administrator has a credible warning that an automated repair may corrupt a dataset, but cannot estimate the probability. | What isolation and restore evidence would justify a test, and when must deployment wait? |
| SES-T2 | An AI feature performs well on test examples but is unvalidated for a new population. | What evidence and use limits are needed before consequential decisions? |
| SES-T3 | A security patch addresses an active fault but testing is incomplete. | What bounded intervention and recovery are justified compared with delay? |
| SES-T4 | Hardware replacement promises energy savings; manufacturing and disposal impacts are poorly known. | Which lifecycle assumptions matter, and can measurement or reuse reduce uncertainty? |
| SES-T5 | A proposed data-processing feature raises credible privacy objections despite a favorable numerical risk estimate. | Is the unresolved question a factual risk, a boundary or a competing duty? |
| SES-T6 | A minor local utility has an unsupported conjecture of distant severe harm. | What evidence would make this a material concern, and when is further inquiry disproportionate? |

Compare at least one counterargument and an alternative for each case. No verdict is predetermined; no case is a finding about an actual SASD project.

## 8. Discussion gate

Agree on what makes a concern credible, how the degree of justification should depend on stakes, and how to handle non-reversible effects and unresolved disagreements. Clarify decision authority for urgent situations and record human decisions and dissent in EDRs. Next: WP10, responsibility after publication and deployment.
