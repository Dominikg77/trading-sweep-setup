# Übergabe · ATAS Indikator «NQ Sweep-Shift Detektor» · 01.12.2026

Startpunkt für den Chat «ATAS Indikator». Zuerst diese Datei lesen, dann `README.md` und den Code im selben Ordner.

## Ziel
Ein ATAS-Indikator in C#/.NET, der die Schritte 1–3 des Setups (Level → Sweep → Shift) aus dem Leitfaden und dem Trading Plan automatisch erkennt, im M1-Chart markiert und in eine CSV protokolliert. Kein Entry, kein Auto-Trading. Zweck: Vergleich mit dem eigenen Replay (Research `m1-replay-november`) und später ein Datensatz ohne Auswahl im Nachhinein.

## Dateien (dev/atas-indikator/)
- `NqSweepShift.csproj`: net10.0-windows, UseWPF + UseWindowsForms, `ATAS_BASE` = `C:\ZusatzProgramme\ATAS Platform`, Debug-Build kopiert nach `%APPDATA%\ATAS\Indicators`
- `SweepShiftIndicator.cs`: Indikator (Level, Sweep, Shift, Zonen-Vorschlag, Labels, CSV-Log, Big Orders über Cumulative Trades)
- `Models.cs`: Level, PendingSweep, ShiftTracker, SwingPoint, H1Bar, SweepEvent (CSV)
- `README.md`: Installation, Anzeige, Einstellungen mit Quelle, CSV-Spalten, Testplan, Prüfpunkte beim ersten Build

## Stand (01.12.2026)
- **Build erfolgreich** auf pcdominik (.NET SDK 10.0.300, Visual Studio 18). Lokale Arbeitskopie: `C:\Users\domin\Downloads\NqSweepShift\NqSweepShift\`.
- Umgebung:
  - ATAS-Programmordner: `C:\ZusatzProgramme\ATAS Platform` (Prozess `OFT.Platform.exe`)
  - `ATAS.Indicators` Version 8.0.15.306, gebaut auf **.NET 10** → Projekt muss `net10.0-windows` sein (net8.0 → CS1705)
  - **Aktiver Datenordner: `%APPDATA%\ATAS`** (Logs von heute, Indikatoren in `%APPDATA%\ATAS\Indicators`)
  - ⚠️ `C:\Users\domin\OneDrive\Importen_App_Data\ATAS` ist eine **alte Kopie** (letztes Log 30.06.2025), wird von ATAS nicht gelesen.
- **Korrekturen in der lokalen Datei, im Projekt-Dokument `SweepShiftIndicator.cs` noch NICHT nachgeführt:**
  - Zeile 488/494: `AddHorizontalLineTillTouch(new LineTillTouch(...))` → `HorizontalLinesTillTouch.Add(new LineTillTouch(...))`
  - Offen (nur Warnung CS0108): eigene Eigenschaft `TickSize` verdeckt `Indicator.TickSize` → in `Tick` umbenennen
  - → Nach dem ersten Test die lokale Datei hochladen und das Projekt-Dokument ersetzen.
- Bestätigt kompiliert (keine Fehler): `ShowZeroValue`, `InstrumentInfo?.TickSize`, `OnCumulativeTrade*`-Overrides, Namespaces `ATAS.Indicators.Drawing`.
- Noch ungeprüft (Laufzeit): Laden in ATAS, Kerzenzeit UTC, Big Orders im Replay.
- Fehlersuche Laden: Log `%APPDATA%\ATAS\Logs\app_JJJJMMTT.log`, Suche nach «NqSweep|SweepShift».

## Festgelegte Regeln (aus Leitfaden / Plan)
- Zeiten intern New York (Cash-Open 09:30 ET), Anzeige MEZ. Begriff immer «Cash-Open».
- Delta im Push 250 / stark 500, Volumen ≥ 2000 pro Kerze, Big Order ab 60 (News 100), Stop 50 Ticks, Cash-Open-Regel: Kerzen > 3× Stop in den ersten 30 Min.
- Sweep: Level geholt + Schluss zurück innerhalb 5 Kerzen, max. 200 Ticks tief, sonst «Bruch».
- Shift: Schluss über letztes M1-Swing-Hoch (Stärke 2) vor dem Sweep-Extrem (Short spiegelverkehrt), max. 45 Kerzen. Neues Extrem vorher = abgebrochen.

## Bewusste Grenzen
- Kein Retest (Schritt 4), keine Stop-Prüfung am Docht, kein Entry.
- Nur automatische Levels; Order-Zonen, CS-Push-Zonen und lokale Tiefs werden nicht erkannt.

## Nächste Schritte
1. ~~Build zum Laufen bringen~~ ✅
2. In ATAS laden (M1 NQ, 3–4 Tage), Zeiten der Levels prüfen (Premarket, Vortag, OR).
3. Replay 02.–04.11. laufen lassen und mit dem Testplan im README vergleichen.
4. Einstellungen anpassen, dann Schritt 4 (Retest-Footprint: Delta über Schwelle in die Zone, kein neues Extrem, nächste Kerze dreht) und Stop ≤ 50 Ticks.

## Offene Idee
Eigenes Research «Algo-Detektor»: Findet der Detektor ≥ 70 % der Setups, die im Replay als A/A+ markiert sind? Noch nicht angelegt (/nq-init-research).
