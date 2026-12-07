# Research M1 Sweep Oktober · Erkenntnisse, Bilder, AI-Auswertungen, Fragen & Antworten

**Stand:** 30.11.2026 · Plan `_plan.md` Status `offen` · Basis: Export `tradingos-export_2026-11-29.json` (29 Trades, 1.–30.10., ohne 12.10., 27.10., 28.10.), davon 21 A/A+.
**Grenze:** Replay im Nachhinein = Obergrenze (Leitfaden: Ehrliche Erwartung). Die Live-Tauglichkeit prüft das November-Replay.
**Schreibweise:** Preise mit Punkt, Abstände in Ticks, Footprint «Delta / Volumen», Zeiten MEZ.

---

## 1. Erkenntnisse (zuerst lesen)

1. **Das Setup funktioniert im Replay.** 22 W / 7 L = 75.9 % (CI 58–88 %). A/A+: 17 von 21 = 81.0 % (CI 60–92 %). Ø Gewinn 389 Ticks, CRV 7.8, +285 Ticks pro Trade (+5.69 R), Profit-Faktor 24.6. Break-even liegt bei ≈ 11 % Trefferquote (Leitfaden: 30–40 % reichen).
2. **Verluste kommen von Entries ohne sichtbare Ablehnung am Retest.** 4 von 7 Verlusten waren laut Log keine Plan-Setups (Plan: No-Go «Kein Entry ohne sichtbare Ablehnung»).
3. **Short läuft besser als Long.** Short 10 von 11 (90.9 %), Long 12 von 18 (66.7 %). 6 von 7 Verlusten waren Long.
4. **Zeitfenster 16:00–16:20 ist die Schwachstelle.** 4 Verluste in 9 Trades, gegenüber 3 in 20 sonst. Nach 18:00: 3 von 3 gewonnen (1.10. 18:57, 15.10. 18:02, 19.10. 18:17).
5. **Der Stop 50 ist in 22 von 29 Trades nie gefährdet** (dd < 50, Median 25). Alle Gewinner dd ≤ 41, alle Verlierer dd ≥ 63 (Lücke 41–63). Ein breiterer Stop rettet einzelne Verluste, hebt aber den Ertrag pro Risiko nicht.
6. **Das Ziel ist der stärkste Hebel.** 22 von 29 Trades erreichten ≥ 600 Ticks (Median möglich 690). TP 600 bringt R 6.17–7.90 gegenüber 5.69 bei TP 400.
7. **Entscheid für den November-Replay: SL 50 / TP 600 (V1).** Live bleibt SL 50 / TP nach Plan, bis das Replay bestätigt.
8. **Einschränkungen:** Klarheit nicht erfasst; News-Details nur ab 22.10.; ATR-Einheit unklar; 12.10., 27.10. (B, kein Entry), 28.10. (Zinsentscheid) fehlen; Export und Log weichen bei einigen Stufen ab (13.10. T1, 14.10., 23.10. T1, 8.10., 22.10.).

---

## 2. Bilder und Screenshots

### 2.1 TradingOS-Screenshots (aus diesem Chat)
Ich habe sie bei der Auswertung gesehen. Inhalt, soweit für das Research relevant:
- Heatmap und Kennzahlen Gesamt / Long / Short (Trefferquote, Ø Gewinn, Profit-Faktor).
- ATR-Panel (Gruppen nach ATR, Trefferquote pro Gruppe).
- Risk / News (On / Neutral / Off, News ja / nein).
- Equity-Kurve.
- TP/SL-Simulator und Matrix. Der Simulator rechnet mit der «TradingOS-Methode» (tatsächliches Ergebnis); Kontrolle: SL 80 / TP 600 = 13.996 Ticks.
Die Bilddateien selbst liegen nicht im Projekt. Die Zahlen daraus stehen in `2026-11-30_auswertung.md`.

### 2.2 Screenshots pro Handelstag
Die M1-/Footprint-Bilder liegen in Notion und sind für mich nicht zugänglich. Dateinamen pro Tag: `DD.10.2026_H1`, `_M5`, `_M15` (Kontext), `_M1`, `_AI_M1` (Trade-Boxen), `_M1_Foot`, `_M1_Foot_1` / `_2`, `_S15`, `_S15_Foot…`. Die Trade-Dateien (Abschnitt 3) halten die Notizen aus den Charts fest.

