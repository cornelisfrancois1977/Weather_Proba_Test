## Polymarket paper — 2026-12-10 15:01 UTC

Equity $976.06 (départ $1,000, -2.4%) | cash $819.12 | 22 paris ouverts | exposition $99.66
Paris clos: 45 | taux de réussite 38% | ROI sur mises -19.0%

**Poids appris:** stat 0%, ml 0%, gemini 25% (le prix garde 75%)
**Skill backtest vs prix (Brier):** {'platt': -0.014, 'logit': -0.0156, 'hgb': -0.0793} sur 548 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: -9.5% (n=12) | ml: -10.8% (n=12) | gemini: +8.9% (n=8) | weather: -771.3% (n=500) | final: +2.0% (n=500)
**Météo:** poids 0% | 443 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD -0.2/x1.30, KDAL +0.4/x0.89, LTFM +0.0/x0.81, VHHH +0.2/x0.86, MPMG +0.4/x0.85, KAUS +0.1/x0.87, OEJN +0.5/x0.74, KDEN -0.0/x0.96, SBGR -0.1/x0.75, EPWA +0.2/x0.78, FACT +0.1/x0.88, KMIA +0.6/x0.81, RCSS +0.9/x0.88, CYYZ +0.4/x0.76, LLBG +0.2/x0.85, RJTT +0.2/x0.87, KSFO +0.1/x0.77, LIMC +0.7/x0.84, ZSPD +0.5/x0.94, WSSS +0.6/x0.82, LFPB -0.0/x1.17, NZWN +1.1/x0.93, EHAM -0.1/x0.70, EDDM -0.9/x1.01, KHOU +0.3/x0.89, EFHK +0.1/x0.74, ZUUU +0.2/x1.10, SAEZ -0.0/x0.88, EGLC +0.3/x0.75, ZBAA +0.5/x0.90, KLAX +0.1/x0.76, ZUCK -0.0/x0.88, WMKK +0.2/x1.03, KORD +0.1/x0.85, RKPK +0.1/x1.29, KATL +0.1/x0.80, KSEA +0.3/x0.75, OPKC +0.2/x0.85, ZHHH -0.1/x1.09, ZSQD -0.0/x0.95, MMMX -0.1/x0.79, LTAC +0.3/x0.91, UUWW +0.1/x0.82, KLGA +0.4/x0.77, ZGSZ +0.1/x0.86, RKSI +0.2/x0.79, RPLL +0.2/x1.02, VILK +0.0/x0.75, ZGGG +0.2/x1.07

**Livre principal:** 38 clos | réussite 37% | P&L $-80.20 | ROI -19.4%
**Livre exploration:** 7 clos | réussite 43% | P&L $-1.01 | ROI -7.2%
Exploration ouverte: 17 paris, $34.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=24, ROI -25.5% | >=0.10: n=21, ROI -11.3%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 16 | 56% | +31.6% | 0.7 |  |
| final | 0.03 | 15 | 53% | -1.3% | -0.0 |  |
| final | 0.05 | 9 | 56% | +8.6% | 0.2 |  |
| final | 0.08 | 5 | 40% | +18.0% | 0.2 | ⚡ SIGNAL (n=5/30, t=0.2/1.0) |
| final | 0.12 | 2 | 0% | -100.0% | n/a |  |
| gemini | 0.02 | 8 | 62% | +16.7% | 0.4 |  |
| gemini | 0.03 | 7 | 57% | +6.2% | 0.1 |  |
| gemini | 0.05 | 6 | 67% | +23.9% | 0.5 |  |
| gemini | 0.08 | 4 | 75% | +13.3% | 0.3 |  |
| gemini | 0.12 | 2 | 100% | +25.6% | 5.8 |  |
| ml | 0.02 | 5 | 20% | -59.6% | -1.5 |  |
| ml | 0.03 | 5 | 20% | -59.6% | -1.5 |  |
| ml | 0.05 | 3 | 0% | -100.0% | n/a |  |
| ml | 0.08 | 1 | 0% | -100.0% | n/a |  |
| stat | 0.02 | 10 | 20% | -50.8% | -1.5 |  |
| stat | 0.03 | 10 | 20% | -50.8% | -1.5 |  |
| weather_L0 | 0.02 | 140 | 33% | -26.0% | -2.0 |  |
| weather_L0 | 0.03 | 137 | 34% | -24.4% | -1.8 |  |
| weather_L0 | 0.05 | 126 | 33% | -23.0% | -1.6 |  |
| weather_L0 | 0.08 | 103 | 30% | -18.3% | -1.1 |  |
| weather_L0 | 0.12 | 81 | 28% | -20.1% | -1.0 |  |
| weather | 0.02 | 140 | 33% | -26.0% | -2.0 |  |
| weather | 0.03 | 137 | 34% | -24.4% | -1.8 |  |
| weather | 0.05 | 126 | 33% | -23.0% | -1.6 |  |
| weather | 0.08 | 103 | 30% | -18.3% | -1.1 |  |
| weather | 0.12 | 81 | 28% | -20.1% | -1.0 |  |

