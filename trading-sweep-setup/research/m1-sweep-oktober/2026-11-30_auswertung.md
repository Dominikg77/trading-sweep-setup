# Auswertung · M1 Sweep Oktober · 30.11.2026

Tags: edge, sl, be, news, risk-on-off, uhrzeit, absorption, erschoepfung, fehler, stufe, cash-open

## Meine Einschätzung (Phase 1)
- Etwas mehr als ein Trade pro Tag.
- SL oft sehr klein bzw. 50 fix, der DD war oft kleiner.
- Bei wenigen Ausnahmen hätte ich mit SL ≈ 80 eine höhere Trefferquote erzielt.
- TP fix 400 könnte man erhöhen, wenn es keine Range ist, auf ca. 600.
- Verluste gab es, bei zwei davon war der Footprint zu wenig klar.
- Hypothesen: TQ > 70 % ja · SL 70–80 besser · TP 600 besser · bessere Ergebnisse möglich.
- Überrascht: Trades auch nach 18 Uhr; am Freitag weniger Trades.

## Datenbasis
- TradingOS-Export «Backtest Oktober - November» (exportedAt 2026-11-29), 29 Trades an 19 Tagen, 1.–30.10. Ohne 12.10., 27.10. (kein Entry, B) und 28.10.
- 22 Handelstage im Oktober. Replay im Nachhinein (Obergrenze), keine Live-Daten.
- A/A+ (Export-Rating): n = 21. B: n = 8. Screenshots TradingOS: Gesamtauswertung, Wochentag × Uhrzeit, Risk/News, TP/SL-Simulator (Zahlen stimmen mit meiner Rechnung überein).
- SL zählt immer 50 Ticks (Projekt-Präferenz). `dd`/`tpPossible` nach Konvention im Plan.
- Simulation: TradingOS-Methode (Variante gewinnt, wenn dd < SL und tpPossible ≥ TP; Trades ohne Entscheidung zählen mit dem tatsächlichen Ergebnis). Das ist die günstigste Annahme. Dazu Untergrenze (nicht erreichte Trades = 0 Ticks) und Worst Case (= −SL).

## Hypothesen-Status
| # | Kriterium | Ergebnis | Status |
|---|---|---|---|
| H1a | ≥ 60 % der Tage mit A/A+ | 16 von 22 Tagen (73 %) | ✅ |
| H1b | Klarheit ≥ 80 % | Klarheit nicht erfasst («?» im Log) | ⏳ |
| H3 | TQ > 70 % und Ø CRV > 1.6 (SL 50 / TP 400, A/A+) | 17 von 21 = 81.0 % (Intervall 60–92 %), Ø Gewinn 389 Ticks, CRV 7.8 | ✅ (unter Marcel ≈ 90 %) |
| Edge | ≥ +1.0 R / Trade | +6.1 R (+305 Ticks) A/A+, +5.7 R alle 29 | ✅ (Obergrenze) |
| H2 | SL 70–80 / TP 600 ≥ +0.3 R und Verlustserie nicht länger | SL 80 / TP 600: −0.8 bis +0.3 R (alle 29), Serie 1 statt 3 | ❌ / ⏳ offen, nicht bestätigt |

Mindest-Stichprobe (30 A/A+) nicht erreicht (n = 21): Tendenz, kein Beweis. Plan bleibt `offen`.

## Kurzfazit
Das Setup kommt fast täglich vor (0.95 A/A+ pro Tag, 1.32 inkl. B) und liegt mit 81 % über der Schwelle, aber unter Marcel. Ein weiterer Stop (80) rettet 5 von 7 Verlusten, bringt pro riskierter Einheit aber weniger (R/Trade 4.2–4.5 gegen 5.69 bei SL 50), weil jeder der 22 Gewinner statt 8 R nur 5 R bringt. Ein grösseres Ziel (TP 600) schlägt die Basisvariante in allen Annahmen (R 6.2–7.9), aber nur 22 von 29 Trades erreichten 600 Ticks. Die Verluste häufen sich zwischen 16:00 und 16:20, an der Richtung Long und an ATR ≥ 29; vier von sieben waren laut Log keine Plan-Setups.