### 2.3 Projektdateien als Referenz
- `Long · A4 quer2x.png` und `Short · A4 quer2x.png`: Skizze des Setups mit 5 Schritten, Stufen A+/A/B, «Merke» und No-Go-Liste. **Beste Kurzerklärung des Setups.**
- Leitfaden-PDF: Beispielcharts Tag 2–4 (Seite 10), Tag 8–10 (Seite 13), Tag 14–15 (Seite 16).

---

## 3. Index aller AI-Auswertungen

**Auswertungen und Notizen (30.11.2026)**
- `2026-11-30_auswertung.md`: Hypothesen, Standardfragen, SL/TP-Varianten, Beispiele, Regelvorschläge.
- `2026-11-30_auswertung-idee-atr-split.md`: Idee SL 80 / grösseres Ziel bei hohem ATR.
- `2026-11-30_erkenntnisse-november.md`: Entscheid SL 50 / TP 600, schlechte und gute Beispiele, Fokus für November, Replay-Testplan.
- Diese Datei: Fragen & Antworten.

**Trade-Dateien** (AI-Text unverändert, mit Screenshot-Namen): `trades/2026-10-DD_trade.md` für
01, 02, 05, 06, 07, 08, 09, 13, 14, 15, 16, 19, 20, 21, 22, 23, 26, 27, 29, 30.
Besonders lehrreich: 07.10. (Stop-Run, zweiter Test gewinnt), 13.10. (Stop 65 = No-Go, BE nicht zu früh), 14.10. (Erschöpfung an Order), 15.10. (Stop in der Zone / Absorption), 19.10. (beide Richtungen am selben Tag), 21.10. (Spike-Retest vs. Absorption), 22.10. (News + Risk Off, Runner-Idee), 27.10. (kein Trade, korrekt), 29.10. (dritter Test).

---

## 4. Fragen & Antworten

### Setup klar ein Edge?
Ja, im Replay. 29 Trades: 75.9 %, +285 Ticks/Trade, Profit-Faktor 24.6. Der Wert ist eine Obergrenze (Auswahl im Nachhinein). Ob der Edge live trägt, zeigt erst das November-Replay mit ≥ 30 A/A+-Trades (Plan: n = 21 < 30, H2 offen).

### Wann funktioniert es gut?
- Short: 10 von 11. Risk On: 5 von 5; Neutral: 8 von 10.
- 16:20–17:00: 9 von 11. Nach 18:00: 3 von 3.
- ATR < 29: 19 von 21 (explorativ).
- Klarer Retest: Absorption (hohes Volumen, kein neues Extrem) oder Erschöpfung (sinkendes Delta und Volumen) (Leitfaden: Retest-Varianten).

### Wann schlecht?
- 16:00–16:20: 5 von 9 (4 Verluste).
- ATR ≥ 29: 3 von 8.
- Long bei Risk Off: 4 von 8.
- Tage mit News-Details: 1 von 5.
- 23.10.: drei Verluste hintereinander (−150 Ticks).

### News-Einfluss?
Ohne News 13 von 16 (81.3 %), mit News 9 von 13 (69.2 %). Details nur für 22., 23., 29.10.: 1 von 5; gegen die News-Richtung 0 von 3. Die 8 Trades «ohne Details» gewannen alle. n zu klein für eine Regel. An News-Tagen gilt die Big-Order-Schwelle 100 (Plan).

### Risk On / Risk Off?
On 5/5, Neutral 8/10, Off 9/14 (64.3 %). «Mit Risk» (Long bei On, Short bei Off) 8 von 9, «gegen Risk» 6 von 10. Tendenz, aber klein.

### Stolpersteine?
- Spike-Retest ohne Ablehnung (21.10. T1, 23.10. T1, 23.10. T3).
- Dritter Test der Zone (29.10.).
- Stop-Run über die Zone (7.10. T1, 15.10. T1: Stop lag in der Zone).
- A-Setup mit dd 63 (23.10. T2).

### Initial-SL 80 Ticks besser?
Nein als Einzelmassnahme. SL 80 rettet 5 von 7 Verlusten (SL 70: 3, SL 100: 6), aber die Verluste werden grösser und die Gewinner sind schon bei dd ≤ 41 sicher.
- Bei TP 600 (R pro Trade, TradingOS-Methode): SL 50 = 7.90, SL 70 = 6.56, SL 80 = 6.03.
- Bei TP 400: SL 50 = 5.69, SL 80 = 4.5.
- Bootstrap SL 80/TP 600 gegen Basis: Δ median +0.32 R, 90 %-Intervall −0.64 bis +1.46 → nicht belegt.
- Nutzen von SL 80: weniger Drawdown und kürzere Verlustserien (V2/V2c), nicht mehr R.
- Der Plan sagt Stop max. 50 Ticks; ein längerer Docht = Trade auslassen (13.10.: Stop 65 bleibt No-Go).

