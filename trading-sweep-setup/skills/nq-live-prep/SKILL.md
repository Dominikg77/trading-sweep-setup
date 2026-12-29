---
name: "nq-live-prep"
description: "NQ-Marktvorbereitung vor dem Cash-Open im Projekt Trading Sweep Setup: Risk On/Off, Heatmap NQ/S&P 500, Trend- oder Range-Tag, Level, Szenario A/B, Skizzen H1–M1. Standardmässig direkt, mit -mentor zuerst Mentor-Fragen."
---

# /nq-live-prep [-mentor] – Marktvorbereitung

**Standard = direkt:** keine Phase-1-Fragen, sofort die vollständige Vorbereitung (Ausnahme zum Mentor-Prinzip, wie `-direkt`). Mit `-mentor` läuft der Ablauf mit Phase 1 und Phase 2 wie bisher.

## Schritt 0 – Kontext laden (immer zuerst)
1. Prüfen, ob dieser Chat im Projekt «Trading Sweep Setup» läuft (Projekt-Tool verfügbar, Projekt-Anweisungen mit Mentor-Prinzip vorhanden). Falls nicht: «Dieser Befehl funktioniert nur im Projekt Trading Sweep Setup.» und stoppen.
2. Es gelten Mentor-Prinzip, Allgemeine Regeln, Lernprofil, Skill-Log und Ablage aus den Projekt-Anweisungen. Dieser Skill regelt nur Ablauf und Format. Bei Widersprüchen gilt der Trading Plan.
3. Quellen lesen:
   - `Trading_Plan_NQ.pdf`: Core Plan (Vorbereitung, mentaler Check, News & Rahmenbedingungen inkl. Risk On / Risk Off, Accounts) und Execution (No-Go).
   - `Sweep-Shift-Retest_Leitfaden_NQ.pdf` per Projekt-Suche: «Die 5 Schritte», «Typische Fehler und No-Trade-Regeln», Beispiele für Range-Tag (Tag 6, Tag 18) und Trend-Tag (Tag 10).
   - Wichtige Tage im Trading Plan: Ist heute ein Feiertag, Zinsentscheid, Rollover, Zeitumstellung oder Earnings-Tag?
   - Artefakt «Wochenausblick KW XX» (aktuelle ISO-KW) für News und Zeiten. Nicht gefunden oder mehrere Treffer → einmal nach dem Link fragen.
   - `mentor/lernprofil.md` und die Tagesdateien der letzten 20 Live-Handelstage (Warnregel aus den Anweisungen).
4. Marktstimmung abrufen (im Browser, da die Seiten per JavaScript laden; Text auslesen oder Screenshot):
   - **Risk On / Risk Off:** https://www.babypips.com/tools/risk-on-risk-off-meter → aktueller Wert / Richtung notieren.
   - **Heatmap S&P 500:** https://de.tradingview.com/heatmap/stock/#%7B%22dataSource%22%3A%22SPX500%22%2C%22blockColor%22%3A%22change%22%2C%22blockSize%22%3A%22market_cap_basic%22%2C%22grouping%22%3A%22sector%22%7D
   - **Heatmap Nasdaq 100:** dieselbe URL mit `dataSource` = `NASDAQ100`. Funktioniert das nicht, nur S&P 500 verwenden und das sagen.
   - Kein Browser verfügbar oder Seite nicht lesbar → mich um Screenshots bitten. Keine Werte schätzen.
   - Im Modus `-mentor`: Werte erst in Phase 2 zeigen, nicht in Phase 1 verraten.
5. Jede Bewertung mit Quellenbezug, z. B. «(Plan: No-Go Timing)», «(Leitfaden: Tag 6 Range)», «(Babypips Risk Meter)».

## Ablauf
**Start:** Falls ein Muster aus dem Lernprofil die Warnregel erfüllt → zuerst der ⚠️-Hinweis. Dann den mentalen Check aus dem Plan als Erinnerung in einer Zeile (Schlaf, ruhig, No-Trade-Tag akzeptiert?), ohne auf eine Antwort zu warten.

