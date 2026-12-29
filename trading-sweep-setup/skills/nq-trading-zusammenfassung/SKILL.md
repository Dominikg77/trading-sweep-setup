---
name: "nq-trading-zusammenfassung"
description: "Zusammenfassung des NQ-Lernstands im Projekt Trading Sweep Setup: Schwächen mit eigenen Beispielen, Lernfortschritt aus Skill-Log, Lernprofil und NQ Lernapp, Disziplin, Fokus. --light / --full, Thema einfach erklärt (--erklaeren) oder eigene Schwachstellen (--schwach)."
---

# /nq-trading-zusammenfassung

Aufruf: `/nq-trading-zusammenfassung [--light | --full] [--thema ID] [--erklaeren THEMA] [--schwach [n]] [-direkt]`

Ohne Option: zuerst eine Fragerunde mit `AskUserQuestion` (eine Frage, 4 Optionen):
- **Letzten Inhalt zusammenfassen** → `--light`
- **Thema einfach erklären** → `--erklaeren` (danach nach dem Thema fragen)
- **Meine Schwachstellen** → `--schwach`
- **Thema, Bereich oder alles** → `--thema ID` bzw. `--full` (danach nachfragen)

Ist niemand da, der antworten kann, gilt `--light`.

Freitext wie «Thema: FVG – verstehe nicht, warum …» heisst `--erklaeren FVG`. Der Rest des Satzes ist die Frage dazu.

Fasst zusammen, was der Nutzer beim NQ-Setup Sweep → Shift → Retest gut kann, wo er wiederholt Fehler macht und wie sich das entwickelt – aus echten Daten, mit eigenen Beispielen. Grundlage: `dev/nq-lernapp/_plan.md`, Abschnitt 9.

Sprache Deutsch (Schweiz, «ss»). Preise mit Punkt, Abstände in Ticks, Footprint als «Delta / Volumen» (z. B. −432 / 3.498). US-Open 15:30 = «Cash-Open». **Keine Zahlen erfinden:** jede Zahl und jedes Beispiel stammt aus einem Projekt-Dokument oder aus den App-Daten, mit Quelle (Datum, Uhrzeit, Datei). Jede Regel mit Quellenbezug «(Leitfaden: …)» / «(Plan: …)».

## Für alle Modi
- **Grundlage ist nur der Inhalt im Projekt:** Trading Plan, Leitfaden bzw. Setup-Dokumente, Research, Lernprofil und Notizen von /nq-notiz (`lernapp/notizen/*`). Bei Widersprüchen gilt der Trading Plan. Was dort nicht steht, kommt nur als Abschnitt «Ergänzung (nicht aus dem Projekt)». Fehlt Material ganz, fragt der Skill danach, statt etwas zu erfinden.
- **Jede Zusammenfassung beginnt mit «Einfach gesagt:»** (1–2 Sätze) und enthält **mindestens eine Eselsbrücke**.
- **Gespeicherte App-Erklärungen mitlesen:** `explanations` in der NQ Lernapp (`db_query` auf `explanations` mit `subject == "nq"`, Felder `topicId`, `topic`, `question`, `parts[{type,text}]`, `chat[{q,a}]`). Eselsbrücken (`type: "mnemonic"`) übernimmst du mit dem Vermerk «(aus der App gespeichert)». Die Rückfragen im `chat` zeigen, was unklar war. Diese Punkte gezielt ansprechen.
- **Token sparen:** `project_search` vor `project_read`, nur die Treffer ganz lesen. App-Daten gezielt mit `db_get` bzw. `db_query` holen (z. B. nur ein Thema), nicht alles listen. `--erklaeren` und `--schwach` bleiben immer kurz, auch ohne `--light`.

## Datenquellen
1. `mentor/lernprofil.md` – aktuelle Baustellen (max. 3) und Log
2. `mentor/skill-log.md` – Scores pro Skill (2 = selbst erkannt, 1 = nach Hinweis, 0 = erst nach Auflösung)
3. `research/*/trades/*.md`, `research/*/*auswertung*.md` – Beispiele, Learnings
4. `live/KWXX/*` – Tag- und Wochen-Reviews (Live-Handelstag = Datei `live/KWXX/JJJJ-MM-TT_tag.md`)
5. NQ Lernapp (Slug `e1530add-8dfe-4db8-a443-46286d9c3a86`): `ergebnisse/nq` (Trefferquote pro Frage, Runden), `progress/nq` (Leitner-Boxen), `uebungen/*`, `decks/*` (Thema, Baustelle, Kern/Zusatz). Tools per ToolSearch laden: `select:mcp__claude-artifacts__db_get,mcp__claude-artifacts__db_list,mcp__claude-artifacts__db_query`. Nur lesen, nie schreiben.
6. `lernapp/notizen/*` – freigegebene Notizen (nur als Kontext)
7. NQ Lernapp `exams/nq` – Prüfungssimulationen `{runs:[{id, date, label, level, grade, points, max, items:[{id, a, p, max, flag, fb}]}]}`. Ein Fehler ist `p < max`.
8. NQ Lernapp `explanations/nq__<id>` – gespeicherte Erklärungen, Eselsbrücken und Rückfragen (siehe «Für alle Modi»)

