---
name: "nq-trading-lernapp"
description: "Karteikarten und Übungen zum NQ-Setup für die NQ Lernapp erstellen bzw. ergänzen (Erstlauf alles, danach nur Fehlendes), mit Fehlern aus Research/Lernprofil und Eingang-Freigabe."
---

# /nq-trading-lernapp

Aufruf: `/nq-trading-lernapp [--thema ID] [--baustellen] [--eingang] [--karten n] [--fragen n] [--neu] [-direkt]`

Füllt die **NQ Lernapp** (Artefakt, eigene Datenbank) mit Karteikarten und Übungen und sichert alles im Projekt «Trading Sweep Setup» unter `lernapp/`. Grundlage: `dev/nq-lernapp/_plan.md`.

Sprache Deutsch (Schweiz, «ss»). Preise mit Punkt, Abstände in Ticks, Footprint als «Delta / Volumen» (z. B. −432 / 3.498). US-Open 15:30 = «Cash-Open». **Keine Zahlen erfinden.** Jede Zahl stammt aus einem Projekt-Dokument; die Quelle steht auf dem Item. Schemata ohne echte Zahlen sind als «Schema» beschriftet.

## Feste Daten

- App: «NQ Lernapp» · Slug `e1530add-8dfe-4db8-a443-46286d9c3a86` · https://claude.ai/artifact/UpnzLPSHFyVwEg4SBTmU21
- Datenbank-Tools: `db_get`, `db_list`, `db_query`, `db_write` (über ToolSearch laden: `select:mcp__claude-artifacts__db_get,mcp__claude-artifacts__db_list,mcp__claude-artifacts__db_query,mcp__claude-artifacts__db_write`).
- Schwellen: immer zuerst `mentor/regel-stop-80.md` lesen, diese Datei geht vor Plan-PDF und Leitfaden. Stand 29.12.2026: **Big Order ab 85 an allen Tagen**, auf oder hinter dem Level, höchstens 10 Ticks davor · Level 15:30–18:00 geholt · Shift Pflicht · Delta > 500 (min. 250) und Volumen ≥ 2000/M1-Kerze nur optional · Setup und Entry im S15 · Stop max. 80 Ticks hinter dem ganzen Retest · Ziel 350 ganz oder halb, Rest bis zum alten Level · BE bei 350 oder nach dem nächsten tieferen Hoch / höheren Tief · kein Entry, solange Kerzen > 3× Stop (Cash-Open) · Fed-Tag kein Trade.
- Volley: Zusatz-Thema `volley`, nur Research. In Übungen nie als live erlaubt darstellen.
- Bei Widerspruch gilt: `mentor/regel-stop-80.md` vor Trading Plan vor Leitfaden.

## Datenmodell (App)

| Dokument | Inhalt |
|---|---|
| `faecher/nq` | `{name:"NQ Setup"}` |
| `lernstand/nq` | `stand`, `teile[{name, themen[{id,name,status:"rot"/"gelb"/"gruen",art:"kern"/"zusatz"}]}]`, `baustellen[{id,name,text}]`, `naechste[]`, `log[{datum,thema,aktivitaet,ergebnis}]` |
| `decks/nq-<themaId>` | `{fach:"nq", themaId, thema, art, cards:[…]}` – **ein Dokument pro Thema** |
| `uebungen/nq-<themaId>` | `{fach:"nq", themaId, thema, art, fragen:[…]}` – ein Dokument pro Thema |
| `progress/nq`, `ergebnisse/nq` | schreibt nur die App (Leitner-Boxen, Trefferquoten). **Nie überschreiben.** Nur lesen. |

**Karte:** `{id, typ:"qa"|"cloze", q, a, quelle, svg?, bild?, alt?, baustelle?, tags?[]}` – Lückentext mit `{{…}}` in `q`.
**Frage:** `{id, typ, frage, optionen?, richtig, erklaerung, loesung?, warum?, quelle, svg?, bild?, alt?, baustelle?, tags?[]}`
- `typ`: `mc` (Auswahl) · `bild` (Grafik + Auswahl) · `kerze` (Grafik mit nummerierten Kerzen, Optionen «Kerze 1» … + «Kein Entry») · `situation` (Disziplin, Tag `disziplin`) · `rf` (`richtig: true|false`) · `text` (Freitext, `loesung` Pflicht).
- Bei `mc/bild/kerze/situation` ist `richtig` der Index in `optionen` (0-basiert). 4 Optionen, plausible Ablenker aus echten Verwechslungen (Absorption ↔ Erschöpfung ↔ Druck ↔ kein Retest). Die richtige Antwort nicht immer an dieselbe Stelle setzen.
- `warum: true` + `loesung` → die App fragt nach der Begründung und lässt sie von Claude prüfen. Für Bild- und Situationsfragen setzen.
- `baustelle` = ID aus `lernstand/nq.baustellen`. `tags` z. B. `kontrast`, `disziplin`, `zusatz`.
- IDs stabil und nie wiederverwenden: `k-<kurz>-NNN`, `u-<kurz>-NNN` (Kürzel z. B. `abs`, `ers`, `dru`, `lvl`, `swp`, `shf`, `ent`, `stp`, `stu`, `dis`, `gef`, `akk`, `tag`). Der Lernfortschritt hängt an der ID.

