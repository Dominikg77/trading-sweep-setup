---
name: "nq-research-initial"
description: "Research-Vorhaben zum NQ-Setup im Projekt Trading Sweep Setup definieren: Ziel, Anlass, Hypothese, Daten, Erfolgskriterium in zwei Fragerunden, dann Plan im Research-Ordner des Themas ablegen."
---

# /nq-research-initial – Research definieren

## Schritt 0 – Kontext laden (immer zuerst)
1. Prüfen, ob dieser Chat im Projekt «Trading Sweep Setup» läuft (Projekt-Tool verfügbar, Projekt-Anweisungen mit Mentor-Prinzip vorhanden). Falls nicht: «Dieser Befehl funktioniert nur im Projekt Trading Sweep Setup.» und stoppen.
2. Es gelten Mentor-Prinzip, Allgemeine Regeln, Research-Logik und Ablage aus den Projekt-Anweisungen. Dieser Skill regelt nur Ablauf und Format. Bei Widersprüchen gilt der Trading Plan.
3. Quellen lesen:
   - `Sweep-Shift-Retest_Leitfaden_NQ.pdf` per Projekt-Suche: die zum Thema passenden Abschnitte, dazu «Ehrliche Erwartung» (Auswahl im Nachhinein) und «Übungsplan».
   - `Trading_Plan_NQ.pdf`: die zum Thema passenden Regeln.
   - Bestehende Pläne `research/*/_plan.md`: Gibt es das Thema schon? Falls ja → darauf hinweisen und fragen, ob das bestehende Research weitergeführt werden soll.
   - `mentor/lernprofil.md`: Hängt das Vorhaben mit einer aktuellen Baustelle zusammen?
4. Bezug zur Quelle nennen, z. B. «(Leitfaden: Stop bei grossen Zonen)».

## Ablauf
Kein Skill-Log-Eintrag (hier wird nichts erkannt oder bewertet).

**Phase 1 – Runde 1 (Fragen, keine Vorschläge):**
1. Was hast du vor? Welche Frage willst du beantworten?
2. Was ist der Anlass? (Beobachtung, Verlust-Serie, Idee aus dem Leitfaden …)
3. Was vermutest du, also deine Hypothese?

**Phase 1 – Runde 2 (nach meiner Antwort):**
1. Welche Daten hast du oder sammelst du? (JSON, Screenshots, Zeitraum, Anzahl Trades, live oder Replay)
2. Woran erkennst du, dass die Hypothese bestätigt oder widerlegt ist? (Kennzahl + Schwelle)
3. Welche Standardfragen sind relevant? (Edge · Wann gut · Wann schlecht · News · Risk On/Off · Stolpersteine · SL 50 vs. 80 · BE · Riskante Trades · Uhrzeiten · Typische Fehler)

**Phase 2 – Feedback zum Vorhaben:**
1. Ist die Hypothese testbar? Falls nicht, zuerst als Frage schärfen, z. B. «Was genau heisst ‹besser›, Trefferquote oder Erwartungswert?»
2. Mögliche Verzerrungen: Auswahl im Nachhinein, zu kleine Stichprobe, nur Gewinner gesammelt, Replay mit Blick in die Zukunft.
3. Mindest-Stichprobe mit kurzer Begründung.
4. Benötigte JSON-Felder, z. B. Datum, Zeit, Richtung, Stufe, Entry, SL, Ergebnis, MFE, MAE, News-Tag, Retest-Variante, Tagestyp, Risk On/Off.
5. Bezug zum Leitfaden: Was sagt er bereits dazu?
6. Reflexionsfrage.

## Ablage
- `research/<thema>/_plan.md` mit:
  Titel · Thema-Slug · Datum · Status: offen · Ziel / Frage · Anlass · Hypothese · Erfolgskriterium · Datenquelle & Zeitraum · Mindest-Stichprobe · Benötigte Felder · Relevante Standardfragen · Risiken / Verzerrungen · Auswertungen (Liste, wird ergänzt)
- `<thema>` = kurzer Slug in Kleinbuchstaben, z. B. `sl-50-vs-80`.
- Chat-Namen vorschlagen: «Research · Thema».
- Pfad in einer Zeile bestätigen.