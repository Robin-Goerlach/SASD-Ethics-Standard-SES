# SASD Ethics Standard (SES)

**Ethische Grundlagen, Verantwortung und Grenzen für SASD**

[English](README.md) | [Lizenz](LICENSE)

> Nicht alles, was technisch machbar, wirtschaftlich attraktiv und rechtlich zulässig ist, ist deshalb auch ethisch vertretbar.

**Projektstatus:** Recherche und Standardentwicklung (Vorentwurfsphase). Eine normative Fassung des SES wurde noch nicht verabschiedet.

## 1. Zweck

Der SASD Ethics Standard (SES) ist eine Initiative zur Erarbeitung eines dokumentierten, in sich stimmigen und zukünftig verbindlichen ethischen Rahmens für die Forschung, Softwareentwicklung, den Technologieeinsatz und die organisatorischen Entscheidungen von SASD.

Sein Zweck besteht darin, festzulegen, welche Verantwortung SASD zu übernehmen bereit ist, nach welchen Grundsätzen wir unser eigenes Handeln beurteilen und welche Grenzen wir respektieren wollen – auch wenn dies zusätzlichen Aufwand bedeutet, eine technisch attraktive Lösung einschränkt oder dazu führt, ein Projekt ganz aufzugeben.

Der SES ist in erster Linie eine Selbstverpflichtung zur Prüfung unseres eigenen Handelns. Er ist weder ein Versuch, andere Entwickler, Organisationen oder Einzelpersonen moralisch zu beurteilen, noch die Behauptung, SASD handle grundsätzlich ethischer als andere.

## 2. Warum ein Ethikstandard?

Technische Entwicklung beinhaltet Entscheidungen, die Menschen, Organisationen, die Gesellschaft und die Umwelt betreffen können. Software kann die Privatsphäre schützen oder beeinträchtigen, Selbstbestimmung stärken oder Abhängigkeiten schaffen, die Sicherheit verbessern oder Missbrauch erleichtern. Entscheidungen über Architektur, Datenerhebung, Automatisierung, Hardwareanforderungen und Geschäftsmodelle können Folgen haben, die über das ursprüngliche technische Ziel hinausgehen.

Technische Machbarkeit, Rechtskonformität und Wirtschaftlichkeit sind notwendige Gesichtspunkte, beantworten aber nicht jede ethische Frage. Eine rechtlich zulässige Funktion kann dennoch manipulativ sein, ein effizientes System unvertretbare Risiken erzeugen und eine nützliche Technologie erhebliches vorhersehbares Missbrauchspotenzial besitzen.

Ethische Fragestellungen können leicht übersehen werden, wenn die Entwicklung von Termindruck, Begeisterung für eine technische Idee oder dem Wunsch nach einer schnellen Problemlösung bestimmt wird. Sich allein auf das Gedächtnis, die Intuition oder gelegentliche Gespräche zu verlassen, erschwert eine konsequente Berücksichtigung.

Der SES soll ethische Reflexion institutionalisieren: Sie soll ein ausdrücklicher, wiederholbarer und dokumentierter Bestandteil unserer Arbeitsweise werden, ohne das persönliche Gewissen oder verantwortliches menschliches Urteilsvermögen zu ersetzen.

## 3. Was wir erreichen wollen

- Ethische Auswirkungen berücksichtigen, bevor wesentliche Entwurfs- und Implementierungsentscheidungen getroffen werden.
- Betroffene Personen, vorhersehbare Schäden, konkurrierende Interessen und relevante Unsicherheiten identifizieren.
- Sinnvolle Mindestanforderungen und nachvollziehbar begründete ethische Grenzen erarbeiten.
- Wiederverwendbares Wissen aufbauen, statt in jedem Projekt dieselben Fragen neu zu entdecken.
- Entscheidungen nachvollziehbar und für konstruktive Kritik zugänglich machen.
- Eine Grundlage für verhältnismäßige Projektbewertungen einschließlich ökologischer Auswirkungen schaffen.
- Entscheidungen bei neuen Erkenntnissen, veränderten Umständen oder bisher übersehenen Risiken erneut betrachten.
- Projekte verändern, einschränken, aussetzen oder einstellen können, wenn ihre ethischen Auswirkungen nicht angemessen berücksichtigt werden können.

