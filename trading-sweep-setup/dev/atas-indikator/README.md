# NQ Sweep-Shift Detektor (ATAS-Indikator)

Erkennt die **Schritte 1–3** aus «Sweep-Shift-Retest_Leitfaden_NQ» und «Trading_Plan_NQ» auf dem M1-Chart:

1. **Level:** Vortag Hoch/Tief, Premarket Hoch/Tief, Opening Range, H1-Swing-Hochs/-Tiefs
2. **Sweep:** Ein Level wird geholt, der Preis schliesst zurück. Geprüft werden Delta im Push, Volumen und Big Orders.
3. **Shift:** Nach dem Sweep bricht der letzte Swing vor dem Extrem (Schluss).

Schritt 4 (Retest) und 5 (Stop/Ziel) bewertet der Indikator **nicht**. Er schlägt nur eine mögliche Zone vor. Er gibt **keine Entry-Signale**, er markiert, protokolliert und hilft beim Vergleich mit dem eigenen Replay.

> Stand: erste Version, **nicht kompiliert getestet**. Sie wurde nach der ATAS-Entwickler-Doku geschrieben, ohne Zugriff auf die ATAS-DLLs. Rechne beim ersten Build mit 1–3 kleinen Anpassungen (siehe «Beim ersten Build prüfen»).

---

## Installation

1. **.NET SDK** installieren, passend zu deiner ATAS-Version:
   - ATAS auf .NET 10 → .NET 10 SDK (Standard im Projekt)
   - ATAS auf .NET 8 → in `NqSweepShift.csproj` `net10.0-windows` durch `net8.0-windows` ersetzen
   - Prüfen: im ATAS-Ordner die Datei `*.runtimeconfig.json` öffnen, Feld `tfm`
2. In `NqSweepShift.csproj` den Pfad `ATAS_BASE` prüfen:
   - Classic ATAS: `C:\Program Files (x86)\ATAS Platform`
   - ATAS X: `C:\Program Files\ATAS X`
