---
name: "git-backup-md"
description: "Text-Dokumente des aktuellen Claude-Projekts (HR oder Trading) und die dazugehörigen eigenen Skills als Backup in den lokalen Git-Ordner unter Programing/Claude_Ablage schreiben; zeigt zuerst das letzte Backup. Aufruf /git-backup-md [--hr|--trading] [--folder NAME] [--nur-md] [--ohne-skills|--nur-skills] [--status]."
---

# /git-backup-md

Sichert die Text-Dokumente des **aktuellen** Claude-Projekts **und die zum Projekt gehörenden eigenen Skills** in das passende Git-Repo auf dem PC. Zuerst zeigt der Skill, wann dieses Projekt zuletzt gesichert wurde. Committen und pushen macht der Nutzer selbst am PC.

## Konfiguration

| Bereich | Flag | Repo-Ordner auf dem PC | GitHub (privat) | Skill-Muster (Standard) |
|---|---|---|---|---|
| HR-Ausbildung | `--hr` | `C:\Users\domin\Programing\Claude_Ablage\hr` | `Dominikg77/hr-ausbildung` | `hr-*`, `git-backup-md` – nur im Master-Projekt (`hr/master/skills/`), Fach-Projekte sichern keine Skills |
| Trading | `--trading` | `C:\Users\domin\Programing\Claude_Ablage\trading` | `Dominikg77/trading-sweep-setup` | `nq-*`, `git-backup-md` |

- Basisordner (Device-Pfad): `~/Programing/Claude_Ablage`
- Jeder Bereichsordner ist ein eigenes Git-Repo (Monorepo pro Bereich).
- Pro Claude-Projekt ein Unterordner, z. B. `hr/master/`, `hr/hr-f-ug/`, `trading/trading-sweep-setup/`.
- Ordner- und Dateinamen, die der Skill selbst anlegt, sind englisch. Die gesicherten Dokumente behalten ihren Namen und Unterpfad aus dem Projekt (z. B. `claude/Lernsystem Konzept.md`), damit das Backup eins zu eins zur Quelle passt.
- Backup-Rhythmus: etwa monatlich. Ein Backup gilt als **aktuell**, wenn es höchstens 31 Tage alt ist.

## Optionen

- `--hr` / `--trading` – Bereich erzwingen. Ohne Flag wird er aus dem Projektnamen erkannt.
- `--folder NAME` – Unterordner für dieses Projekt erzwingen (englisch, kebab-case).
- `--nur-md` – nur `.md`-Dokumente sichern. Standard: **alle Text-Dokumente** des Projekts (z. B. `.md`, `.html`, `.txt`, `.csv`, `.json`, Vorlagen), ohne Bilder, PDFs, Office-Dateien und andere Binärdateien.
- `--status` – nur den Backup-Status anzeigen (Schritt 3) und dann aufhören, nichts schreiben.
- `--ohne-skills` – nur Projekt-Dokumente sichern, Skills auslassen.
- `--nur-skills` – nur die Skills sichern (Schritte 5b, 6, 7b), keine Projekt-Dokumente.

## Skill-Manifest

Welche Skills zu einem Projekt gehören, steht im Manifest `<bereich>/<ordner>/skills/README.md` im Repo. Der Nutzer muss nichts auswählen:
- **Muster** (eine Zeile `Muster: nq-*, git-backup-md`): alle eigenen Skills, deren Name passt, werden automatisch gesichert – auch neue (z. B. ein neuer `nq-…`-Skill).
- **Zusätzlich** (eine Zeile `Zusätzlich: name-a, name-b`): einzelne weitere Skills, die nicht zum Muster passen. Leer lassen, wenn keine.
- **Ausgeschlossen** (eine Zeile `Ausgeschlossen: name`): Skills, die trotz Muster nicht gesichert werden sollen.
- Darunter die Tabelle, die der Skill selbst pflegt: `| Skill | Status | Geändert in Claude | Gesichert | Notiz |`.
- Fehlt das Manifest, wird es beim ersten Lauf mit dem Skill-Muster aus der Konfiguration angelegt. Der Nutzer passt die drei Zeilen bei Bedarf am PC an.

