# Arbeitspapier 08 — Selbstbestimmung, Freiheit und Manipulation

[English](autonomy-and-manipulation.md) | [Arbeitspapier 07](intention-means-consequences.de.md) | [Forschungsagenda](../research/research-agenda.de.md)

Status: Diskussionsvorschlag, 14.12.2026. SES-D04, D05, D06, D07, D11, D14, D18; Q03–Q05. Keine verabschiedete Anforderung, kein Rechtsgutachten und keine Projektbewertung.

## 1. Zweck

Software sollte Menschen darin unterstützen, eigene Entscheidungen zu treffen und umzusetzen, statt diese unbemerkt durch Interessen des Anbieters zu ersetzen. Jede Benutzeroberfläche strukturiert Wahlmöglichkeiten; Selbstbestimmung verlangt nicht die Abwesenheit jeglicher Beeinflussung. Zu untersuchen ist, ob Menschen wesentliche Informationen verstehen, sich ein eigenes Urteil bilden, echte Alternativen nutzen und Entscheidungen ohne ungerechtfertigten Druck oder Behinderung überdenken können.

Praktische Freiheit hängt von Barrierefreiheit, Wissen, Zeit, wirtschaftlichen Umständen und Machtverhältnissen ab. Eine nominelle Wahlmöglichkeit ist nicht unbedingt eine echte. Umgekehrt darf ein Mensch bequeme Voreinstellungen, Delegation oder einen Dienst mit legitimen Vertragsgrenzen frei wählen. Der Schutz anderer, IT-Sicherheit und körperliche Sicherheit können transparente, verhältnismäßige Beschränkungen rechtfertigen. Einwilligung genügt nicht, um Schäden für Dritte zu rechtfertigen oder anwendbare Grenzen aufzuheben.

## 2. Forschungsgrundlage und Einschränkungen

