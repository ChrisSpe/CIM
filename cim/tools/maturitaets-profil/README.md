# Maturitätsprofil Open Innovation

**Kursbezug:** CIM Modul 2, Einheit 4 – Innovationsstrategie und Open-Innovation-Maturität (Prof. Dr. Ellen Enkel), Foliensatz 4, Folien 39, 44–47, 65, 66; dazu das Originalpaper Enkel, Bell & Hogenkamp (2011)
**Stand:** 2026-12-30 (abgeglichen mit dem Excel-Tool „Open innovation maturity tool SMEs“ von Prof. Enkel)

## Zweck

Setzt das **Open-Innovation-Maturity-Tool** (Lehrstuhl ABWL & Mobilität, Universität Duisburg-Essen) als Selbsteinschätzung um: drei Elemente, 10 Dimensionen, 21 Kriterien, jeweils fünf Reifegrade. Ergebnis ist ein Spinnendiagramm wie auf Folie 45 („Maturitätsprofile: wenig reif versus reif“) mit Ist-Profil, Soll-Profil und den beiden Folienbeispielen als Vergleich.

Leitfrage der Folie: *Wo liegen Lücken – und welche sind für unsere Strategie tatsächlich relevant?*

## Bedienung

`index.html` im Browser öffnen (keine Installation nötig).

| Schritt | Inhalt |
|---|---|
| 1. Einheit | Unternehmen, bewertete Einheit (Standort, BU, Team), Strategietyp als Ziel-Archetyp (Defender / Analyzer / Prospector), Anlass, Fragenvariante (allgemein / Zusammenarbeit mit KMU), optionale Zusatzdimension |
| 2.–4. Elemente | Klima für Innovation · Partnerschaftsfähigkeiten · Interne Prozesse: je Kriterium Ist- und Soll-Stufe 1–5, optional Begründung. Ausfüllregel: zwischen zwei Stufen gilt die niedrigere. Je Element eine Zusammenfassung, was die Stufen insgesamt bedeuten |
| 5. Profil & Lücken | Spinnendiagramm (Ist, Soll, „wenig reif“, „reif“, Elementsektoren eingefärbt), Vergleich mit anderen Einheiten oder früheren Einschätzungen inkl. Mittelwert je Frage, Lückentabelle, strategisch relevante Lücken mit Maßnahme, Balken je Dimension |
| 6. Ergebnis | Kennzahlen je Element, optionale Gewichtung der Elemente, Fazit, Plausibilitätscheck, Export |

**Texte bearbeiten:** Über den Knopf oben lassen sich alle Texte ändern, also Element- und Dimensionsnamen, Leitfragen, Kriteriennamen und die fünf Stufentexte. Kriterien und Dimensionen kann man hinzufügen oder löschen. Geänderte Kriterien sind als *bearbeitet* markiert. „Alle Texte auf Originalstand (Folien und Paper) zurücksetzen“ stellt die Originaltexte und gelöschte Folienkriterien wieder her; Bewertungen und eigene Kriterien bleiben erhalten. Die Texte werden mit dem Ergebnis gespeichert.

**Ideen für eigene Kriterien:** Im Bearbeitungsmodus lassen sich Kriterien aus der Liste „Merkmale eines reifen OI-Unternehmens“ und den Themenvorschlägen des Excel-Tools (z. B. Inside-out, Intermediäre, Crowd, Cross-Industry) mit einem Klick als unternehmensspezifische Kriterien anlegen.

**Mehrere Einheiten und Vorher/Nachher:** In Schritt 5 lassen sich gespeicherte Einschätzungen (.json/.md) als Vergleichslinien laden. Das Tool zeigt je Kriterium die Werte und den Mittelwert (Reife des Unternehmens = Mittelwert je Frage über alle Einheiten) sowie die Veränderung gegenüber einer früheren Einschätzung.

**Beispiel laden** füllt ein fiktives Beispiel (Maschinenbauer, Analyzer, OI-Pilot zu Predictive Maintenance).

## Inhalte und Herkunft

