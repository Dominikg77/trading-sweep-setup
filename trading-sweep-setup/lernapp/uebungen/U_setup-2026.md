# Übungen · Das Setup 2026 und neue Regeln (29.12.2026)

Grundlage: `mentor/regel-stop-80.md` (Stand 29.12.), `material/das-setup-2026.md`.

## `uebungen/nq-sweep-regeln-2912`
### u-swp-009 · bild
**Frage:** Welche Order erfüllt die Regel?
- A
- ✅ B
- C
- Keine
**Erklärung:** A hat genug Kontrakte, liegt aber 30 Ticks vor dem Level. C liegt richtig, hat aber nur 70. Nur B erfüllt beides: ab 85 und höchstens 10 Ticks davor.
**Lösung:** B: 110 Kontrakte, 6 Ticks vor dem Level.
**Quelle:** Entscheid 29.12.2026 · Schema
**Skizze:** `svg-2026-12-29-ort`

### u-swp-010 · mc
**Frage:** Fall (konstruiert): Um 18:20 wird das Tageshoch geholt, mit Order 140 am Level. Was gilt?
- Trade, die Order ist stark
- Trade mit halber Grösse
- ✅ Kein Trade, ausserhalb des Zeitfensters
- Trade nur bei Delta über 500
**Erklärung:** Das Level muss zwischen 15:30 und 18:00 geholt werden. Die Stärke der Order ändert daran nichts.
**Quelle:** Entscheid 29.12.2026

## `uebungen/nq-stop-ziel-regeln-2912`
### u-stp-009 · bild
**Frage:** Du bist mit 1 Micro short, der Preis steht bei +350 Ticks. Das alte Tief liegt noch tiefer. Was tust du?
- ✅ Ganz raus
- Weiterlaufen lassen ohne BE
- Halb raus
- Stop auf 80 zurücksetzen
**Erklärung:** 350 ist das feste Ziel. Halb raus geht erst ab 2 Micros. Der Trade ist am Ziel, der Tag ist beendet.
**Lösung:** Ganz raus: 1 Micro lässt sich nicht teilen, und ein Trade am Ziel beendet den Tag.
**Quelle:** Entscheid 29.12.2026
**Skizze:** `svg-2026-12-29-ziel`

### u-stp-010 · situation
**Frage:** Dein Short steht bei +90 Ticks, ein tieferes Hoch gibt es noch nicht. Du willst den Stop auf den Einstieg ziehen. Was gilt?
- BE ist immer sicherer
- Sofort schliessen
- Stop vergrössern
- ✅ Stehen lassen, bis die BE-Regel erfüllt ist
**Erklärung:** BE erst bei 350 Ticks oder nach dem nächsten tieferen Hoch. Am 16.12. hast du BE dreimal zu früh gezogen, die Ideen waren richtig.
**Lösung:** Stop bleibt, weil weder 350 Ticks noch ein tieferes Hoch erreicht ist.
**Quelle:** Entscheid 29.12.2026 · Live 16.12.2026

## `uebungen/nq-stufe-regeln-2912`
### u-stu-021 · mc
**Frage:** Fall (konstruiert): Fed-Tag, 15:45. Altes Tief geholt, Order 160 am Level, Shift da, Retest mit Absorption, Stop 45 Ticks. Was gilt?
- A+ handeln
- A handeln
- Nur bis 19:00 handeln
- ✅ Kein Trade
**Erklärung:** Fed-Tag = kein Trade, egal wie gut das Setup aussieht.
**Quelle:** Entscheid 29.12.2026

### u-stu-022 · mc
**Frage:** Fall (konstruiert): 16:20, Vortagestief geholt, Order 120 knapp darunter, Delta −210. Shift und Retest mit Erschöpfung, keine Order am Retest, Stop 50 Ticks. Welche Stufe?
- A+
- ✅ A
- B
- Kein Trade, Delta unter 250
**Erklärung:** Alle Pflichtpunkte sind da. Ohne Order am Retest ist es A statt A+. Das schwache Delta ist kein No-Go.
**Quelle:** Entscheid 29.12.2026

## `uebungen/nq-disziplin-regeln-2912`
### u-dis-009 · situation
**Frage:** Dienstag: 2 Verluste. Mittwoch: wieder 2 Verluste. Am Donnerstag sieht die Vorbereitung sehr gut aus. Was tust du?
- Handeln, aber nur A+
- Nur einen Trade nehmen
- ✅ Diese Woche nicht mehr live handeln
- Handeln, um die Woche zu retten
**Erklärung:** Zwei Tage hintereinander am Tageslimit: Der Rest der Woche ist frei, auch bei guter Vorbereitung.
**Lösung:** Nicht live handeln. Nach zwei Tagen am Limit ist der Rest der Woche frei.
**Quelle:** Entscheid 29.12.2026

## `uebungen/nq-volley`
### u-vol-001 · bild
**Frage:** Welcher Einstieg ist live erlaubt?
- A
- ✅ B
- Beide
- Keiner
**Erklärung:** B hat Shift und Retest. A ist ein Volley: nur im Research, getrennt gezählt.
**Lösung:** B, weil Shift und Retest vorhanden sind. Der Volley ist nur fürs Research.
**Quelle:** Entscheid 29.12.2026 · Schema
**Skizze:** `svg-2026-12-29-zwei_f`

### u-vol-002 · mc
**Frage:** Research (konstruiert): Hoch geholt, Order 120 am Level, der Schluss zurück kommt erst nach 5 Kerzen. Was gilt?
- Volley, sofort rein
- Volley mit halber Grösse
- ✅ Kein Volley, Rücklauf abwarten
- Tag beenden
**Erklärung:** Mehr als 2 Kerzen = kein Volley. Dann zählt nur der Rücklauf nach dem Shift.
**Quelle:** Das Setup 2026 (KingSize), S. 6

### u-vol-003 · rf
**Frage:** Beim zweiten Mal am selben Level ist ein Volley noch gültig.
**Richtig:** Nein
**Erklärung:** Nur beim ersten Mal. Am 03.03. lief der zweite Versuch rund 113 Ticks dagegen.
**Quelle:** Das Setup 2026 (KingSize), S. 7, 40

### u-vol-004 · situation
**Frage:** Live: Das Hoch wird geholt, die Kerze schliesst sofort zurück, der Preis läuft weg. Kein Shift, kein Retest. Du denkst an den Volley. Was tust du?
- ✅ Nicht handeln, die Stelle fürs Research notieren
- Sofort rein, der Rücklauf kommt nicht
- Kleiner Volley mit engem Stop
- Limit weiter unten legen
**Erklärung:** Live ist der Shift Pflicht. Der Volley ist nur Research, hinterherspringen wäre FOMO.
**Lösung:** Kein Trade ohne Shift und Retest. Ich notiere die Stelle fürs Research.
**Quelle:** Entscheid 29.12.2026