3. Bauen: `dotnet build` (oder in Visual Studio / Rider öffnen)
4. Die `NqSweepShift.dll` aus `bin\Debug\net10.0-windows\` in ATAS laden:
   - Im Indikator-Fenster unten links **«Add custom indicator»**, oder
   - nach `%APPDATA%\ATAS\Indicators` kopieren (ATAS X: `%APPDATA%\ATAS X\Indicators`) und in der Statusleiste neu laden.
   - Im Debug-Build kopiert das Projekt die DLL automatisch nach `%APPDATA%\ATAS\Indicators`.
5. M1-Chart NQ öffnen, **mindestens 3–4 Tage laden** (für Vortag und H1-Levels), Indikator «NQ Sweep-Shift Detektor» hinzufügen.

---

## Was du im Chart siehst

| Element | Bedeutung |
|---|---|
| Blaue Linien | Vortag Hoch/Tief (RTH 15:30–22:00 MEZ) |
| Orange Linien | Premarket Hoch/Tief (18:00 ET Vortag bis Cash-Open) |
| Violette Linien | Opening Range Hoch/Tief (erste 15 Min nach dem Cash-Open) |
| Gelb gestrichelt | H1-Swing-Level, endet automatisch bei der ersten Berührung |
| Label **SWEEP** | Am Extrem des Sweeps: Level, Uhrzeit MEZ, Delta / Volumen, Big Orders, Prüfzeichen |
| Label **SHIFT ↑/↓** | Kerze, die den Swing bricht, mit Delta / Volumen |
| Grüne/rote Linie | Der gebrochene Swing (Referenz für den Shift) |
| Oranges Rechteck | **Vorschlag** für die Retest-Zone: letzte Gegenkerze vor dem Shift. Nur ein Hinweis, nicht die Zone nach Leitfaden |

**Prüfzeichen im Sweep-Label:**
- `Δ✓✓` Delta im Push ≥ 500 · `Δ✓` ≥ 250 · `Δ✗` darunter
- `V✓` mindestens eine Kerze ≥ 2000 Volumen
- `O✓` Big Order ab 60 (News-Tag 100) im Sweep · `O✗` keine · `O?` keine Daten (z. B. im Replay)
- `CO!` Cash-Open-Regel: im Sweep eine Kerze > 3× Stop in den ersten 30 Min → laut Plan kein Entry

Label «Zone xx T > 50»: Die vorgeschlagene Zone ist höher als dein Stop. Der Stop gehört dann hinter den Retest-Docht, kein blindes Limit (Leitfaden: Merke).

---

## Einstellungen (mit Quelle)

| Gruppe | Einstellung | Standard | Quelle |
|---|---|---|---|
| 1 Zeit | Kerzenzeit ist UTC | ja | ATAS-Standard, bei falschen Zeiten umstellen |
| 1 Zeit | Opening Range | 15 Min | eigene Annahme, «CS Hoch/Tief» |
| 1 Zeit | Sweeps suchen bis | 13 Uhr NY = 19:00 MEZ | Oktober: Trades bis ~19:00, Fokus «nach 18:00 nicht ausblenden» |
| 2 Level | Vortag / Premarket / OR / H1 | an | Leitfaden: Level = Vortag, Premarket, Range, H1 |
| 2 Level | H1 Swing-Stärke | 2 | Annahme |
| 2 Level | Level zusammenfassen | 8 Ticks | Annahme |
| 3 Sweep | Schluss zurück innerhalb | 5 Kerzen | Annahme, «holt kurz und kommt zurück» |
| 3 Sweep | Sweep max. Tiefe | 200 Ticks | Annahme, darüber = Ausbruch |
| 3 Sweep | Delta im Push | 250 / 500 | Leitfaden: Delta > 500 (min. 250) |
| 3 Sweep | Volumen | 2000 | Leitfaden: ≥ 2000 pro Kerze |
| 3 Sweep | Big Order | 60, News 100 | Trading Plan (Leitfaden: 85) |
| 4 Shift | M1 Swing-Stärke | 2 | Annahme |
| 4 Shift | Shift max. nach Sweep | 45 Kerzen | Annahme |
| 4 Shift | Shift bei Schluss | ja | Leitfaden: «Struktur bricht» |
| 5 Regeln | Stop | 50 Ticks | Plan: max. 50 |
| 5 Regeln | Cash-Open-Regel | 30 Min | Plan: kein Entry, solange Kerzen > 3× Stop |

Alle Zeiten rechnet der Code in **New-York-Zeit** (Cash-Open 09:30 ET) und zeigt sie in **MEZ**. Die Wochen mit unterschiedlicher Sommerzeit (Cash-Open 14:30 MEZ) stimmen damit automatisch.

---

## CSV-Log

Datei: `Dokumente\NqSweepShift\sweep_shift_log.csv` (Trennzeichen `;`, Preise mit Punkt).

Ein Eintrag pro Sweep, sobald klar ist, wie er ausging:
- `Shift`: Swing gebrochen
- `kein Shift`: innerhalb von 45 Kerzen nicht gebrochen
- `neues Extrem vor Shift`: Sweep gescheitert
- `Bruch`: Level nicht zurückgeholt (Ausbruch)

Spalten: Datum, Zeit MEZ, Richtung, Level, Levelpreis, Extrem, Sweep-Ticks, Push-Delta, Max-Volumen, Anzahl/Max Big Orders, Prüfungen, Cash-Open-Regel, ATR10, Ergebnis, Shift-Zeit/-Preis/-Delta/-Volumen, Kerzen bis Shift, Zone von/bis/Ticks.

Doppelte Einträge werden übersprungen. Willst du nach einer Änderung der Einstellungen neu protokollieren, die CSV löschen.

---

## Testplan mit deinem Replay

Lass den Indikator über die Tage laufen, die wir schon besprochen haben, und vergleiche:

| Tag | Was du gesehen hast | Erwartung an den Indikator |
|---|---|---|
| 02.11. | Long-Sweep LOW 28683.75 ~16:33–16:37, Shift ~16:41 | Sweep «Premarket Tief» oder «OR Tief», Shift |
| 02.11. | Short-Sweep H1 28861.75 ~17:28, Shift 17:38 | Sweep «H1 Hoch», Shift |
| 03.11. | Long-Sweep Pre-Market-Tief ~28222 um 16:30, Shift 16:36 | Sweep «Premarket Tief», Shift |
| 03.11. | Sweep 17:00 in die Order-Zone 28245–28255 | **wird nicht erkannt**: lokales Tief bzw. Order-Zone ist kein automatisches Level |
| 04.11. | Short-Sweep ~28969 um 16:14–16:15, Shift 16:19 | Sweep «H1 Hoch» bzw. «Vortag Hoch», Shift, Zone-Warnung > 50 Ticks |
| 04.11. | Long 17:05 / 17:28 an der CS-Push-Zone | wahrscheinlich nicht erkannt (Zone, kein Level) |

**Auswerten:**
- Wie viele deiner A/A+-Setups findet der Detektor (Ziel ≥ 70 %)?
- Wie viele Fehlalarme gibt es (Sweep + Shift ohne Setup bei dir)?
- Wo liegen die Unterschiede? Meist bei Level-Art, Sweep-Fenster oder Swing-Stärke → Einstellung anpassen, erneut testen.

---

## Beim ersten Build prüfen

Diese Stellen konnte ich nur aus der Doku ableiten. Gibt es einen Compiler-Fehler, liegt er sehr wahrscheinlich hier:

| Stelle | Falls Fehler |
|---|---|
| `ShowZeroValue = false` bei `ValueDataSeries` | Zeile entfernen. Linien fallen dann ausserhalb der Session auf 0. Alternativ `VisualMode.Dots` nehmen |
| `InstrumentInfo?.TickSize` | Durch `0.25m` ersetzen |
| `protected override` bei `OnCumulativeTrade`, `OnUpdateCumulativeTrade`, `OnCumulativeTradesResponse` | Modifier an die Basisklasse anpassen (`public override`) |
| Namespaces `ATAS.Indicators.Drawing` (TrendLine, DrawingRectangle, LineTillTouch, DrawingText) | Visual Studio schlägt den richtigen `using` vor |
| Big Orders im Replay | Kommen evtl. keine Cumulative Trades → Label zeigt `O?`. Dann die Big Orders weiter selbst prüfen |
| Kerzenzeit | Stimmen die Level-Zeiten nicht (z. B. Premarket falsch), «Kerzenzeit ist UTC» umstellen |

---

## Grenzen (bewusst)

- **Kein Retest, kein Entry.** Absorption vs. Druck ist der schwierigste Teil und kommt erst, wenn die Schritte 1–3 mit deinem Replay übereinstimmen.
- **Nur automatische Levels.** Order-Zonen («Fette Order vor dem CS»), CS-Push-Zonen und lokale Tiefs erkennt der Indikator nicht.
- **Zone = Vorschlag.** Die echte Zone nach Leitfaden ist «der Bereich, aus dem der Shift kam». Der Vorschlag nimmt nur die letzte Gegenkerze.
- **H1-Levels** entstehen nur aus den geladenen M1-Daten. Mehr Tage laden = mehr H1-Levels.

## Nächste Schritte

1. Build zum Laufen bringen, 02.–04.11. im Replay vergleichen.
2. Einstellungen anpassen, bis die Sweeps zu deinen Markierungen passen.
3. Dann Schritt 4: Retest-Footprint (Delta über Schwelle in die Zone, kein neues Extrem, nächste Kerze dreht) und Stop-Prüfung ≤ 50 Ticks.
