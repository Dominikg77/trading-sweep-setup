# Idee zur Auswertung · ATR-Split mit SL 80 · 30.11.2026

Gehört zu `research/m1-sweep-oktober/2026-11-30_auswertung.md`. Tags: sl, edge, fehler

## Meine Idee (Phase 2, korrigiert)
- Erste Version: ATR ≤ 20 mit TP 500 / SL 50 und ATR > 20 mit TP 700 / SL 75, Risiko über SL 75 gerechnet. Das war nicht gemeint.
- Gemeint: Bei **ATR über 20, besser über 25** bewusst **SL 80** und **TP erhöhen**. Darunter SL 50.
- Risiko: 250 $ pro Trade. Bei SL 80 sind das 0.625 NQ, bei SL 50 1 NQ. R = Ergebnis in Ticks ÷ SL.

## Annahmen
- Alle 29 Trades. Simulation: Worst Case (nicht Entschiedene = −SL) / Untergrenze (= 0) / TradingOS-Methode (= tatsächliches Ergebnis).
- Gruppen: ATR > 20: 21 Trades (15 W / 6 L), ATR ≤ 20: 8 Trades (7 W / 1 L). ATR > 25: 11 Trades (6 W / 5 L), ATR ≤ 25: 18 Trades (16 W / 2 L).
- Verluste ATR > 25: dd 63, 67, 74, 90, 196. Kleinster tpPossible in dieser Gruppe: 644.

## Ergebnis A: nur die Gruppe mit hohem ATR (R pro Trade: Worst / Untergrenze / TradingOS)
| Variante | ATR > 20 (n = 21) | ATR > 25 (n = 11) |
|---|---|---|
| SL 50 / TP 400 (Ist) | 5.00 / 5.05 / 5.43 | 3.91 |
| SL 80 / TP 400 | 4.14 / 4.19 / 4.43 | 3.91 |
| SL 80 / TP 500 | 4.87 / 4.96 / 5.44 | 4.93 |
| **SL 80 / TP 600** | **5.48 / 5.62 / 6.07** | **5.95** |
| SL 80 / TP 700 | 4.11 / 4.49 / 5.86 | 5.20 / 5.39 / 5.78 |
| SL 80 / TP 800 | 3.19 / 3.71 / 5.80 | 5.00 / 5.27 / 6.12 |
| SL 80 / TP 900 | 1.92 / 2.58 / 5.11 | 2.34 / 2.89 / 4.59 |
- TP 600 ist der Bestwert. Ab TP 700 fallen Worst Case und Untergrenze, weil weniger Trades das Ziel erreichen (ATR > 25: 2 Trades mit tpPossible 644 und 650).

## Ergebnis B: kombiniert, alle 29 Trades (R pro Trade, Worst / Untergrenze / TradingOS)
- Basis SL 50 / TP 400: 5.2 / 5.28 / 5.69, längste Verlustserie 3.
- Referenz SL 50 / TP 600 für alle: 6.17 / 6.38 / 7.90, Verlustserie 3.
- Kombi ATR ≤ 20: SL 50 / TP 500, ATR > 20: SL 80 / TP 600: 5.59 / 5.76 / 6.50, Serie 1.
- **Kombi ATR ≤ 25: SL 50 / TP 500, ATR > 25: SL 80 / TP 600: 6.19 / 6.33 / 7.30, Serie 1, Trefferquote ≈ 86 % (25 von 29, TradingOS-Methode).**
- Kombi ATR > 25 mit TP 700: 5.91 / 6.11 / 7.23. Mit TP 800: 5.83 / 6.07 / 7.36.
- Verglichen mit der Basis ist die Kombi in allen drei Annahmen besser (+1.0 R im Worst Case). Verglichen mit SL 50 / TP 600 für alle bringt sie ähnlich viel R, aber weniger Verluste und eine kürzere Verlustserie.

## Einschränkungen
- Die ATR-Grenzen (20 / 25) wurden nach Sicht der Daten gewählt (Anpassung an die Daten). Die Gruppe ATR > 25 hat nur 11 Trades. Muss im November-Replay ohne Anpassung bestehen.
- ATR-Einheit und Zeitebene unklar (Export: «ticks/points»).
- SL 80 verstösst gegen den Plan (No-Go «Stop passt nicht in 50 Ticks»). Laut Research-Plan kommt ein Stop über 50 erst in Frage, wenn H2 hier und im November-Replay bestätigt ist.
- Ohne Intraday-Pfad bleibt offen, was Trades machen, die ihr Ziel nicht erreichten.
