# Working paper 08 — Self-determination, freedom and manipulation

[Deutsch](autonomy-and-manipulation.de.md) | [Working paper 07](intention-means-consequences.md) | [Research agenda](../research/research-agenda.md)

Status: discussion proposal, 2026-12-14. SES-D04, D05, D06, D07, D11, D14, D18; Q03–Q05. Not an adopted requirement, legal opinion or project assessment.

## 1. Purpose

Software should support people in making and implementing their own decisions rather than covertly replacing those decisions with the provider's interests. An interface necessarily structures choices; autonomy does not require the absence of all influence. It requires examining whether people can understand relevant information, form their own judgment, act on meaningful options and reconsider decisions without unjustified pressure or obstruction.

Practical freedom depends on accessibility, knowledge, time, economic circumstances and power relationships. A nominal option is not necessarily a meaningful option. Conversely, an individual may freely choose convenient defaults, delegation or a service with legitimate contractual limitations. Protection of others, security and safety may justify transparent, proportionate restrictions. Consent is not sufficient to justify harm to third parties or override applicable boundaries.

## 2. Research basis and limits

| Source | Contribution | Limitation |
| --- | --- | --- |
| REF-22, [SEP: Personal Autonomy](https://plato.stanford.edu/entries/personal-autonomy/) | Contested accounts of self-government and external influence | Philosophical secondary source, not a usability specification |
| REF-23, [SEP: The Ethics of Manipulation](https://plato.stanford.edu/entries/ethics-manipulation/) | Distinguishes contested notions of manipulation, persuasion and coercion; examines harm, autonomy and respect | No universally accepted definition or automatic test |
| REF-24, [OECD: Dark commercial patterns](https://www.oecd.org/en/publications/dark-commercial-patterns_44f5e846-en.html), 2022-10-26 | Working definition, evidence and consumer-policy responses | Official abstract reviewed; full report not reviewed in this session |
| REF-06, [W3C Ethical Web Principles](https://www.w3.org/TR/ethical-web-principles/) | §§2.2, 2.4–2.5: user interests, accessibility, privacy and understanding risks | Web-platform scope; transfer to desktop or infrastructure requires argument |
| REF-25, [EU Regulation 2022/2065 (DSA)](https://eur-lex.europa.eu/eli/reg/2022/2065), Art. 25 and recital 67 | Legal reference for deceptive or autonomy-impairing interface design | Indexed official excerpts consulted; direct article retrieval failed; scope and exclusions must be assessed separately |
| REF-26, [EU Regulation 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679), Arts. 7 and 20 | Consent withdrawal and conditional personal-data portability | Indexed official text consulted; no general right to export every kind of project data or to override others' rights |

SEP and W3C HTML and the OECD publication landing page were directly accessible on 2026-12-14. The legal references inform ethical research, not a finding of compliance or a claim that the DSA applies to all SASD products. See [reference register](../research/reference-register.md).

## 3. Distinguish influence mechanisms

| Mechanism | Proposed working distinction | Illustrative example |
| --- | --- | --- |
| Information and explanation | Makes relevant facts and options understandable | Explaining backup consequences |
| Persuasion | Openly gives reasons for an option | Explaining the benefit of an update |
| Choice architecture | Structures defaults, sequence or salience; unavoidable to some degree | Defaulting to a conservative privacy setting |
| Manipulation | Materially undermines informed, self-directed choice through deception, exploitation or concealed pressure; candidate definition, not consensus | Concealing the real recurring cost |
| Coercion | Uses a threat or imposed penalty to constrain choice; context and legitimacy matter | Threatening unrelated data loss to force an upgrade |
| Protective restriction | Limits an action to protect legitimate interests with proportionate and intelligible reasons | Requiring authentication before exporting sensitive records |

These categories can overlap; labels alone do not decide ethical acceptability. Consider intent, actual effects, reasonable foreseeability, ability to refuse, asymmetry of power, alternatives and safeguards. A harmful choice architecture can require correction even absent evidence of deliberate manipulation. A protective label is not evidence that a restriction is necessary.

## 4. Practical dimensions of autonomy

| Dimension | Candidate design approach | Evidence to examine |
| --- | --- | --- |
| Understand | Clear language, costs, risks, data uses and consequences before commitment | Comprehension tests and accessible presentation |
| Choose | Real alternatives without artificially inflated refusal effort | Compare acceptance and refusal journeys, not just click count |
| Reconsider | Accessible settings, withdrawal of optional consent, reversible defaults | Test change and revocation, including keyboard use |
| Delegate | Explicit scope of automation, visible status, appropriate human intervention | Permission and override tests; explain unsafe overrides |
| Leave | Documented export formats, migration path, cancellation and retention information | Export/import round trip, fidelity and third-party data controls |
| Contest | Correct data or challenge consequential automated decisions where appropriate | Test correction and escalation paths |

A design review should examine the entire user journey, including disabled states, mobile and assistive-technology paths, consequences after refusal, and what happens outside the interface. No fixed click-count rule guarantees fairness. Protective friction for irreversible or dangerous actions may be justified, whereas asymmetric friction designed to impede an ordinary legitimate choice is suspect. A requested data export must respect authorization, third-party confidentiality, applicable retention duties and security; export, deletion and cancellation are distinct operations.

## 5. Candidate propositions

| ID | Proposal | Challenge |
| --- | --- | --- |
| SES-P40 | Design should support meaningful, informed choices rather than covertly steer people toward SASD's interests. | When does ordinary persuasion cross the line? |
| SES-P41 | Material terms, costs, data use and consequential limitations should be understandable before commitment. | How prevent information overload without concealing important facts? |
| SES-P42 | Refusal or withdrawal of optional permissions should not face unjustified additional obstacles or retaliation. | Which security and contractual safeguards are legitimate? |
| SES-P43 | Defaults, personalization and automation should preserve appropriate user control and disclose consequential influence. | When does overriding a protective default create unacceptable risks to others? |
| SES-P44 | Avoid unnecessary dependencies and artificial barriers to leaving, including foreseeable data loss; provide proportionate portability and transition support. | How reconcile portability with confidentiality, cost and legal obligations? |
| SES-P45 | Examine manipulation risks in relation to affected people, power asymmetry and actual effects, not solely the designer's declared intentions. | What evidence distinguishes a usability mistake from a systematic harmful pattern? |

All are proposals. P40–P45 develop P12, P18, P23, P25, P35–P37 and boundary candidate B04, without adopting or expanding that prohibition. Consolidation is needed before normative drafting.

## 6. Illustrative links to SASD development

An expert view may organize complexity without concealing essential information or removing accessibility. A simple view should still expose consequential choices. An open or documented export format can reduce dependency, but not every proprietary format is inherently unethical. Local processing and optional synchronization may increase control where feasible; these are context-dependent architecture options, not unconditional duties. AI suggestions should be distinguishable from verified facts and from actions authorized by a human; meaningful control can include preauthorized bounded automation. Review engagement metrics alongside user welfare and actual task completion rather than treating time spent or conversion as an unconditional objective.

These examples can inform a future SASD Screen Design Philosophy interface, architecture and commercial policy. This paper does not modify other projects or require a universal implementation.

## 7. Fictional stress tests

| ID | Scenario | Question |
| --- | --- | --- |
| SES-U1 | Optional analytics consent is prominent, while refusal is hidden. | Is the resulting choice meaningful; can the journeys be made comparable? |
| SES-U2 | A subscription is easy to start but difficult to cancel. | What friction is justified for identity verification, and what serves only retention? |
| SES-U3 | A research notebook can export only a flat PDF, losing structured annotations and links. | Is there a proportionate migration format that preserves meaningful work? |
| SES-U4 | A security setting prevents a novice from disabling a critical protection without explanation. | What explanation, role authority and safeguards permit responsible control? |
| SES-U5 | An educational app uses frequent reminders and personalized engagement cues. | Do these support a learner's own goals or exploit attention and dependency? |
| SES-U6 | A recommendation system ranks a provider's paid products higher without a clear disclosure. | Can users understand the material incentive and select alternatives? |

No case is a finding about actual SASD products. Record user goals, affected non-users, intended mechanism, alternatives, practical freedom, evidence and counterarguments. Test accessibility and refusal or exit paths; avoid collecting unnecessary sensitive data.

## 8. Discussion gate

Should autonomy be a foundational commitment? Which manipulation practices warrant a narrow prohibition under B04, which belong to minimum design duties, and which remain context-dependent? How far should portability extend beyond statutory rights? Where are legitimate protective restrictions necessary? Record human decisions and dissent in EDRs. Next: WP09, ethical uncertainty.

## Follow-up

[Working paper 09](ethical-uncertainty.md) explores uncertainty, precaution and responsible action (SES-P46–P51).
