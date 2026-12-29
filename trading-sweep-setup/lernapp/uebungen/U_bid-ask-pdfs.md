# Übungen · PDFs «Bid und Ask einfach erklärt» und «Liquidität Market Profile» (E-048 … E-054, 2026-12-19)

App-Dokumente: `uebungen/nq-orderbuch` (zusatz), `uebungen/nq-auktion` (zusatz), `uebungen/nq-absorption-riese`, `uebungen/nq-kontext-level-liq`, `uebungen/nq-stop-ziel-kosten`. Skizzen: `lernapp/grafiken-2026-12-19.md`.

## orderbuch
### u-ord-001 · rf
**Aussage:** Ein Stop-Loss garantiert genau den Stoppreis. → **Falsch**
**Erklärung:** Beim Erreichen wird der Stop zum Market-Order, der Fill kann einige Ticks schlechter sein (PDF S. 3). Slippage einplanen (Plan: max. 50 Ticks, hinter den Docht).
**Quelle:** PDF Bid und Ask S. 3 · E-048

### u-ord-002 · mc
**Frage:** Bid ist 90, Ask ist 100. Du willst sofort kaufen. Was zahlst du?
**Optionen:** 90, den Bid · 95, die Mitte · **100, den Ask ✅** · 105, Ask plus Aufschlag
**Erklärung:** Sofort kaufen = Ask nehmen (Market-Order), du zahlst den Spread. Bei 90 anstellen wäre ein Limit.
**Quelle:** PDF Bid und Ask S. 3 · E-048

### u-ord-003 · bild · Skizze `svg-2026-12-19-orderbuch`
**Frage:** Orderbuch (Schema): Du kaufst 20 Kontrakte per Market-Order. Wo wirst du gefüllt?
**Optionen:** 20 bei 27.000,50 · **12 bei 27.000,50 und 8 bei 27.000,75 ✅** · 20 bei 27.000,25 · 8 bei 27.000,50 und 12 bei 27.000,75
**Erklärung:** Verkäufer von unten nach oben fressen: erst 12 (Stufe leer), dann 8 bei 27.000,75. Der Kauf schiebt den Preis hoch = Slippage (PDF S. 4).
**Quelle:** PDF Bid und Ask S. 4 · E-049

### u-ord-004 · mc
**Frage:** Eine Footprint-Kerze: 79 Käufer griffen sofort zu, 92 Verkäufer. Wie gross ist das Delta?
**Optionen:** +13 · +171 · −171 · **−13 ✅**
**Erklärung:** Delta = Käufer minus Verkäufer = 79 − 92 = −13 (PDF S. 7).
**Quelle:** PDF Bid und Ask S. 7 · E-049

## auktion
### u-auk-001 · bild · Skizze `svg-2026-12-19-auktion-zwei` (zwei Kerzen, siehe Grafikdatei)
**Frage:** Schema: Links steht am Hoch 31 | 28 (Bid | Ask), rechts 7 | 0. Was zeigt die rechte Kerze am Hoch?
**Optionen:** Offene Auktion · **Geschlossene Auktion: oben kaufte niemand mehr ✅** · Absorption durch einen Riesen · Erschöpfung der Käufer
**Erklärung:** Eine 0 beim Ask am Hoch = Auktion dort fertig (PDF S. 10). Nur ein Hinweis; Entry erst nach Shift und Retest (Plan: No-Go).
**Quelle:** PDF Bid und Ask S. 10 · E-051

### u-auk-002 · rf
**Aussage:** Eine 0 beim Ask am Hoch heisst, der Preis muss unbedingt zurück und das Hoch noch einmal holen. → **Falsch**
**Erklärung:** Das gilt für die offene Auktion. Bei einer 0 muss der Preis nicht zurück (PDF S. 10).
**Quelle:** PDF Bid und Ask S. 10 · E-051

### u-auk-003 · mc
**Frage:** Am Hoch einer Kerze stehen auf beiden Seiten Zahlen (31 | 28). Was liegt laut PDF näher?
**Optionen:** **Der Preis kommt oft zurück und macht die Auktion fertig ✅** · Der Preis muss nie mehr dorthin · Sofort Short, das Hoch ist erledigt · Absorption ist bestätigt, Entry eine Kerze danach
**Erklärung:** Zahlen auf beiden Seiten = offen. Auch dann kein Entry ohne Shift und Ablehnung am Retest (Plan: No-Go).
**Quelle:** PDF Bid und Ask S. 10 · E-051

## absorption
### u-abs-019 · bild · Skizze `svg-2026-12-19-footprint` · Baustelle `absorption`
**Frage:** Kerze ins H1-Hoch (Schema): Delta +253, Volumen sehr hoch, 150 beim Ask, danach dreht der Preis ab. Wer war stärker?
**Optionen:** Die Käufer, weil das Delta positiv ist · **Der Riese beim Ask, weil der Preis nach dem Druck abdreht ✅** · Niemand, das Delta ist zu klein · Die Käufer, weil das Volumen so hoch ist
**Erklärung:** Stärker ist, wer am Ende den Preis bestimmt (PDF S. 9). Ein Hinweis; Entry erst nach Shift und Retest.
**Quelle:** PDF Bid und Ask S. 9 · E-050

### u-abs-020 · mc · Baustelle `absorption`
**Frage:** Beim Ask stehen im Beispiel 34, 48, 150, 62, 41 und 30. Welche Zahlen zählen nach Plan an einem normalen Tag als Big Order?
**Optionen:** Nur die 150 · **150 und 62 ✅** · 150, 62 und 48 · Keine, die Schwelle ist 100
**Erklärung:** Plan: ab 60, News-Tage ab 100 (Plan: Execution, Schritt 2). Das PDF rechnet mit 85, dort zählt nur die 150. An einem News-Tag nach Plan nur die 150.
**Quelle:** PDF Bid und Ask S. 8 und 9 · Plan · E-050

## kontext-level
### u-lvl-009 · mc
**Frage:** Der Preis fährt unter das Vortagestief, kehrt innert Minuten in die Range zurück, grosse Orders stehen gegen die Bewegung. Welcher Fall?
**Optionen:** Akzeptanz: Ausdehnung nach unten · Neuer Wert draussen · **Sweep: Ablehnung, zurück nach innen (VAL, POC, VAH) ✅** · Rotation im Vortagesprofil, nichts passiert
**Erklärung:** Merkmale von Fall 1 (PDF Market Profile S. 5). Entry erst nach Shift und Retest.
**Quelle:** PDF Liquidität Market Profile S. 5 · E-053

### u-lvl-010 · rf
**Aussage:** Ein grosser Käufer findet seine Verkäufer in den Buy-Stops über dem Hoch. → **Falsch**
**Erklärung:** Er findet sie in den Sell-Stops unter dem Tief. Die Buy-Stops über dem Hoch geben einem grossen Verkäufer die Käufer (PDF Market Profile S. 4).
**Quelle:** PDF Liquidität Market Profile S. 4 · E-052

## stop-ziel
### u-stp-008 · mc
**Frage:** Pauschal 3 Ticks Kosten pro Trade. Wie viel vom Ziel frisst das bei 20 Ticks und bei 300 Ticks?
**Optionen:** 3 % und 0.3 % · 30 % und 3 % · 6 % und 0.5 % · **15 % und 1 % ✅**
**Erklärung:** 3/20 = 15 %, 3/300 = 1 %. Darum Ziele von 300 bis 400 Ticks (Plan).
**Quelle:** PDF Bid und Ask S. 12 · E-054 · Plan: Execution
