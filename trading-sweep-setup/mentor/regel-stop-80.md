# Aktuelle Regeln (Stand 29.12.2026)

**Einzige gültige Fassung.** Ersetzt ältere Werte in Trading Plan, Projekt-Anweisungen, Leitfaden, Skills und Notizen. Frühere Tage bleiben nach den damaligen Regeln bewertet. (Der Dateiname ist historisch, die Datei enthält alle Regeln.)

## Setup: Sweep → Shift → Retest

| Punkt | Regel | Art |
|---|---|---|
| Level | altes Hoch oder Tief, rausgezoomt. Hochs und Tiefs der letzten 5 Tage und die Sammelzone vor dem Cash-Open einzeichnen | Pflicht |
| Zeitfenster | Level wird zwischen **15:30 und 18:00** geholt | Pflicht |
| Bubble / Big Order | ab **85** Kontrakten, Bid oder Ask, an allen Tagen gleich. 82 ist nicht 85 | Pflicht am Sweep |
| Ort der Order | auf oder hinter dem Level, höchstens **10 Ticks davor** | Pflicht |
| Delta / Volumen am Sweep | Delta > 500 (min. 250), Volumen ≥ 2000 pro M1-Kerze | **optional**, nur Zusatzsignal, kein No-Go |
| Shift | Struktur gebrochen: tieferes Tief nach Hoch-Sweep, höheres Hoch nach Tief-Sweep | **Pflicht** |
| Retest | zurück in die Zone, aus der der Shift kam. Druck, Delta dreht, kein neues Extrem (Absorption oder Erschöpfung) | Pflicht |
| Entry | im **S15**, eine Kerze nach der geschlossenen Dreh-Kerze | Pflicht |
| Stop | hinter dem Extrem des **ganzen Retests**, max. **80 Ticks**. Passt er nicht: kein Trade. Gesetzt wird der gemessene Abstand. Nie verbreitern | Pflicht |
| Order-Template | **kein fester SL 80** im Template (Entscheid 29.12.). Der gemessene Abstand wird vor jedem Klick eingetragen | Pflicht |
| Ziel | **350 Ticks: ganz oder halb raus**, der Rest läuft bis zum alten Hoch / Tief. Mit 1 Micro: ganz raus bei 350 | Pflicht |
| BE | bei **350 Ticks** oder nach dem nächsten tieferen Hoch / höheren Tief, was zuerst kommt | Pflicht |
| Cash-Open | kein Entry, solange die Kerzen > **3× Stop** sind (bei Stop 80 = 240 Ticks) | Pflicht |
| Fed-Tag | Tag mit Zinsentscheid: **kein Trade** | Pflicht |
| Grösse | **1 Micro** für 20 Handelstage | Pflicht |
| Tagesende | 2 Trades · 2 Verluste · ein Regelbruch · ein Trade am Ziel | Pflicht |
| Offener Trade um 18:00 | entscheiden: ganz raus oder Stop nachziehen (nur näher an den Preis, nie weiter weg) | Pflicht |
| Wochenpause | zwei Handelstage hintereinander am Tageslimit (je 2 Verluste): **Rest der Woche frei**, kein Live-Trade | Pflicht |

## Zeitrahmen
Level: H1, M15, Vortage. **Setup und Entry: S15.** M1 dient als Überblick und für die optionalen Delta- und Volumenwerte.

## Stufen
- **A+:** alle Schritte, Order ab 85 am Sweep und am Retest, sauberer Shift.
- **A:** alle Schritte, Order am Sweep, keine am Retest oder ein Schritt knapp.
- **B:** kein Sweep oder keine Order am Level → kein Trade.

## No-Go (ein Punkt reicht)
Kein Shift · keine Order ab 85 am Level · keine sichtbare Ablehnung · Entry am Extrem oder nur wegen einer Bubble · Level bricht ohne Gegenwehr · dritter Test der Zone · Stop > 80 · Kerzen > 3× Stop · Fed-Tag · Level ausserhalb 15:30–18:00 geholt · 5 Minuten vor News · Tag beendet

## Sätze zum Vorlesen
1. **Level:** «Ich bin rausgezoomt. Mein Level ist das alte Hoch / Tief bei …»
2. **Sweep:** «Das Level wurde geholt, der Preis kommt zurück. Order ab 85 am Level: …»
3. **Shift:** «Die Struktur ist gebrochen. Meine Zone ist von … bis …» Vor dem Rücklauf festlegen.
4. **Retest:** «Der Preis ist zurück in meiner Zone. Druck, Dreh, kein neues Extrem.»
5. **Stop und Ziel:** «Mein Stop liegt hinter dem ganzen Retest, … Ticks. Raus bei 350.»

## *Volley (nur Research)
Einstieg direkt nach dem Schluss zurück über das Level, ohne Shift und ohne Retest. **Nie live.** Bedingungen und Zählung: `research/s15-replay-november/_plan.md`, Abschnitt «Sonderregel Volley».

## Verlauf
- 23.12.2026: Stop 80 statt 50. Daten (Research 30.11., n = 29): Trefferquote 76 % → 90 %, R pro Trade 5.69 → 4.2–4.5.
- 24.12.2026: Entry S15, Ziel 300–600, Big Order ab 60, max. 2 Trades, 1 Micro.
- 29.12.2026: nach Abgleich mit «Das Setup 2026» (`material/das-setup-2026.md`): Bubble 85, Ort der Order, Zeitfenster bis 18:00, Fed-Tag, Ziel 350 + Rest, BE bei 350, Delta und Volumen optional, Volley nur Research. Stop 80 und Shift bewusst behalten. Dazu: 18:00-Entscheid bei offenem Trade und Wochenpause nach zwei Tagen am Limit.

## Annahmen (bitte bestätigen)
- «Setup ist im S15»: Sweep, Shift und Retest werden im S15 gelesen, nicht mehr im M1.
- Die Order ab 85 am Sweep ist Pflicht, weil Delta und Volumen optional sind.
- «ab 100 starkes Signal» entfällt, es gibt nur noch die Schwelle 85.
- Zeitfenster gilt für das Holen des Levels, der Entry darf später kommen.
- «Tageslimit» für die Wochenpause heisst 2 Verluste am Tag, weil kein Betrag festgelegt ist.
- Offen: Was gilt, wenn ein altes Level näher als 350 Ticks liegt?