Ein Chat sieht immer nur sein eigenes Projekt. `--hr --trading` zusammen oder „alle HR-Projekte“ geht deshalb nicht in einem Lauf. Wenn der Nutzer das verlangt, kurz erklären: pro Projekt einen Chat öffnen und dort `/git-backup-md` aufrufen.

## Ablauf

### 1. Bereich und Unterordner bestimmen
1. `Projects` → `project_info` aufrufen: Projektname und Dokumentliste mit `created_at` holen.
2. Bereich: Flag hat Vorrang. Sonst: Name beginnt mit „HR“ → `hr`; Name enthält „Trading“ oder „NQ“ → `trading`. Passt nichts, einmal kurz nachfragen.
3. Unterordner, in dieser Reihenfolge:
   - `--folder NAME`, falls angegeben;
   - die Zeile zu diesem Projektnamen in der Tabelle der `README.md` des Bereichs, falls vorhanden (so bleibt der Ordner stabil);
   - Master-Projekt des Bereichs (HR: Name ist „HR Ausbildung“ oder „HR Ausbildiung“) → `master`;
   - sonst Slug aus dem Projektnamen: Kleinbuchstaben, ä→ae, ö→oe, ü→ue, ß→ss, alle anderen Zeichen außer a–z und 0–9 → `-`, mehrfache `-` zusammenfassen, Rand-`-` entfernen. Beispiel: „HR-F-UG Unternehmen und Gesellschaft“ → nur das Kürzel vor dem ersten Leerzeichen nehmen, wenn der Name mit `HR-F-` beginnt → `hr-f-ug`; „Trading Sweep Setup“ → `trading-sweep-setup`.

### 2. Zugriff auf den PC
1. `get_device_info` aufrufen. Ist `~/Programing/Claude_Ablage` nicht unter `connectedFolders`, einmal `device_request_folder_access` mit genau diesem Ordner anfragen.
2. Ist die Desktop-App nicht erreichbar oder lehnt der Nutzer ab: abbrechen und sagen, dass der PC an und die Claude-Desktop-App offen sein muss. Nichts anderes versuchen.

### 3. Status zuerst melden
Bevor irgendetwas gesichert wird:
1. Aktuelle Ortszeit mit `current_time` holen.
2. Per `device_bash` die Zeile dieses Projekts aus der Tabelle „Projekte“ der Bereichs-`README.md` lesen (letztes Backup, Anzahl Dateien).
3. Daraus berechnen:
   - Tage seit dem letzten Backup;
   - Anzahl Projekt-Dokumente mit `created_at` nach dem letzten Backup (= neu seit dem Backup). Änderungen an bestehenden Dokumenten sieht man daran nicht; das kurz erwähnen, wenn die Zahl 0 ist.
4. Sofort mit `SendUserMessage` melden, z. B.:

   > **HR-F-UG → `hr/hr-f-ug/`**
   > Letztes Backup: **2026-12-07 15:10** (vor 3 Tagen, 12 Dateien) · 🟢 aktuell
   > Seit dem Backup neu im Projekt: 2 Dokumente

   Ampel: 🟢 bis 31 Tage, 🟡 32–45 Tage, 🔴 über 45 Tage. Gibt es noch keine Zeile: „Noch kein Backup für dieses Projekt“.
5. Mit `--status` hier aufhören. Sonst ohne Rückfrage weiter mit Schritt 4.

### 4. Bereichsordner vorbereiten (nur wenn etwas fehlt)
Mit `device_bash` unter `$HOME/mnt/Claude_Ablage/<bereich>/` prüfen. Fehlt `.gitignore` oder `README.md`, aus den Vorlagen unten anlegen. Bestehende Dateien nie überschreiben, außer der Projekttabelle in Schritt 7. Fehlt in einer bestehenden `.gitignore` die Zeile `!**/skills/**`, nur diese Zeile am Ende anhängen (sonst würden Skripte und Assets in Skill-Ordnern ignoriert).

### 5. Dokumente einsammeln
1. Aus `project_info` alle Einträge unter `docs` nehmen (das sind die Text-Dokumente, auch HTML-Apps und Vorlagen). Mit `--nur-md` nur `.md`. Alles unter `files` (PDFs, Bilder, Office-Dateien und andere Uploads) überspringen und im Bericht als „nicht gesichert“ zählen.
2. Jedes Dokument mit `project_read` lesen und **unverändert** nach `/mnt/user-data/outputs/git-backup/<bereich>/<ordner>/<pfad im projekt>` schreiben:
   - Kommt der Inhalt als lokaler Dateipfad zurück: mit `cp` kopieren.
   - Kommt er inline: exakt so mit dem `Write`-Tool schreiben. Nichts kürzen, umformulieren oder zusammenfassen.

