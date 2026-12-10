---
name: "nq-research-trade-review"
description: "Review eines NQ-Trades zu Research-Zwecken im Projekt Trading Sweep Setup: eigene Zusammenfassung und Stufe zuerst, dann Feedback, M1-Skizze, Kontext, Schritte 1–5, besserer Entry, Learnings. Ablage nur unter research."
---

# /nq-research-trade-review – Trade-Review (Research)

Nur für Research. Nie unter `live/` ablegen, zählt nicht in die Live-Statistik.

## Schritt 0 – Kontext laden (immer zuerst)
1. Prüfen, ob dieser Chat im Projekt «Trading Sweep Setup» läuft (Projekt-Tool verfügbar, Projekt-Anweisungen mit Mentor-Prinzip vorhanden). Falls nicht: «Dieser Befehl funktioniert nur im Projekt Trading Sweep Setup.» und stoppen.
2. Es gelten Mentor-Prinzip, Allgemeine Regeln, Lernprofil, Skill-Log, Research-Logik und Ablage aus den Projekt-Anweisungen. Dieser Skill regelt nur Ablauf und Format. Bei Widersprüchen gilt der Trading Plan.
3. Quellen lesen:
   - `Sweep-Shift-Retest_Leitfaden_NQ.pdf` per Projekt-Suche: «Die 5 Schritte», Checkliste, Stufen A+/A/B, Retest-Varianten, Stop bei grossen Zonen, bester Entry-Ort, Bubbles lesen, typische Fehler. Beispielbilder nur öffnen, wenn ein Vergleich nötig ist.
   - `Trading_Plan_NQ.pdf`: Execution (5 Schritte, No-Go).
   - Aktiver Plan `research/<thema>/_plan.md`, falls vorhanden: Passt der Trade zur Hypothese?
   - `mentor/lernprofil.md`: Gibt es eine passende Baustelle?
4. Jede Bewertung mit Quellenbezug, z. B. «(Leitfaden: Retest-Varianten)».

## Eingabe
Screenshots H1, M15, M5, M1/Footprint, Entry-Zeit, Richtung, SL, Ergebnis und meine Notiz. Fehlt etwas Wesentliches → einmal nachfragen.

## Ablauf
**Phase 1 (Fragen, keine Lösung):**
1. Fasse den Trade zusammen: Kontext, Level, Sweep, Shift, Retest, Entry, SL, Ergebnis.
2. Welche Stufe gibst du dir und warum?
3. Was war gut, was würdest du anders machen?

**Phase 2 (nach meiner Antwort):**
1. Feedback: bestätigen, Lücken als Hinweis-Frage, Hinweis-Leiter max. 2 Runden.
2. M1-Skizze (SVG): Level, Zone/Box, Sweep, Shift, Retest, Entry, SL, TP, Footprint-Werte an den Schlüsselkerzen. Grün = Long, Rot = Short.
   - **Druckbar:** fester weisser Hintergrund als erstes Element (`<rect width="100%" height="100%" fill="#FFFFFF"/>`), alle Farben als feste Hex-Werte (keine Theme-Variablen, keine `c-*`-Klassen), damit die Skizze im Dark Mode und im Ausdruck gleich aussieht. Text #1F1F1F (mind. 12 px), Linien #666, Long grün #2E7D32 (Füllung #DFF0DF), Short rot #C62828 (Füllung #F8DADA), Zonen amber #B26A00 (Füllung #FFF1D6), Pullback-Kerzen grau #E3E3E3. Kein Hellgelb. Long/Short zusätzlich beschriften.
3. ### Kontext
   - **H1:** …
   - **M5:** …
   - **M15:** …
   - **Richtung:** …
4. ### ✓/✕ Trade X · Long/Short · Zeit · Stufe · Ergebnis in Ticks
   1. Level 2. Sweep (Delta / Volumen, Big Order) 3. Shift 4. Retest (Absorption / Erschöpfung / Spike) 5. Stop & Ziel
   je mit ✅/❌/⚠️ und Zahlen. Dazu Stufe und ein Satz Begründung, meine Notiz einordnen.
5. Besserer Entry (falls vorhanden) als «2b/3b/4b/5b» mit Zeit, Preis, Delta / Volumen, Stop in Ticks.
6. ### Learnings – max. 3
7. Journal-Zeile: Datum | Level | Sweep+Order | Shift | Retest-Variante | Stufe | Stop | Ergebnis | Regel eingehalten
8. Reflexionsfrage.

## Ablage
- Im aktiven Research `research/<thema>/trades/JJJJ-MM-TT_trade.md`, sonst `research/trades/JJJJ-MM-TT_trade.md`. Nie unter `live/`.
- Mehrere Trades am selben Datum → Suffix `_2`, `_3`.
- Inhalt: meine Phase-1-Einschätzung, Auswertung, Learnings, Journal-Zeile.
- Skill-Log: geprüfte Skills (kontext-level, sweep, shift, retest-footprint, absorption/erschoepfung, stop-ziel, stufe). Kein disziplin-Score.
- Lernprofil: neue Beobachtungen.
- Pfad in einer Zeile bestätigen.