# Plan · NQ Lernapp & Lernmethodik

Status: **Entwurf, Entscheide eingetragen** · erstellt 05.12.2026 · zuletzt ergänzt 08.12.2026 (Prüfung, Erklärung/Eselsbrücke, Haiku, --erklaeren/--schwach)

Ziel: Das Setup Sweep → Shift → Retest nicht nur im Research und Live anwenden, sondern gezielt **üben**: Karteikarten, Übungen mit Grafiken (Footprint, M1-Skizzen, eigene Chart-Ausschnitte), die Fehler, die im Research und Live immer wieder vorkommen, und **geprüftes Zusatzwissen** (FVG, Marktphasen, Fairer Preis, News …).

---

## 0. Entscheide (05.12.2026)

| Punkt | Entscheid |
|---|---|
| **Big Order** | Normaler Tag **ab 60**, News-Tag **ab 85**, **ab 100** = starkes Signal. Weicht vom Trading Plan (60 / News 100) und vom Leitfaden (85) ab → Plan und Projektanweisungen anpassen (Abschnitt 9). |
| **Grafiken** | Beides: gezeichnete SVG-Grafiken **und** Ausschnitte deiner eigenen Charts. |
| **Name** | «NQ Lernapp». |
| **Disziplin** | Situationsübungen in der App **und** Auswertung der echten Trades in der Zusammenfassung. |
| **Zusatzwissen** | Themen ausserhalb von Leitfaden und Plan (FVG, Marktphasen, Fairer Preis, News, im Chat Erklärtes) kommen **nicht automatisch** in die App. Sie landen zuerst im **Eingang** und gehen erst nach deiner Freigabe in die App. |
| **Inhalte aus Trades** | Was wir in Trade-Reviews ausarbeiten (Learnings, Fehler, besserer Entry), geht **direkt** in die App. |
| **Neuer Skill** | `/nq-notiz` für Infos, die du selbst geben willst (Abschnitt 8). |

---

## 1. Lernmethodik

### Der Lernkreislauf

```
Research / Replay / Live ──(Learnings, Fehler)──────────────┐
                                                            ▼
mentor/lernprofil.md + skill-log.md ──► /nq-trading-lernapp ──► NQ Lernapp
        ▲                                     ▲                    │
        │                     Eingang ──(Freigabe durch dich)      │ Üben, Leitner, Prüfung
        │                        ▲                                 │
        │       /nq-notiz, Chat-Erklärungen, neue Begriffe         │
        │                                                          │
        └──── /nq-woche-review-live · /nq-trading-zusammenfassung ◄┘ (Trefferquoten, Boxen, Noten, Erklärungen)
```

Jeder Fehler aus dem Research wird zu Lernmaterial. Zusatzwissen geht über den Eingang, damit nur in die App kommt, was du wirklich brauchst. Die Ergebnisse aus der App fliessen zurück in Wochen-Review und Zusammenfassung. So siehst du, ob ein Muster nur «verstanden» oder wirklich **automatisch** ist.

### Prinzipien

| Prinzip | Umsetzung im NQ-Setup |
|---|---|
| **Abrufen statt Lesen** | Karten und Fragen zwingen zur Antwort, bevor die Lösung kommt. |
| **Verteilte Wiederholung** | Leitner-Boxen 1–5 (täglich → alle 2 Wochen), wie in der HR Lernapp. |
| **Kontrastpaare** | Zwei fast gleiche Bilder mit einem Unterschied, z. B. Trade 1 vs. Trade 2: gleicher Entry-Preis, aber einmal Druck, einmal Absorption. |
| **Gemischt üben** | Absorption, Erschöpfung, Druck und «keine Ablehnung» in einer Runde mischen, nicht Thema für Thema. So lernst du unterscheiden, nicht nur wiedererkennen. |
| **Fehler zuerst** | Inhalte zu den aktuellen Baustellen bekommen mehr Gewicht und starten in Box 1. |
| **Kern vor Zusatz** | Kern = Leitfaden, Plan, eigene Trades. Zusatzwissen nur nach Freigabe, in der App als «Zusatz» markiert. |
| **Begründung** | Bei Bildfragen nach der Wahl ein kurzer Grund (Freitext, KI-Bewertung). Raten zählt nicht. |
| **Eigene Beispiele** | Möglichst echte Trades aus Research und Replay, mit Datum, Uhrzeit und Delta / Volumen. Quelle steht auf der Karte. |

### Routine (Vorschlag)

- **Vor der Session (5–10 Min):** fällige Karten in der App.
- **Nach Research oder Review:** `/nq-trading-lernapp` → neue Fehler werden zu Karten, Eingang kurz durchgehen. Danach eine kurze Runde «Baustellen».
- **Wenn dir etwas einfällt oder erklärt wurde:** `/nq-notiz` → landet im Eingang.
- **Wochenende:** eine Prüfungssimulation (Mittel, Gemischt) + `/nq-trading-zusammenfassung --schwach` oder `--light`.