### 5b. Skills einsammeln (ausser `--ohne-skills` oder HR-Fach-Projekt)
1. Manifest `<bereich>/<ordner>/skills/README.md` per `device_bash` lesen (Muster, Zusätzlich, Ausgeschlossen, Tabelle). Fehlt es: Muster aus der Konfiguration nehmen und das Manifest in Schritt 7b anlegen.
2. Die eigenen Skills des Nutzers finden: im Container `find ~/.claude/skills -name manifest.json` – in der `manifest.json` stehen alle Skills mit `name`, `updatedAt` und `isOwn`. Nur Skills mit `isOwn: true` berücksichtigen (keine eingebauten Anthropic- oder fremden Plugin-Skills). Der Skill-Ordner liegt neben der `manifest.json` als `<name>/`.
3. Auswahl = eigene Skills, deren Name zu einem Muster passt, plus «Zusätzlich», minus «Ausgeschlossen».
4. Jeden ausgewählten Skill-Ordner **komplett** (SKILL.md und alle weiteren Dateien wie Referenzen, Skripte, Vorlagen) unverändert nach `/mnt/user-data/outputs/git-backup/<bereich>/<ordner>/skills/<name>/` kopieren (`cp -r`). Nichts ändern, auch keine Frontmatter.
5. Status bestimmen:
   - **aktiv** – Skill im Account vorhanden.
   - **deprecated** – Skill steht in der Manifest-Tabelle bzw. liegt im Repo unter `skills/`, ist aber nicht mehr im Account (gelöscht oder umbenannt). Dateien im Repo **nicht löschen**, nur in der Tabelle `deprecated` mit Datum eintragen. Wurde er umbenannt (gleiche Beschreibung unter neuem Namen), in der Notiz «ersetzt durch `<neuer-name>`» vermerken.
   - Taucht ein deprecated Skill wieder im Account auf, wieder **aktiv** setzen.
6. Wenn der Cache keine `manifest.json` hat oder leer ist: Skills auslassen und im Bericht sagen, dass die Skills in dieser Sitzung nicht lesbar waren. Nichts als deprecated markieren.

### 6. Vergleichen und schreiben
1. Auf dem PC per `device_bash` die bestehenden Dateien im Zielordner mit `md5sum` auflisten (inklusive `skills/`), im Container ebenso für die neuen. Skills und Dokumente werden gleich behandelt: Ein geänderter Skill wird überschrieben, die alte Fassung bleibt im Git-Verlauf.
2. Einteilen in **neu**, **geändert**, **unverändert** und **nur noch lokal** (im Projekt gelöscht oder umbenannt).
3. Nur neue und geänderte Dateien mit `device_commit_files` nach `~/Programing/Claude_Ablage/<bereich>/<ordner>/<pfad>` schreiben (höchstens 50 pro Aufruf). Danach die Prüfsummen auf dem PC noch einmal mit denen im Container vergleichen.
4. „Nur noch lokal“-Dateien **nicht löschen**, nur im Bericht auflisten. Der Nutzer entscheidet selbst. Bei Skills gilt «nur noch lokal» als **deprecated** (Schritt 5b).

### 7. README aktualisieren
In der Tabelle „Projekte“ der Bereichs-`README.md` die Zeile für dieses Projekt anlegen oder aktualisieren: Projektname | Ordner | letztes Backup (`JJJJ-MM-TT HH:MM`, Ortszeit aus Schritt 3) | Anzahl gesicherter Dateien. Das Datum auch dann aktualisieren, wenn alle Dateien unverändert waren: Es zeigt, wann zuletzt geprüft wurde. Den Rest der README nicht ändern. Die Datei per `device_bash` in place bearbeiten (kurzes Python-Skript) und nicht neu abtippen.