**Niches détectées** (labo contrefactuel, 40 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.02; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather|px.15-.30 | 20 | -81.2% | À ÉVITER |
| weather_L0|px.15-.30 | 20 | -81.2% | À ÉVITER |
| weather|spr>=.06 | 24 | -63.9% | À ÉVITER |
| weather_L0|spr>=.06 | 24 | -63.9% | À ÉVITER |
| weather|dl<1j | 43 | -57.7% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_weather | 5 | +18.0% | -68.5% | -3.8 |
| weather | 37 | +9.6% | -21.7% | -2.3 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $33.67 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Will Bitcoin dip to $40,000 in December? | NO | $16.70 | 0.45 | $26.43 | 01-01 | Pari cohérent. Règles claires basées sur Binance 1m, liquidité suffisante ($80k), edge plausible et pas de doublon. Données cohérentes. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $25.82 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Russia military action against an EU country by December 31, 2026? | NO | $9.33 | 0.72 | $12.09 | 01-01 | Pari cohérent. Les règles définissent précisément les frappes militaires (air/surface). Le prix et l'edge de 8.4% sont plausibles vu la liquidité et l'horizon. Pas de doublon. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $13.49 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $2.22 | 01-01 | exploration gemini edge +0.102 |
| Will FUT Win the PGL Major Singapore 2026? | NO | $2.00 | 0.86 | $2.31 | 12-15 | exploration gemini edge +0.086 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.18 | 01-01 | exploration gemini edge +0.082 |
| Kimberly Powell announced resignation or removal by December 31, 2026? | NO | $2.00 | 0.85 | $2.06 | 01-01 | exploration gemini edge +0.095 |
| Howard Lutnick out as Secretary of Commerce by December 31? | NO | $2.00 | 0.85 | $2.01 | 01-01 | exploration gemini edge +0.095 |
| Will the average Ornn H100 rental price in December 2026 be above $3.20? | NO | $2.00 | 0.89 | $2.15 | 01-01 | exploration gemini edge +0.065 |
| Will the average Ornn B200 rental price in December 2026 be above $8.60? | NO | $2.00 | 0.43 | $2.12 | 01-01 | exploration gemini edge +0.075 |
| Government shutdown by December 12? | NO | $2.00 | 0.79 | $2.17 | 12-13 | exploration gemini edge +0.165 |
| Marine Le Pen French presidential odds leader on December 31? | NO | $2.00 | 0.46 | $2.89 | 12-31 | exploration ml edge +0.081 |
| Will the average Ornn B300 rental price in December 2026 be above $11.00? | YES | $2.00 | 0.33 | $2.15 | 01-01 | exploration gemini edge +0.175 |
