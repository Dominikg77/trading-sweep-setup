# Research · M1 Replay November

- **Thema-Slug:** m1-replay-november
- **Datum:** 2026-11-30
- **Status:** offen
- **Vorgänger:** `research/m1-sweep-oktober/` (abgeschlossen 30.11.2026, Bewertung im Nachhinein = Obergrenze)

## Ziel / Frage
1. Erkenne ich Sweep → Shift → Retest im Replay **ohne Blick in die Zukunft** und handle es aktiv, Kerze für Kerze ab dem Cash-Open?
2. Hält die Variante **SL 50 fix / TP 600** (V1 aus dem Oktober) auch ohne Zukunft?
3. Bleibe ich dabei ruhig und regelkonform? (Ruhe auf die Probe stellen)

## Anlass (meine Sicht, Phase 1)
- Mehr Daten sammeln, aufbauend auf dem Oktober.
- Ich lade nicht den ganzen Tag, sondern starte erst ab dem Cash-Open. So sehe ich nicht schon im Voraus, wie der Tag läuft.
- Ich handle im Replay aktiv (Order, Stop, Ziel) und spule nicht einfach vor.
- Ich will meine Ruhe auf die Probe stellen.

## Hypothese
**Meine Sicht (Phase 1):** Ich fahre SL 50 / TP 600 mit einer Trefferquote von 75 % und finde ca. 20–30 Trades.

**Geschärft (Phase 2):**
- **H1 Ergebnis:** A/A+, SL 50 fix / TP 600: Trefferquote ≥ 75 %.
- **H2 Ziel:** V1 (SL 50 / TP 600) bringt mehr R pro Trade als die Basis SL 50 / TP 400, gerechnet auf dieselben Trades.
- **H3 Erkennen:** Ich erkenne und handle die A/A+-Setups im Moment. Massgebend sind die Setups, die ich nach dem Handelstag im Rückblick finde.
- **H4 Ruhe:** Ich handle regelkonform, ohne Entry zu früh, ohne Entry ohne Retest, ohne dritten Zonen-Test und ohne Verstoss gegen die Cash-Open-Regel oder die 2-Verluste-Regel.
- **Vergleich:** Alle Kennzahlen stelle ich den Oktober-Zahlen gegenüber (A/A+ 81.0 %, alle 75.9 %, +5.69 R Basis, V1 6.2–7.9 R).

## Erfolgskriterium
| # | Kriterium | Kennzahl | Schwelle |
|---|---|---|---|
| H1 | Trefferquote V1 | WIN / (WIN + LOSS), nur A/A+, nach Plan gehandelt | ≥ 75 % |
| H2 | Ziel-Hebel | R pro Trade V1 − R pro Trade Basis (TP 400), gleiche Trades | > 0 |
| H3 | Erkennungsquote | gehandelte A/A+ ÷ A/A+, die im Rückblick nach dem Handelstag gefunden werden | ≥ 70 % (Vorschlag) |
| H3b | Fehlalarme | Entries, die im Rückblick kein A/A+ sind | ≤ 20 % der Entries (Vorschlag) |
| H4 | Ruhe | regelkonforme Entscheidungen ÷ alle Entscheidungen | ≥ 90 % (Vorschlag) |

- Die Schwellen für H3, H3b und H4 sind Vorschläge des Mentors. Ich passe sie vor dem ersten Replay-Tag an, nicht danach.
- Zur Einordnung: Im Oktober erreichten nur 22 von 29 Trades (75.9 %) überhaupt 600 Ticks, und das im Nachhinein. 75 % mit TP 600 ohne Zukunft ist also ein ehrgeiziges Ziel.
- Live gilt weiterhin der Plan: Stop max. 50 Ticks, Ziel 300–400 Ticks bzw. nächstes Level (Plan: No-Go Risiko). TP 600 wird nur im Replay geprüft.

## Risiko-Management (Replay)
- **SL 50 fix** (wie im Oktober, damit die Zahlen vergleichbar bleiben).
- **TP 600.**
- Filter: Liegt der Retest-Docht mehr als 50 Ticks vom Entry entfernt, kein Trade.
- BE erst nach dem nächsten Gegenhoch bzw. Gegentief.
- **Idee V3 (02.12.2026, nur gerechnet, nicht gehandelt):** SL 40 bei ATR < 25, SL 80 bei ATR ≥ 25, Risiko in $ gleich (Grösse anpassen). Auswertung am Monatsende zusammen mit V1, Basis und V2c. Dafür pro Trade `atr`, `dd` und Docht-Abstand in Ticks erfassen.

## Entry-Regel (Entscheid 02.12.2026)
- **Zeitrahmen: M1.** «Eine Kerze danach» gilt auf M1. S15 bleibt vorerst eine offene Idee und wird nicht gehandelt.
- Ablauf immer gleich: Retest-Kerze schliessen lassen → Schatten an/in der Zone + Absorption/Erschöpfung im Footprint + kein neues Extrem → Entry mit dem Open der nächsten M1-Kerze → Stop hinter den Retest-Docht. Close → Docht > 50 Ticks = kein Trade (Plan: Execution Schritt 4/5; Leitfaden: «erst, wenn die Ablehnung sichtbar ist», «bis der Docht steht»).
- Kein Entry im Schatten der offenen Kerze, kein blindes Limit, nicht auf eine Gegenkerze warten.