### Ab wann klar BE ziehen?
**Aus dem Export nicht beantwortbar:** `dd` ist der Gegenlauf von Entry bis Ziel, die Reihenfolge fehlt. Hinweise aus den Trades:
- 12 von 22 Gewinnern liefen ≥ 16 Ticks gegen den Entry.
- 13.10. T2: Rücklauf bis ~30790 um 16:41, ein früher BE hätte ausgestoppt (eigene Notiz «Nicht zu früh BE»).
- Regel aus der AI-Auswertung vom 13.10.: BE erst, wenn das nächste tiefere Hoch (Short) bzw. höhere Tief (Long) steht.
- 22.10.: Runner mit gemeinsamem Stop über dem letzten tieferen Hoch (~29487), nur als Idee, nicht gehandelt.
→ Replay-Zusatzfeld für November: Wann stand das erste Gegenhoch/-tief? BE-Test mit dieser Regel.

### Welche Trades sind eher riskant?
- 7 Gewinner mit dd 32–41 (nur 9–18 Ticks vom Stop).
- 8 B-Trades (Leitfaden: in der Eval auslassen); 5 von 8 gewannen.
- 5 Trades nach erreichtem Tagesziel 250 Ticks (Plan: No-Go), alle 5 gewannen, bleibt trotzdem No-Go.
- Schlechte Beispiele: 21.10. T1 16:09 (B, dd 196), 23.10. T1 16:19 (dd 74), 23.10. T3 17:35 (B, dd 77), 29.10. 16:53 (dritter Test, dd 90), 7.10. T1 16:03, 15.10. T1 16:17, 23.10. T2 16:35.

### Welche Uhrzeiten?
- 15:30–16:00: 2 Trades (beide B, beide W).
- 16:00–17:00: 20 Trades, 14 W / 6 L (+5.106 Ticks); 16:00–16:20 5 W / 4 L.
- 17:00–18:00: 4 Trades, 3 W.
- Nach 18:00: 3 Trades, 3 W (+1.200 Ticks).
- Freitag: nicht weniger Trades (1.4 pro Tag wie Donnerstag); alle 3 Freitag-Verluste am 23.10.
- Cash-Open-Regel: kein Entry, solange die Kerzen > 3× Stop sind.

### Typische Fehler?
- Entry ohne sichtbare Ablehnung (3 von 7 Verlusten).
- Dritter Test der Zone (1).
- Stop 1 Tick zu knapp (29.10.: Docht −51, Ziel später erreicht).
- Stop in der Order-Zone statt dahinter (15.10. T1).
- Stop an der Box-Kante statt direkt hinter dem Docht (13.10., 14.10.).
- Zu früher BE (13.10.).

### Gute Screenshots

**Setup super erklärt**
- Projektdatei `Short · A4 quer2x.png` / `Long · A4 quer2x.png` (Schema).
- 19.10. T1 Long (+400): Sweep −132 / 2.040 → −81 / 2.267 → +517 / 2.921, Shift ~29728, Retest in die Order-Zone 29757–29770 mit 84 Verkäufern (−382 / 2.098, −23 / 2.113, −360 / 2.616), kein tieferes Tief. Dateien `19.10.2026_M1`, `_AI_M1`, `_M1_Foot`, `_M1_Foot_1`.
- 21.10. T2 Long 16:40: −294 / 2.036 (doppeltes Volumen), kein neues Tief, +400.
- Leitfaden Seite 16 (Tag 14–15).

**Erschöpfungs-Beispiel**
- 14.10. T1 Short, Retest 16:03 an die 338er-Order: Delta +211 → +106 → −3 → +89, Volumen 3.913 → 2.193–2.861, dd 5. Dateien `14.10.2026_M1_Foot`, `_M1_Foot_2`.
- Weitere: 7.10. T2 (drei Wellen mit sinkendem Volumen), 9.10., 16.10., 22.10. (Delta 177 → 94).