### 7b. Skill-Manifest aktualisieren (wenn Skills gesichert wurden)
`<bereich>/<ordner>/skills/README.md` per `device_bash` mit einem kurzen Python-Skript in place bearbeiten: die Zeilen Muster/Zusätzlich/Ausgeschlossen unverändert lassen, die Tabelle neu schreiben – eine Zeile pro Skill, sortiert nach Name: Skill | `aktiv` / `deprecated seit JJJJ-MM-TT` | `updatedAt` aus der `manifest.json` (JJJJ-MM-TT) | heutiges Datum, wenn neu oder geändert, sonst bisheriges | Notiz (z. B. «ersetzt durch …»). Fehlt die Datei, aus der Vorlage unten anlegen.

### 8. Bericht
Kurz auf Deutsch:
- Projekt → Zielordner, Backup jetzt: Datum und Uhrzeit (vorher: Datum aus Schritt 3)
- Anzahl neu / geändert / unverändert / nur noch lokal / übersprungen, mit Dateinamen bei neu, geändert und nur noch lokal
- Skills: gesichert (neu / geändert / unverändert), neu deprecated, wieder aktiv – jeweils mit Namen
- Die Git-Befehle zum Kopieren:

```powershell
cd C:\Users\domin\Programing\Claude_Ablage\<bereich>
git add -A
git commit -m "Backup <JJJJ-MM> <ordner>"
git push
```

Git selbst nicht ausführen. Commit und Push macht der Nutzer am PC.

## Vorlagen

### `.gitignore`
```
# Alles ignorieren ...
*
# ... ausser Ordnern, Text-Dokumenten und Repo-Dateien
!*/
!*.md
!*.html
!*.txt
!*.csv
!*.json
!.gitignore
# Skill-Ordner komplett (inkl. Skripte und Assets)
!**/skills/**
```

### `skills/README.md` (Skill-Manifest)
```
# Skills – <Projektname>

Eigene Claude-Skills, die zu diesem Projekt gehören. Gepflegt von /git-backup-md.
Die drei Zeilen unten darfst du anpassen; die Tabelle schreibt der Skill.

Muster: <Skill-Muster aus der Konfiguration>
Zusätzlich:
Ausgeschlossen:

| Skill | Status | Geändert in Claude | Gesichert | Notiz |
|---|---|---|---|---|
```

### `README.md` (HR)
```
# HR-Ausbildung – Backup

Backup der Text-Dokumente (Markdown, HTML, Vorlagen) aus den Claude-Projekten der HR-Ausbildung (HR-Assistent/in).
Arbeitsquelle sind die Claude-Projekte. Dieses Repo ist nur ein Backup mit Versionsverlauf.

## Inhalt
- `master/` – Projekt „HR Ausbildung“: Konzepte, Vorlagen, Ablage
- `<fach-kürzel>/` – ein Ordner pro Fach-Projekt, z. B. `hr-f-ug/` (Unternehmen und Gesellschaft)
- Pro Fach: Text-Fassungen der Unterlagen, Gliederung, Lernstand, Zusammenfassungen, Notizen, Karteikarten/Übungen

## Nicht enthalten
PDFs, Fotos von Buchseiten und andere Originale. Diese bleiben in Claude bzw. Google Drive.

## Ablauf
1. Im jeweiligen Claude-Projekt `/git-backup-md` aufrufen (ca. einmal im Monat, pro Projekt).
2. Hier `git add -A`, `git commit`, `git push`.

**Privat halten:** Die Inhalte basieren auf urheberrechtlich geschütztem Lehrmaterial.

## Projekte
| Projekt | Ordner | Letztes Backup | Dateien |
|---|---|---|---|
```

### `README.md` (Trading)
```
# Trading – Backup

Backup der Text-Dokumente (Markdown, HTML, Vorlagen) aus den Claude-Projekten zum Trading (Setups, Reviews, Research, Lernprofil).
Arbeitsquelle sind die Claude-Projekte. Dieses Repo ist nur ein Backup mit Versionsverlauf.

## Inhalt
- Ein Ordner pro Claude-Projekt, z. B. `trading-sweep-setup/`

## Nicht enthalten
Screenshots, PDFs und andere Originale.

## Ablauf
1. Im jeweiligen Claude-Projekt `/git-backup-md` aufrufen (ca. einmal im Monat, pro Projekt).
2. Hier `git add -A`, `git commit`, `git push`.

## Projekte
| Projekt | Ordner | Letztes Backup | Dateien |
|---|---|---|---|
```