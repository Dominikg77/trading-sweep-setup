# Erkenntnisse M1 Sweep Oktober und Fokus für das November-Replay · 30.11.2026

Basis: `2026-11-30_auswertung.md` (n = 29, A/A+ = 21, Replay im Nachhinein = Obergrenze) und `2026-11-30_auswertung-idee-atr-split.md`. Tags: edge, sl, fehler, stufe, uhrzeit, risk-on-off, cash-open

## Entscheidung für November
**SL 50 bleibt, TP wird auf 600 Ticks erhöht** (Variante V1). Im Replay und bei der Erfassung gilt: Stop immer 50 Ticks, Ziel 600 Ticks (oder nächstes Level, falls vorher). Hinweis: Der Plan nennt Ziel 300–400 Ticks bzw. nächstes Level. TP 600 ist eine bewusste Abweichung, die im Replay geprüft wird. Live ändert sich erst etwas, wenn das Replay es bestätigt.

## Die klare Erkenntnis
**Das Setup funktioniert im Nachhinein (81 % bei A/A+, Ø CRV 7.8, +6.1 R pro Trade). Verloren wird nicht durch den Stop, sondern durch Trades ohne sichtbare Ablehnung am Retest.** 4 von 7 Verlusten waren laut Log keine Plan-Setups (Schritt 4 fehlt oder dritter Test). Ein weiterer Stop (SL 80) hebt die Trefferquote von 76 % auf 90 %, bringt pro riskierter Einheit aber weniger (R 4.2–4.5 gegen 5.69). Das grössere Ziel (TP 600) hat den grösseren Hebel (R 6.2–7.9).

## Zahlen in Kurzform
| Thema | Ergebnis |
|---|---|
| Häufigkeit | 16 von 22 Tagen mit A/A+, 0.95 A/A+ pro Tag |
| Trefferquote | A/A+ 17 von 21 = 81 % (Intervall 60–92 %), alle 29 = 75.9 % |
| Short / Long | 10 von 11 / 12 von 18, 6 von 7 Verlusten waren Long |
| 16:00–16:20 | 4 Verluste in 9 Trades, sonst 3 in 20 |
| ATR ≥ 29 | 3 von 8, ATR < 29 19 von 21 (explorativ) |
| SL 80 allein | rettet 5 von 7 Verlusten, R pro Trade sinkt |
| TP 600 | R 6.2–7.9 gegen 5.69, 22 von 29 erreichten ≥ 600 |
| ATR > 25: SL 80 / TP 600 | R 5.95 gegen 3.91 (n = 11), Kombi mit SL 50 darunter: R 6.2–7.3, Verlustserie 1 statt 3 |

## Varianten-Vergleich (alle 29 Trades, gleiches Risiko ca. 200 $ pro Trade)
8 MNQ bei SL 50, 5 MNQ bei SL 80. MNQ = 0.50 $ pro Tick. Werte: Worst Case – Untergrenze – TradingOS-Methode. Ohne Kommission und Slippage.
| Variante | Total | Max. Drawdown | Längste Verlustserie | R pro Trade |
|---|---|---|---|---|
| Basis: SL 50 / TP 400 | 30'200 – 30'600 – 33'024 $ | 600 $ | 3 | 5.2 – 5.7 |
| **V1: SL 50 / TP 600 für alle (gewählt)** | 35'800 – 37'000 – 45'824 $ | 600 $ | 3 | 6.2 – 7.9 |
| V2: ATR ≥ 25: SL 80 / TP 700 (5 MNQ), sonst SL 50 / TP 500 | 34'000 – 35'200 – 41'699 $ | 200 – 400 $ | 1–2 | 5.9 – 7.2 |
| V2c: wie V2, aber TP 600 bei ATR ≥ 25 | 35'400 – 36'200 – 41'824 $ | 200 – 400 $ | 1–2 | 6.1 – 7.2 |
- V1 gegen Basis bei gleicher Grösse: +5'600 bis +12'800 $, gleicher Drawdown (600 $) und gleicher schlechtester Tag (−600 $, 23.10.).
- A/A+ allein (21 Trades): Basis 22'800 – 23'200 – 25'624 $, V1 27'000 – 28'000 – 35'224 $.
- Preis von V1: bester Tag 4'800 $ statt 3'200 $, 13–14 Tage über 2'000 $ (jeder Gewinner bei 8 MNQ = 2'400 $). Nur 22 von 29 Trades erreichten 600 Ticks. Mit 8 MNQ und TP 600 liegt ein Tag mit einem Gewinner exakt auf dem Tageslimit von ca. 2'400 $ (Leitfaden: Konsistenzregel), zwei Gewinner darüber.
- V2/V2c: halber Drawdown, kürzere Verlustserie, aber SL 80 (gegen den Plan, Plan: No-Go Risiko) und ATR-Grenze auf nur 12 Trades gestützt (Anpassung an die Daten).

