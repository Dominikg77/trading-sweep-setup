# Notizen · Orderbuch & Grundbegriffe

Zusatz-Thema `orderbuch` (Teil 9) · Bezug `absorption`, `stop-ziel`, `sweep` · Volltext: `material/bid-ask-einfach-erklaert.md`

## 2026-12-19 · Bid, Ask, Spread, Limit und Market, Stop-Loss
**Quelle:** PDF «Bid und Ask einfach erklärt» (KingSize Trading Mentoring), S. 2–3 und 12
**Originaltext:** Zusammenfassung des PDF (Wortlaut nicht übernommen, Volltext in `material/bid-ask-einfach-erklaert.md`).
**Kern:**
- Bid = höchster Preis, den Käufer zahlen wollen. Ask = tiefster Preis, den Verkäufer haben wollen. Spread = Lücke dazwischen (beim NQ normalerweise 1 Tick). Bid liegt immer unter Ask; ein Handel entsteht erst, wenn einer nachgibt.
- Limit-Order = warten: genau der gewünschte Preis, aber vielleicht nie gefüllt. Market-Order = sofort nehmen: immer gefüllt, kostet Spread und manchmal Slippage. Merke: Sofort kostet etwas, warten ist billiger, aber nicht sicher.
- Ein Stop-Loss ist eine Notbremse beim Broker. Wird er erreicht, wird daraus ein Market-Order. Der Fill kann bei schnellem Markt einige Ticks schlechter sein als der Stop (Cash-Open, News: mehr Slippage).
- Beispiel: Bid 90, Ask 100. Sofort kaufen = 100 zahlen.
**Abgleich:**
- ➕ Bid/Ask/Spread, Limit gegen Market und Stop als Market stehen nicht in Plan und Leitfaden.
- ✅ Plan: Stop hinter den Retest-Docht, max. 50 Ticks. Der Hinweis auf Slippage ergänzt das (Plan: Execution).
- ⚠️ Plan: kein blindes Limit (Entscheid 02.12., vgl. E-042). Das PDF erklärt Limit nur als Orderart, nicht als Entry-Regel. Plan gilt.
**Bilder:** –
**Eingang:** E-048

## 2026-12-19 · Orderbuch, Tick und Delta
**Quelle:** PDF «Bid und Ask einfach erklärt», S. 4–7
**Originaltext:** Zusammenfassung des PDF (Wortlaut nicht übernommen). Zahlen im PDF sind laut PDF frei erfunden.
**Kern:**
- Das Orderbuch zeigt pro Preisstufe, wie viele Kontrakte warten. Beispiel: bester Ask 27.000,50 (12), bester Bid 27.000,25 (20). 20 Kontrakte Market-Kauf = 12 bei 27.000,50 und 8 bei 27.000,75. Der Kauf schiebt den Preis hoch (Slippage).
- Der Preis bewegt sich nur, wenn eine Seite leergefressen wird (die Stufe steht dann auf 0). Je grösser die wartende Zahl, desto schwerer kommt der Preis durch: eine dicke Order ist eine Wand.
- Tick: NQ 1 Tick = 0.25 Punkte = 5 $ (MNQ 0,50 $). 50 Ticks Stop = 250 $ pro NQ.
- Footprint: pro Preisstufe, wie viele Verkäufer (Bid) und wie viele Käufer (Ask) sofort zugegriffen haben. Delta = Käufer minus Verkäufer. Beispiel 79 − 92 = −13: Verkäufer etwas stärker. Delta fast null = viel gehandelt, keiner gewinnt.
**Abgleich:**
- ✅ Plan: «Delta im Push über 500 (mindestens 250)», Abstände in Ticks (Plan: Execution, Allgemeine Regeln).
- ➕ Orderbuch-Mechanik, Slippage, Tick-Werte in Dollar stehen nicht in Plan und Leitfaden.
**Bilder:** Skizze `svg-2026-12-19-orderbuch` (Orderbuch-Treppe, Schema).
**Eingang:** E-049
