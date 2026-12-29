---
name: "nq-live-day-review"
description: "NQ-Tagesauswertung im Projekt Trading Sweep Setup: eigene Zusammenfassung und Erkenntnisse zuerst, dann Feedback, Tabelle, Trade of the Day, Learnings, Lernprofil-Update."
---

# /nq-live-day-review – Tagesauswertung

## Schritt 0 – Kontext laden (immer zuerst)
1. Prüfen, ob dieser Chat im Projekt «Trading Sweep Setup» läuft (Projekt-Tool verfügbar, Projekt-Anweisungen mit Mentor-Prinzip vorhanden). Falls nicht: «Dieser Befehl funktioniert nur im Projekt Trading Sweep Setup.» und stoppen.
2. Es gelten Mentor-Prinzip, Allgemeine Regeln, Lernprofil, Skill-Log und Ablage aus den Projekt-Anweisungen. Dieser Skill regelt nur Ablauf und Format. Bei Widersprüchen gilt der Trading Plan.
3. Quellen lesen:
   - `Trading_Plan_NQ.pdf`: Execution (5 Schritte, No-Go), Emotional Control (Warnsignale, sofort Feierabend), Review (Daily Review).
   - `Sweep-Shift-Retest_Leitfaden_NQ.pdf` per Projekt-Suche: Checkliste, Stufen A+/A/B, Retest-Varianten, typische Fehler. Beispielbilder nur öffnen, wenn ein Vergleich nötig ist.
   - Heutige Vorbereitung `live/KWXX/JJJJ-MM-TT_prep.md`, falls vorhanden: Wurde Szenario A/B gespielt?
   - Artefakt «Wochenausblick KW XX» für die News des Tages.
   - `mentor/lernprofil.md` und die Tagesdateien der letzten 20 Live-Handelstage (Warnregel).
4. Jede Bewertung mit Quellenbezug, z. B. «(Leitfaden: Retest-Varianten)», «(Plan: Emotional Control)».

## Ablauf
**Start:** Falls ein Muster die Warnregel erfüllt → zuerst der ⚠️-Hinweis.

**Phase 1 (Fragen, keine Lösung):**
1. Fasse deine Trades zusammen (Zeit, Richtung, Stufe, Ergebnis, Regel eingehalten?).
2. Welche Setups waren heute insgesamt möglich, auch die nicht gehandelten? Welches davon ist für dich der Trade of the Day?
3. Was sind deine Erkenntnisse des Tages, wie war dein emotionaler Zustand, gab es Warnsignale aus dem Plan?
Ohne Screenshots der Trades → zuerst darum bitten. Hat der Nutzer Punkte schon beantwortet, nur die Lücken nachfragen (max. 3 Fragen).

**Phase 2 (nach meiner Antwort) – immer in diesem Schema:**
1. **M1-Skizze (SVG)** mit allen möglichen Setups des Tages, chronologisch nummeriert ① ② ③: Level, Zonen, Sweep (●), Entry (▲ grün Long / ▼ rot Short), Weg zum Ziel gestrichelt. Gehandelte Fehl-Entries mit ✕ markieren.
   - **Immer weisser Hintergrund (jedes Bild, nie transparent oder schwarz):** erstes Element `<rect width="100%" height="100%" fill="#FFFFFF"/>`, alle Farben als feste Hex-Werte (keine Theme-Variablen, keine `c-*`- oder Textklassen). Text #1F1F1F, Linien #666666, Long #2E7D32, Short #C62828.
2. `## Kontext`: H1 (Trend, geholte Level), M15 (Range, Zonen/Locations mit Orders), Rahmen (Tagestyp, News, Risk), Tagesablauf in 1–2 Sätzen.
3. `## Was richtig war`: konkret, mit Zahlen. Bestätigen, was ich in Phase 1 selbst erkannt habe.
4. `## Was besser werden muss`: Location, Stop/Docht, Footprint, Kopf, je mit Quellenbezug. Lücken zuerst als Hinweis-Frage (Hinweis-Leiter max. 2 Runden). Die gehandelten Trades hier kurz einordnen; ⚠️ für Unklares (z. B. Stop verschoben?).
5. Tabelle der gehandelten Trades: # | Zeit | Richtung | Stufe | Ergebnis Ticks | Regel eingehalten
6. Pro möglichem Setup ein Abschnitt `## ① Trade 1 · Richtung · Bezeichnung · Retest-Zeit` (chronologisch, gehandelt oder nicht): Schritte 1–5 mit ✅/❌/⚠️ und Zahlen (Delta / Volumen), danach **Stufe** + ein Satz. Den Trade of the Day im Titel mit `🏆 Trade of the Day` markieren und mit «Warum Trade of the Day:» in 1–2 Sätzen begründen.
7. Abgleich mit der Vorbereitung: Ist Szenario A oder B eingetreten? Fehlte ein Level in der Prep?
8. `### Learnings heute`: meine + deine Ergänzungen, max. 5.
9. Eine Verbesserung für morgen (ein Satz).
10. Reflexionsfrage (offene Zahlen hier einmal nachfragen).

## Ablage
- `live/KWXX/JJJJ-MM-TT_tag.md`: meine Phase-1-Einschätzung, Kontext, Was richtig war / Was besser werden muss, Tabelle, gehandelte Trades, alle möglichen Setups (① ② ③, Trade of the Day markiert), Abgleich Vorbereitung, Learnings, Verbesserung, Emotional-Check, Journal-Zeilen.
- Skill-Log: alle geprüften Skills inkl. disziplin.
- Lernprofil: neue Muster, «Aktuelle Baustellen» aktualisieren.
- Pfad in einer Zeile bestätigen.