## Antworten auf die Standardfragen
**Edge.** 29 Trades: 22 W / 7 L = 75.9 % (58–88 %), Ø Trade +284.7 Ticks, Profit-Faktor 24.6, Summe +8.256 Ticks. A/A+: 81.0 %, +305 Ticks. B: 5 von 8 = 62.5 %, +231 Ticks. Mit CRV 7.8 liegt der Break-even bei ≈ 11 % Trefferquote (Leitfaden: 30–40 % reichen).
**Wann gut.** Short 10 von 11 (90.9 %) gegen Long 12 von 18 (66.7 %). Risk On 5 von 5, Neutral 8 von 10, Off 9 von 14. 16:20–17:00: 9 von 11. Nach 18:00: 3 von 3 (alle A). ATR < 29: 19 von 21 (90 %).
**Wann schlecht.** 16:00–16:20: 5 von 9 (4 Verluste). ATR ≥ 29: 3 von 8. Long bei Risk Off: 4 von 8. Tage mit News-Details: 1 von 5. 23.10.: 3 Verluste hintereinander (−150 Ticks, schlechtester Tag).
**News.** Ohne News 13 von 16 (81.3 %), mit News 9 von 13 (69.2 %). Die 8 Trades «ohne Details» gewannen alle. Mit Details (22., 23., 29.10.): 1 von 5; gegen die News-Richtung 0 von 3, mit der Richtung 1 von 2; Prognose traf zu 2 von 5. n zu klein.
**Risk On/Off.** On 5/5, Neutral 8/10, Off 9/14 (64.3 %). «Mit Risk» (Long bei On / Short bei Off) 8 von 9, «gegen Risk» 6 von 10.
**Stolpersteine.** Retest ohne Ablehnung / Spike-Retest (21.10. T1, 23.10. T1, 23.10. T3), dritter Test der Zone (29.10.), Stop-Run über die Zone (7.10. T1, 15.10. T1), A-Setup mit dd 63 (23.10. T2).
**SL 50 vs. 70/80.** Siehe Tabelle. 22 von 29 Trades (76 %) hatten dd < 50, Median 25. Alle Gewinner dd ≤ 41, alle Verlierer dd ≥ 63 (Lücke 41–63). Verluste: dd 63, 67, 68, 74, 77, 90, 196. SL 70 rettet 3, SL 80 rettet 5, SL 100 rettet 6.
**BE.** Nicht beantwortbar: `dd` ist der Gegenlauf ab Entry bis zum Ziel, die Reihenfolge fehlt. Hinweis: 12 von 22 Gewinnern liefen ≥ 16 Ticks gegen den Entry; 13.10. T2 (dd ≈ 16–25) wäre mit frühem BE ausgestoppt worden.
**Riskante Trades.** 7 Gewinner mit dd 32–41 (nur 9–18 Ticks vom Stop). 8 B-Trades (Leitfaden: B in der Eval auslassen). 5 Trades nach erreichtem Tagesziel 250 Ticks (Plan: No-Go), alle 5 gewannen.
**Uhrzeiten.** 15:30–16:00: 2 Trades (beide B, beide W). 16:00–17:00: 20 Trades, 14 W / 6 L (+5.106 Ticks); davon 16:00–16:20 5 W / 4 L. 17:00–18:00: 4 Trades, 3 W. Nach 18:00: 3 Trades, 3 W (+1.200).
**Wochentag.** Mo 4 Trades / 4 Tage, Di 5 / 4, Mi 6 / 4, Do 7 / 5, Fr 7 / 5 (1.4 pro Tag, wie Do). Nicht weniger am Freitag. Freitag 4 W / 3 L, alle 3 Verluste am 23.10. (Range-Tag, News).
**Typische Fehler.** Entry ohne sichtbare Ablehnung (3 von 7 Verlusten), dritter Test (1), Stop 1 Tick zu knapp (29.10.: Docht −51, Ziel später erreicht).

### SL/TP-Varianten (alle 29, R/Trade = Ticks ÷ SL)
| Variante | TQ (TradingOS) | R/Trade Untergrenze → TradingOS | Ticks/Trade Untergrenze → TradingOS |
|---|---|---|---|
| SL 50 / TP 400 (Ist) | 75.9 % | 5.69 | 285 |
| SL 50 / TP 600 | 75.9 % | 6.17 → 7.90 | 309 → 395 |
| SL 70 / TP 600 | 86.2 % | 5.27 → 6.56 | 369 → 460 |
| SL 80 / TP 400 | 93.1 % | 4.17 → 4.50 | 335 → 360 |
| SL 80 / TP 600 | 89.7 % | 4.86 → 6.03 | 389 → 483 |
Bootstrap (10.000 Ziehungen): Δ R SL 80 / TP 600 gegen Basis: Median +0.32 R, 90-%-Intervall −0.64 bis +1.46 (alle 29); A/A+ Median +0.67, Intervall −0.63 bis +2.21.
Zerlegung (TradingOS-Methode, alle 29): nur SL 80: 4.50 R; nur TP 600: 7.90 R; beide: 6.03 R. In Ticks bringt SL 80 mehr, braucht aber 60 % mehr Risiko pro Trade bei gleicher Grösse.