Das Ziel ist weder die Beseitigung jedes Risikos noch die Garantie ethischer Vollkommenheit. Es geht darum, Verantwortung zu erkennen, begründete Entscheidungen zu treffen und entsprechend zu handeln.

## 4. Vorgeschlagener Geltungsbereich

Der beabsichtigte Geltungsbereich geht über das Schreiben von Quellcode hinaus. Vorbehaltlich einer Präzisierung während der Standardentwicklung umfasst er Forschung und Experimente, Anforderungsentwicklung, Software- und Hardwareentwurf, Infrastruktur, Bereitstellung, Betrieb, Wartung, Sicherheitsforschung, künstliche Intelligenz, Datenverarbeitung, Dokumentation, Lizenzierung, Vermarktung und die Einstellung von Projekten.

Der SES soll projektübergreifend für SASD gelten, einschließlich interner Werkzeuge und Prototypen. Die Prüftiefe sollte der Art, dem Umfang und den möglichen Folgen der Tätigkeit entsprechen. Ein kleines lokales Hilfsprogramm sollte nicht dieselbe Untersuchung erfordern wie ein System, das sensible personenbezogene Daten verarbeitet oder folgenreiche automatisierte Entscheidungen trifft.

Wo SASD die Nutzung einer Technologie durch Dritte nicht kontrollieren kann, sollte der vorgeschlagene Rahmen zwischen unmittelbarer Verantwortung, angemessenen Einflussmöglichkeiten und vorhersehbarem Missbrauch einerseits sowie Folgen, die vernünftigerweise weder vorhergesagt noch verhindert werden können, andererseits unterscheiden.

## 5. Ethische Grundlagen und Grenzen

Bevor wir konkrete Anforderungen verabschieden, müssen wir die Grundlagen untersuchen, auf denen diese Anforderungen beruhen.

Was ist Verantwortung und gegenüber wem tragen wir sie? Wie sollen Absichten, eingesetzte Mittel und Folgen gewichtet werden? Welche Rolle spielen Menschenwürde, Selbstbestimmung, Gewissen, Gerechtigkeit und der Schutz des Lebens? Wie gehen wir vor, wenn Pflichten miteinander in Konflikt stehen oder die Folgen einer Handlung unsicher sind? Wo endet unsere Verantwortung nach der Veröffentlichung oder Inbetriebnahme?

Die Erarbeitung dieser Grundlagen ist ein wesentlicher Bestandteil dieses Repositorys und keine bloße vorbereitende Formalität.

Drei Kategorien ethischer Bestimmungen werden vorgeschlagen:

| Kategorie | Beabsichtigte Bedeutung |
| --- | --- |
| Mindestanforderungen | Verpflichtungen, denen die jeweils betroffenen SASD-Tätigkeiten gerecht werden sollen. |
| Ethische Abwägungsbereiche | Situationen, die eine begründete Betrachtung konkurrierender berechtigter Interessen und des Kontexts erfordern. |
| Ethische rote Linien | Klar definierte Ziele oder Handlungen, die SASD unabhängig von technischen oder wirtschaftlichen Vorteilen ablehnen würde. |

Der genaue Inhalt dieser Kategorien muss noch erarbeitet und ausdrücklich verabschiedet werden. Eine insgesamt günstige Bewertung sollte nicht dazu dienen, eine einschlägige rote Linie außer Kraft zu setzen.

## 6. Vorgeschlagene Forschungsthemen

Die folgende Agenda benennt Untersuchungsbereiche. Sie ist noch kein Katalog verbindlicher Anforderungen.