| Inhalt | Quelle |
|---|---|
| Elemente, Dimensionen, 21 Kriterien | Folie 44 und 66 (Teilelemente); englische Originalbezeichnungen aus Folie 45 und Paper |
| Namen im Spinnendiagramm | eindeutige Kurznamen nach der Leitfrage im Paper (z. B. *Transaction currency* = „Budget für Zusagen“, *Information gathering* = „Zentrales Reporting“); der Name auf Folie 66 steht beim Kriterium dabei |
| Leitfragen je Dimension | Folie 47 (Maturity-Schnellcheck); Training & Education: aus dem Paper |
| Leitfrage je Kriterium | Paper, Anhang (übertragen) |
| Reifegrad-Leitern „Klare Strategie“ und „Bewertung“ | Folie 65 (wortgleich mit dem Paper) |
| Reifegrad-Leitern aller übrigen Kriterien | Paper, Anhang (übertragen) |
| Namen der Reifegrade | Paper: 1 Initial, 2 Wiederholbar, 3 Definiert, 4 Gesteuert, 5 Optimierend (initial/arbitrary, repeatable, defined, managed, optimizing) |
| Referenzprofile „wenig reif“ (Diary Com.) und „reif“ (Nokia) | Folie 45, Werte aus den Spinnendiagrammen abgelesen (ganzzahlig, ca.); im Paper anonymisiert als Food Com (unreif), Research Com (halbreif), TeleCom (reif) |
| Strategietyp-Fit | Folie 37: Defender selektiv, Analyzer gezielt, Prospector breit öffnen |
| KMU-Variante der Leitfragen, Ausfüllregel, Mittelwert über Einheiten, Vorher/Nachher, Gewichtung, Stufen-Zusammenfassungen je Element, Ideenliste | Excel-Tool „Open innovation maturity tool SMEs“ (Prof. Enkel), übertragen |
| Zusatzdimension „Umsetzungsfähigkeit“ (OI-Wissen → Strategie, OI-Konzepte → Markt) | Excel-Tool, dort als Vorschlag mit Platzhalter-Stufen; Stufen hier **eigene Formulierung, nicht validiert**, keine Referenzwerte |

## Speichern, Laden, Formate

| Format | Wofür | Laden möglich |
|---|---|---|
| `.pdf` | Profil, Balken je Dimension, vollständiges Dokument inkl. Kriterienkatalog – zum Weitergeben | nein |
| `.md` | lesbar in GitHub, Obsidian, Notion; Daten (inkl. geänderter Texte) stecken unsichtbar als Kommentar drin | ja |
| `.json` | reine Datendatei | ja |
| `.svg` / `.png` | nur das Spinnendiagramm | nein |

Der Entwurf bleibt zusätzlich im Browser gespeichert (localStorage). „Neue Einschätzung“ löscht die Bewertungen, behält aber die bearbeiteten Texte.

## Hinweise

- Die Hinweis-Regeln (z. B. zu viele relevante Lücken, Soll unter Ist, Strategietyp-Fit) sind eigene Setzungen auf Basis der Kursinhalte.
- Das Diagramm startet im Zentrum bei 0, wie im Excel-Tool; nicht bewertete Kriterien bleiben so erkennbar.
- Die Zusatzdimension „Umsetzungsfähigkeit“ ist ausdrücklich nicht validiert. Sie ist standardmäßig aus, wird überall als Entwurf markiert (* im Diagramm) und fließt, wenn eingeschaltet, in die Durchschnitte des Elements „Interne Prozesse“ ein.

## Literatur

- Enkel, E., Bell, J. & Hogenkamp, H. (2011): Open Innovation Maturity Framework. *International Journal of Innovation Management* 15(6), 1161–1189. doi:10.1142/S1363919611003696
- Enkel, E., Bogers, M. & Chesbrough, H. (2020): Exploring open innovation in the digital age: A maturity model and future research directions. *R&D Management* 50(1), 161–168. (Sechs Stufen von Folie 39; die Folie nennt 2022.)