## Beste Beispiele (Screenshots in Notion unter dem Tag)
- **Setup super erklärt:** 19.10., Trade 1, 16:33 Long: Sweep −132 / 2.040 → +517 / 2.921, Shift über ca. 29728, Retest-Absorption in der Order-Zone, +400, dd 33.
- **Erschöpfung:** 14.10., Trade 1, 16:04 Short: 338er-Order, Delta +211 → +106 → −3 → +89 bei fallendem Volumen, dd 5, ≥ 400 Ticks.
- **Absorption:** 15.10., Trade 2, 18:02 Short: 2.145 / +269 (höchstes Volumen), kein neues Hoch, +400. Dazu 21.10., Trade 2, 16:40: −294 / 2.036, kein neues Tief (Akkumulation nach gescheitertem Retest).
- **Gutes No-Trade:** 27.10. (Sweep −293 / 1.823 ohne Order, Retest-Dochte über der Zone, danach ≈ 1.000 Ticks verpasst: Plan-konform) und 29.10. (dritter Test).

## Erkenntnisse (max. 7)
1. H3 und Edge erfüllt: 81 % bei CRV 7.8 (n = 21, Intervall 60–92 %). Unter Marcel (≈ 90 %).
2. Trefferquote ≠ Ergebnis: SL 80 hebt die Trefferquote von 76 % auf 90 %, senkt aber R/Trade von 5.69 auf 4.2–4.5 (nur SL).
3. TP 600 schlägt TP 400 in allen drei Annahmen (R 6.2–7.9 gegen 5.69), aber nur 22 von 29 Trades erreichten 600 (Median möglich 690).
4. Qualität schlägt Stop-Weite: 4 von 7 Verlusten waren laut Log keine Plan-Setups (Schritt 4 fehlt oder dritter Test).
5. Verluste häufen sich zwischen 16:00 und 16:20 (4 von 9) und an einem Tag (23.10.: 3 hintereinander).
6. Explorative Filter (nicht unabhängig, überlappen sich): Long 6 von 7 Verlusten, ATR ≥ 29 (5 von 7 Verlusten), Risk Off bei Long.
7. Kein Freitag-Effekt: 1.4 Trades pro Freitag, die 3 Freitagsverluste stammen alle vom 23.10.

## Regelvorschläge (Entscheidung bei mir)
- **Regel:** Live bleibt SL 50. **Grund:** SL 80 senkt R pro Trade, H2 nicht bestätigt. **Daten:** n = 29, R 4.2–4.5 gegen 5.69.
- **Regel (Test im November-Replay):** TP 600 oder zweiter Kontrakt als Runner statt fix 400. **Grund:** R 6.2–7.9 gegen 5.69. **Daten:** 22 von 29 erreichten ≥ 600.
- **Regel (bestehende Regel anwenden):** Model A endet nach 2 Verlusten in Folge (Plan: Core Plan). **Grund:** 23.10. mit 3 Verlusten (−150 Ticks). **Daten:** 1 Tag.
- **Testidee:** Zwischen 16:00 und 16:20 nur Entry mit sichtbarer Ablehnung im Footprint. **Daten:** 4 von 9 Verlusten, n klein.
- **Testidee:** ATR ≥ 29 als Warnsignal (Einheit des ATR klären). **Daten:** 3 von 8.
- **Testidee:** Tagesziel 250 Ticks (Plan) gegen TP 400: 5 Zweit-Trades nach einem Gewinner gewannen alle (+2.000 Ticks).

## Offene Fragen / fehlende Felder
- Fehlen im Export: Entry-Preis, Level-Typ, Tagestyp, Delta/Volumen am Sweep, Retest-Variante, Big Orders, fehlender Schritt, Klarheit (überall «?»), Stop-Art, Notion-Link, «nach Plan handelbar».
- 12.10. (nicht gesendet), 27.10. (B, kein Entry, nicht im Export), 28.10. (Zinsentscheid-Tag, keine Daten).
- Rating-Abweichungen Export / Log: 13.10. T1 (Export B, Log A, nicht handelbar), 14.10. (Export A/A, Log A / A−), 23.10. T1 (Export A, Log B), 8.10. (Export WIN, Log nicht gehandelt), 22.10. (Log 2 Entries, Export 1). Log-bereinigt (23.10. T1 als B): 17 von 20 = 85 %.
- 21.10. T2: tpPossible 83 bei tp 400 (Datenfehler?). dd-Lücke zwischen 41 und 63. ATR-Einheit (Ticks oder Punkte, Zeitebene). News-Details erst ab 22.10.
- Frage zur Annahme: Was passiert bei einem TP 600 mit den 7 Trades, die nur 287–557 Ticks erreichten?

## Reflexionsfrage
Vier der sieben Verluste hatten laut deinem Log keine sichtbare Ablehnung oder einen dritten Test. Woran hättest du das live im Footprint erkannt, bevor du eingestiegen wärst?