---

## 2. NQ Lernapp (Klon der HR Lernapp)

### Vorgehen

- Die **HR Lernapp bleibt unverändert** im Account (Artefakt «HR Lernapp», keine Änderung).
- Neues Artefakt **«NQ Lernapp»** mit dem Code der HR Lernapp als Basis.
- Die App speichert ihre Daten in der eigenen Datenbank des Artefakts. Der Klon hat damit **eigene, leere Daten**. Nichts aus HR wird übernommen.
- Die md-Dateien der HR-Fächer gehören zum HR-Projekt. Hier starten wir mit **leeren Vorlagen** (siehe Abschnitt 6).

### Anpassungen gegenüber der HR-Version

| Bereich | HR Lernapp | NQ Lernapp |
|---|---|---|
| Titel / Texte | HR, Fach, Prüfung | NQ, Setup, «Setup-Sicherheit» |
| Fach-Auswahl | mehrere Fächer | ein Bereich «NQ Setup» (Auswahl ausgeblendet) |
| Ring | Prüfungsbereitschaft + Prüfungsdatum | Setup-Sicherheit, ohne Datum (nur Kern-Themen zählen) |
| Verweise | /hr-import, /hr-ueben … | /nq-trading-lernapp, /nq-notiz |
| Fehlerschwerpunkte | Liste | **Baustellen** aus dem Lernprofil, mit Trefferquote pro Baustelle |
| Fragetypen | Auswahl, Richtig/Falsch, Freitext | + **Bildfrage**, + **Kerze wählen**, + **Situation** (Disziplin) |
| Bilder | – | SVG-Grafik **oder** eigener Chart-Ausschnitt |
| Karteikarten | Text, Lückentext | + **Bild auf der Vorderseite** |
| Filter | Thema | + **Kern / Zusatz / alle** |
| Neuer Button | – | **«Baustellen üben»** (nur Inhalte mit Tag `baustelle`) |
| Prüfung, Erklärung | (in HR nachträglich ergänzt) | seit 08.12. ebenfalls drin, siehe Abschnitt 12 |

### Neue Fragetypen

**a) Bildfrage (`bild`)** – Grafik direkt in der Frage, darunter die Antwortkacheln.
- Beispiel: Footprint von 3 Retest-Kerzen mit «Delta / Volumen» und Bubbles.
- Frage: «Was zeigt der Retest?» → Absorption · Erschöpfung · Druck (noch keine Ablehnung) · kein Retest in die Zone.
- Optional danach: Freitext «Warum?» (KI prüft gegen die Musterlösung).

**b) Kerze wählen (`kerze`)** – M1-Skizze oder Chart-Ausschnitt mit nummerierten Kerzen.
- Frage: «Auf welcher Kerze wäre der Entry?» → Kacheln «Kerze 1 … 6» + «kein Entry».
- Die Erklärung nennt den Grund, z. B. «Kerze 4 schliesst mit Docht in der Zone, Absorption sichtbar → Entry eine Kerze danach (Kerze 5)».

**c) Situation (`situation`, Tag `disziplin`)** – eine Handelssituation, du wählst, was du tust.
- Beispiel: «Du wurdest um 16:50 ausgestoppt. Der Preis dreht sofort zurück in die Zone, Delta noch −190. Was tust du?» → sofort wieder rein · Limit in die Zone · auf Shift und Retest warten · Tag beenden.
- Erklärung mit Bezug zum Plan (No-Go, 2-Verluste-Pause, Tagesziel) und zum eigenen Beispiel (02.11. 16:50).
- Themen: Re-Entry nach Stop, Entry zu früh, Zögern bei gültigem Setup, Tagesziel erreicht, Grösse erhöhen nach Verlust.

**d) Karteikarte mit Bild** – Vorderseite: Grafik + Frage, Rückseite: Antwort + Regel + Quelle.

### Grafiken

**Gezeichnete SVG-Grafiken** (sauberes Schema):
- Footprint-Kerzen mit Delta / Volumen: Absorption vs. Erschöpfung vs. Druck
- Gefangene Käufer / Verkäufer (Order am Extrem, danach Bruch in die Gegenrichtung)
- Sweep mit und ohne Schwellen (Delta > 500, Volumen ≥ 2000, Big Order 60 / News 85)
- Shift: Push-Extrem gebrochen vs. nur «schwacher» Shift
- Entry-Kerze: zu früh (im Schatten) · richtig (eine Kerze nach dem Close) · No-Go (3. Test)
- Stop: hinter dem Docht ≤ 50 vs. grosse Zone > 50 → kein Trade
- Kontext: rausgezoomtes Level vs. «lokales Tief»
- Zusatz (nach Freigabe): FVG, Marktphasen, Fairer Preis / Value Area

