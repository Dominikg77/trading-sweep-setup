# Karten · PDFs «Bid und Ask einfach erklärt» und «Liquidität Market Profile» (E-048 … E-054, 2026-12-19)

App-Dokumente: `decks/nq-orderbuch` (zusatz), `decks/nq-auktion` (zusatz), `decks/nq-absorption-riese`, `decks/nq-kontext-level-liq`, `decks/nq-stop-ziel-kosten` · Notizen: `lernapp/notizen/orderbuch.md`, `auktion.md`, `absorption.md`, `kontext-level.md`, `stop-ziel.md` · Material: `material/bid-ask-einfach-erklaert.md`, `material/liquiditaet-market-profile.md`
Schwelle: Es gilt der Plan: Big Order ab 60, News-Tage ab 100 (nicht die 85 aus dem Bid-und-Ask-PDF).

## orderbuch (zusatz)
### k-ord-001 · qa
**Frage:** Was sind Bid, Ask und Spread?
**Antwort:** Bid = höchster Preis, den Käufer zahlen wollen. Ask = tiefster Preis, den Verkäufer haben wollen. Spread = die Lücke dazwischen, beim NQ normalerweise 1 Tick. Bid liegt immer unter Ask; ein Handel entsteht erst, wenn einer nachgibt.
**Quelle:** PDF Bid und Ask S. 2 und 6 · E-048

### k-ord-002 · qa
**Frage:** Limit-Order gegen Market-Order: Vorteil und Nachteil?
**Antwort:** Limit = warten: genau dein Preis, aber vielleicht nie ein Fill. Market = sofort nehmen: immer drin, zahlt Spread und manchmal Slippage. Entry-Regel bleibt der Plan (kein blindes Limit, Entscheid 02.12.).
**Quelle:** PDF Bid und Ask S. 3 · E-048

### k-ord-003 · qa
**Frage:** Was wird aus einem Stop-Loss, sobald der Preis ihn erreicht?
**Antwort:** Ein Market-Order. Du bekommst den nächsten Preis, der da ist; bei schnellem Markt einige Ticks schlechter als der Stop. Slippage einplanen (Plan: Stop hinter den Docht, max. 50 Ticks).
**Quelle:** PDF Bid und Ask S. 3 und 12 · E-048

### k-ord-004 · qa · Skizze `svg-2026-12-19-orderbuch`
**Frage:** Wann bewegt sich der Preis im Orderbuch?
**Antwort:** Nur wenn eine Seite leergefressen wird. Wer kauft, frisst die Verkäufer von unten nach oben, wer verkauft, die Käufer von oben nach unten. Leere Stufe (0) = der Preis springt zum nächsten Level. Dicke Order = Wand.
**Quelle:** PDF Bid und Ask S. 4 und 5 · E-049

### k-ord-005 · qa
**Frage:** Was ist 1 Tick beim NQ in Punkten und in Dollar?
**Antwort:** 0.25 Punkte = 5 $ pro NQ (MNQ 0,50 $). 50 Ticks Stop = 250 $ pro NQ.
**Quelle:** PDF Bid und Ask S. 6 · E-049

### k-ord-006 · cloze
**Frage:** Delta = {{Käufer minus Verkäufer}}. Bei 79 Käufern und 92 Verkäufern ist das Delta {{−13}}: Die Verkäufer waren etwas stärker.
**Hinweis:** Delta fast null = viel gehandelt, keiner hat gewonnen.
**Quelle:** PDF Bid und Ask S. 7 · E-049

## auktion (zusatz)
### k-auk-001 · qa · Skizze `svg-2026-12-19-auktion`
**Frage:** Woran erkennst du im Footprint eine geschlossene Auktion?
**Antwort:** Am Extrem steht eine 0 (oben beim Ask, unten beim Bid). Dort will keiner mehr hin, der Preis muss nicht zurück. Nur ein Hinweis, kein Entry (Plan: No-Go).
**Quelle:** PDF Bid und Ask S. 10 · E-051

### k-auk-002 · qa
**Frage:** Was bedeutet eine offene Auktion am Extrem einer Kerze?
**Antwort:** Zahlen auf beiden Seiten: Es wurde noch gekauft und verkauft, nichts ist entschieden. Der Preis kommt oft zurück und holt das Extrem noch einmal.
**Quelle:** PDF Bid und Ask S. 10 · E-051