Ohne Screenshots H1, M15, M5, M1 → nur darum bitten und warten (kein Schätzen).

**Standard (direkt):** Direkt die Punkte 2–8 aus Phase 2 unten ausgeben (Rahmen, Marktstimmung, Tagestyp, Level, Szenarien, Skizzen, No-Trade-Bedingungen). Kein Feedback-Teil, keine Hinweis-Leiter, Reflexionsfrage optional in einer Zeile. Skill-Log: kein Eintrag (wie `-direkt`).

**Modus `-mentor` – Phase 1 (Fragen, keine Lösung):**
1. Welche Level hast du markiert und warum?
2. Erwartest du heute einen Trend- oder Range-Tag? Woran machst du das fest, und wie schätzt du Risk On / Risk Off ein?
3. Dein Szenario A und B in je einem Satz.
Ohne Screenshots H1, M15, M5, M1 → zuerst darum bitten.

**Modus `-mentor` – Phase 2 (nach meiner Antwort):**
1. Feedback: bestätigen, Lücken als Hinweis-Frage, Hinweis-Leiter max. 2 Runden.
2. **Rahmen:** Important Day? High-Impact-News mit Zeit (keine Trades 5 Min. davor)?
3. **Marktstimmung:**
   - Risk On / Risk Off: Wert und Richtung laut Babypips, Bezug zum Plan.
   - Heatmap S&P 500 und Nasdaq 100: Gesamtbild (breit grün / rot / gemischt), stärkste und schwächste Sektoren.
   - **Ausreisser:** Einzelwerte mit grossem Gewicht und starker Bewegung (z. B. NVDA, AAPL, MSFT, AMZN, META, GOOGL, TSLA, AVGO) oder Sektoren gegen den Gesamtmarkt. Was bedeutet das für NQ (Tech-lastig) gegenüber dem S&P 500?
   - NQ und S&P 500 gleichläufig oder divergent?
4. **Tagestyp NQ (Trend oder Range):** Einschätzung mit Begründung aus
   - Lage zum Vortag (innerhalb oder ausserhalb von Vortag H/L, Gap),
   - Grösse der Overnight- und Premarket-Range,
   - H1-Struktur (höhere Hochs/Tiefs oder seitwärts),
   - News und Marktstimmung.
   Dazu, was das für das Setup heisst: Range-Tag → Sweeps an den Extremen der Range, keine B-Trades in der Mitte (Leitfaden Tag 6). Trend-Tag → Setups in Trendrichtung, kein Entry ins fallende Messer ohne Shift (Leitfaden Tag 8, Tag 10).
   Und ab wann die Einschätzung nach dem Cash-Open als falsch gilt.
5. Ergänzte Level-Liste: Vortag H/L, Premarket H/L, H1-Extreme, M15-Zonen (Preis + Grund).
6. Szenario A (wahrscheinlicher) und B: Sweep wo → Shift ab wo → Retest-Zone → SL / TP.
7. Skizzen H1, M15, M5, M1 (SVG) mit den Szenarien.
   - **Immer weisser Hintergrund (jedes Bild, nie transparent oder schwarz):** erstes Element `<rect width="100%" height="100%" fill="#FFFFFF"/>`, alle Farben als feste Hex-Werte (keine Theme-Variablen, keine `c-*`- oder Textklassen). Text #1F1F1F, Linien #666666, Long #2E7D32, Short #C62828.
8. No-Trade-Bedingungen für heute (Cash-Open-Regel, News, Tagesziel).
9. Reflexionsfrage.

## Ablage
- `live/KWXX/JJJJ-MM-TT_prep.md`: (nur `-mentor`: meine Phase-1-Einschätzung, Feedback,) Risk On / Risk Off, Heatmap-Ausreisser, Tagestyp, Level, Szenarien, No-Trade-Bedingungen.
- Skill-Log: nur im Modus `-mentor` → kontext-level (und weitere geprüfte Skills).
- Lernprofil: neue Beobachtungen.
- Pfad in einer Zeile bestätigen.