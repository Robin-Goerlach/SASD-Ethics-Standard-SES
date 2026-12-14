# Working paper 05 — Human dignity and the protection of life

[Deutsch](human-dignity-and-life.de.md) | [Working paper 04](ethical-boundaries.md) | [Research agenda](../research/research-agenda.md)

Status: discussion proposal, 2026-12-14. SES-D01, D02, D07 and D16; related Q03–Q05 and Q08. No adopted principle or project approval.

## 1. A proposed foundation

Human dignity concerns how people are treated, not their economic usefulness, technical ability, social position, health, age or agreement with SASD. Respect for life concerns protection against avoidable threats to life and bodily integrity. These concepts overlap but are not interchangeable: a non-physical humiliation can violate dignity; an accidental physical injury does not automatically demonstrate deliberate disrespect.

A possible foundation is equal basic moral standing for every human being. This is a proposed commitment, not an assertion that all moral theories derive it identically. Equal standing is compatible with different needs and protective measures; it is incompatible with assigning lesser human worth simply because a person needs support or cannot exercise full autonomy.

## 2. Research basis and source limits

| Source | Relevant contribution to SES research | Limit |
| --- | --- | --- |
| REF-09, [Universal Declaration of Human Rights](https://www.un.org/en/about-us/universal-declaration-of-human-rights), 1948 | Preamble, Arts. 1–3, 5 and 7: equal dignity, freedom, life, security and protection against degrading treatment. | International declaration; direct page opening failed this session, indexed official text consulted. Not itself an engineering checklist. |
| REF-14, German Basic Law, [Art. 1](https://www.gesetze-im-internet.de/gg/art_1.html), [Art. 2](https://www.gesetze-im-internet.de/gg/art_2.html) | Dignity, life and physical integrity as constitutional reference points. | Art. 1 directly addresses state authority; do not infer identical direct constitutional duties for a private developer. Art. 1 full text and Art. 2 indexed text checked; no legal opinion. |
| REF-15, [UNESCO Universal Declaration on Bioethics and Human Rights](https://www.unesco.org/en/legal-affairs/universal-declaration-bioethics-and-human-rights), 2005, Arts. 3–8, 10–12, 18–20 | Personal welfare, consent, vulnerability, equality, responsible deliberation and risk management. | Official HTML reviewed; applies to medicine, life sciences and associated technologies. Transfer to other software must be justified separately. |
| REF-16, [Stanford Encyclopedia of Philosophy: Dignity](https://plato.stanford.edu/archives/spr2023/entries/dignity/), Spring 2023, introduction and §§1, 1.2.2 | Distinguishes universal standing from rank and surveys disputed historical and philosophical foundations. | Secondary source, primarily Western philosophical traditions; not an exhaustive consensus or primary-text study. |

One starting point for public justification is equal human standing irrespective of usefulness. Philosophical accounts of rights, respect and relational duties, as well as religious or other worldview-based accounts, may offer different reasons. Explore them without assuming everyone shares a single metaphysical foundation. In particular, do not make demonstrated rational autonomy a precondition for respect. The familiar Kantian interpretation of treating people as ends rather than merely as means is relevant, but its historical and philosophical interpretation is debated (REF-16). Primary-text study remains open.

## 3. Distinguish intrinsic worth, risk and operational decisions

- **Human worth:** not a variable to optimize or a score to assign to individuals.
- **Protection of life:** identify credible pathways to physical harm, reduce avoidable risks and do not conceal residual uncertainty.
- **Allocation decisions:** prioritizing an urgent protective action or scarce service is not necessarily a judgment about whose life is worth more. Criteria, authority, fairness and scope require justification.
- **Autonomy:** protective intent does not automatically justify overriding an individual's choices. Consent does not automatically authorize every risk or remove third-party concerns.

Safety engineering can use probabilities and impact estimates; this is distinct from pricing the intrinsic worth of a person. A requirement of zero risk would be impracticable and can obscure the harms of refusing useful protective technology. Serious risk calls for domain competence, evidence proportionate to consequences, and limits of use; where this cannot be established, consider reducing scope, seeking qualified review or declining deployment.

## 4. Candidate propositions

| ID | Proposal | Challenge |
| --- | --- | --- |
| SES-P22 | Equal basic human dignity should not depend on performance, wealth, health, belief or ability. | How do we accommodate differing needs without stigmatization? |
| SES-P23 | People should not be reduced to resources, data points or instruments of another party's goals. | When is legitimate measurement compatible with respect and informed participation? |
| SES-P24 | Avoidable threats to life and bodily integrity deserve special scrutiny, independent of commercial benefit. | How do we distinguish reasonable residual risk from unacceptable risk? |
| SES-P25 | Reduced capacity or practical freedom to choose increases the need for appropriate protection without negating the person's agency. | How can protective measures avoid paternalism? |
| SES-P26 | Consequential decisions should distinguish operational prioritization from judgments of a person's intrinsic worth. | How can scarce capacity be allocated fairly without assigning human worth scores? |
| SES-P27 | A credible severe safety limitation should affect intended use, disclosures and release decisions, including the option not to deploy. | Could refusal or delay leave a greater existing danger unaddressed? |

All are candidates; no absolute hierarchy between rights or adopted interpretation of SES-B01/B02/B06 is implied.

## 5. Design implications to test, not yet requirements

| Concern | Candidate evidence or design response |
| --- | --- |
| Humiliation or stigmatization | Neutral interface language, review of labels and access to correction; no inference of personal worth from a score. |
| Loss of agency | Understandable choices, accessible explanations, meaningful human review where decisions matter. |
| Physical harm | Intended-use boundaries, documented hazard analysis, validated protective measures, rollback where feasible and appropriate expertise. |
| Misleading health information | Distinguish recording and education from diagnosis or treatment; communicate limits and require appropriate domain review before safety-critical use. |
| Exclusion | Accessibility checks and reasonable accommodation; investigate why a feature is unavailable to some people. |

A technically attractive control is not automatically sufficient or necessary. Evidence should match the actual risk and affected population. Do not promise safety, medical effectiveness or conformance without appropriate substantiation.

## 6. Fictional stress tests

| ID | Scenario | Question |
| --- | --- | --- |
| SES-H1 | An education tool ranks pupils and shows the ranking publicly. | Does feedback require public comparison, or can it be private, contextual and correctable? |
| SES-H2 | A health notebook turns unverified observations into reassuring treatment advice. | What intended-use boundary, validation or refusal is appropriate? |
| SES-H3 | An accessibility feature requires additional development effort. | Which practical alternatives preserve equal participation without assuming all users have identical needs? |
| SES-H4 | An automated repair can restore a vital service but might interrupt a safety-relevant dependency. | How do we account for risks of action and omission without equating service uptime with human worth? |
| SES-H5 | A prospective customer asks for a capability intended to humiliate or coerce people. | Where is SASD's contribution material, and can redesign remove the harmful purpose? |

Record opposing arguments, credible evidence, affected perspectives and unresolved uncertainty. No example is a conclusion about an actual SASD project.

## 7. Decisions before adoption

Discuss whether equal dignity and protection of life should be foundational commitments; distinguish ethical respect from a requirement to accept every request or belief; define when deliberate degrading treatment or purposeful severe harm constitutes a precise prohibition; identify residual-risk criteria and conflicts between protection and autonomy. Do not settle contested bioethical questions by implication or extend the scope of specialized sources without argument.

Next working paper: SES-Q05, personal conscience and institutional responsibility. An explicit human EDR is needed for adoption of any candidate.

## Follow-up

[Working paper 06](conscience-and-accountability.md) explores personal conscience, organizational accountability and dissent, including SES-P28–P33.
