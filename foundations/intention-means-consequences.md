# Working paper 07 — Intention, means and consequences

[Deutsch](intention-means-consequences.de.md) | [Working paper 06](conscience-and-accountability.md) | [Research agenda](../research/research-agenda.md)

Status: discussion proposal, 2026-12-14. SES-Q01, Q03, Q04, Q06 and Q08; D03, D06, D08, D09, D10, D14. No adopted principles or project approvals.

## 1. Three perspectives, not three excuses

SASD needs to distinguish why it acts, what it actually does, and what results from its actions or omissions. An appealing goal cannot automatically justify the means; a regrettable outcome does not automatically prove prior moral culpability; a favorable outcome does not automatically vindicate the decision that produced it. Evaluate the original decision using information reasonably available at that time, and evaluate present duties using current evidence (WP01–02).

| Dimension | Question | Example of evidence |
| --- | --- | --- |
| Motive and purpose | Why do we act, and what end do we seek? | Project charter, declared and actual incentives |
| Means | What actions, mechanisms and dependencies produce the intended result? | Requirements, architecture, access controls, business model |
| Foreseeable effects | Who may benefit or suffer, directly or indirectly? | Impact analysis, credible warnings, tests |
| Actual effects | What happened, including unexpected outcomes? | Incident reports, user feedback, measurements |
| Omission and alternatives | What if we choose a different means, delay or abstain? | Comparative options, baseline and uncertainty |

Do not infer intent solely from an unfortunate result. Conversely, stated benevolent intent is not sufficient evidence when the design or incentives point elsewhere.

## 2. Research basis and limitations