| ID | Themenbereich | Leitfrage |
| --- | --- | --- |
| SES-D01 | Menschenwürde | Respektieren wir Menschen als eigenständige Persönlichkeiten? |
| SES-D02 | Schutz menschlichen Lebens | Welche Risiken für das Leben und die körperliche Unversehrtheit sind nicht vertretbar? |
| SES-D03 | Schadensvermeidung | Welche direkten und indirekten Schäden sind vernünftigerweise vorhersehbar? |
| SES-D04 | Autonomie und Selbstbestimmung | Behalten Menschen eine tatsächliche Entscheidungsfreiheit? |
| SES-D05 | Privatsphäre | Welche personenbezogenen Informationen dürfen berechtigterweise erhoben und verarbeitet werden? |
| SES-D06 | Ehrlichkeit und Transparenz | Sind unsere Aussagen, Offenlegungen und Darstellungen wahrheitsgemäß? |
| SES-D07 | Gerechtigkeit und Fairness | Werden Menschen ungerechtfertigt benachteiligt oder ausgeschlossen? |
| SES-D08 | Sicherheit | Werden Anwender und betroffene Dritte angemessen geschützt? |
| SES-D09 | Missbrauch und Dual Use | Welcher vorhersehbare Missbrauch sollte Entwurf oder Veröffentlichung beeinflussen? |
| SES-D10 | Ökologische Verantwortung | Sind Energie-, Hardware- und sonstiger Ressourcenbedarf gerechtfertigt? |
| SES-D11 | Wirtschaftliche Verantwortung | Sind unsere Geschäftspraktiken und wirtschaftlichen Anreize fair? |
| SES-D12 | Geistiges Eigentum | Respektieren wir die Rechte und Beiträge anderer? |
| SES-D13 | Wissenschaftliche Integrität | Werden Belege, Quellen, Grenzen und Unsicherheiten korrekt dargestellt? |
| SES-D14 | Künstliche Intelligenz | Welche Entscheidungen dürfen unter welchen Schutzmaßnahmen an Maschinen delegiert werden? |
| SES-D15 | Gesellschaftliche Verantwortung | Welche weiterreichenden Folgen kann unsere Arbeit für die Gesellschaft haben? |
| SES-D16 | Besondere Schutzbedürftigkeit | Wie schützen wir Kinder und andere besonders gefährdete Personen? |
| SES-D17 | Langfristige Verantwortung | Welche Verantwortung bleibt bei Wartung, Einstellung und nach Veröffentlichung bestehen? |
| SES-D18 | Barrierefreiheit | Können vermeidbare Hindernisse für Teilhabe und Nutzung reduziert werden? |
| SES-D19 | Verantwortungsvolle Zusammenarbeit | Welche Kooperationen, Aufträge und Kundenbeziehungen sind vertretbar? |
| SES-D20 | Persönliche Verantwortung | Wer trifft Entscheidungen, übernimmt Verantwortung und geht Bedenken nach? |

Diese Themen überschneiden sich und sind nicht abschließend. Ihre Kennungen sind vorläufig.

## 7. Verhältnis zu bestehenden Standards und Forschung

SASD muss nicht bei null anfangen. Bestehende berufsethische Regelwerke, ethische Theorien, wissenschaftliche Forschung und technische Leitlinien bieten wertvolle Perspektiven und Erfahrungen.

Mögliche Referenzen für eine vergleichende Untersuchung sind:

- Die ethischen Leitlinien der Gesellschaft für Informatik (GI).
- Der ACM Code of Ethics and Professional Conduct.
- Der gemeinsame IEEE-CS/ACM Software Engineering Code of Ethics and Professional Practice.
- ISO 26000, Leitfaden zur gesellschaftlichen Verantwortung.
- Die UNESCO-Empfehlung zur Ethik der künstlichen Intelligenz.
- Die Arbeiten der OECD zu verantwortungsvoller KI und Sorgfaltspflichten.
- Die W3C Ethical Web Principles und Web Sustainability Guidelines.

