# Bid und Ask einfach erklärt

Quelle: «Bid_und_Ask_einfach_erklärt.pdf» (KingSize Trading Mentoring, 12 Seiten, vertraulich, nur für Mentees). Lernmaterial, keine Anlageberatung. Alle Zahlen in den Beispielen sind laut PDF frei erfunden und dienen nur der Erklärung.

**Schwelle: Es gilt der Trading Plan.** Das PDF nennt auf Seite 8 und 9 «ab 85 Kontrakten» für eine fette Order. Im Projekt gilt der Plan: **Big Order ab 60 Kontrakten, an News-Tagen ab 100** (Plan: Execution, Schritt 2). Die 85 aus dem PDF wird nicht verwendet.
Folge für das Beispiel auf Seite 9: Dort steht neben der 150 auch eine 62 beim Ask (27.000,50). Mit der Plan-Schwelle 60 würde auch die 62 zählen. Im PDF gilt sie nicht, weil dort 85 verwendet wird.

## 1. Der Flohmarkt: Bid, Ask und Spread (Seite 2)
- **Bid** = der Preis, den Käufer bieten (das Höchste, was sie zahlen wollen). Beispiel 90 EUR.
- **Ask** = der Preis, den Verkäufer verlangen (das Mindeste, was sie haben wollen). Beispiel 100 EUR.
- **Spread** = die Lücke dazwischen (10 EUR).
- Bid ist immer niedriger als Ask. Einen Handel gibt es erst, wenn einer nachgibt.

## 2. Warten oder sofort nehmen (Seite 3)
| | Limit-Order (warten) | Market-Order (sofort nehmen) |
|---|---|---|
| Idee | In die Schlange stellen, Preis abwarten | Nehmen, was da ist |
| Vorteil | Genau der gewünschte Preis | Sofort drin, klappt immer |
| Nachteil | Preis kommt vielleicht nie, dann kein Trade | Spread und manchmal etwas mehr (Slippage) |

- Beispiel: Bid 90, Ask 100. Sofort kaufen = 100 zahlen. Warten = bei 90 anstellen, nur gefüllt, wenn ein Verkäufer nachgibt.
- **Stop-Loss** = Notbremse beim Broker. Erreicht der Preis ihn, wird daraus ein Sofort-Verkauf (Market). Bei schnellem Markt kann der Fill einige Ticks schlechter sein als der Stop.
- Merke: Sofort kostet etwas. Warten ist billiger, aber nicht sicher.

## 3. Das Orderbuch (Seite 4 und 5)
- Zeigt, wie viele Kontrakte auf jedem Preis warten. Käufer (Bid) unten, Verkäufer (Ask) oben, dazwischen die Lücke von 1 Tick.
- Beispiel Seite 4: bester Ask 27.000,50 (12), bester Bid 27.000,25 (20). 20 Kontrakte sofort kaufen = 12 bei 27.000,50 plus 8 bei 27.000,75. Der Kauf schiebt den Preis hoch, das ist **Slippage**.
- Wer kauft, frisst die Verkäufer von unten nach oben. Wer verkauft, frisst die Käufer von oben nach unten.
- Wird ein Level komplett leergekauft, steht dort eine 0, und der Preis springt zum nächsten Level (Seite 5).
- Der Preis bewegt sich nur, wenn eine Seite leergefressen wird. Je grösser die wartende Zahl, desto schwerer kommt der Preis durch. Eine dicke Order ist wie eine Wand.

## 4. Was ist ein Tick? (Seite 6)
- Beim NQ ist 1 Tick = 0.25 Punkte.
- Wert pro Kontrakt: NQ 1 Tick = 5 $, 10 Ticks = 50 $, 100 Ticks = 500 $. MNQ 1 Tick = 0,50 $, 10 Ticks = 5 $, 100 Ticks = 50 $.
- Beispiel: 1 NQ, Stop 80 Ticks = 400 $ Risiko, Ziel 300 Ticks = 1.500 $.
- Der Spread beim NQ ist normalerweise 1 Tick. Jeder Sofort-Trade kostet also mindestens 5 $. Deshalb lohnen sich Ziele von 300 Ticks, aber nicht von 5 Ticks.

## 5. Footprint und Delta (Seite 7)
- Die Kerze zeigt, wo der Preis war. Der Footprint zeigt, wer gedrückt hat: pro Preisstufe, wie viele Verkäufer sofort zugegriffen haben (Bid) und wie viele Käufer (Ask).
- **Delta = Käufer minus Verkäufer.** Beispiel: 79 − 92 = −13, die Verkäufer waren etwas stärker.
- Delta positiv = Käufer drücken. Delta negativ = Verkäufer drücken. Delta fast null = viel gehandelt, keiner hat gewonnen.