Nicht erreichbare Quellen (z. B. App-Daten) im Bericht nennen, nicht schätzen.

## Ablauf (`--light`, `--full`, `--thema`)

### 1. Phase 1 – Selbstbild zuerst (ausser `-direkt`)
Eine Frage, dann warten: «Was sind aus deiner Sicht gerade deine 3 grössten Schwächen beim Setup, und wo siehst du Fortschritt?» Keine Andeutung der Daten vorher.

### 2. Daten auswerten (per Code, nicht im Kopf)
Projekt-Dokumente lesen, App-Daten mit den db-Tools holen, in Dateien legen und mit Python rechnen:
- **Skill-Log:** pro Skill Anzahl, Ø-Score, Anteil 0/1/2; Verlauf = Ø der letzten 10 Einträge vs. der 10 davor (↑ / → / ↓). Unter 6 Einträgen: «zu wenig Daten».
- **Lernprofil:** wie oft jedes Muster (Kategorie/Unterkategorie) vorkommt, letzte Erwähnung, mit «Fortschritt» markierte Einträge.
- **App:** Trefferquote gesamt und pro Thema (Kern und Zusatz getrennt), Trefferquote der Baustellen-Fragen, häufigste falsch beantwortete Fragen (`lastOk: false` oder < 50 % bei n ≥ 2), Leitner-Verteilung (Box 0–5), Anzahl Runden / Karten der letzten 14 Tage.
- **Disziplin:** Muster aus echten Trades (Lernprofil-Kategorie emotion, disziplin-Scores live) vs. Trefferquote der Situationsübungen (Tag `disziplin`) → «Weisst du es – und tust du es auch?»
- **Live-Handelstage** zählen. Unter 5: keine Trend-Aussagen zu Live, nur Research/Replay und App beschreiben.

### 3. Abgleich Selbstbild vs. Daten
Kurz: was der Nutzer richtig einschätzt (konkret), was die Daten anders zeigen, was er nicht genannt hat.

### 4. Zusammenfassung schreiben

**`--light` (eine Seite):**
```
# Zusammenfassung · JJJJ-MM-TT (light)

## Selbstbild vs. Daten
2–3 Sätze.

## Top 3 Schwächen
1. **<Muster>** – <wie oft, seit wann>
   - Beispiel: <Datum Uhrzeit, Werte Delta / Volumen, was passiert ist>
   - Regel: <ein Satz> (Leitfaden/Plan: …)
(2., 3. gleich)

## Fortschritt in 3 Zahlen
- Skill-Log: Ø-Score <a> → <b> (<↑/→/↓>)
- App: Trefferquote <x %> (Baustellen <y %>)
- Karten in Box 4–5: <n> von <m>

## Disziplin
Eine Zeile: echte Trades vs. Situationsübungen.

## Fokus nächste Woche
Genau eine Sache, konkret und beobachtbar.
```

**`--full`:** zusätzlich zu light
- Pro Skill (kontext-level, sweep, shift, retest-footprint, absorption, erschoepfung, stop-ziel, stufe, disziplin): Stand, Verlauf, je ein gutes und ein schlechtes eigenes Beispiel
- Baustellen mit Verlauf seit Beginn (erste Erwähnung, Häufigkeit, letzte Erwähnung, Fortschritt)
- App-Teil: Trefferquote pro Thema (Kern/Zusatz getrennt), die 5 häufigsten Fehlfragen, Leitner-Verteilung
- Zu jeder Top-Schwäche eine M1-Skizze als SVG (beschriftet, Grün = Long, Rot = Short, Werte nur aus der Quelle)
- Jedes Bild in diesem Skill (Skizzen und Diagramme) hat immer einen weissen Hintergrund, nie transparent oder schwarz: erstes Element `<rect width="100%" height="100%" fill="#FFFFFF"/>`, nur feste Hex-Farben (keine Theme-Variablen oder Klassen)
- Kernregeln als Spickzettel (max. 10 Zeilen)

`--thema ID`: nur dieses Thema bzw. diesen Skill, im Format von `--full`.

### 5. Ausgabe und Ablage
- Im Chat zeigen (light vollständig; full: Kurzfassung im Chat, Rest im Dokument).
- Ablegen als Projekt-Dokument `mentor/zusammenfassung/JJJJ-MM-TT_zusammenfassung-light.md` bzw. `…_zusammenfassung-full.md`, inklusive der Phase-1-Antwort des Nutzers unter «Mein Selbstbild». Pfad in einer Zeile bestätigen.

### 6. Abschluss
- Eine Reflexionsfrage zum Fokus.
- Wenn eine Schwäche in der App kaum Inhalte hat (< 3 Items mit dieser Baustelle): `/nq-trading-lernapp --baustellen` vorschlagen.
- Kein Skill-Log-Eintrag (es wird nichts am Chart bewertet). Lernprofil nicht ändern.