**Eigene Chart-Ausschnitte** (echte Bilder):
- Quelle: Screenshots, die du im Chat schickst (Research, Replay, Live, /nq-notiz).
- Claude schneidet den relevanten Ausschnitt zu, nummeriert bei Bedarf die Kerzen und legt das Bild in der App ab.
- Auf der Karte stehen Datum, Uhrzeit und die Werte aus dem Review.
- Nur Ausschnitte, deren Auswertung schon abgeschlossen ist (Phase 2), damit die Lösung stimmt.

Farben wie in den Skizzen: Grün = Long, Rot = Short. Zahlen nur aus echten Trades oder klar als Schema markiert.

### Datenmodell (wie HR, ergänzt)

| Sammlung | Inhalt | Neu |
|---|---|---|
| `faecher` | ein Eintrag `nq` | – |
| `lernstand/nq` | Teile, Themen mit Status rot/gelb/grün, nächste Schritte, Log | `baustellen[]`, Thema-Feld `art` (`kern` / `zusatz`) |
| `decks` | Karteikarten pro Thema | `svg` oder `bild` (Chart-Ausschnitt), `tags` (`baustelle`, `kontrast`, `disziplin`, `zusatz`), `quelle` |
| `uebungen` | Fragen pro Thema | Typen `bild`, `kerze`, `situation`; `svg` oder `bild`, `tags`, `quelle`; optional `level` (`easy`/`medium`/`hard`) |
| `progress/nq` | Leitner-Boxen, Tageslog | – |
| `ergebnisse/nq` | Runden, Trefferquote pro Frage (`n`, `ok`, `lastOk`, `last`) | Prüfungsresultate fliessen hier zusätzlich ein |
| `exams/nq` | Prüfungssimulationen `{runs:[…]}`, max. 30 | **neu 08.12.** (Abschnitt 12) |
| `explanations/nq__<id>` | gespeicherte Erklärungen, Eselsbrücken, Rückfragen | **neu 08.12.** (Abschnitt 12) |

Der Eingang liegt **nicht** in der App, sondern nur im Projekt (`lernapp/_eingang.md`). In der App steht nur, was freigegeben ist.

Claude kann die App-Daten später mit den Datenbank-Tools lesen. Damit fliessen die App-Ergebnisse in Review und Zusammenfassung.

---

## 3. Inhalte (Gliederung)

### Kern (direkt in die App)

| Teil | Themen (ID) | Grundlage |
|---|---|---|
| **1 Kontext & Level** | `kontext-level` Rauszoomen, altes Level (Premarket, Vortag, H1, Week) · `tagestyp` Trendtag, Range, Inside Day | Leitfaden: Typische Fehler · Plan: Level |
| **2 Sweep** | `sweep` Schwellen (Delta > 500, Volumen ≥ 2000, Big Order 60 / News 85 / stark ab 100), Cash-Open-Regel (Kerzen > 3× Stop) | Plan: Schwellen |
| **3 Shift** | `shift` Bruch des Push-Extrems, Trendlinie, «kein Shift → kein Trade» | Leitfaden: Schritt 3 |
| **4 Retest & Footprint** | `absorption` · `erschoepfung` · `druck` · `gefangene` gefangene Käufer/Verkäufer · `akkumulation` | Leitfaden: Retest-Varianten, Bubbles lesen |
| **5 Entry** | `entry` welche Kerze, eine Kerze danach, Zonentests zählen | Plan: Execution |
| **6 Stop & Ziel** | `stop-ziel` Docht, max. 50, grosse Zonen, ATR, Ziel 300–400 / nächstes Level | Plan: Risiko |
| **7 Stufen & No-Go** | `stufe` A+ / A / B, No-Go-Liste | Leitfaden: Stufen · Plan: No-Go |
| **8 Disziplin** | `disziplin` FOMO, Re-Entry nach Stop, Zögern bei gültigem Setup, Tagesziel, Grösse | Plan · Lernprofil |

Erstbefüllung (Richtwert): pro Thema ca. 8–12 Karten und 6–10 Übungen, davon mind. ein Drittel mit Grafik. Disziplin: ca. 8 Situationsübungen.

### Zusatz (nur nach Freigabe)

**Teil 9 · Zusatzwissen.** Themen entstehen erst, wenn du den ersten Eintrag freigibst. Kandidaten:

