## Polymarket paper — 2026-12-10 20:01 UTC

Equity $970.97 (départ $1,000, -2.9%) | cash $817.43 | 23 paris ouverts | exposition $101.66
Paris clos: 46 | taux de réussite 39% | ROI sur mises -18.9%

**Poids appris:** stat 0%, ml 0%, gemini 25% (le prix garde 75%)
**Skill backtest vs prix (Brier):** {'platt': -0.0168, 'logit': -0.0165, 'hgb': -0.0775} sur 549 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: -10.2% (n=13) | ml: -12.2% (n=13) | gemini: +10.1% (n=9) | weather: -687.6% (n=500) | final: +2.0% (n=500)
**Météo:** poids 0% | 457 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD -0.2/x1.30, KDAL +0.4/x0.89, LTFM +0.0/x0.81, VHHH +0.2/x0.86, MPMG +0.4/x0.85, KAUS +0.1/x0.87, OEJN +0.5/x0.74, KDEN -0.0/x0.96, SBGR -0.1/x0.75, EPWA +0.2/x0.78, FACT +0.1/x0.88, KMIA +0.6/x0.81, RCSS +0.8/x0.92, CYYZ +0.4/x0.76, LLBG +0.2/x0.85, RJTT +0.2/x0.85, KSFO +0.1/x0.77, LIMC +0.7/x0.84, ZSPD +0.5/x0.91, WSSS +0.6/x0.80, LFPB -0.0/x1.17, NZWN +1.1/x0.93, EHAM -0.1/x0.70, EDDM -0.9/x1.01, KHOU +0.3/x0.89, EFHK +0.1/x0.74, ZUUU +0.3/x1.08, SAEZ -0.0/x0.88, EGLC +0.3/x0.75, ZBAA +0.6/x0.88, KLAX +0.1/x0.76, ZUCK -0.0/x0.86, WMKK +0.2/x1.03, KORD +0.1/x0.85, RKPK +0.1/x1.26, KATL +0.1/x0.80, KSEA +0.3/x0.75, OPKC +0.3/x0.83, ZHHH -0.1/x1.06, ZSQD -0.0/x0.95, MMMX -0.1/x0.79, LTAC +0.2/x0.92, UUWW +0.1/x0.82, KLGA +0.4/x0.77, ZGSZ +0.0/x0.86, RKSI +0.2/x0.77, RPLL +0.2/x1.02, VILK +0.1/x0.74, ZGGG +0.2/x1.07

**Livre principal:** 38 clos | réussite 37% | P&L $-80.20 | ROI -19.4%
**Livre exploration:** 8 clos | réussite 50% | P&L $-0.70 | ROI -4.4%
Exploration ouverte: 18 paris, $36.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=25, ROI -25.2% | >=0.10: n=21, ROI -11.3%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 17 | 59% | +30.6% | 0.8 |  |
| final | 0.03 | 15 | 53% | -1.3% | -0.0 |  |
| final | 0.05 | 9 | 56% | +8.6% | 0.2 |  |
| final | 0.08 | 5 | 40% | +18.0% | 0.2 | ⚡ SIGNAL (n=5/30, t=0.2/1.0) |
| final | 0.12 | 2 | 0% | -100.0% | n/a |  |
| gemini | 0.02 | 9 | 67% | +16.6% | 0.5 |  |
| gemini | 0.03 | 8 | 62% | +7.4% | 0.2 |  |
| gemini | 0.05 | 7 | 71% | +22.7% | 0.6 |  |
| gemini | 0.08 | 5 | 80% | +13.8% | 0.4 |  |
| gemini | 0.12 | 2 | 100% | +25.6% | 5.8 |  |
| ml | 0.02 | 6 | 17% | -66.3% | -2.0 |  |
| ml | 0.03 | 6 | 17% | -66.3% | -2.0 |  |
| ml | 0.05 | 4 | 0% | -100.0% | n/a |  |
| ml | 0.08 | 1 | 0% | -100.0% | n/a |  |
| stat | 0.02 | 11 | 18% | -55.3% | -1.8 |  |
| stat | 0.03 | 11 | 18% | -55.3% | -1.8 |  |
| weather_L0 | 0.02 | 143 | 32% | -27.5% | -2.1 |  |
| weather_L0 | 0.03 | 140 | 33% | -26.0% | -2.0 |  |
| weather_L0 | 0.05 | 128 | 32% | -24.2% | -1.7 |  |
| weather_L0 | 0.08 | 105 | 30% | -19.9% | -1.2 |  |
| weather_L0 | 0.12 | 82 | 28% | -21.1% | -1.1 |  |
| weather | 0.02 | 143 | 32% | -27.5% | -2.1 |  |
| weather | 0.03 | 140 | 33% | -26.0% | -2.0 |  |
| weather | 0.05 | 128 | 32% | -24.2% | -1.7 |  |
| weather | 0.08 | 105 | 30% | -19.9% | -1.2 |  |
| weather | 0.12 | 82 | 28% | -21.1% | -1.1 |  |

**Niches détectées** (labo contrefactuel, 40 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.02; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather|px.15-.30 | 20 | -81.2% | À ÉVITER |
| weather_L0|px.15-.30 | 20 | -81.2% | À ÉVITER |
| weather|spr>=.06 | 24 | -63.9% | À ÉVITER |
| weather_L0|spr>=.06 | 24 | -63.9% | À ÉVITER |
| weather|liq<2k | 21 | -59.4% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_weather | 5 | +18.0% | -68.5% | -3.8 |
| weather | 37 | +9.6% | -21.7% | -2.3 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $33.70 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Will Bitcoin dip to $40,000 in December? | NO | $16.70 | 0.45 | $24.71 | 01-01 | Pari cohérent. Règles claires basées sur Binance 1m, liquidité suffisante ($80k), edge plausible et pas de doublon. Données cohérentes. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $24.28 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Russia military action against an EU country by December 31, 2026? | NO | $9.33 | 0.72 | $12.00 | 01-01 | Pari cohérent. Les règles définissent précisément les frappes militaires (air/surface). Le prix et l'edge de 8.4% sont plausibles vu la liquidité et l'horizon. Pas de doublon. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $13.12 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $2.20 | 01-01 | exploration gemini edge +0.102 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.18 | 01-01 | exploration gemini edge +0.082 |
| Kimberly Powell announced resignation or removal by December 31, 2026? | NO | $2.00 | 0.85 | $2.11 | 01-01 | exploration gemini edge +0.095 |
| Howard Lutnick out as Secretary of Commerce by December 31? | NO | $2.00 | 0.85 | $2.01 | 01-01 | exploration gemini edge +0.095 |
| Will the average Ornn H100 rental price in December 2026 be above $3.20? | NO | $2.00 | 0.89 | $2.13 | 01-01 | exploration gemini edge +0.065 |
| Will the average Ornn B200 rental price in December 2026 be above $8.60? | NO | $2.00 | 0.43 | $2.16 | 01-01 | exploration gemini edge +0.075 |
| Government shutdown by December 12? | NO | $2.00 | 0.79 | $2.34 | 12-13 | exploration gemini edge +0.165 |
| Marine Le Pen French presidential odds leader on December 31? | NO | $2.00 | 0.46 | $2.29 | 12-31 | exploration ml edge +0.081 |
| Will the average Ornn B300 rental price in December 2026 be above $11.00? | YES | $2.00 | 0.33 | $2.28 | 01-01 | exploration gemini edge +0.175 |
| Will the highest temperature in Hong Kong be 23°C on December 10? | YES | $2.00 | 0.11 | $0.18 | 12-10 | exploration weather edge +0.174 |
