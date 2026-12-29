# Range · Karten und Übungen (aus /nq-notiz 07.12.2026, E-010)

App-Dokumente: `decks/nq-range`, `uebungen/nq-range` · themaId `range` · art `zusatz` · Notiz: `lernapp/notizen/range.md` · Grafiken: `lernapp/grafiken-range.md`

## Karten
### k-rng-001 · qa mit Grafik `svg-range_a`
**Frage:** Was passiert in einer Range?
**Antwort:** Positionierung und Liquidierung. An den Extremen liegen Stops, Take-Profits und Limit-Orders; Positionen werden auch im Mittelteil aufgebaut, um einen guten Durchschnittspreis zu erzielen.
**Quelle:** Call 07.12.2026 · Plan: Range-Extreme als Level

### k-rng-002 · qa
**Frage:** Warum faked der Markt eine Range – und wie läuft das ab?
**Antwort:** An den Extremen steigen viele ein. Institutionelle passen ihre Limits an oder ziehen Liquidität zurück → schneller Dump aus der Range, viele eröffnen zusätzlich Shorts. Unter der Range liegt die Liquidität für grössere Orders (Durchschnittspreis verbessern). Sichtbar an Delta, Volumen und grossen Orders – danach zurück in die Range.
**Quelle:** Call 07.12.2026 · Leitfaden: Sweep

### k-rng-003 · qa mit Grafik `svg-range_b` · Tags `kontrast`
**Frage:** Bruch oder Absorption am Range-Extrem – woran unterscheidest du sie?
**Antwort:** Bruch: impulsiv raus, wenig Gegenwehr, einseitige Auktion (FVG), Shift – der Re-Test bestätigt, dann Setup in Bruchrichtung. Absorption: hohes Delta und Volumen, grosse Limits getroffen, Preis kommt nicht weiter und kehrt in die Range zurück – Shift abwarten, Setup in Gegenrichtung.
**Quelle:** Call 07.12.2026 · Leitfaden: Die zwei Retest-Varianten

### k-rng-004 · cloze
**Text:** Bruch: Preis verlässt die Range {{impulsiv}} und bestätigt den Shift durch einen {{Re-Test}}. Absorption: Viel Orderflow trifft auf {{passive Liquidität}}, der Preis kommt nicht weiter und kehrt {{in die Range}} zurück.
**Quelle:** Call 07.12.2026 (Merksatz)

## Übungen
### u-rng-001 · mc · Tags `kontrast`
**Frage:** Der Preis läuft über das Range-Hoch, hohes Delta und Volumen, grosse Limit-Orders werden getroffen – aber er kommt nicht weiter und dreht schnell zurück in die Range. Was ist das?
**Optionen:** Bruch – Long-Setup suchen · **Absorption – Rückkehr in die Range, Shift abwarten, dann Short-Setup oben** ✅ · Erschöpfung · Kein Signal
**Erklärung:** Aggressive Market-Orders werden von passiven Limits absorbiert: kein neues Extrem, Rückkehr in die Range (Leitfaden: Die zwei Retest-Varianten). Entry erst nach Shift und Retest.
**Musterlösung (Warum-Frage):** Absorption: viel Orderflow, kein Weiterlaufen, Rückkehr in die Range. Shift abwarten, dann Short am oberen Range-Bereich.
**Quelle:** Call 07.12.2026

### u-rng-002 · rf
**Aussage:** Viel Volumen beim Ausbruch aus der Range bestätigt den Bruch. → **Falsch**
**Erklärung:** Viel Volumen allein ist kein Beweis – es kann auch starke Gegenwehr und Absorption zeigen. Ein Bruch zeigt sich durch impulsive Bewegung, wenig Gegenwehr, einseitige Auktion (FVG) und Shift; bestätigt wird er erst durch den Re-Test.
**Quelle:** Call 07.12.2026

### u-rng-003 · situation · Baustelle `entry-zu-frueh` · Tags `disziplin`
**Frage:** Der Preis bricht impulsiv über das Range-Hoch, wenig Gegenwehr, eine einseitige Auktion (FVG) bleibt zurück. Was tust du?
**Optionen:** Sofort Long, bevor es wegläuft · Short am Ausbruch – das ist ein Fake · **Re-Test abwarten; bestätigt er den Bruch, nach einem Long-Setup suchen** ✅ · Limit mitten in die FVG legen
**Erklärung:** Der Bruch ist erst mit dem Re-Test bestätigt (Leitfaden: Schritt 4 · Plan: No-Go «Kein Entry ohne sichtbare Ablehnung»). Sofort einsteigen wäre ein Entry ohne Retest – FOMO.
**Musterlösung (Warum-Frage):** Nicht hinterherspringen. Re-Test abwarten, Ablehnung prüfen, dann Long-Setup.
**Quelle:** Call 07.12.2026