| Quelle | Beitrag | Grenze |
| --- | --- | --- |
| REF-22, [SEP: Personal Autonomy](https://plato.stanford.edu/entries/personal-autonomy/) | Umstrittene Auffassungen von Selbstbestimmung und äußerer Beeinflussung | Philosophische Sekundärquelle, keine Usability-Spezifikation |
| REF-23, [SEP: The Ethics of Manipulation](https://plato.stanford.edu/entries/ethics-manipulation/) | Unterscheidet umstrittene Begriffe der Manipulation, Überzeugung und Nötigung; betrachtet Schaden, Autonomie und Respekt | Keine allgemein anerkannte Definition oder automatische Prüfung |
| REF-24, [OECD: Dark commercial patterns](https://www.oecd.org/en/publications/dark-commercial-patterns_44f5e846-en.html), 26.10.2022 | Arbeitsdefinition, Erkenntnisse und verbraucherpolitische Maßnahmen | Offizielle Zusammenfassung geprüft; Vollbericht in dieser Sitzung nicht ausgewertet |
| REF-06, [W3C Ethical Web Principles](https://www.w3.org/TR/ethical-web-principles/) | §§2.2, 2.4–2.5: Anwenderinteressen, Barrierefreiheit, Privatsphäre und Risikoverständnis | Web-Plattform; Übertragung auf Desktop oder Infrastruktur begründen |
| REF-25, [EU-Verordnung 2022/2065 (DSA)](https://eur-lex.europa.eu/eli/reg/2022/2065), Art. 25 und Erwägungsgrund 67 | Rechtlicher Bezug zu täuschender oder selbstbestimmungsbeeinträchtigender Oberflächengestaltung | Indexierte offizielle Auszüge herangezogen; direkter Artikelabruf scheiterte; Geltungsbereich und Ausnahmen getrennt prüfen |
| REF-26, [EU-Verordnung 2016/679 (DSGVO)](https://eur-lex.europa.eu/eli/reg/2016/679), Art. 7 und 20 | Widerruf von Einwilligung und bedingte Übertragbarkeit personenbezogener Daten | Indexierter offizieller Text herangezogen; kein allgemeines Recht auf Export sämtlicher Projektdaten oder Missachtung fremder Rechte |

SEP- und W3C-HTML sowie OECD-Publikationsseite waren am 14.12.2026 direkt zugänglich. Die Rechtsquellen dienen ethischer Forschung, nicht einer Konformitätsfeststellung oder der Behauptung, der DSA gelte für sämtliche SASD-Produkte. Siehe [Quellenregister](../research/reference-register.de.md).

## 3. Beeinflussungsmechanismen unterscheiden

| Mechanismus | Vorgeschlagene Arbeitsunterscheidung | Beispiel |
| --- | --- | --- |
| Information und Erklärung | Wesentliche Fakten und Optionen verständlich machen | Folgen einer Datensicherung erläutern |
| Überzeugung | Offen Gründe für eine Option vorbringen | Nutzen eines Updates erläutern |
| Entscheidungsarchitektur | Voreinstellungen, Reihenfolge oder Auffälligkeit gestalten; teilweise unvermeidbar | Datenschutzfreundliche Voreinstellung |
| Manipulation | Informierte eigene Entscheidungen wesentlich durch Täuschung, Ausnutzung oder verdeckten Druck beeinträchtigen; Definitionsvorschlag, kein Konsens | Tatsächliche wiederkehrende Kosten verschleiern |
| Nötigung | Durch Drohung oder auferlegten Nachteil Wahlmöglichkeiten beschränken; Kontext und Legitimität beachten | Mit sachfremdem Datenverlust drohen, um Upgrade zu erzwingen |
| Schutzbeschränkung | Handlung mit verhältnismäßigen verständlichen Gründen zum Schutz legitimer Interessen begrenzen | Authentifizierung vor Export sensibler Unterlagen verlangen |

Die Kategorien können sich überschneiden; Bezeichnungen allein entscheiden nicht über ethische Vertretbarkeit. Absicht, tatsächliche Folgen, vernünftige Vorhersehbarkeit, Ablehnungsmöglichkeit, Machtgefälle, Alternativen und Schutzmaßnahmen betrachten. Eine schädliche Entscheidungsarchitektur kann auch ohne Nachweis vorsätzlicher Manipulation Korrektur erfordern. Die Bezeichnung als Schutzmaßnahme beweist nicht deren Erforderlichkeit.

## 4. Praktische Dimensionen der Selbstbestimmung

| Dimension | Möglicher Gestaltungsansatz | Zu untersuchende Nachweise |
| --- | --- | --- |
| Verstehen | Klare Sprache, Kosten, Risiken, Datenverwendungen und Folgen vor Festlegung | Verständnistests und zugängliche Darstellung |
| Wählen | Echte Alternativen ohne künstlich erhöhte Ablehnungshürden | Zustimmungs- und Ablehnungsabläufe vergleichen, nicht nur Klickzahlen |
| Überdenken | Zugängliche Einstellungen, Widerruf optionaler Einwilligung, änderbare Voreinstellungen | Änderung und Widerruf einschließlich Tastaturbedienung prüfen |
| Delegieren | Ausdrücklicher Automatisierungsumfang, sichtbarer Status, angemessenes menschliches Eingreifen | Berechtigungs- und Übersteuerungstests; unsichere Übersteuerung erklären |
| Verlassen | Dokumentierte Exportformate, Migrationsweg, Kündigungs- und Aufbewahrungsinformationen | Export-Import-Rundlauf, Vollständigkeit und Schutz von Drittdaten prüfen |
| Widersprechen | Daten korrigieren oder folgenreiche automatisierte Entscheidungen gegebenenfalls anfechten | Korrektur- und Eskalationsmöglichkeiten testen |

Eine Gestaltungsprüfung sollte den gesamten Anwenderablauf einschließlich deaktivierter Zustände, mobiler und assistiver Bedienwege, Folgen einer Ablehnung und Vorgänge außerhalb der Oberfläche untersuchen. Keine feste Klickzahl garantiert Fairness. Schutzbedingte Hürden vor irreversiblen oder gefährlichen Handlungen können begründet sein, asymmetrische Hürden zur Behinderung gewöhnlicher legitimer Wahlmöglichkeiten hingegen bedenklich. Datenexport muss Autorisierung, Vertraulichkeit Dritter, anwendbare Aufbewahrungspflichten und Sicherheit beachten; Export, Löschung und Kündigung sind unterschiedliche Vorgänge.

## 5. Thesen zur Diskussion

| ID | Vorschlag | Gegenfrage |
| --- | --- | --- |
| SES-P40 | Gestaltung sollte echte informierte Wahl ermöglichen, statt Menschen verdeckt in Richtung SASD-Interessen zu lenken. | Wann überschreitet gewöhnliche Überzeugung die Grenze? |
| SES-P41 | Wesentliche Bedingungen, Kosten, Datenverwendungen und folgenreiche Einschränkungen sollten vor Festlegung verständlich sein. | Wie vermeiden wir Informationsüberlastung, ohne Wichtiges zu verschleiern? |
| SES-P42 | Ablehnung oder Widerruf optionaler Berechtigungen sollten keinen ungerechtfertigten Zusatzhürden oder Benachteiligungen unterliegen. | Welche Sicherheits- und Vertragsvorkehrungen sind legitim? |
| SES-P43 | Voreinstellungen, Personalisierung und Automatisierung sollten angemessene Anwenderkontrolle erhalten und folgenreiche Beeinflussung offenlegen. | Wann erzeugt das Übersteuern einer Schutzvoreinstellung unvertretbare Risiken für andere? |
| SES-P44 | Unnötige Abhängigkeiten und künstliche Ausstiegshürden einschließlich vorhersehbaren Datenverlusts vermeiden; verhältnismäßige Portabilität und Übergangshilfe anbieten. | Wie vereinbaren wir Portabilität mit Vertraulichkeit, Kosten und Rechtspflichten? |
| SES-P45 | Manipulationsrisiken anhand Betroffener, Machtgefälle und tatsächlicher Folgen untersuchen, nicht allein anhand erklärter Gestaltungsabsichten. | Welche Nachweise unterscheiden einen Bedienfehler von einem systematischen schädlichen Muster? |

Alle Thesen sind Vorschläge. P40–P45 vertiefen P12, P18, P23, P25, P35–P37 und Grenzkandidat B04, ohne dieses Verbot zu verabschieden oder auszuweiten. Vor normativer Formulierung ist Konsolidierung erforderlich.

## 6. Beispielhafte Bezüge zur SASD-Entwicklung

Eine Expertenansicht kann Komplexität ordnen, ohne wesentliche Informationen zu verschleiern oder Barrierefreiheit zu beseitigen. Auch eine einfache Ansicht sollte folgenreiche Wahlmöglichkeiten sichtbar machen. Offene oder dokumentierte Exportformate können Abhängigkeiten verringern; nicht jedes proprietäre Format ist an sich unethisch. Lokale Verarbeitung und optionale Synchronisierung können Kontrolle erhöhen, soweit machbar; dies sind kontextabhängige Architekturoptionen, keine unbedingten Pflichten. KI-Vorschläge sollten von verifizierten Tatsachen und menschlich autorisierten Handlungen unterscheidbar sein; angemessene Kontrolle kann vorab autorisierte begrenzte Automatisierung umfassen. Nutzungskennzahlen gemeinsam mit Anwenderwohl und tatsächlicher Aufgabenerfüllung betrachten, statt Verweildauer oder Abschlussquoten unbedingt zu maximieren.

Diese Beispiele können eine zukünftige Schnittstelle zur SASD Screen Design Philosophy, Architektur und Geschäftspolitik begründen. Dieses Papier ändert keine anderen Projekte und verlangt keine einheitliche Implementierung.

## 7. Fiktive Belastungsproben

| ID | Szenario | Frage |
| --- | --- | --- |
| SES-U1 | Zustimmung zu optionaler Analyse ist auffällig, Ablehnung verborgen. | Ist die Wahl echt; lassen sich die Abläufe vergleichbar gestalten? |
| SES-U2 | Ein Abonnement lässt sich leicht abschließen, aber schwer kündigen. | Welche Hürde dient Identitätsprüfung und welche ausschließlich Kundenbindung? |
| SES-U3 | Ein Forschungsnotizbuch exportiert nur ein flaches PDF; strukturierte Anmerkungen und Verknüpfungen gehen verloren. | Gibt es ein verhältnismäßiges Migrationsformat, das die Arbeit erhält? |
| SES-U4 | Eine Sicherheitseinstellung hindert Anfänger ohne Erklärung daran, eine kritische Schutzfunktion abzuschalten. | Welche Erklärung, Rollenbefugnis und Schutzmaßnahmen ermöglichen verantwortliche Kontrolle? |
| SES-U5 | Eine Lern-App nutzt häufige Erinnerungen und personalisierte Nutzungsanreize. | Unterstützen diese eigene Lernziele oder nutzen sie Aufmerksamkeit und Abhängigkeit aus? |
| SES-U6 | Ein Empfehlungssystem platziert bezahlte Produkte des Anbieters ohne klare Offenlegung höher. | Können Anwender den wesentlichen Anreiz erkennen und Alternativen wählen? |

Kein Fall bewertet tatsächliche SASD-Produkte. Anwenderziele, betroffene Nichtanwender, beabsichtigten Mechanismus, Alternativen, praktische Freiheit, Nachweise und Gegenargumente festhalten. Barrierefreiheit sowie Ablehnungs- und Ausstiegswege prüfen; keine unnötigen sensiblen Daten erheben.

## 8. Vor der Entscheidung zu diskutieren

Soll Selbstbestimmung eine grundlegende Selbstverpflichtung sein? Welche Manipulationspraktiken rechtfertigen ein enges Verbot unter B04, welche gehören zu Mindestpflichten der Gestaltung und welche bleiben kontextabhängig? Wie weit soll Portabilität über gesetzliche Rechte hinausreichen? Wo sind legitime Schutzbeschränkungen erforderlich? Menschliche Entscheidungen und Dissens in EDRs festhalten. Nächstes Thema: WP09, ethische Unsicherheit.

## Vertiefung

[Arbeitspapier 09](ethical-uncertainty.de.md) untersucht Unsicherheit, Vorsorge und verantwortungsvolles Handeln (SES-P46–P51).