| Thema (ID) | Beispiele |
|---|---|
| `fvg` | Fair Value Gap: was es ist, wann es im Setup als Zone hilft |
| `marktphasen` | Akkumulation, Trend, Verteilung, Range; wie man sie auf H1/M15 erkennt |
| `fairer-preis` | Value Area, POC, Rücklauf zum fairen Preis (z. B. 06.11. Inside Day) |
| `news` | Welche News relevant sind (Zinsentscheid, CPI, NFP …), Verhalten am News-Hoch/-Tief (z. B. 10.11.), Big Order ab 85 |
| `begriffe` | Begriffe, die in Reviews oder im Chat neu erklärt wurden |
| `uebersehen` | Dinge, die du in einer Auswertung übersehen hast und die nicht in einen Kern-Teil passen |

Zusatz-Inhalte zählen **nicht** in die Setup-Sicherheit (Ring). In der App kannst du sie über den Filter «Zusatz» gezielt üben oder ausblenden.

---

## 4. Rückkopplung: Fehler aus dem Lernprozess üben

### Quellen, die `/nq-trading-lernapp` liest

1. `mentor/lernprofil.md` → «Aktuelle Baustellen» und Log
2. `mentor/skill-log.md` → Einträge mit Score 0 und 1
3. `research/*/trades/*.md` → Learnings, «Besserer Entry», Fehler je Schritt
4. `research/*/…_auswertung.md` und `live/KWXX/` → Learnings, Wochen-Verbesserung
5. App-Ergebnisse (`ergebnisse/nq`, `exams/nq`) → Fragen, die du in der App wiederholt falsch hast
6. `lernapp/_eingang.md` → nur Einträge mit Status `freigegeben`

### Regeln für neue Inhalte

| Signal | Neue Inhalte | Weg |
|---|---|---|
| Score **0** im Skill-Log | 2 Karten + 2 Übungen (davon 1 Bild/Kerze), Tag `baustelle`, Start Box 1 | direkt |
| Score **1** im Skill-Log | 1 Karte oder 1 Übung | direkt |
| Learnings / besserer Entry aus Trade-Reviews | 1–2 Karten oder Übungen pro Learning | direkt |
| Emotion-Eintrag im Lernprofil oder disziplin 0/1 | 1 Situationsübung, Tag `disziplin` | direkt |
| Muster ≥ 3× in den letzten 20 Live-Tagen | Kontrastpaar (richtig vs. falsch) + Eintrag in `baustellen[]` | direkt |
| App-Frage 2× falsch | Variante derselben Frage mit anderem Beispiel | direkt |
| Neuer Begriff / Konzept ausserhalb Leitfaden und Plan (in Reviews gefunden) | Vorschlag | **Eingang** |
| Info aus `/nq-notiz` | Vorschlag | **Eingang** |
| Baustelle gelöst (20 Live-Tage ohne Muster) | Tag `baustelle` entfernen, Karten bleiben im normalen Leitner-Lauf | – |

### Beispiele aus dem bisherigen Lernprofil

- **Druck statt Erschöpfung:** 29.10. 16:47, −502 / 3.206 in die Zone, danach 2. Push −134 auf neues Tief. → Bildfrage «Was zeigt der Retest?» (Antwort: Druck).
- **Positives Delta ≠ Absorption:** 02.11. 16:46, +55 / 2.241 an der 230er-Order. → Karte «Absorption heisst: die Gegenseite drückt aggressiv, kein neues Extrem».
- **Erschöpfung ohne Dreh:** 05.11. 18:01–18:04, −64 / 2.350 → −70 / 1.342 → 57 / 1.547. → Kontrastpaar mit 04.11. (−181 / 1.515 → −85 / 1.089 mit Dreh).
- **Absorption richtig:** 03.11. T2 17:06, −328 / 1.978, −209 / 2.075, Order 78, kein neues Tief. → Positivbeispiel.
- **Entry zu früh:** 03.11. T1 16:56, Entry weil «eine Kerze nicht weiterkam», −338 / 1.906 macht neues Tief. → Kerze-wählen-Übung.
- **3. Test = No-Go:** 29.10. → Übung «Trade oder kein Trade?».
- **Shift fehlt:** 10.11. 16:07, Push-Tief bricht erst 16:15. → Übung «Ist der Shift da?».
- **Rauszoomen:** 02.11. Pre-Cash-Tief 28683.75 als «lokales Tief» benannt; 05.11. Trendkanal als Level. → Karte «Welches Extrem stand vorher?».
- **Re-Entry nach Stop (FOMO):** 02.11. 16:50 in den Druck (−127 / 2.041, −190 / 1.494). → Situationsübung.
- **Zögern:** 04.11. ~18:13 gültigen Long nicht genommen. → Situationsübung.

---

## 5. Eingang & Freigabe (Zusatzwissen)

### Datei `lernapp/_eingang.md`