## Beispiel-Trades: was nicht gut war
1. **21.10. Trade 1 · 16:09 Long · B · −50 (dd 196).** Spike-Retest vor dem eigentlichen Retest: −423 / 2.481 und −271 / 3.213, 350 Ticks in 2 Kerzen nach unten. Keine Ablehnung sichtbar. Achten auf: erst sehen, dass die Verkäufer aufgefangen werden. Der bessere Entry war Trade 2 um 16:40 nach der Akkumulation (−294 / 2.036, kein neues Tief, +400).
2. **23.10. Trade 1 · 16:19 Long · −50 (dd 74).** Retest direkt nach fetter Gegen-Order (−461 / 283 Verkäufer), keine Ablehnung, Markt drückt rein. Inside Day mit News (Retail Sales), Risk Off 26. Achten auf: Order allein ist kein Retest, die Ablehnung muss danach kommen.
3. **23.10. Trade 3 · 17:35 Short · B · −50 (dd 77).** «Footprint gar nichts zu sehen», der Preis lief nur zur Order. Dritter Verlust des Tages (−150 Ticks, schlechtester Tag). Achten auf: Der Plan beendet Model A nach 2 Verlusten in Folge, hier fiel der Trade nach dem zweiten Verlust.
4. **29.10. 16:53 Long · B · −50 (dd 90).** Dritter Test derselben Zone (Plan: No-Go). −502 / 3.206 war ein aggressiver Push, keine Erschöpfung. Der Stop wurde um 1 Tick getroffen (Docht −51), das Ziel kam danach. Tag nach Core PCE, ATR 34. Achten auf: Zonen-Tests zählen.
5. **7.10. Trade 1 · 16:03 Long · A · −50 (dd 68).** Regelkonformer Verlust: Stop-Run bis 31192.5 knapp unter H1, Risk Off 21. Achten auf: Liegt der Docht genau auf einem offensichtlichen Level (H1), wird der Stop dort eher geholt.
6. **15.10. Trade 1 · 16:17 Long · A− · −50 (dd 67).** Fake bis ca. 29767.5, den Stop um 10–13 Ticks verfehlt. ATR 38, Risk Off 26.5. Achten auf: hoher ATR bedeutet grössere Dochte.
7. **23.10. Trade 2 · 16:35 Long · A− · −50 (dd 63).** Sauberes Bild, aber «SL reicht hier nicht aus» an einem Range-Tag mit News.

Zum Vergleich gut: 19.10. Trade 1 (16:33 Long, Absorption in der Order-Zone, +400, dd 33), 14.10. Trade 1 (16:04 Short, Erschöpfung an der 338er-Order, dd 5), 15.10. Trade 2 (18:02 Short, Absorption 2.145 / +269, +400). Screenshots liegen in Notion unter dem jeweiligen Tag.

## Worauf ich im November mehr achte
1. **Schritt 4 zuerst:** Sehe ich Absorption (hohes Volumen, kein neues Tief/Hoch) oder Erschöpfung (Delta und Volumen fallen)? Ohne sichtbare Ablehnung kein Entry, ich warte auf das höhere Tief oder die Akkumulation (Plan: No-Go).
2. **Zonen-Tests zählen:** Der dritte Test ist ein No-Go. Ein Push mit Delta über 500 in die Zone ist Aggression, ich warte auf die Ablehnung.
3. **16:00–16:20:** Nach dem Cash-Open und der 16:00-News Spike-Retests erwarten. Nur mit sichtbarer Ablehnung, Kerzen nicht grösser als 3× Stop.
4. **Long bei Risk Off, Range- oder Inside Day und News:** Hier lagen 4 von 7 Verlusten (Long bei Risk Off 4 von 8). Short bei Risk Off: 5 von 6. Explorativ, im Replay prüfen.
5. **ATR notieren:** ATR ≥ 25 bedeutet grössere Dochte. Einheit im Export klären.
6. **Nach 2 Verlusten in Folge:** Model A beenden, 10 Minuten Pause (Plan: Core Plan). 23.10. ist das Beispiel.
7. **Stop hinter den Docht, nicht an die Box-Kante** und die Stop-Ticks pro Setup notieren (Plan: Execution).

## Test im November-Replay (ohne Zukunft, ohne Anpassung)
- Hauptvariante: **SL 50 / TP 600** (V1), 8 MNQ, ca. 200 $ Risiko pro Trade.
- Zum Vergleich mitrechnen (nur Auswertung, keine Entscheidung im Moment des Trades): Basis SL 50 / TP 400 und V2c (ATR ≥ 25: SL 80 / TP 600 mit 5 MNQ, sonst SL 50 / TP 500). Live bleibt SL 50 (Plan: No-Go Risiko), bis H2 im Replay bestätigt ist.
- Pro Trade vor dem Weiterlaufen notieren: Stufe, Klarheit 1–3, Retest-Variante, fehlender Schritt, ATR, wievieltes Mal die Zone getestet wird, Uhrzeit, Tagestyp.
- Für TP 600 zusätzlich erfassen: erreicht der Trade 400 Ticks, und kommt er danach bis zum Einstand zurück (was kostet TP 600 gegen TP 400)? Wie viele Ticks erreicht der Trade maximal?
- Mindest-Stichprobe: 30 A/A+-Trades. Erfolg: Trefferquote A/A+ > 70 %, R pro Trade über der Basis.
- Tageslimit beachten: Bei 8 MNQ und TP 600 ist ein Gewinner 2'400 $.
- Offen: Export/Log-Abweichungen (13.10., 14.10., 23.10. T1), Klarheit nicht erfasst, 12.10. und 28.10. ohne Daten.
