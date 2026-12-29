---
name: "nq-notiz"
description: "Eigene Infos zum NQ-Trading (Chat-Erklärungen, Übersehenes, FVG, Marktphasen, Fairer Preis, News, Tipps von Marcel) im Projekt Trading Sweep Setup als Notiz ablegen und als Vorschlag für die NQ Lernapp in den Eingang stellen."
---

# /nq-notiz – Zusatzwissen festhalten, getrennt vom Setup

Aufruf: `/nq-notiz [--thema ID] [--neu-thema NAME] [--offen]` + Text und/oder Screenshots.

Hält Infos fest, die der Nutzer selbst in die NQ Lernapp bringen will: Erklärungen aus dem Chat, Dinge, die er in einer Auswertung übersehen hat, allgemeines Wissen (FVG, Marktphasen, Fairer Preis, News, welche News relevant sind, Verhalten am News-Hoch …), Tipps von Marcel, eigene Beobachtungen. Die Notiz ist eine **Ergänzung**: Trading Plan und Leitfaden bleiben massgeblich (bei Widerspruch gilt der Plan). Grundlage: `dev/nq-lernapp/_plan.md`, Abschnitte 5 und 8.

Sprache Deutsch (Schweiz, «ss»). Preise mit Punkt, Abstände in Ticks, Footprint als «Delta / Volumen». US-Open 15:30 = «Cash-Open». **Nichts dazuerfinden:** nur festhalten, was der Nutzer sagt oder was im Gespräch wirklich geklärt wurde. Keine Zahlen erfinden; Unlesbares mit «?» markieren.

Kein Mentor-Prinzip mit Bewertung und **kein Skill-Log**: Es wird nichts bewertet.

## Optionen
- `--thema ID`: Thema vorgeben (Kern-ID aus `lernapp/_gliederung.md` oder Zusatz-ID wie `fvg`, `marktphasen`, `fairer-preis`, `news`, `begriffe`, `uebersehen`).
- `--neu-thema NAME`: neues Zusatz-Thema vorschlagen (Slug in Kleinbuchstaben).
- `--offen`: nichts speichern, nur die offenen Vorschläge aus `lernapp/_eingang.md` auflisten und anbieten, sie jetzt freizugeben.

## Ablauf

### 1. Inhalt sammeln
- Quelle ist der Text des Nutzers (und mitgeschickte Screenshots). Ohne Text, aber mitten in einem Gespräch: das zuletzt im Chat Geklärte nehmen und es dem Nutzer in 2–4 Stichpunkten zur Bestätigung zeigen, bevor gespeichert wird.
- Höchstens **2 Rückfragen**, nur zur Klärung, nie zur Bewertung, z. B. «Gilt das für Long und Short?», «Woher stammt die Info (Marcel, eigener Trade, Buch, Video)?», «Zu welchem Tag/Trade gehört der Screenshot?». Danach speichern.

### 2. Thema zuordnen
- `lernapp/_gliederung.md` lesen. Passt der Inhalt zu einem Kern-Thema (z. B. Absorption, Entry), dieses nehmen; sonst ein bestehendes Zusatz-Thema.
- Passt nichts: ein neues Zusatz-Thema vorschlagen (Slug + Name) und nur mit Zustimmung des Nutzers anlegen. Neue Zusatz-Themen kommen in `_gliederung.md` unter «Zusatz (Teil 9)» mit dem Vermerk «(nur Notizen, noch nicht in der App)».
- Geht es um mehrere Themen, pro Thema eine eigene Notiz.

### 3. Abgleich mit Plan und Leitfaden
`Trading_Plan_NQ.pdf` und `Sweep-Shift-Retest_Leitfaden_NQ.pdf` per `project_search` zum Thema durchsuchen. Jede Aussage erhält einen Vermerk:
- ✅ stimmt mit Plan/Leitfaden überein
- ➕ ergänzt (steht dort nicht oder nur knapp)
- ⚠️ widerspricht → «Plan gilt:» mit der Planaussage. Die Abweichung sichtbar lassen, nicht glätten.

Zuerst `mentor/regel-stop-80.md` lesen: Diese Datei enthält die aktuellen Entscheide des Nutzers (z. B. Big Order ab 85 an allen Tagen, Stop max. 80, Ziel 350, Entscheid 29.12.2026) und geht vor Plan und Leitfaden. Was damit übereinstimmt, gilt als ✅ mit Hinweis auf den Entscheid.

### 4. Notiz speichern
Pfad: `lernapp/notizen/<themaId>.md` (eine Datei pro Thema, chronologisch ergänzt). Gibt es die Datei, zuerst lesen und ergänzen, nie überschreiben; Doppeltes zusammenführen. Format pro Eintrag:

```
## JJJJ-MM-TT · <kurzer Titel>
**Quelle:** <Marcel / eigener Trade TT.MM. HH:MM / Chat / Buch …>
**Originaltext:** <Text des Nutzers, unverändert>
**Kern:** 2–4 Stichpunkte in einfachen Worten, mit Beispiel
**Abgleich:** ✅ / ➕ / ⚠️ Plan gilt: …
**Bilder:** <Verweis auf Screenshot, falls vorhanden>
**Eingang:** E-NNN
```

Screenshots: nicht in die Notiz einbetten, nur beschreiben, worauf sie sich beziehen. Sollen sie in die App, merkt der Vorschlag «Chart-Ausschnitt» vor; `/nq-trading-lernapp` schneidet sie zu.

### 5. Vorschlag in den Eingang
`lernapp/_eingang.md` lesen und eine Zeile pro Notiz anhängen (nächste freie ID `E-NNN`):
`| E-NNN | JJJJ-MM-TT | /nq-notiz (<Quelle>) | <themaId> | <Inhalt kurz> | <z. B. 2 Karten, 1 Bildfrage> | <✅/➕/⚠️ …> | vorschlag | |`

Vorschlag-Grösse: pro Notiz 1–3 Karten und 0–2 Übungen; eine Bildfrage nur, wenn ein Bild oder ein klares Schema dazu passt.

### 6. Freigabe
Am Ende fragen (AskUserQuestion, eine Frage): **«Direkt in die App übernehmen?»** – Ja / Nein, später / Ändern.
- **Ja:** Status in `_eingang.md` auf `freigegeben` setzen und den Inhalt mit dem Ablauf von `/nq-trading-lernapp` (Schritte 4 und 5: in die App schreiben, `K_/U_` und `_sync.md` sichern) übertragen. Zusatz-Themen mit `art: "zusatz"` und Teil «9 Zusatzwissen» in `lernstand/nq`. Bei ⚠️ nur nach ausdrücklicher Bestätigung.
- **Nein, später:** bleibt `vorschlag`; wird beim nächsten `/nq-trading-lernapp` zur Freigabe gezeigt.
- **Ändern:** Anpassung übernehmen, Status `geaendert`, dann wie «Ja».

### 7. Abschluss (kurz)
- Was gespeichert wurde: Notiz-Pfad, Eingang-ID, Thema.
- Jede ⚠️-Abweichung zum Plan nennen.
- Pfad in einer Zeile bestätigen.

## Qualität
- Eine gute Notiz versteht man in drei Wochen ohne das Gespräch: kurz, konkret, mit Beispiel.
- Keine Chat-Floskeln, kein Gesprächsverlauf, nur das Ergebnis.
- Der Nutzer entscheidet: Will er etwas nicht speichern oder anders formuliert haben, wird das übernommen.