Eine Tabelle, ein Eintrag pro Vorschlag:

| ID | Datum | Quelle | Thema | Inhalt (kurz) | Vorschlag | Status |
|---|---|---|---|---|---|---|
| E-001 | 2026-12-05 | /nq-notiz | `fvg` | FVG als Zone für den Retest | 2 Karten, 1 Bildfrage | vorschlag |
| E-002 | 2026-12-05 | 10.11. Trade-Review | `news` | Sweep über das News-Hoch, Shift erst 16:15 | 1 Karte | vorschlag |

*(Beispielzeilen zur Illustration, nicht angelegt.)*

Status: `vorschlag` → `freigegeben` / `geaendert` / `verworfen`.

### Ablauf

1. Neue Vorschläge kommen aus `/nq-notiz` oder aus Reviews (Begriffe ausserhalb von Leitfaden und Plan).
2. Beim nächsten `/nq-trading-lernapp` siehst du die offenen Vorschläge als kurze Liste und entscheidest pro Eintrag: **übernehmen · ändern · verwerfen · später**.
3. Nur `freigegeben` und `geaendert` gehen in die App. Verworfenes bleibt mit Grund in der Datei, damit es nicht wieder vorgeschlagen wird.
4. **Abgleich:** Widerspricht ein Vorschlag dem Trading Plan oder dem Leitfaden, steht das beim Vorschlag («⚠️ widerspricht Plan: …»). Der Plan hat Vorrang. Ein Widerspruch kommt erst nach deiner ausdrücklichen Bestätigung in die App.

---

## 6. Ablage im Projekt

```
lernapp/
  _gliederung.md        Teile, Themen, IDs (Kern + freigegebener Zusatz)
  _lernstand.md         Status pro Thema, Baustellen, Trefferquoten, letzter Abgleich
  _sync.md              was wann in die App übertragen wurde (IDs, Datum, Quelle)
  _eingang.md           Vorschläge für Zusatzwissen mit Status
  notizen/JJJJ-MM-TT_<thema>.md  deine Notizen aus /nq-notiz (Originaltext + Bilder-Verweis)
  karten/K_<thema>.md   Sicherung aller Karten (Text + SVG, Verweis auf Bild)
  uebungen/U_<thema>.md Sicherung aller Übungen (Text + SVG + Lösung)
mentor/zusammenfassung/
  JJJJ-MM-TT_zusammenfassung[-light].md
  erklaeren/<thema>.md  aus --erklaeren
  schwachstellen.md     aus --schwach (wird jedes Mal neu geschrieben)
dev/nq-lernapp/
  _plan.md              dieser Plan
```

- Alles startet leer. HR-Dateien werden nicht kopiert.
- Die md-Dateien sind die Sicherung. Geht die App-Datenbank verloren, kann der Skill sie daraus neu befüllen. (Prüfungsläufe und gespeicherte Erklärungen sind nur in der App gespeichert.)
- Chart-Ausschnitte liegen als Bild beim App-Artefakt. In `K_`/`U_` und in den Notizen steht der Verweis darauf.

---

## 7. Skill `/nq-trading-lernapp`

**Aufruf:** `/nq-trading-lernapp [--thema ID] [--baustellen] [--eingang] [--karten n] [--fragen n] [--neu]`
Screenshots, die du mitschickst, werden als Chart-Ausschnitte verarbeitet. `--eingang` = nur offene Vorschläge durchgehen.

**Erster Lauf** (keine `lernapp/_sync.md` vorhanden oder `--neu`):
1. Leitfaden, Trading Plan, Lernprofil, Skill-Log und alle Research-Trades lesen.
2. `_gliederung.md` anlegen (nur Kern-Teile 1–8), `_eingang.md` leer anlegen.
3. Pro Thema Grundkarten und Übungen erstellen (Abschnitt 3), danach die Fehler-Inhalte (Abschnitt 4) und die Situationsübungen.
4. Begriffe aus den Reviews, die nicht im Leitfaden oder Plan stehen (z. B. Inside Day, fairer Preis, News-Hoch), als Vorschläge in den Eingang.
5. Alles Kern-Material in die NQ Lernapp schreiben und als `K_`/`U_` sichern, `_sync.md` und `_lernstand.md` anlegen.
6. Offene Vorschläge im Eingang auflisten und um Freigabe bitten.

**Folgende Läufe** (nur was fehlt):
1. `_sync.md` lesen → Datum des letzten Abgleichs.
2. Nur neue Quellen seit diesem Datum: neue Log- und Skill-Log-Einträge, neue Trades, Auswertungen, Wochen-Reviews, App-Fehler, neue Screenshots.
3. Doppelte vermeiden (gleiche Quelle + gleiches Muster = schon vorhanden).
4. Fehlende Themen auffüllen, wenn ein Thema unter dem Richtwert liegt.
5. Eingang: offene Vorschläge zur Freigabe zeigen, freigegebene übertragen.
6. Kurzer Bericht: «x neue Karten, y neue Übungen, davon z zu Baustellen · n Vorschläge offen».

