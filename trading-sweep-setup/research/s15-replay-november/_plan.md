# Research · S15 Replay November

- **Thema-Slug:** s15-replay-november
- **Datum:** 2026-12-24 · **angepasst:** 2026-12-29 (vor dem ersten erfassten Replay-Tag)
- **Status:** offen
- **Ersetzt:** `m1-replay-november` (SL 50 fix, Entry M1). Die alten Trades zählen hier nicht mit.
- **Regeln:** `mentor/regel-stop-80.md` (Stand 29.12.) · **Übungsablauf:** `mentor/lernsystem.md`

## Ziel / Frage
1. Funktioniert das Setup im S15 mit Stop max. 80, Bubble ab 85 und Ziel 350, ohne Blick in die Zukunft?
2. Halte ich die Regeln bei jeder Entscheidung ein?
3. Nebenfrage, getrennt gezählt: Was bringt der **Volley**?

## Anlass
- Entscheid 24.12.2026: Replay neu anfangen, mit SL 80 und S15.
- Entscheid 29.12.2026: Regeln nach «Das Setup 2026» angepasst (`material/das-setup-2026.md`).

## Hypothese (meine Sicht)
- **Trefferquote 80 %** mit Stop max. 80 und Entry im S15 (24.12.2026, damals mit TP 600).
- ⚠️ Mit Ziel 350 vor Tag 1 bestätigen oder ändern, danach nicht mehr.
- Einordnung (Mentor, Oktober, n = 29, im Nachhinein, M1-Entry): Stop 80 / Ziel 350 = 26 von 29 (90 %), 3.9 R pro Trade. Stop 80 / Ziel 600 = 20 von 29 (69 %), 5.1 R. 350 trifft öfter, bringt pro Trade aber weniger. R als Untergrenze: Trades ohne erreichtes Ziel zählen 0.

## Erfolgskriterium (nur Plan-Trades, ohne Volley)
| Kriterium | Kennzahl | Schwelle |
|---|---|---|
| Ergebnis | Trefferquote A/A+ = 350 erreicht ÷ (350 erreicht + Stop), nur neue Tage | ≥ 80 % |
| Ertrag | R pro Trade, immer neben der Trefferquote lesen | wird ausgewiesen |
| Regeln | regelkonforme Entscheidungen ÷ alle Entscheidungen | ≥ 90 % (Vorschlag) |
| Stop | gesetzt = gemessen | 100 % (Vorschlag) |
| Erkennen | gehandelte A/A+ ÷ alle A/A+ im Rückblick | ≥ 70 % (Vorschlag) |

R = Ergebnis in Ticks ÷ tatsächlicher Stop in Ticks. BE-Ausstiege separat ausweisen.

## Regeln im Replay
- **Level:** Hochs und Tiefs der letzten 5 Tage, Sammelzone, H1. Geholt zwischen 15:30 und 18:00.
- **Sweep:** Order ab 85 auf oder hinter dem Level, höchstens 10 Ticks davor. Delta und Volumen notieren, aber nicht als No-Go.
- **Shift:** Pflicht. Zone vor dem Rücklauf festlegen.
- **Retest und Entry (S15):** Druck, Delta dreht, kein neues Extrem. Entry eine S15-Kerze nach der Dreh-Kerze.
- **Stop:** hinter dem ganzen Retest, max. 80, gemessen. Nie verbreitern.
- **Ziel:** 350. Zusätzlich notieren, wie weit der Preis bis zum alten Level und maximal lief (Läufer nur gerechnet).
- **BE:** bei 350 oder nach dem nächsten tieferen Hoch / höheren Tief.
- **Cash-Open:** kein Entry, solange die Kerzen > 3× Stop sind.
- **Fed-Tag:** kein Trade. **Dritter Test der Zone:** kein Trade.
- **Tagesende:** 2 Trades, 2 Verluste, ein Regelbruch oder ein Trade am Ziel.
- **18:00, Trade noch offen:** ganz raus oder Stop nachziehen. Entscheid und weiteren Verlauf notieren.
- **Wochenpause** (zwei Tage mit je 2 Verlusten): gilt nur live. Im Replay markieren, aber weiterspielen, damit die Stichprobe vollständig bleibt.
- Altes Level näher als 350 Ticks: offen, vor Tag 1 entscheiden.