## Fokus (aus dem Oktober)
1. Nur Entries mit sichtbarer Ablehnung (Absorption oder Erschöpfung im Footprint), sonst auslassen.
2. Spike-Retest: auf das nächste höhere Tief bzw. tiefere Hoch warten. Kommt keines, kein Trade.
3. Dritter Test der Zone = No-Go. Zählweise (02.12.): Die Sweep-Kerze zählt nicht als Test. Ein Test, der die Zone bricht, zählt.
4. SL fix 50. Liegt der Docht weiter weg, auslassen.
5. 16:00–16:20 und ATR ≥ 29 besonders streng prüfen. Long bei Risk Off kritisch.
6. Nach 18:00 nicht ausblenden (Oktober 3 von 3).
7. BE nur nach dem nächsten Gegenhoch bzw. Gegentief.

## Datenquelle & Zeitraum
- **Zeitraum:** November 2026, alle Handelstage (2.11.–30.11.)
- **Methode (aktiv handeln):** Chart bis 15:30 laden, Level markieren (Vortag, Premarket, H1, Range), dann ab dem Cash-Open Kerze für Kerze im Replay. An wichtigen Stellen (Sweep, Shift, Retest) anhalten, Screenshot machen und notieren: «Was müsste jetzt passieren?» Dann weiterlaufen lassen, den Entry nehmen wie live (SL 50, TP 600) (Leitfaden: Übungsplan, Woche 3–4).
- **Rückblick nach dem Handelstag:** Erst wenn der Tag fertig gehandelt ist, bis zum Ende spulen und alle A/A+-Setups markieren, auch die nicht gehandelten. Vergleich mit den eigenen Trades ergibt H3 und H3b. Kein Vorspulen während des Handels.
- **Erfassung:**
  - **Trarity:** Trades werden automatisch abgelegt.
  - **TradingOS:** Kennzahlen von Hand erfassen (gleiche Felder wie im Oktober), Export als JSON für die Auswertung.
  - Tagestext im Format des Oktobers, Screenshots in Notion.
- **Mindest-Stichprobe nicht erreicht:** ins Replay Dezember verlängern, nicht mit dem Oktober zusammenlegen, weil die Methode eine andere ist.

## Mindest-Stichprobe
- **30 A/A+-Trades.** Bei 30 Trades schwankt die Trefferquote noch um ±15 Prozentpunkte. Der Unterschied zwischen 75 % und 81 % (Oktober) ist damit noch nicht sicher zu trennen.
- Erwartet: 20–30 Trades (Oktober 0.95 A/A+ pro Tag). Unter 30 gelten die Ergebnisse nur als Tendenz.

## Benötigte Felder
**TradingOS (wie Oktober):** `date`, `time`, `direction`, `rating`, `tp`, `tpPossible`, `sl`, `dd`, `crv`, `atr`, `outcome`, `note`, `risk`, `news`
- Konvention `dd` wie im Oktober: maximaler Gegenlauf ab Entry, bis `tpPossible` erreicht ist.
- `tp` = Ergebnis V1 (+600 / −50 / BE).

**Beim Entry notieren (im Moment, wird nicht mehr geändert):**
- Stufe A+ / A / B und Klarheit 1–3
- Retest-Variante: Absorption / Erschöpfung, mit Delta / Volumen
- Wievielter Test der Zone
- Docht-Abstand zum Entry in Ticks (Entry = Open der Kerze nach der Retest-Kerze, M1)
- Ruhe: ruhig / unruhig, Regelbruch ja / nein (welcher)
- Bewusst nicht gehandelt: Setup gesehen, aber kein Entry, mit Grund
- Screenshot mit allem markiert (Level, Sweep, Shift, Retest, Entry, SL, TP)

**Im Rückblick ergänzen:**
- Verpasstes A/A+-Setup: ja / nein
- Erreicht 400 Ticks? Danach zurück bis Einstand? Maximale Ticks (für V1 vs. Basis)
- Tagestyp (Trend / Range / Inside), Level-Typ, Uhrzeit-Fenster, ATR, News, Risk On/Off
- Fehlender Schritt bei B / Verlust

## Relevante Standardfragen
- Edge
- News
- Risk On/Off
- SL 50 (Vergleich mit V2c: ATR ≥ 25 SL 80 / TP 600, und V3: SL 40 / 80 nach ATR 25, nur gerechnet)
- Typische Fehler
- Uhrzeiten (Cash-Open, 16:00–16:20, nach 18:00)

## Risiken / Verzerrungen
- **Replay ≠ live:** kein echtes Geld, Pausen möglich. Die Ruhe im Replay ist eine Obergrenze für die Ruhe live.
- **Erinnerung an den Tag:** Den November habe ich teilweise schon gesehen. Tage, an die ich mich erinnere, markiere ich mit `note: bekannt`.
- **Nachträgliches Korrigieren:** Notizen beim Entry werden nicht mehr geändert.
- **Start ab Cash-Open:** Setups vor 15:30 fallen weg. Für den Vergleich mit dem Oktober filtere ich dort die Trades vor 15:30 heraus.
- **Kleine Stichprobe:** < 30 A/A+ = Tendenz.
- **Schwellen nach dem Blick in die Daten anpassen:** nicht erlaubt. Die Schwellen werden vor Tag 1 fixiert. Neue Stop-Ideen (V3) laufen nur als Rechnung mit, die gehandelte Regel bleibt SL 50.
- **Zwei Erfassungen (Trarity / TradingOS):** Abweichungen zwischen den beiden Tools vor der Auswertung abgleichen.

## Auswertungen
- (noch keine)