**Mentor-Prinzip:** Vor dem Erstellen eine Frage: «Welche Baustelle willst du diese Woche üben, und woran merkst du im Chart, dass du sie wieder machst?» Die Antwort fliesst als Karte ein. `-direkt` überspringt die Frage (die Freigabe im Eingang bleibt trotzdem).

**Offen:** Neue Übungen bekommen optional ein Feld `level` (`easy`/`medium`/`hard`) für die Prüfungs-Stufe. Ohne das Feld leitet die App die Stufe aus dem Fragetyp ab.

---

## 8. Skill `/nq-notiz`

Für Infos, die du selbst in die Lernapp bringen willst: Erklärungen aus dem Chat, Dinge, die du übersehen hast, allgemeines Wissen (FVG, Marktphasen, Fairer Preis, News …), Tipps von Marcel, eigene Beobachtungen.

**Aufruf:** `/nq-notiz [--thema ID] [--neu-thema NAME]` + Text und/oder Screenshots.

**Ablauf:**
1. Deinen Text unverändert als Notiz ablegen (`lernapp/notizen/JJJJ-MM-TT_<thema>.md`), Screenshots als Verweis.
2. **Rückfrage, wenn nötig (max. 2):** z. B. «Gilt das für Long und Short?», «Woher stammt die Info (Marcel, eigener Trade, Buch)?». Keine Bewertung deiner Info, nur Klärung.
3. **Abgleich** mit Trading Plan und Leitfaden: passt / ergänzt / widerspricht. Widersprüche werden klar markiert.
4. **Thema zuordnen:** bestehender Kern-Teil oder Zusatz-Thema (neu nur mit deiner Zustimmung).
5. **Vorschlag** für Karten und Übungen (Anzahl, Typ, ggf. Grafik) als Eintrag in `_eingang.md`, Status `vorschlag`.
6. Am Ende: «Direkt freigeben?» → Ja = sofort in die App, Nein = bleibt im Eingang bis zum nächsten `/nq-trading-lernapp`.

**Kein Skill-Log**, da nichts bewertet wird.

---

## 9. Skill `/nq-trading-zusammenfassung`

**Aufruf:** `/nq-trading-zusammenfassung [--light | --full] [--thema ID] [--erklaeren THEMA] [--schwach [n]] [-direkt]`. Ohne Option: Fragerunde (Letzten Inhalt zusammenfassen · Thema einfach erklären · Meine Schwachstellen · Thema, Bereich oder alles). Details zu den neuen Modi in Abschnitt 12.

**Phase 1 (Mentor-Prinzip):** «Was sind aus deiner Sicht deine 3 grössten Schwächen gerade, und wo siehst du Fortschritt?» Danach erst die Zusammenfassung, mit Abgleich Selbstbild vs. Daten.

**Inhalt `--light` (1 Seite):**
- Top 3 Schwächen, je mit einem eigenen Beispiel (Datum, Uhrzeit, Delta / Volumen) und der Regel dazu
- Fortschritt in 3 Zahlen: Score-Trend Skill-Log, Trefferquote App, Karten in Box 4–5
- Disziplin in einer Zeile (echte Trades + Situationsübungen)
- Fokus für die nächste Woche (eine Sache)

**Inhalt `--full`:**
- Pro Skill (kontext-level, sweep, shift, retest-footprint, absorption, erschoepfung, stop-ziel, stufe, disziplin): Stand, Verlauf, Beispiele gut und schlecht
- Baustellen mit Verlauf seit Beginn
- Disziplin: Muster aus echten Trades vs. Trefferquote der Situationsübungen (weisst du es, und tust du es auch?)
- App: Trefferquote pro Thema (Kern und Zusatz getrennt), häufigste Fehlfragen, Leitner-Verteilung
- Skizzen zu den Schwächen (SVG)
- Kernregeln als Spickzettel

**Datenquellen:** Lernprofil, Skill-Log, Research-Trades, Wochen-Reviews, App-Daten (inkl. `exams`, `explanations`), freigegebene Notizen.
**Ablage:** `mentor/zusammenfassung/JJJJ-MM-TT_zusammenfassung[-light].md`. Unter 5 Live-Handelstagen keine Trend-Aussagen (Projektregel).

---

## 10. Anpassungen an bestehenden Teilen

