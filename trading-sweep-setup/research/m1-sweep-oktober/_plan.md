# Research · M1 Sweep Oktober

- **Thema-Slug:** m1-sweep-oktober
- **Datum:** 2026-11-29 (korrigiert am selben Tag)
- **Status:** abgeschlossen (30.11.2026)

## Abschluss (30.11.2026)
- Auf Wunsch abgeschlossen. Ergebnis: Edge im Replay ✅ (75.9 % bei 29 Trades, A/A+ 81.0 %, +285 Ticks pro Trade), H1a ✅, H3 ✅, H1b ⏳ (Klarheit nicht erfasst), **H2 ❌/⏳ nicht bestätigt** (SL 80 / TP 600: −0.8 bis +0.3 R gegenüber der Basis).
- Stichprobe: 21 A/A+ < 30 Minimum. Die Ergebnisse gelten nur als Tendenz und als Obergrenze (Auswertung im Nachhinein).
- **Entscheid:** SL bleibt 50, TP 600 (V1) wird im November-Replay getestet. V2c (ATR-Split) läuft zum Vergleich mit. Live gilt weiterhin max. 50 Ticks Stop.
- **Folge-Research:** November-Replay Kerze für Kerze → `research/m1-replay-november/_plan.md` (angelegt 30.11.2026).
- Zusammenfassung mit Fragen & Antworten: `2026-11-30_fragen-und-antworten.md`.

## Ziel / Frage
1. Kommt Marcels Sweep → Shift → Retest im NQ (M1) regelmässig vor, und sind die 5 Schritte im Chart klar erkennbar?
2. Mit welcher Kombination aus SL und TP erzielt das Setup das beste Ergebnis (SL 50 / TP 400 laut Leitfaden vs. SL 70–80 / TP 600)?
3. Eignet sich das Setup als einziges Setup für mich?

## Anlass (meine Sicht, Phase 1)
Ich handle seit Längerem viele Setups, bin aber nicht konstant profitabel. Jetzt will ich mich auf ein einziges Setup konzentrieren, das Setup meines Mentors Marcel. Laut Leitfaden kommt es 1–2× pro Tag vor und hat ein CRV von 1:6 bis 1:8. Marcel erreicht damit ca. 90 % Trefferquote.

## Hypothese (meine Sicht, Phase 1)
- **H1:** Das Setup kommt an den meisten Handelstagen 1–2× vor, und die 5 Schritte lassen sich klar einzeichnen.
- **H2:** Ein weiterer SL (ca. 70–80 Ticks) mit einem TP von 600 Ticks bringt ein besseres Ergebnis als SL 50 / TP 400.
- **H3:** Ich erreiche eine Trefferquote über 70 % bei einem durchschnittlichen CRV über 1.6 (Marcel: ca. 90 %).

## Abgrenzung
- **Dieses Research** prüft die Grundthese im Nachhinein: Ich spule bis zum Tagesende und markiere dann. Es geht darum, ob das Setup überhaupt vorkommt und wie es abschneidet.
- **Folge-Research (November):** Replay Kerze für Kerze ohne Blick in die Zukunft. Dort klären wir, ob ich das Setup live sehe und ruhig einsteigen kann (Leitfaden: Übungsplan, Woche 3–4).

## Erfolgskriterium
Die Trefferquote berechne ich aus `outcome` (WIN / LOSS / BREAKEVEN, BE = `tp` innerhalb ±5). Der Erwartungswert in R (Ergebnis in Ticks geteilt durch den SL in Ticks) dient dazu, SL/TP-Varianten fair zu vergleichen, weil Trefferquote und CRV dort gegenläufig sind.

| # | Kriterium | Schwelle |
|---|---|---|
| H1a | Häufigkeit | an ≥ 60 % der Handelstage mindestens ein A+/A-Setup |
| H1b | Klarheit | ≥ 80 % der A+/A-Setups mit allen 5 Schritten eindeutig eingezeichnet (Klarheit = 3) |
| H3 | Basisvariante SL 50 / TP 400, nur A+/A, nur nach Plan handelbare Setups | Trefferquote > 70 % **und** durchschnittliches realisiertes CRV > 1.6 |
| Edge | gleiche Basisvariante | Erwartungswert ≥ +1.0 R pro Trade |
| H2 | Variante SL 70–80 / TP 600 | Erwartungswert in R mindestens 0.3 R höher als die Basisvariante, und die längste Verlustserie ist nicht länger |

- Referenz: Marcel erreicht ca. 90 %. Liege ich bei 70–90 %, ist die Hypothese bestätigt, aber ich liege unter dem Mentor.
- Die Auswertung im Nachhinein ist eine Obergrenze (Leitfaden: Ehrliche Erwartung). Das November-Replay zeigt, wie viel davon live bleibt.
- Regel bis zum Abschluss: Live gilt weiterhin max. 50 Ticks Stop (Plan: No-Go Risiko). Ein Stop über 50 kommt erst in Frage, wenn H2 hier und im November-Replay bestätigt ist.

