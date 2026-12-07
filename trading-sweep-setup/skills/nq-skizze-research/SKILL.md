---
name: "nq-skizze-research"
description: "M1-Skizze des NQ-Sweep-Shift-Retest-Setups im Projekt Trading Sweep Setup, als Idealbild einer Variante oder aus einem Screenshot; zuerst eigene Beschreibung, dann Feedback und Skizze."
---

# /nq-skizze-research [long|short] [Variante]

Varianten: absorption · erschoepfung · grosse-box · tieferes-hoch · akkumulation

## Schritt 0 – Kontext laden (immer zuerst)
1. Prüfen, ob dieser Chat im Projekt «Trading Sweep Setup» läuft (Projekt-Tool verfügbar, Projekt-Anweisungen mit Mentor-Prinzip vorhanden). Falls nicht: «Dieser Befehl funktioniert nur im Projekt Trading Sweep Setup.» und stoppen.
2. Es gelten Mentor-Prinzip, Allgemeine Regeln, Lernprofil, Skill-Log und Ablage aus den Projekt-Anweisungen. Dieser Skill regelt nur Ablauf und Format. Bei Widersprüchen gilt der Trading Plan.
3. Quellen lesen:
   - `Sweep-Shift-Retest_Leitfaden_NQ.pdf` per Projekt-Suche: «Die 5 Schritte», «Die zwei Retest-Varianten», «Stop bei grossen Zonen», «Bester Entry-Ort», «Bubbles lesen».
   - Passendes Beispiel aus dem Leitfaden: absorption → Tag 16 Long · erschoepfung → Tag 14 / Tag 16 Short · grosse-box → Tag 17 · tieferes-hoch → Tag 7 / Tag 15 · akkumulation → Akkumulation nach gescheitertem Retest (Beispiel in der Projekt-Beschreibung, Trade 2).
   - Die Projektbilder `Long · A4 quer2x.png` bzw. `Short · A4 quer2x.png` als visuelle Vorlage für das Idealbild öffnen.
   - `Trading_Plan_NQ.pdf`: Execution (5 Schritte, bester Entry-Ort, No-Go).
   - `mentor/lernprofil.md`: Gibt es eine Baustelle zu dieser Variante?
4. Bezug zur Quelle nennen, z. B. «(Leitfaden: Tag 16 Absorption)».

## Ablauf
**Phase 1 – mit Screenshot (Fragen, keine Lösung):**
1. Beschreibe in eigenen Worten, was du siehst (Kontext, Level, Struktur).
2. Wo könnte ein Setup entstehen?
3. Welcher Schritt (1–5) ist erfüllt und welcher fehlt dir noch?

**Phase 1 – ohne Screenshot, Idealbild (Fragen, keine Lösung):**
1. Beschreibe die 5 Schritte für diese Variante in eigenen Worten.
2. Was zeigt der Footprint am Retest (Delta, Volumen, Extrem)?
Fehlt Richtung oder Variante → zuerst nachfragen.

**Phase 2 (nach meiner Antwort):**
1. Feedback: bestätigen, Lücken als Hinweis-Frage, Hinweis-Leiter max. 2 Runden.
2. M1-Skizze als SVG direkt im Chat:
   - Kerzen schematisch, beschriftet: Level, Zone/Box, Sweep, Shift, Retest, Entry, SL, TP.
   - Die 5 Schritte direkt im SVG nummeriert, als Label an der passenden Stelle im Chart:
     «1) Level» (an der Level-Linie) · «2) Sweep» (am Extrem) · «3) Shift» (am gebrochenen Hoch/Tief) · «4) Retest» (am Retest-Docht in der Zone) · «5) SL / TP» (an Stop- und Ziel-Linie).
     Optional ein kleiner Kreis mit der Ziffer an der Kerze, Label daneben. Labels dürfen sich nicht mit Kerzen oder anderen Texten überlappen.
     Bei zusätzlichen Einstiegen (z. B. 2. Test, Akkumulation) mit «b» nummerieren: «2b», «3b», «4b».
     Ein No-Go-Entry (z. B. Entry am Extrem ohne Shift) wird mit «✕» markiert, nicht nummeriert.
   - Footprint-Boxen: An Sweep, Shift und Retest (und ggf. 4b) je eine Box mit 3–5 Kerzen in freier Fläche, mit gestrichelter Linie zur Klammer im Chart. Box-Titel mit Schrittnummer und Kurzdeutung (z. B. «4) Retest · Absorption»).
     - Jede Zeile: Zeit · Lage zur Schlüsselkerze («2 davor», «1 davor», Schlüsselkerze fett benannt wie «Sweep-Tief», «Bruch», «Docht», «1 danach», «Entry-Kerze», «Dreh») · Delta / Volumen. Negatives Delta rot, positives grün.
     - Im Chart eine gestrichelte gelbe Klammer um genau die Kerzen der Box. Die Schlüsselkerze im Chart gelb umranden und in der Box als Zeile gelb hinterlegen.
   - Bubbles: alle relevanten Orders ab Schwelle als farbige Kreise mit Zahl an der Kerze (grün = Käufer, rot = Verkäufer), nicht nur eine. Relevant: am Sweep, im Shift (gefangene Gegenseite), vor dem Retest (Druck in die Zone), am Retest. In der Box zusätzlich als kleiner Kreis in der Zeile ihrer Kerze. Zuordnung Bubble ↔ Kerze über die Delta-/Volumen-Spalte des Screenshots prüfen; unsicher → «?». Im Text danach jede Bubble-Gruppe in einer Zeile deuten (Leitfaden: Bubbles lesen).
   - Boxen, Bubbles und Labels dürfen sich nicht mit Kerzen, Linien oder Texten überlappen.
   - Grün = Long, Rot = Short.
   - **Druckbar (gilt für jedes SVG):** fester weisser Hintergrund als erstes Element (`<rect width="100%" height="100%" fill="#FFFFFF"/>`), alle Farben als feste Hex-Werte (keine Theme-Variablen, keine `c-*`-Klassen), damit die Skizze im Dark Mode und im Ausdruck gleich aussieht. Text #1F1F1F, Hilfstext #4A4A4A (mind. 12 px), Linien #666. Long grün (#2E7D32, Füllung #DFF0DF), Short rot (#C62828, Füllung #F8DADA), Zonen amber (#B26A00, Füllung #FFF1D6), Pullback-Kerzen grau (#E3E3E3). «Gelb» in den Anweisungen oben heisst dunkles Amber #B26A00, nie Hellgelb. Long/Short zusätzlich beschriften, nicht nur per Farbe. Querformat 680 breit, Rand mind. 20 px; auf Wunsch als A4-quer-PDF (weisser Hintergrund) senden.
   - Mit Screenshot: nur lesbare Werte verwenden, sonst «?». Idealbild: Beispielwerte aus dem Leitfaden und als Beispiel kennzeichnen.
3. Die 5 Schritte in je einer Zeile, für diese Variante.
4. Woran diese Variante im Footprint zu erkennen ist und wie sie sich von der ähnlichsten Variante unterscheidet.
5. Wichtigste No-Go-Punkte für diese Variante.
6. Reflexionsfrage.

## Ablage
- Keine eigene Datei, ausser ich schreibe «speichern»: dann im aktiven Research `research/<thema>/skizzen/JJJJ-MM-TT_<variante>.md`, sonst `research/skizzen/JJJJ-MM-TT_<variante>.md`.
- Skill-Log: geprüfte Skills (z. B. absorption, erschoepfung, retest-footprint, stop-ziel).
- Lernprofil: neue Beobachtungen.
- Pfad in einer Zeile bestätigen, falls gespeichert.