Diese Referenzen sind Ausgangspunkte, keine automatisch übernommenen Anforderungen oder Konformitätsaussagen. Ihr Geltungsbereich, ihre Fassung, Annahmen, Stärken und Grenzen sollten untersucht und dokumentiert werden, bevor ihre Grundsätze übernommen oder angepasst werden. Der SES sollte sich auch mit unterschiedlichen philosophischen Perspektiven und begründeten Gegenargumenten auseinandersetzen, einschließlich solcher Positionen, die SASD letztlich ablehnt.

## 8. Von den Grundsätzen zur Praxis

Der Standard und die Instrumente seiner Anwendung sollten konzeptionell getrennt bleiben.

| Bestandteil | Zweck |
| --- | --- |
| SASD Ethics Standard (SES) | Definiert die ethischen Verpflichtungen, Anforderungen und Grenzen. |
| Ethisches Bewertungsverfahren | Legt fest, wie Projekte bewertet und Bedenken weiterbehandelt werden. |
| Checklisten | Helfen, relevante Fragestellungen konsequent zu identifizieren. |
| Prompt-Bibliothek | Unterstützt strukturierte, KI-gestützte kritische Reflexion. |
| Ethical Decision Records (EDRs) | Dokumentieren Entscheidungen, Alternativen, Begründungen und verbleibende Bedenken. |
| Fallstudien | Prüfen Grundsätze anhand realistischer Konflikte und Gegenbeispiele. |
| Referenzbibliothek | Bewahrt Quellen, Forschungsergebnisse und vergleichende Analysen. |

Dies sind vorgeschlagene Bestandteile der übergeordneten SASD-Ethics-Initiative, keine fertiggestellten Werkzeuge oder bereits eingerichteten eigenständigen Repositorys.

Eine Bewertung sollte früh genug beginnen, um die Entscheidung über die Verfolgung eines Projekts beeinflussen zu können. Sie sollte bei wesentlichen Änderungen des Zwecks, der Zielgruppe, Architektur, Datennutzung, Verbreitung oder des Risikoprofils erneut vorgenommen werden.

Mögliche Ergebnisse sind die Fortführung, Fortführung unter bestimmten Schutzauflagen, Überarbeitung, Zurückstellung bis zu weiteren Untersuchungen oder die Entscheidung, ein Projekt nicht zu verfolgen. Eine ethische Bewertung ist nicht bloß ein abzuhakender Punkt vor der Veröffentlichung.

KI kann unterstützen, indem sie übersehene Aspekte identifiziert, Quellen recherchiert und Gegenargumente formuliert. Sie kann weder den Standard verabschieden noch eine abschließende ethische Freigabe erteilen oder im Namen von SASD Verantwortung übernehmen.

## 9. Beispielhafte Fragestellungen aus SASD-Projekten

Die folgenden Beispiele sind Ausgangspunkte für zukünftige Fallstudien, keine abgeschlossenen Bewertungen oder Feststellungen von Fehlverhalten.

| Bereich | Beispielfragen |
| --- | --- |
| Sicherheit und Administration | Wann wird legitimes technisches Monitoring zu unverhältnismäßiger Überwachung? |
| Controlled Remediation | Welche automatisierten Eingriffe benötigen menschliche Autorisierung, verlässliche Grenzen oder Wiederherstellungsmechanismen? |
| Gesundheitsbezogene Software | Wie lassen sich sensible Daten, Unsicherheiten und das Risiko irreführender Hinweise angemessen berücksichtigen? |
| Unterrichtsverwaltung | Welche Schutzmaßnahmen sind für Schülerdaten und Kinder angemessen? |
| Research Notebooks | Wie können Quellenqualität, interpretative Annahmen und Unsicherheiten sichtbar gemacht werden? |
| Document Sanitization | Wie können datenschutzfördernde Funktionen unter Berücksichtigung vorhersehbaren Missbrauchs gestaltet werden? |
| Infrastruktur und Softwareeffizienz | Wann rechtfertigen Redundanz, Cloud-Dienste oder höhere Hardwareanforderungen ihre ökologischen Kosten? |

