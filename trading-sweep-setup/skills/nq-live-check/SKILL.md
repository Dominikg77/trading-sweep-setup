---
name: "nq-live-check"
description: "Schneller NQ-Live-Check im Projekt Trading Sweep Setup: bei welchem der 5 Schritte steht der Markt, nächster Trigger, No-Go aktiv, plus M1-Skizze. Immer direkt, ohne Fragen."
---

# /nq-live-check – Live-Check

Zeitkritisch: immer direkt, keine Mentor-Fragen, kein Skill-Log-Eintrag. Kurz bleiben.

## Schritt 0 – Kontext laden (schnell)
1. Prüfen, ob dieser Chat im Projekt «Trading Sweep Setup» läuft. Falls nicht: «Dieser Befehl funktioniert nur im Projekt Trading Sweep Setup.» und stoppen.
2. Zuerst `mentor/regel-stop-80.md` lesen (aktuelle Regeln). Diese Datei geht vor Projekt-Anweisungen, Trading Plan und Leitfaden.
3. Nur lesen, was live nötig ist:
   - Heutige Vorbereitung `live/KWXX/JJJJ-MM-TT_prep.md`, falls vorhanden (Level, Szenario A/B, Tagestyp, News-Zeiten).
   - Sonst die News-Zeiten aus dem Wochenausblick, falls schon im Chat bekannt.
   - Leitfaden oder Plan nur per Projekt-Suche, wenn ein Schritt unklar ist. Keine vollständigen PDFs lesen.
4. Bezug zur Quelle in Kurzform, z. B. «(Plan: No-Go)».

## Eingabe
Aktueller Screenshot S15/Footprint, optional M1/M5/M15. Ohne Screenshot → nur darum bitten.

## Ausgabe
**Text (max. 8 Zeilen):**
- **Schritt:** Bei welchem Schritt (1–5) steht der Markt? Bezug zum heutigen Szenario A/B, falls vorhanden.
- **Nächster Trigger:** konkreter Preis / Bedingung.
- **Gültig wenn … / ungültig wenn …**
- **No-Go aktiv?** Fed-Tag · News in < 5 Min. · Level nicht zwischen 15:30 und 18:00 geholt · keine Order ab 85 am Level (höchstens 10 Ticks davor) · kein Shift · Kerzen > 3× Stop (Cash-Open) · dritter Test der Zone · Stop passt nicht in 80 Ticks · Tag beendet (2 Trades, 2 Verluste, Regelbruch, Trade am Ziel).
- **Volley** (Einstieg ohne Shift und Retest) ist live nie erlaubt, nur Research.

**M1-Skizze (immer):** schematisch als SVG direkt im Chat, kompakt:
- Bisherige Kerzen bis jetzt, mit Level, Zone/Box und den bereits erfüllten Schritten (Sweep, Shift …) beschriftet.
- Erwarteter nächster Schritt gestrichelt: wo der Retest stattfinden müsste, möglicher Entry-Bereich, SL hinter dem Docht, TP.
- Ungültigkeits-Level als rote Linie.
- Grün = Long, Rot = Short. Nur Werte verwenden, die im Screenshot lesbar sind, sonst «?».
- **Druckbar:** fester weisser Hintergrund als erstes Element (`<rect width="100%" height="100%" fill="#FFFFFF"/>`), alle Farben als feste Hex-Werte (keine Theme-Variablen, keine `c-*`-Klassen). Text #1F1F1F (mind. 12 px), Linien #666, Long grün #2E7D32 (Füllung #DFF0DF), Short rot #C62828 (Füllung #F8DADA), Zonen amber #B26A00 (Füllung #FFF1D6), Pullback-Kerzen grau #E3E3E3. Kein Hellgelb. Long/Short zusätzlich beschriften.

Keine Entry-Empfehlung, nur Abgleich mit meinen Regeln. Nichts erfinden.

## Ablage
Keine eigene Datei. Nur wenn ich «notieren» schreibe: eine Zeile mit Uhrzeit und Schritt in `live/KWXX/JJJJ-MM-TT_tag.md` unter «Live-Checks» anhängen.