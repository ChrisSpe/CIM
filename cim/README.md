# CIM – Certified Innovation Manager (RUB-Akademie)

Tools, die aus den Kursinhalten der CIM-Fortbildung entstanden sind.

## Tools

| Tool | Modul / Tag | Thema | Beschreibung |
|---|---|---|---|
| [Stage-Gate-Assistent](tools/stage-gate-assistent/) | Modul 1, Tag 3 | Innovationsprozesse (Cooper) | Fragt Projektdaten, Deliverables, Must-/Should-meet-Kriterien und die Gate-Entscheidung ab und erzeugt ein Gate-Protokoll als Markdown. Alte Protokolle lassen sich laden und zum nächsten Gate fortführen. |
| [Bröring-Arbeitsblätter](tools/broering-arbeitsblaetter/) | Bröring: BM-Design für Technologiesysteme | TPM, Value Proposition Canvas, Ecosystem Pie Model | Drei Arbeitsblätter mit Erklärungen ausfüllen, im Layout der Originalvorlagen als PNG/SVG ausgeben, als .md/.json speichern und laden. |
| [Agile-Stage-Gate-Planer](tools/agile-stage-gate-planer/) | Modul 1, Tag 3 | Agile-Stage-Gate-Hybrid (Cooper) | Projekt aufsetzen und Sprint für Sprint führen: Stages, Hypothesen, Sprint-Reviews, Gates, grafische Auswertung und Projektdokument als Markdown. |
| [Cross-Industry-Assistent](tools/cross-industry-assistent/) | Modul 2, Einheit 6 | Cross-Industry Innovation (Enkel & Gassmann) | Führt von der Problemabstraktion über analoge Branchen, kognitive Distanz und Transfer-Fit-Check bis zu Anpassung und 30-Tage-Pilot. Ergebnis: Cross-Industry Innovation Canvas (12 Felder) als PDF, .md, .json, SVG/PNG; laden und weiterbearbeiten. |
| [Maturitätsprofil Open Innovation](tools/maturitaets-profil/) | Modul 2, Einheit 4 | OI-Maturity-Tool (Enkel) | Ist- und Soll-Reife in 21 Kriterien (Klima, Partnerschaftsfähigkeiten, interne Prozesse) mit den Stufenleitern aus Enkel, Bell & Hogenkamp 2011 einschätzen, Spinnendiagramm gegen „wenig reif“ und „reif“ (Folie 45), relevante Lücken mit Maßnahmen. Alle Texte änderbar. Export als PDF, .md, .json, SVG/PNG; laden und weiterbearbeiten. |

## Neues Tool hinzufügen

1. `_vorlage-tool/` nach `tools/<tool-name>/` kopieren.
2. `README.md` ausfüllen, Tool als `index.html` (oder Skript) ablegen.
3. Zeile in der Tabelle oben ergänzen.

## PDF-Export

Alle Tools erzeugen auf Knopfdruck ein PDF direkt im Browser. Dafür werden beim ersten Klick die Bibliotheken [jsPDF](https://github.com/parallax/jsPDF) und [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) (beide MIT) von cdn.jsdelivr.net nachgeladen – dafür ist eine Internetverbindung nötig.