Solche Fälle sollten auch prüfen, ob vorgeschlagene Regeln praktikabel, verhältnismäßig und hinreichend präzise sind. Wir sollten sowohl mögliche Schäden durch Unterlassen als auch Risiken des Handelns betrachten und Technologien nicht ohne Prüfung ihres Zwecks und Kontexts grundsätzlich für vertretbar oder unvertretbar erklären.

## 10. Anforderungen an den Standard selbst

Der SES sollte verständlich, in sich stimmig, technologieneutral, praktikabel, transparent, überarbeitbar und hinreichend präzise für eine aussagekräftige Bewertung sein. Seine Anwendung sollte verhältnismäßig sein und nicht der Bequemlichkeit oder wirtschaftlichen Interessen untergeordnet werden.

Vorgeschlagene Anforderungen sollten von erläuternden Inhalten unterscheidbar sein. Ein zukünftiger normativer Text kann MUST, MUST NOT, SHOULD, SHOULD NOT und MAY mit ausdrücklich definierten Bedeutungen, stabilen Kennungen und dokumentierter Anwendbarkeit verwenden.

Öffentliche Zugänglichkeit allein begründet noch keine Glaubwürdigkeit. Glaubwürdigkeit hängt davon ab, ob SASD den Standard tatsächlich anwendet, Grenzen anerkennt, schwierige Entscheidungen dokumentiert und auf Hinweise auf Mängel reagiert.

## 11. Entwicklungsroadmap

Folgende Meilensteine werden ohne feste Termine vorgeschlagen:

| Meilenstein | Arbeitspaket |
| --- | --- |
| M0 | Repository und Dokumentationskonventionen einrichten. |
| M1 | Anforderungen an den Ethikstandard selbst definieren. |
| M2 | Bestehende ethische Rahmenwerke recherchieren und vergleichen. |
| M3 | Philosophische und ethische Grundlagen untersuchen. |
| M4 | Bedeutung und Umfang unserer Verantwortung klären. |
| M5 | Geltungsbereich und Anwendbarkeit des SES definieren. |
| M6 | Einzelne ethische Themenbereiche untersuchen. |
| M7 | Mindestanforderungen und ethische Grenzen formulieren. |
| M8 | Konflikte, Unsicherheiten und schwierige Fallstudien untersuchen. |
| M9 | Vorschläge für normative Anforderungen formulieren. |
| M10 | SES 0.1.0 Draft erstellen. |
| M11 | Den Entwurf anhand bestehender und geplanter SASD-Projekte erproben. |
| M12 | Den Entwurf überarbeiten und kritisch begutachten lassen, soweit möglich auch aus externer Perspektive. |
| M13 | SES 1.0.0 nach Erreichen der notwendigen Reife ausdrücklich verabschieden und veröffentlichen. |

Die ersten vorgeschlagenen Arbeitsdokumente sollen den Prozess der Standardentwicklung, die Anforderungen an den Standard selbst und die Forschungsagenda behandeln. Die Roadmap kann sich im Laufe der Arbeit verändern.

## 12. Dokumentation, Weiterentwicklung und Mitwirkung

GitHub dient dazu, die Entwicklungsgeschichte zu bewahren, nachvollziehbare Überarbeitungen zu ermöglichen und offene Fragen festzuhalten. Englisch ist als primäre Dokumentationssprache vorgesehen; deutsche Übersetzungen werden mit der Endung .de.md neben den englischen Dateien gepflegt.

Forschungsnotizen, Arbeitspapiere, vorgeschlagene Grundsätze und Fallstudien müssen von verabschiedeten Anforderungen unterscheidbar sein. Ein Vorschlag wird nicht allein durch einen Commit in diesem Repository normativ. Verabschiedung, Anwendbarkeit und spätere Änderungen sollten ausdrücklich dokumentiert werden.

Ein Ethical Decision Record sollte Kontext, betroffene Parteien, Alternativen, befürwortende und entgegenstehende Argumente, Referenzen, Entscheidung, Begründung, Folgen, verbleibende Bedenken und Bedingungen für eine erneute Bewertung erfassen.