## Grafiken

- **SVG** (gezeichnet): eine Zeile, Attribute in einfachen Anführungszeichen, `xmlns='http://www.w3.org/2000/svg'`, `viewBox` ca. 560×320, **weisser Hintergrund** (`<rect … fill='#ffffff'/>`), Schrift `Helvetica,Arial,sans-serif`, keine externen Bilder/Fonts/Scripts. Grün `#1f9d6b` = Long/Käufer, Rot `#d64545` = Short/Verkäufer, Text `#0c1420`, grau `#57637a`. Zone als gestrichelte Box mit Preisen. Unter jeder Kerze «Delta / Volumen», Kerzen bei Kerze-Fragen als K1, K2 … nummeriert. Was die Antwort verrät (spätere Kerzen, Ergebnis), weglassen und mit «?» andeuten.
- Vor dem Schreiben jede Grafik mit `rsvg-convert` in ein PNG rendern und ansehen (Read). Nichts darf sich überlappen.
- **Chart-Ausschnitt** (Screenshot des Nutzers, nur von Trades mit abgeschlossenem Review): zuschneiden (Python/Pillow), max. 1000 px breit, als JPEG/WebP ≤ 150 KB, Kerzen bei Bedarf nummerieren, in `bild` als `data:image/jpeg;base64,…` speichern. In `K_/U_` nur den Verweis notieren.
- Ziel: mindestens ein Drittel der Items eines Themas mit Grafik.

## Quellen

1. `mentor/lernprofil.md` (Baustellen + Log) und `mentor/skill-log.md` (Score 0/1)
2. `research/*/trades/*.md` (Phase-1-Einschätzung, Schritte 1–5, Learnings, besserer Entry), `research/*/*auswertung*.md`
3. `live/KWXX/*` (Tag- und Wochen-Reviews), falls vorhanden
4. `Sweep-Shift-Retest_Leitfaden_NQ.pdf`, `Trading_Plan_NQ.pdf` (Regeln, Definitionen)
5. App-Ergebnisse `ergebnisse/nq` (Fragen mit `lastOk:false` oder Trefferquote < 50 % bei n ≥ 2)
6. `lernapp/_eingang.md` – nur Einträge mit Status `freigegeben` oder `geaendert`

Projekt-Dokumente mit `project_read` / `project_search` lesen. Bei vielen Trades zuerst `project_search` nach dem Thema, dann nur die Treffer lesen.

## Regeln für neue Inhalte

| Signal | Inhalt | Weg |
|---|---|---|
| Skill-Log Score 0 | 2 Karten + 2 Übungen (min. 1 Bild/Kerze), `baustelle` setzen falls passend | direkt |
| Skill-Log Score 1 | 1 Karte oder 1 Übung | direkt |
| Learning / besserer Entry aus Trade-Review | 1–2 Items pro Learning | direkt |
| Emotion-Eintrag im Lernprofil, disziplin 0/1 | 1 Situationsübung, Tag `disziplin` | direkt |
| Muster ≥ 3× in den letzten 20 Live-Tagen | Kontrastpaar (Tag `kontrast`) + Eintrag in `baustellen` | direkt |
| App-Frage wiederholt falsch | Variante mit anderem Beispiel | direkt |
| Begriff/Konzept ausserhalb Leitfaden und Plan (FVG, Marktphasen, Fairer Preis, News, Inside Day …) | Vorschlag | **Eingang** |
| Baustelle im Lernprofil nicht mehr aktiv | aus `baustellen` entfernen, Items behalten | – |

Gute Items: eine Frage = ein Gedanke; echte Fälle mit Datum/Uhrzeit in `quelle`; Erklärung mit Regelbezug «(Leitfaden: …)» / «(Plan: …)»; Kontrastpaare (gleiches Bild, ein Unterschied) für die häufigsten Verwechslungen; Positiv- **und** Negativbeispiele; Entry-Fragen immer «nach dem Close von Kx» formulieren. Keine Doppelten: gleiche Quelle + gleiches Muster = schon vorhanden (in `_sync.md` und `K_/U_` prüfen).