## 6. Absorption: der Riese hinter der Tür (Seite 8)
- Menge drückt von aussen gegen eine Tür, hinter der Tür steht ein Riese (grosse Limit-Orders) und hält sie zu.
- Im Chart: Volumen plötzlich sehr hoch · Delta stark in eine Richtung · auf der Gegenseite steht eine grosse Order (**Plan: ab 60, News-Tage ab 100**) · der Preis kommt trotzdem nicht weiter oder dreht um.
- Je stärker der Druck war, desto wertvoller ist das Signal, wenn der Preis trotzdem abprallt.
- An einem Hoch oder Tief ist so ein Riese ein Hinweis, dass die Bewegung dort zu Ende sein könnte. Es ist ein Hinweis, keine Garantie.

## 7. Wer war stärker? (Seite 9)
- Stärker ist nicht, wer am meisten drückt, sondern wer am Ende den Preis bestimmt.
- Beispiel: Kerze läuft ins H1-Hoch, Delta +253, Volumen sehr hoch, eine fette Order (150) beim Ask, der Preis dreht um. Die Käufer haben mit Market-Orders gedrückt und verloren, der Riese hat alles aufgenommen und gewonnen.
- Das Setup laut PDF: 1. Sweep (H1-Hoch oder -Tief) · 2. Wucht (Delta, Volumen, fette Order) · 3. Shift · 4. Retest zur fetten Order, sie hält · 5. Einstieg gegen die Bewegung, Ziel nächstes Extrem. Am Tief spiegelverkehrt.
- Die genauen Richtwerte stehen im Plan (Delta im Push > 500, min. 250 · Volumen ≥ 2000 pro Kerze · Big Order ab 60 · Stop max. 50 Ticks · Ziel 300–400 Ticks).
- Wenn der Riese mehr Grösse hat als gedacht, läuft der Preis trotzdem durch. Deshalb gibt es den Stop.

## 8. Offene und geschlossene Auktion (Seite 10)
- **Offen (unfertig):** Am Extrem stehen auf beiden Seiten Zahlen. Käufer und Verkäufer haben dort noch gehandelt. Der Preis kommt oft zurück und holt das Hoch (macht die Sache fertig).
- **Geschlossen (fertig):** Am Extrem steht eine **0** (oben beim Ask, unten beim Bid). Oben hat niemand mehr gekauft, unten niemand mehr verkauft. Der Preis muss nicht zurück.
- Merkregel: Zahlen auf beiden Seiten = noch offen. Eine 0 am Extrem = fertig.

## 9. Innere und äussere Liquidität (Seite 11)
- Liquidität = dort stehen viele Orders. Grosse Spieler brauchen solche Stellen, um ihre Menge zu füllen, ohne den Preis zu verschieben.
- **Äussere Liquidität** = am Rand (Hoch und Tief der Range). Dahinter liegen die Stops der anderen. Fährt der Preis über das Hoch, lösen diese Stops aus, und Grosse haben genug Gegenseite.
- **Innere Liquidität** = in der Mitte: kleine Hochs und Tiefs, Lücken (FVGs), Preise mit viel Volumen.
- Im Setup: Der Preis holt den Zaun (H1-Hoch/-Tief) · dort steht der Riese · der Preis dreht, die Auktion ist dort geschlossen · Einstieg gegen die Bewegung, Ziel nächstes Extrem.

## 10. Wie handelst du damit? (Seite 12)
Drei Fragen vor jedem Trade:
1. **Warten (Limit) oder sofort (Market)?** Auch beim Warten gibt es eine Schlange: Berührt der Preis das Level nur gerade so, waren vielleicht andere vor dir.
2. **Wo ist die Notbremse?** Der Stop wird zum Sofort-Verkauf, ein paar Ticks Slippage einplanen. Bei Cash-Open und News: grössere Lücken, mehr Slippage.
3. **Was kostet der Trade?** Spread (meist 1 Tick), Slippage und Gebühren. **Pauschal 3 Ticks pro Trade.** Bei 300–500 Ticks Ziel okay, bei 20 Ticks Ziel frisst es dich auf.

Checkliste: Bid, Ask, Spread kennen · Limit oder Market klar · Stop = Notbremse mit Slippage · Delta und Footprint als Hinweis, nicht als Garantie · in Ticks reden und rechnen.

## Abgleich mit Plan und Leitfaden
- ⚠️ Big Order: PDF 85, Plan **60** (News ab 100). Plan gilt.
- ✅ Absorption (Seite 8, 9): entspricht dem Leitfaden «Die zwei Retest-Varianten» und «Bubbles lesen».
- ✅ Die 5 Schritte (Seite 9): entsprechen den 5 Schritten im Plan. Das PDF nennt «Wucht» als eigenen Schritt, der Plan fasst ihn in den Sweep (Schritt 2).
- ➕ Ergänzt gegenüber Plan und Leitfaden: Orderbuch und Slippage, Limit gegen Market, offene und geschlossene Auktion, pauschal 3 Ticks Kosten pro Trade.
- ✅ Ziel «nächstes Extrem» passt zu Plan «300–400 Ticks bzw. nächstes Level».