## Sonderregel Volley (nur Research, nie live)
- **Bedingungen:** altes Level geholt · Order ab 85 am Level (gleiche Ortsregel) · Schluss zurück in höchstens **2 S15-Kerzen** · erstes Mal an diesem Level · Zeitfenster 15:30–18:00 · Cash-Open-Regel und Fed-Tag gelten auch hier.
- **Entry:** direkt nach dem Schluss zurück. **Stop zum Testen:** 80 Ticks ab Entry. **Ziel:** 350.
- **Immer notieren:** Abstand vom Entry bis zum Extrem in Ticks (im PDF teils rund 90–95), Gegenlauf, Anzahl Kerzen bis zum Schluss zurück, Grösse und Ort der Order, danach Shift und Retest ja/nein.
- **Zählung:** `setup` = «Volley», eigene Statistik. Ein Volley zählt nicht als einer der 2 Trades und nicht in die Trefferquote oben. Erst den Plan-Trade entscheiden, den Volley danach nur markieren.
- **Vergleich später:** Volley gegen Retest am selben Level: Trefferquote, R, wie oft kam kein Retest mehr? Stop 50 und Stop hinter dem Extrem nur rechnen.
- **Entscheid frühestens ab 30 Volleys.** Darunter nur Tendenz, keine Aufnahme in den Trading Plan.

## Datenquelle & Zeitraum
- November 2026, Chart bis 15:30 laden, dann Kerze für Kerze.
- **Zuerst die neuen Tage (13):** 11., 12., 13., 16., 17., 18., 19., 20., 23., 24., 25., 27. (verkürzt) und 30.11.
- **Danach die bekannten Tage (7):** 02.–06., 09. und 10.11. Mit `note: bekannt` erfassen und getrennt auswerten.
- Erst nach dem fertig gehandelten Tag zurückspulen und verpasste Setups markieren.
- Erfassung in TradingOS, Tagestext unter `research/s15-replay-november/trades/`, Screenshots in Notion.

## Mindest-Stichprobe
- 30 A/A+-Trades, darunter nur Tendenz. Der November reicht voraussichtlich nicht, dann mit Dezember verlängern (09.12. = Fed-Tag, auslassen).

## Benötigte Felder
- **TradingOS:** `date`, `time`, `direction`, `setup`, `rating`, `tp`, `tpPossible`, `sl`, `dd`, `crv`, `atr`, `outcome`, `note`, `risk`, `news`
- `sl` = **gemessener** Stop, nicht pauschal 80.
- **Beim Entry notieren, später nicht ändern:** Stufe · Order (Grösse, Ticks vor/hinter dem Level) · Uhrzeit Sweep · Absorption oder Erschöpfung mit Delta / Volumen · wievielter Test · Stop · ruhig ja/nein · Regelbruch ja/nein
- **Auch ohne Trade notieren:** Stelle, fehlender Schritt
- **Im Rückblick:** verpasstes Setup · maximale Ticks · Ticks bis zum alten Level · Tagestyp
- Orders 60–84 am Level ebenfalls notieren, damit sich 85 später prüfen lässt.

## Relevante Standardfragen
Edge · Volley · Ziel 350 vs. Läufer · SL 50 vs. 80 (nur gerechnet) · Uhrzeiten · Typische Fehler · News · Risk On/Off

## Risiken / Verzerrungen
- Bekannte Tage verfälschen die Trefferquote, deshalb getrennt.
- Replay ist ruhiger als live.
- S15 rauscht stärker, auch beim Shift: Ein kleiner Bruch ist schnell da. Solche Fälle mitzählen.
- Volleys im Rückblick nur dann zählen, wenn alle Bedingungen beim Kerzenschluss sichtbar waren.

## Auswertungen
- (noch keine)