## Ablauf

### 0. Vorbereitung
- `lernapp/_sync.md` lesen. Fehlt sie oder `--neu` → **Erstlauf**, sonst **Ergänzungslauf**.
- `mentor/lernprofil.md` lesen (aktuelle Baustellen).

### 1. Mentor-Frage (ausser `-direkt`)
Eine Frage, dann warten: «Welche Baustelle willst du diese Woche üben, und woran merkst du im Chart, dass du sie wieder machst?» Die Antwort wird zu einer Karte (Quelle «eigene Aussage, Datum»).

### 2a. Erstlauf
1. `_gliederung.md` prüfen/anlegen (Kern-Teile 1–8, Plan Abschnitt 3), `lernstand/nq` schreiben (alle Themen `rot`).
2. Pro Kern-Thema ca. 8–12 Karten und 6–10 Übungen (Disziplin ca. 8 Situationen). **Ein bis zwei Teile pro Lauf**, um das Nutzungslimit zu schonen; in `_sync.md` unter «Noch offen» festhalten, was fehlt.
3. Fehler-Inhalte nach den Regeln oben.
4. Begriffe ausserhalb Leitfaden/Plan als Vorschläge in `_eingang.md`.

### 2b. Ergänzungslauf
1. Quellen nur ab «Letzter Abgleich» in `_sync.md`: neue Lernprofil-/Skill-Log-Einträge, neue Trade-Reviews und Auswertungen, App-Fehler, mitgeschickte Screenshots.
2. Themen unter dem Richtwert auffüllen («Noch offen» in `_sync.md` abarbeiten).
3. `--thema ID` = nur dieses Thema · `--baustellen` = nur Baustellen-Inhalte · `--karten n` / `--fragen n` = Menge pro Thema.

### 3. Eingang (immer, ausser keine offenen Einträge)
Offene Vorschläge als kurze Liste zeigen, pro Eintrag: **übernehmen · ändern · verwerfen · später**. Mit AskUserQuestion, max. 4 Einträge pro Frage. Freigegebene als Zusatz-Thema (`art:"zusatz"`, Teil «9 Zusatzwissen» in `lernstand/nq`) anlegen. Widerspricht ein Vorschlag dem Plan, mit ⚠️ markieren; nur nach ausdrücklicher Bestätigung übernehmen. `--eingang` = nur diesen Schritt.

### 4. In die App schreiben
- Vorher die betroffenen Dokumente mit `db_get` lesen (Version!). Neue Items an die bestehenden Arrays **anhängen**, bestehende Items nicht verändern ausser bei Korrektur (ID bleibt).
- `db_write` mit `ifVersion` für bestehende Dokumente, max. 50 Ops pro Aufruf, ein Aufruf nach dem anderen, nach grossen Aufrufen 2 s warten.
- `lernstand/nq`: `stand` = heute, Themen-Status anpassen (Regel unten), `naechste` (2–3 konkrete Schritte), Log-Eintrag `{datum, thema, aktivitaet:"/nq-trading-lernapp", ergebnis:"x Karten, y Übungen"}`, `baustellen` = die aktuellen Baustellen aus dem Lernprofil (max. 3, gleiche IDs beibehalten).
- Status-Regel pro Thema aus `ergebnisse/nq`: `gruen` = Trefferquote ≥ 80 % bei ≥ 8 Antworten; `gelb` = ≥ 50 % oder < 8 Antworten mit ≥ 1 Runde; sonst `rot`.

### 5. Sichern im Projekt
- `lernapp/karten/K_<themaId>.md` und `lernapp/uebungen/U_<themaId>.md`: vollständiger Text jedes Items (Frage, Optionen mit ✅, Erklärung, Lösung, Quelle, Baustelle); SVG einmal im Codeblock mit Kennung `svg-<datum>-<kurz>`, weitere Verwendung nur als Verweis. Datei lesen, ergänzen, ganz zurückschreiben.
- `lernapp/_sync.md`: «Letzter Abgleich» = heute; Tabelle «Übertragen» ergänzen (Datum, Dokument, IDs, Quelle); «Noch offen» aktualisieren.
- `lernapp/_gliederung.md` und `_eingang.md` aktualisieren, wenn sich etwas geändert hat.

### 6. Bericht (kurz)
«x neue Karten, y neue Übungen (z mit Grafik), davon n zu Baustellen · m Vorschläge offen · noch offen: …» und eine Reflexionsfrage zur Baustelle. Kein Skill-Log (es wird nichts bewertet).