- REF-19: [SEP, Doctrine of Double Effect](https://plato.stanford.edu/entries/double-effect/), §§1, 3–4. The distinction between harm used instrumentally and harmful side effects is debated; unintended harm alone is not justified by this doctrine. Necessity, proportionality and harm reduction remain relevant. Critics question whether intention can do the proposed justificatory work and whether side effects can be distinguished consistently.
- REF-20: [SEP, Consequentialism](https://plato.stanford.edu/entries/consequentialism/), especially §5 on actual versus expected consequences. Different versions disagree over the appropriate consequence criterion. This does not resolve SES's proposed non-negotiable boundaries.
- REF-21: Thomas Aquinas, [Summa Theologiae, II–II, q.64, a.7](https://www.newadvent.org/summa/3064.htm#article7), historical primary work in English translation. In a specific discussion of self-defense, Aquinas distinguishes intended effects from effects outside intention and argues that a good intention does not suffice if the act is disproportionate. The medieval theological and legal context is not our software policy; later formulations of double effect must not simply be attributed to Aquinas.

All three HTML texts were accessible on 2026-12-14. No original Latin edition was compared. REF-19 and REF-20 are secondary sources. The inclusion of a theological source is scholarly engagement, not endorsement of its doctrine or a position on self-defense, warfare or medical ethics. See [reference register](../research/reference-register.md).

## 3. Distinguish purpose, means and adverse effects

| Category | Description | Fictional software example |
| --- | --- | --- |
| Intended end | The result sought for its own sake in this decision | Restore a failed service |
| Instrumental means | Chosen mechanism by which the end is achieved | Restart a service within an authorized change |
| Harm as a means | The adverse effect is itself used to secure the goal | Deliberately misleading users so they subscribe |
| Foreseen side effect | An adverse effect predicted but not used to obtain the goal | Brief interruption of unrelated work during maintenance |
| Foreseeable but overlooked effect | A material risk that reasonable inquiry might reveal | Loss of unsaved work not considered before restart |
| Not reasonably foreseeable effect | A consequence not reasonably discoverable at the time | A previously unknown defect despite appropriate checks |

The classification is provisional and depends on evidence. Intention cannot be determined merely by labeling a feature benevolent. A useful counterfactual question: if the alleged side effect disappeared while the useful mechanism remained, would the goal still be reached and would the design owner welcome its removal? This helps investigate whether harm is part of the mechanism, but is not a sufficient or conclusive test of intention.

Distinguish a chosen technical operation that burdens someone from a deliberate violation of a right; not every cost or adverse effect is intrinsically impermissible. Consent, authorization, existing duties and the distribution of risks matter. A credible severe risk calls for deeper inquiry even if the outcome is unintended.

## 4. A proposed non-numeric deliberation model

1. Specify the actual objective, the people affected and the chosen causal mechanism.
2. Identify applicable duties and boundaries first. A benefit cannot cancel an applicable red line.
3. Compare realistic alternatives, including inaction, reduced scope and postponement.
4. Assess reasonably foreseeable effects, seriousness, reversibility, distribution, uncertainty and who can control them.
5. Explain why the chosen means and residual risks are justified, which harms are avoided or mitigated, and how the decision could be revisited.
6. Compare actual outcomes to prior expectations and examine whether corrective action or a new decision is needed.

This is an analytical proposal, not the separate SASD Ethics Assessment Process. It does not impose a numerical moral score, guarantee acceptance, or create exceptions to proposed boundaries. A rule needs independent justification before treating it as absolute.

## 5. Candidate propositions

| ID | Proposal | Challenge |
| --- | --- | --- |
| SES-P34 | Purpose, chosen means and reasonably foreseeable consequences should be examined distinctly and together. | When can intent be inferred reliably from design and incentives? |
| SES-P35 | A beneficial purpose does not by itself justify a harmful or prohibited means. | How distinguish proportionate burdens from inherently unacceptable conduct? |
| SES-P36 | Foreseen adverse side effects remain ethically relevant even if not desired. | What degree of mitigation is reasonably required? |
| SES-P37 | Where feasible, prefer a comparably effective alternative that reduces material harm without introducing other unacceptable effects. | Who bears costs of the alternative, and how do we compare uncertain evidence? |
| SES-P38 | Evaluate prior diligence separately from actual outcomes, while responding to credible new harm. | How prevent hindsight bias without ignoring lessons from failure? |
| SES-P39 | For dual-use technology, consider the actual intended context, SASD's contribution and realistic misuse pathways rather than judging by a product label alone. | When is refusal appropriate despite legitimate uses? |

No proposition is adopted. P35 supplements rather than replaces P18; P38 draws on P07–P10; P39 develops P02 and P11. Consolidation is needed before drafting requirements.

## 6. Fictional stress tests

| ID | Scenario | Question |
| --- | --- | --- |
| SES-I1 | A subscription service makes cancellation unnecessarily confusing to retain revenue. | Is confusion a side effect or an instrument of the business goal? Can the goal be achieved without it? |
| SES-I2 | Defensive monitoring improves reliability but collects unnecessary personal information. | Which data are actually required, and which alternatives preserve protection with less intrusion? |
| SES-I3 | A reversible automated repair is likely to help but may disrupt unrelated work. | Is the interruption justified, minimized, and understood by those affected? What happens if no action is taken? |
| SES-I4 | A more efficient system needs replacement hardware. | Does lower operating energy shift environmental harm into manufacture and disposal? Compare lifecycle evidence. |
| SES-I5 | AI accelerates documentation but introduces plausible false statements. | What evidence and human review are appropriate before publication? |
| SES-I6 | Two equally careful releases have different outcomes because of a previously unknown dependency defect. | How distinguish fault, learning and present remedial duties without judging solely by outcome? |

No verdict is predetermined. Record alternatives, affected parties, plausible causal paths, competing duties, evidence and uncertainties. Cases are illustrative, not findings about actual SASD projects.

## 7. Discussion gate

Do we accept purpose, means and consequences as separately necessary perspectives? Which harms cannot be deliberately used as a means under our candidate boundaries? How do we recognize a foreseeable but unintended side effect without using the category to excuse avoidable harm? What is the minimum credible comparison with alternatives? Record human decisions and dissent in EDRs; clarify how P34–P39 relate to earlier propositions. The next paper, WP08, will explore self-determination, freedom and manipulation.

## Follow-up

[Working paper 08](autonomy-and-manipulation.md) examines practical autonomy and manipulation (SES-P40–P45).