Konstruktive Kritik ist willkommen. GitHub Issues und Pull Requests können genutzt werden, um Lücken aufzuzeigen, Quellen vorzuschlagen, Annahmen zu hinterfragen und Änderungen anzuregen. Meinungsverschiedenheiten sollten durch sachlich begründete Diskussion statt persönlicher Beurteilung behandelt werden. Sensible personenbezogene Informationen, vertrauliche Projektdetails und ausnutzbare Sicherheitsinformationen sollten nicht in ethischen Fallakten veröffentlicht werden.

## 13. Status und Grenzen

Dieses README beschreibt die Motivation, die beabsichtigte Ausrichtung und das vorgeschlagene Vorgehen bei der Entwicklung. Es ist nicht der verabschiedete SES und sollte nicht als normative Richtlinie, Rechtsgutachten, Zertifizierungssystem oder Garantie ethischer Vertretbarkeit verstanden werden.

Es wird weder eine unabhängige Zertifizierung noch eine externe Anerkennung oder bereits nachgewiesene Projektkonformität behauptet. Jede zukünftige Konformitätsaussage sollte die anwendbare SES-Version, den Bewertungsumfang, die Nachweise und bekannte Grenzen benennen.

Der Standard soll menschliches Urteilsvermögen unterstützen, nicht ersetzen. Die Verantwortung für Entscheidungen verbleibt bei den verantwortlichen Menschen.

## 14. Lizenz

Siehe [LICENSE](LICENSE) für die bestehende Lizenz des Repositorys. Für Referenzen und Materialien Dritter gelten deren jeweilige Lizenzbedingungen.

---

**Der Zweck des SES besteht nicht darin, uns selbst für ethisch zu erklären, sondern einen Rahmen zu schaffen, anhand dessen wir bereit sind, unser eigenes Handeln zu prüfen, zu hinterfragen und messen zu lassen.**

## Arbeitsdokumente (Vorentwurf)

- [Entwicklungsverfahren](governance/standard-development.de.md)
- [Anforderungen an SES selbst](governance/standard-requirements.de.md)
- [Forschungsagenda](research/research-agenda.de.md)
- [Erstes Quellenregister](research/reference-register.de.md)
- [Arbeitspapier 01: Verantwortung und Grenzen](foundations/responsibility-and-boundaries.de.md)
- [Arbeitspapier 02: Die Pflicht, sich Wissen anzueignen](foundations/knowledge-and-responsibility.de.md)
- [Arbeitspapier 03: Wem gegenüber tragen wir Verantwortung?](foundations/affected-parties.de.md)
- [Arbeitspapier 04: Ethische Grenzen und Pflichtenkonflikte](foundations/ethical-boundaries.de.md)
- [Arbeitspapier 05: Menschenwürde und Schutz menschlichen Lebens](foundations/human-dignity-and-life.de.md)
- [Arbeitspapier 06: Persönliches Gewissen und institutionelle Verantwortung](foundations/conscience-and-accountability.de.md)
- [Arbeitspapier 07: Absicht, Mittel und Folgen unseres Handelns](foundations/intention-means-consequences.de.md)
- [Arbeitspapier 08: Selbstbestimmung, Freiheit und Manipulation](foundations/autonomy-and-manipulation.de.md)
- [Arbeitspapier 09: Ethische Unsicherheit, Vorsorge und verantwortungsvolles Handeln](foundations/ethical-uncertainty.de.md)
- [Vergleichende Analyse: ACM- und IEEE/ACM-Berufskodizes](research/comparative-analysis/professional-codes.de.md)
- [Vergleichende Analyse: Ethische Leitlinien der GI](research/comparative-analysis/gi-2018.de.md)
- [Vorlage für ethische Entscheidungsprotokolle](templates/ethical-decision-record.de.md)

Alle Dokumente sind Vorschläge oder Forschungsunterlagen; keine Verabschiedung wird unterstellt. Die Zusammenführung der Arbeitsdokumente in main sichert den Forschungsstand; sie verabschiedet weder den SES noch gibt sie ein Projekt frei.