## Datenquelle & Zeitraum
- **Zeitraum:** Oktober 2026, 22 Handelstage (1.10.–30.10.)
- **Methode:** pro Tag bis zum Tagesende spulen, Level markieren, alle Setups einzeichnen und in TradingOS erfassen
- **Screenshots:** in Notion
- **Export:** TradingOS-JSON («Backtest Oktober - November»), mit allen Trades am Schluss
- **Tagestext:** pro Tag ein Text im Format des 13.10.: Kontext (Level, Tagestyp, Zonen) und je Trade die 5 Schritte mit ✅ / ⚠️ / ❌, Stop-Ticks, Stufe und Learnings. Die Texte kommen zusammen mit dem Export.

## Mindest-Stichprobe
- **30 Setups (A+/A)**, alle Handelstage des Oktobers.
- Begründung: Bei 30 Trades schwankt die Trefferquote noch um ±15 Prozentpunkte. Mit weniger Trades lassen sich SL/TP-Varianten nicht unterscheiden.
- Unter 30 Setups: Ergebnis nur als Tendenz, das November-Replay abwarten.

## Benötigte Felder
**Schon im Export:** `date`, `time`, `direction`, `rating`, `tp`, `tpPossible`, `sl`, `dd`, `crv`, `atr`, `outcome`, `note`, `risk`, `news`

**Konvention für `dd`:** maximaler Gegenlauf ab Entry, bis `tpPossible` erreicht ist. Bei einem Verlust steht in `tp` −50, `dd` zeigt den tatsächlichen Gegenlauf.
- Simulation: Eine Variante (SL s / TP t) gewinnt, wenn `dd` < s und `tpPossible` ≥ t.
- Die Rechnung ist vorsichtig: Bis zu einem tieferen TP kann der Gegenlauf kleiner gewesen sein.

**Aus dem Tagestext (pro Setup):**
- **Entry-Preis**
- **Level-Typ:** Vortag / Premarket / H1 / Range
- **Tagestyp:** Trend / Range
- **Delta / Volumen am Sweep**
- **Retest-Variante:** Absorption / Erschöpfung
- **Big Orders** am Sweep und am Retest
- **Fehlender Schritt** (bei B-Setups und gescheiterten Setups): 1–5
- **Klarheit 1–3:** Wie eindeutig waren die 5 Schritte eingezeichnet?
- **Stop-Art:** hinter dem Docht / fix
- **Notion-Link** zum Screenshot
- **Nach Plan handelbar:** ja / nein (z. B. «A-Setup, aber nicht handelbar», weil der Stop über 50 Ticks liegt wie am 13.10., Trade 1 mit ≈ 65 Ticks)

Setups mit «nicht handelbar» zählen in der Häufigkeit (H1a) mit, aber nicht in der Trefferquote (H3). Sie zeigen aber, wie oft ein SL über 50 Ticks gebraucht würde (H2).

## Relevante Standardfragen
Alle:
- Edge
- Wann gut / wann schlecht
- News
- Risk On/Off
- Stolpersteine
- SL 50 vs. 70/80
- BE (z. B. 13.10., Trade 2: Rücklauf bis ~30790 um 16:41)
- Riskante Trades
- Uhrzeiten (z. B. Cash-Open)
- Typische Fehler

## Risiken / Verzerrungen
- **Auswahl im Nachhinein:** Weil ich bis zum Tagesende spule, sehe ich Level, Sweep und Ziel schon. Das Ergebnis ist eine Obergrenze. Die Live-Tauglichkeit prüft das November-Replay.

## Auswertungen
- 2026-11-30 · n = 29 (A/A+: 21) · H1a ✅ · H1b ⏳ · H3 ✅ · Edge ✅ · H2 ❌/⏳ nicht bestätigt · [2026-11-30_auswertung.md](research/m1-sweep-oktober/2026-11-30_auswertung.md)
- 2026-11-30 · Idee ATR-Split mit SL-75-Sizing (Ergänzung) · [2026-11-30_auswertung-idee-atr-split.md](research/m1-sweep-oktober/2026-11-30_auswertung-idee-atr-split.md)
- 2026-11-30 · Erkenntnisse November (Entscheid SL 50 / TP 600, Beispiele, Fokus, Replay-Testplan) · [2026-11-30_erkenntnisse-november.md](research/m1-sweep-oktober/2026-11-30_erkenntnisse-november.md)
- 2026-11-30 · Fragen & Antworten, Bilder, Index der AI-Auswertungen · [2026-11-30_fragen-und-antworten.md](research/m1-sweep-oktober/2026-11-30_fragen-und-antworten.md)
- Export abgelegt: `research/m1-sweep-oktober/tradingos-export_2026-11-29.json`