### k-auk-003 · cloze
**Frage:** Zahlen auf beiden Seiten am Extrem = {{offen}}. Eine {{0}} am Extrem = {{fertig}}.
**Quelle:** PDF Bid und Ask S. 10 · E-051

## absorption (kern, `decks/nq-absorption-riese`)
### k-abs-020 · qa · Skizze `svg-2026-12-19-footprint` · Baustelle `absorption`
**Frage:** Wer war stärker: die Käufer mit Delta +253 oder die grosse Order beim Ask?
**Antwort:** Stärker ist, wer am Ende den Preis bestimmt. Käufer drückten (Delta +253, Volumen sehr hoch), 150 beim Ask hielten dagegen, der Preis drehte: Der Riese (Verkäufer) hat gewonnen. Hinweis, keine Garantie; Entry erst nach Shift und Retest.
**Quelle:** PDF Bid und Ask S. 9 · E-050 · Plan: No-Go

### k-abs-021 · qa · Baustelle `absorption`
**Frage:** Woran erkennst du den «Riesen hinter der Tür» (Absorption)?
**Antwort:** Volumen plötzlich sehr hoch · Delta stark in eine Richtung · grosse Order auf der Gegenseite (Plan: ab 60, News-Tage ab 100) · der Preis kommt nicht weiter oder dreht. Hinweis, keine Garantie.
**Quelle:** PDF Bid und Ask S. 8 · E-050 · Plan: Execution, Schritt 2

## kontext-level (kern, `decks/nq-kontext-level-liq`)
### k-lvl-018 · qa
**Frage:** Was ist äussere und was innere Liquidität?
**Antwort:** Äussere = Stops hinter den Extremen (Buy-Stops über dem Hoch, Sell-Stops unter dem Tief), Ziel der Sweeps. Innere = Strukturen innerhalb der Range: Value Area (VAH, VAL), POC, HVN und LVN, kleine Hochs und Tiefs, FVGs.
**Quelle:** PDF Bid und Ask S. 11 · PDF Liquidität Market Profile S. 2 · E-052

### k-lvl-019 · qa
**Frage:** Warum muss der Preis zum Extrem? Wer muss wohin?
**Antwort:** Grosse Verkäufer brauchen Käufer: Buy-Stops über dem Hoch (Stop-Loss der Shorts plus Stop-Buys der Breakout-Käufer), danach fällt der Preis oft. Grosse Käufer brauchen Verkäufer: Sell-Stops unter dem Tief, danach steigt der Preis oft. Muster, keine Garantie.
**Quelle:** PDF Liquidität Market Profile S. 4 · E-052

### k-lvl-020 · qa
**Frage:** Was bedeutet es, solange der Preis im Profil des Vortags handelt?
**Antwort:** Rotation um innere Liquidität, kein Trend. POC und LVN sind Zwischenziele. Erst der Bruch von Vortageshoch oder -tief öffnet die äussere Liquidität.
**Quelle:** PDF Liquidität Market Profile S. 3 · E-053

### k-lvl-021 · qa
**Frage:** Nach dem Bruch des Vortagesextrems: Ablehnung oder Akzeptanz, woran erkennst du es?
**Antwort:** Ablehnung (Sweep): schnelle Rückkehr, Absorption, grosse Orders gegen die Bewegung, Weg VAL → POC Vortag → VAH → anderes Extrem. Akzeptanz: bleibt draussen, baut Volumen auf, neuer Wert und neuer POC draussen, weiter zur nächsten äusseren Liquidität.
**Quelle:** PDF Liquidität Market Profile S. 5 · E-053

## stop-ziel (kern, `decks/nq-stop-ziel-kosten`)
### k-stp-009 · qa
**Frage:** Was kostet ein Trade pauschal, und warum ist ein Ziel von 20 Ticks zu klein?
**Antwort:** Spread (meist 1 Tick) + Slippage + Gebühren, pauschal 3 Ticks. Bei 300 bis 400 Ticks Ziel okay, bei 20 Ticks 15 % des Ziels. Stop = Market-Order, Slippage einplanen.
**Quelle:** PDF Bid und Ask S. 3, 6 und 12 · E-054 · Plan: Execution