- **Big Order (Entscheid 05.12.):**
  - Projektanweisungen, Zeile «Schwellen»: «Big Order ab 60 (News-Tage ab 100)» → «Big Order ab 60 (News-Tage ab 85), ab 100 starkes Signal». Das musst du in den Projektanweisungen selbst ändern.
  - `Trading_Plan_NQ.pdf` ist eine hochgeladene Datei und kann von hier aus nicht geändert werden. Entweder du lädst eine neue Version hoch, oder die Projektanweisung gilt als Nachtrag zum Plan.
- **Projektanweisungen:** neue Zeile «**Lernen:** /nq-trading-lernapp · /nq-notiz · /nq-trading-zusammenfassung».
- **/nq-woche-review-live**, **/nq-auswertung-research**, **/nq-trade-research:** am Ende ein Hinweis «Neue Lerninhalte → /nq-trading-lernapp». Wird im Review ein Konzept ausserhalb von Leitfaden und Plan erklärt, kommt ein Vorschlag in `lernapp/_eingang.md`. Optional die App-Trefferquote der Woche in die Kennzahlen.
- **Skill-Log:** bleibt für Research und Live. App-Ergebnisse stehen separat in `lernapp/_lernstand.md`, damit Üben und echtes Anwenden getrennt messbar bleiben.

---

## 11. Umsetzung (Reihenfolge)

- [ ] 0. Big-Order-Schwelle in den Projektanweisungen anpassen (du)
- [ ] 1. NQ Lernapp als neues Artefakt aus dem HR-Code erstellen, Texte anpassen, Datenbank leer
- [ ] 2. Fragetypen `bild`, `kerze`, `situation`, Bild-Karteikarten (SVG + Chart-Ausschnitt), Filter Kern/Zusatz, Button «Baustellen üben»
- [ ] 3. Mit 2–3 Testkarten und -fragen prüfen (Darstellung hell/dunkel, Handy)
- [ ] 4. Skill `/nq-trading-lernapp` schreiben (inkl. Eingang und Freigabe)
- [ ] 5. Skill `/nq-notiz` schreiben
- [ ] 6. Erster Lauf: Erstbefüllung Kern + Fehler-Inhalte + Situationsübungen, Eingang mit ersten Vorschlägen
- [ ] 7. Skill `/nq-trading-zusammenfassung` schreiben, ersten `--light`-Lauf machen
- [ ] 8. Projektanweisungen (Zeile «Lernen») und Hinweise in Woche-Review / Auswertung / Trade-Research ergänzen
- [ ] 9. Nach 2 Wochen prüfen: Wird geübt? Sinken die Fehler im Skill-Log? Wird der Eingang regelmässig geleert?
- [x] 10. Erweiterungen aus der HR Lernapp (08.12.): Prüfung, 💡 Erklärung / Eselsbrücke, Haiku für alle KI-Aufrufe (App publiziert)
- [ ] 11. Skill-Edits `/nq-trading-zusammenfassung` (`--erklaeren`, `--schwach`) übernehmen (du, über die Vorschlagskarte)
- [ ] 12. Test-Checkliste in Abschnitt 12 durchgehen

---

## 12. Erweiterungen 08.12.2026 (aus der HR Lernapp übernommen)

### KI-Modell
Alle KI-Aufrufe der App laufen mit **Haiku**: `const AI={model:'claude-haiku-5-5',modelTier:'quick',effort:'low'}`. Das gilt für Freitext bewerten (Üben und Prüfung), «Warum?» prüfen, Erklärungen und das Chatfeld. Frage und Lösung sind immer vorgegeben, Haiku vergleicht bzw. erklärt nur.

### Tab «Prüfung»
- **Setup:** Bereich (Kern/Zusatz/alle) · Umfang Mittel 20 / Gross 40 · Stufe Leicht / Gemischt / Schwer · Zeitdruck Normal / Knapp (−20 %) / Ohne Limit. Die letzte Wahl wird gemerkt.
- **Stufe:** Feld `level` (`easy`/`medium`/`hard`) an der Übung. Fehlt es: Richtig/Falsch = leicht, Auswahl (mc, bild, kerze, situation) = mittel, Freitext = schwer.
- **Auswahl:** gleichmässig über die Themen, passende Stufe zuerst, sortiert nach Thema und Typ (Richtig/Falsch → Auswahl → Freitext).
- **Zeit:** 60 / 90 / 240 s pro Typ, aufgerundet auf 5 Minuten. Die Endzeit wird gespeichert, bei 0:00 wird automatisch abgegeben. Eine laufende Prüfung übersteht das Neuladen (localStorage).
- **Ablauf:** Deckblatt → fixes Band mit Uhr («knapp» ab 5 Min), Fragen-Navigator, Markieren, Tasten (Pfeile, 1–4, M) → Übersicht vor der Abgabe → Bestätigung.
- **Bewertung:** Auswahl und Richtig/Falsch 1 Punkt, Freitext 2 Punkte (Haiku, 3 parallel, sonst selbst bewerten). Note = 1 + 5 × Punkte / Maximum, bestanden ab 4.0.
- **Auswertung:** Note, Punkte, Zeit · pro Thema (schwächstes zuerst) und pro Fragetyp · «Auf einen Blick» · «Nachlesen» mit Filter · «Nur Fehler wiederholen» · Notenverlauf im Prüfungs-Tab und im Lernstand.
- **Speichern:** `exams/nq` = `{runs:[{id, date, time, label, size, level, pressure, dur, used, auto, points, max, open, pct, grade, passed, topics, items:[{id, a, p, max, flag, fb}]}]}`, max. 30 Läufe. Jede Frage zusätzlich in `ergebnisse/nq` (`n`, `ok`, `lastOk`, `last`).