**Absorptions-Beispiel**
- 15.10. T2 Short 18:02: Volumen 2.145, Delta +269, kein neues Hoch, Docht bis ~30037.5. Dateien `15.10.2026_M1_Foot`, `_M1_Foot_2`.
- 19.10. T1 (84 Verkäufer, siehe oben).
- 13.10. T2: Delta +305 / 1.677, kleine Kerze mit Schatten, 104 Verkäufer in grüner Kerze.
- 21.10. T2: −294 / 2.036 ohne neues Tief.
- Abgrenzung (15.10.): hohes Volumen und der Preis kommt nicht weiter = Absorption; kleiner werdendes Volumen und Kerzen = Erschöpfung.

### Wieso SL 50 und TP 600?
- **SL 50:** Plan-Regel (max. 50 Ticks). 76 % der Trades hatten dd < 50, alle Gewinner dd ≤ 41. SL 80 hebt R nicht (6.03 gegenüber 7.90 bei TP 600) und die Streuung der Differenz ist gross. Es bleibt auch bei ATR ≥ 25 bei 50 mit mehr Risiko in $ (Größe statt Stopp).
- **TP 600:** 22 von 29 Trades erreichten ≥ 600 (Median möglich 690). R 6.17–7.90 gegenüber 5.2–5.7 bei TP 400.
- **Bei gleichem Risiko (≈ 200 $, 8 MNQ SL 50):** Basis SL50/TP400: 30.200 – 30.600 – 33.024 $ (Worst – Untergrenze – TradingOS), MaxDD 600, Serie 3. V1 SL50/TP600: 35.800 – 37.000 – 45.824 $, MaxDD 600, Serie 3, bester Tag 4.800 $. V2 (ATR ≥ 25: SL 80 / TP 700 mit 5 MNQ, sonst SL 50 / TP 500): 34.000 – 35.200 – 41.699 $, MaxDD 200–400, Serie 1–2. V2c (TP 600 bei ATR ≥ 25): 35.400 – 36.200 – 41.824 $.
- **Warum V1 und nicht V2:** V2 senkt Drawdown und Serie, bringt aber nicht mehr Ertrag. Die ATR-Grenzen (20/25) wurden nach dem Ansehen der Daten gewählt (n = 11–12), also Data-Snooping. V2c wird im Replay mitgerechnet.
- **Abweichung vom Plan:** Das Ziel liegt über 300–400 Ticks. Daher gilt V1 nur im Replay; live bleibt es bei SL 50 und dem Planziel, bis das Replay bestätigt.
- **Tageslimit:** 8 MNQ × 600 Ticks = 2.400 $ pro Gewinner. Konsistenzregel ca. 2.400 $/Tag, keine neuen Trades ab +2.000 $ (Leitfaden).

---

## 5. Fokus für den November-Replay
1. Nur Entries mit sichtbarer Ablehnung (Absorption oder Erschöpfung im Footprint), sonst auslassen.
2. Spike-Retest: auf das nächste höhere Tief / tiefere Hoch warten; kommt keines, kein Trade.
3. Dritter Test der Zone = No-Go.
4. Stop direkt hinter den Docht, nicht in die Zone und nicht an die Box-Kante; passt er nicht in 50 Ticks, auslassen.
5. 16:00–16:20 und ATR ≥ 29 besonders streng prüfen; Long bei Risk Off kritisch.
6. Nach 18:00 nicht ausblenden (3 von 3).
7. BE nur nach dem nächsten Gegenhoch / -tief.

**Replay-Zusatzfelder:** Klarheit (1–3), News-Detail, erreicht der Trade 400 Ticks und kehrt zum Entry zurück?, maximale Ticks, Zeit des ersten Gegenhochs/-tiefs, Stufe aus Export und Log einheitlich.

## 6. Offene Fragen
- Plan-Zeitraum 1.–23.10. oder 1.–30.10.? (Log-Stand veraltet.)
- 12.10., 27.10., 28.10.: nachtragen?
- Stufenabweichungen Export / Log klären.
- 21.10. T2: tpPossible 83 passt nicht zu tp 400.
- ATR-Einheit klären.

## Quellen im Projekt
`Trading_Plan_NQ.pdf`, `Sweep-Shift-Retest_Leitfaden_NQ.pdf`, `2026-11-30_auswertung.md`, `2026-11-30_auswertung-idee-atr-split.md`, `2026-11-30_erkenntnisse-november.md`, `trades/2026-10-*_trade.md`, `tradingos-export_2026-11-29.json`.
