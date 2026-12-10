---
name: "nq-research-full-review"
description: "Daten zum aktiven NQ-Research im Projekt Trading Sweep Setup auswerten: eigene Sicht zuerst, dann Auswertung per Code gegen Hypothese und Erfolgskriterium aus dem Plan, Standardfragen, Beispiele, Regelvorschläge."
---

# /nq-research-full-review – Research auswerten

## Schritt 0 – Kontext laden (immer zuerst)
1. Prüfen, ob dieser Chat im Projekt «Trading Sweep Setup» läuft (Projekt-Tool verfügbar, Projekt-Anweisungen mit Mentor-Prinzip vorhanden). Falls nicht: «Dieser Befehl funktioniert nur im Projekt Trading Sweep Setup.» und stoppen.
2. Es gelten Mentor-Prinzip, Allgemeine Regeln, Research-Logik, Skill-Log und Ablage aus den Projekt-Anweisungen. Dieser Skill regelt nur Ablauf und Format. Bei Widersprüchen gilt der Trading Plan.
3. Aktives Research bestimmen (Research-Logik):
   - Plan, der in diesem Chat erstellt oder genannt wurde, sonst der einzige Plan mit Status `offen`.
   - Mehrere offene Pläne → auflisten und fragen.
   - Kein Plan → /nq-research-initial vorschlagen. Mit `-direkt` auch ohne Plan auswerten.
4. Quellen lesen:
   - `research/<thema>/_plan.md` und alle früheren Auswertungen dazu.
   - `Sweep-Shift-Retest_Leitfaden_NQ.pdf` per Projekt-Suche: die zum Thema passenden Abschnitte, dazu Fallbeispiele 18 Tage und «Ehrliche Erwartung».
   - `Trading_Plan_NQ.pdf`: die zum Thema passenden Regeln, wichtige Tage (für News-Einfluss).
   - Bei Bedarf `live/`-Tagesdateien als zusätzliche Datenquelle, getrennt von Replay-Daten ausweisen.
5. Jede Aussage mit Quellenbezug, z. B. «(Leitfaden: Tag 17)», «(Daten: n = 24)».

## Eingabe
JSON (Trade-Daten / Auswertungen), Text, PDF, Screenshots oder Link. JSON vollständig einlesen, Felder gegen «Benötigte Felder» im Plan prüfen und fehlende nennen.

## Ablauf
**Phase 1 (Fragen, keine Ergebnisse verraten):**
1. Fasse in eigenen Worten zusammen, was du in den Daten erkennst.
2. Stützt das deine Hypothese aus dem Plan? Warum?
3. Was hat dich überrascht?

**Phase 2 (nach meiner Antwort):**
Auswertung mit Code, keine Zahlen schätzen. Jede Aussage mit Beleg und n. Zu dünne Basis → «zu wenig Daten (n = X, Ziel laut Plan: Y)». Abgleich mit Leitfaden: bestätigt ✅ · ergänzt ➕ · widerspricht ❌.
1. Feedback: Welche deiner Vermutungen bestätigen die Daten, welche nicht? Hinweis-Leiter max. 2 Runden.
2. **Hypothese:** bestätigt ✅ · widerlegt ❌ · offen ⏳, gemessen am Erfolgskriterium aus dem Plan.
3. Kurzfazit (3–5 Sätze), bei Folgeauswertungen mit Vergleich zur letzten Auswertung.
4. Antworten auf die im Plan gewählten Standardfragen, je mit Antwort, Beleg und n:
   Edge? (Trefferquote, Ø Ticks, CRV, Erwartungswert) · Wann gut? · Wann schlecht? · News-Einfluss · Risk On / Risk Off · Stolpersteine · SL 50 vs. 80 Ticks (mit MAE) · Ab wann BE? (mit MFE/MAE) · Riskante Trades · Uhrzeiten (vor 15:30 · 15:30–16:00 · 16:00–17:00 · 17:00–18:00 · danach) · Typische Fehler.
5. Diagramme, wo sie mehr zeigen als Zahlen (z. B. Ergebnis pro Uhrzeit, SL-Vergleich), inline im Chat.
6. Beste Beispiele mit Datum, Uhrzeit, Bild und Grund: Setup super erklärt · Erschöpfung · Absorption · optional gutes No-Trade-Beispiel.
7. Erkenntnisse (max. 7) + Regelvorschläge («Regel: … · Grund: … · Daten: …») + Testideen. Ich entscheide über Regeländerungen.
8. Offene Fragen und fehlende Datenfelder.
9. Reflexionsfrage.

## Ablage
- `research/<thema>/JJJJ-MM-TT_auswertung.md`: meine Phase-1-Einschätzung, Datenbasis (n, Zeitraum, live/Replay), Hypothesen-Status, Kurzfazit, Antworten, Beispiele, Erkenntnisse, Regelvorschläge, offene Fragen.
- Tags aus: edge, sl, be, news, risk-on-off, uhrzeit, absorption, erschoepfung, fehler, stufe, cash-open
- Im Plan unter «Auswertungen» verlinken (Datum, n, Hypothesen-Status).
- Hypothese klar entschieden und Mindest-Stichprobe erreicht → fragen, ob der Plan auf `abgeschlossen` gesetzt werden soll.
- Skill-Log: nur Skills, die beim Lesen der Daten wirklich geprüft wurden.
- Pfad in einer Zeile bestätigen.