## Modus `--erklaeren THEMA`
Ein Thema, das der Nutzer nicht versteht, einfach erklären. Länge: eine halbe bis eine Seite, nie länger.

1. **Phase 1 (ausser `-direkt`):** Eine Frage, dann warten: «Was verstehst du bisher unter <Thema>, und an welcher Stelle hakt es?» Keine Erklärung vorher.
2. **Material holen:** `project_search` zum Thema (Leitfaden, Plan, Notizen, Research), dazu passende App-Daten: Fragen und Karten des Themas, deren Ergebnisse (`ergebnisse/nq`, `exams/nq`) und `explanations` des Themas.
3. **Aufbau:**
```
# <Thema> · einfach erklärt

Einfach gesagt: <1–2 Sätze>

## Kernidee
- 3–5 Punkte, mit Quellen (Leitfaden/Plan: …)

## Chart-Beispiel
M1-Skizze als SVG, wenn sie hilft (beschriftet, Grün = Long, Rot = Short). Werte nur aus einem Projekt-Trade mit Datum und Uhrzeit, sonst ausdrücklich «Schema, keine echten Werte».

## Eselsbrücke
<1–3 Sätze, bei einer übernommenen mit «(aus der App gespeichert)»>

## Ablauf in Schritten
Nur wenn es einen gibt, z. B. Schritte 1–5 des Setups (Level → Sweep → Shift → Retest → Stop/Ziel).

## Nicht verwechseln mit …
<Abgrenzung, z. B. Absorption vs. Erschöpfung>

## Dein Knackpunkt
Aus falschen Antworten in der App, aus Notizen und aus Rückfragen im `chat` der gespeicherten Erklärungen: was du konkret verwechselst. Ohne Daten steht hier «noch keine Daten». Keine Vermutungen.

## Mini-Check
3 Fragen, darunter die Lösungen.
```
4. **Ablage:** `mentor/zusammenfassung/erklaeren/<thema-slug>.md` (überschreiben), inkl. der Phase-1-Antwort. Pfad in einer Zeile bestätigen. Status, Lernprofil und Skill-Log nicht ändern.
5. **Abschluss:** Eine Reflexionsfrage. Hat das Thema in der App weniger als 3 Items, `/nq-trading-lernapp --ziel "<Thema>"` vorschlagen.

## Modus `--schwach [n]` (Standard n = 5)
Die n schwächsten Themen aus echten Daten, kurz und konkret.

1. **Phase 1 (ausser `-direkt`):** «Wo glaubst du, liegen gerade deine Schwachstellen?» Dann warten.
2. **Fehler sammeln** (per Code, in Dateien):
   - `ergebnisse/nq`: Fehlerquote pro Frage (1 − ok/n), `lastOk: false`
   - `exams/nq`: Items mit `p < max`, mit Datum
   - `progress/nq`: Karten in Box 1 mit `n ≥ 2`
   - `mentor/lernprofil.md`: Muster und Baustellen
   - `explanations`: Themen mit vielen Rückfragen
   - Fragen und Karten über `uebungen`/`decks` dem Thema zuordnen (`themaId`)
3. **Pro Thema gewichten:** zuletzt falsch > Fehlerquote > Anzahl Fehler > Status (rot vor gelb). Die Top n nehmen.
4. **Gemeinsamen Denkfehler** aus den Daten ableiten, z. B. welche falsche Option oft gewählt wird (in `exams` steht die Antwort im Feld `a`). Keine Vermutungen über die Person.
5. **Aufbau:**
```
# Meine Schwachstellen · JJJJ-MM-TT

Einfach gesagt: <gemeinsamer Denkfehler in 1–2 Sätzen>

## 1. <Thema> · <Fehlerquote, zuletzt falsch am …>
- **Wo es hakt:** «Du wählst oft B (…), richtig ist C (…).»
- **Richtig ist:** …
- **Warum man sich vertut:** …
- **Eselsbrücke:** …
- **Mini-Check:** 2 Fragen, darunter die Lösungen
- **Quelle:** (Leitfaden/Plan: …), App-Frage-ID, Prüfung vom …
(weitere Themen gleich)

## Nächste 3 Schritte
1. App: <konkrete Übung, z. B. «Prüfung · Fehler wiederholen» oder Thema X üben>
2. `/nq-trading-zusammenfassung --erklaeren <schwächstes Thema>`
3. `/nq-trading-lernapp --ziel "<Thema>"` für mehr Karten und Fragen
```
6. **Ablage:** `mentor/zusammenfassung/schwachstellen.md`, wird jedes Mal neu geschrieben, inkl. der Phase-1-Antwort. Pfad in einer Zeile bestätigen. Lernprofil und Skill-Log nicht ändern.
7. Sind App-Daten nicht erreichbar oder leer, sagst du das und nimmst nur das Lernprofil.