### Knopf «💡 Erklärung / Eselsbrücke»
- **Wo:** Üben (nach der Antwort und in «Nochmals anschauen»), Karteikarten (aufgedeckt), Prüfung (unter «Nachlesen»).
- **Ein Klick:** Eine gespeicherte Erklärung wird sofort gezeigt, ohne KI-Aufruf. Sonst schreibt Haiku 2–4 Sätze und nennt bei falscher Antwort den Denkfehler.
- **Mehr:** Eselsbrücke · Lösungsweg (max. 5 Schritte, z. B. Setup-Schritte 1–5) · Zusammenhang und Abgrenzung · «Anders erklären» mit Chart-Beispiel (beliebig oft).
- **Chatfeld** «Noch unklar? Frag hier kurz nach …», Enter schickt ab, die Antwort wird gestreamt.
- **Regeln für Haiku:** kurz, die Lösung der App gilt, keine Regeln, Schwellen oder Zahlen, die nicht im Trading Plan oder Leitfaden stehen, «Cash-Open», nur **fett** und Listen.
- **Speichern (automatisch):** Jede fertige Erklärung und jede Chat-Antwort wird ohne Knopf gespeichert (Fehlermeldungen nicht). Im Panel steht «✓ Automatisch gespeichert». «Nicht behalten» leert die gespeicherte Fassung, beim nächsten Klick wird neu erklärt. Dokument `explanations/nq__<id>` = `{subject:"nq", id, kind:"question"|"card", topicId, topic, question, parts:[{type:"short"|"mnemonic"|"steps"|"context"|"alt", text}], chat:[{q,a}], date}`. Texte max. 3000 Zeichen, die letzten 10 Rückfragen.

### `/nq-trading-zusammenfassung` erweitert
- **Für alle Modi:** nur Projekt-Inhalt (sonst als Ergänzung markiert oder nachfragen), Beginn mit «Einfach gesagt:», mind. eine Eselsbrücke, gespeicherte `explanations` mitlesen (Eselsbrücken markiert übernehmen, Rückfragen = was unklar war).
- **`--erklaeren THEMA`:** ½–1 Seite: Einfach gesagt · Kernidee · Chart-Beispiel · Eselsbrücke · Ablauf · Nicht verwechseln mit … · Dein Knackpunkt · Mini-Check (3 Fragen). Ablage `mentor/zusammenfassung/erklaeren/<thema>.md`.
- **`--schwach [n]`:** Fehler aus `ergebnisse/nq`, `exams/nq`, Box 1 mit n ≥ 2, Lernprofil, `explanations`. Gewichtung: zuletzt falsch > Fehlerquote > Anzahl > Status. Pro Thema: Wo es hakt · Richtig ist · Warum man sich vertut · Eselsbrücke · Mini-Check (2) · Quelle, am Schluss 3 nächste Schritte. Ablage `mentor/zusammenfassung/schwachstellen.md` (wird neu geschrieben).
- **Token sparen:** `project_search` vor `project_read`, App-Daten gezielt mit `db_get`/`db_query`.

### Test-Checkliste
- [ ] Prüfung Mittel/Gemischt/Normal starten, Tab wechseln und neu laden: Uhr läuft weiter
- [ ] Antworten ändern, markieren, Tasten 1–4 / Pfeile / M, Übersicht, Abgeben
- [ ] Freitext-Bewertung mit Fortschritt, Note, Nachlesen-Filter, «Nur Fehler wiederholen»
- [ ] Notenverlauf im Lernstand
- [ ] 💡 in Üben, «Nochmals anschauen», Karteikarten, Nachlesen; Mehr-Knöpfe, Chat → «✓ Automatisch gespeichert»; «Nicht behalten» → nächster Klick erklärt neu
- [ ] Beim zweiten Öffnen kein KI-Aufruf mehr (sofort sichtbar)
