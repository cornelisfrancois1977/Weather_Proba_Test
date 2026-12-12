## Polymarket paper — 2026-12-12 09:01 UTC

Equity $979.86 (départ $1,000, -2.0%) | cash $833.65 | 23 paris ouverts | exposition $101.66
Paris clos: 60 | taux de réussite 40% | ROI sur mises -14.2%

**Poids appris:** stat 0%, ml 0%, gemini 25% (le prix garde 75%)
**Skill backtest vs prix (Brier):** {'platt': -0.0145, 'logit': -0.0165, 'hgb': -0.083} sur 553 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: -6.8% (n=17) | ml: -8.7% (n=17) | gemini: -5.9% (n=13) | weather: -682.7% (n=500) | final: +2.5% (n=500)
**Météo:** poids 0% | 530 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD -0.0/x1.29, KDAL +0.4/x0.84, LTFM +0.1/x0.81, VHHH +0.1/x0.84, MPMG +0.5/x0.80, KAUS +0.2/x0.83, OEJN +0.5/x0.74, KDEN +0.1/x0.95, SBGR -0.1/x0.81, EPWA +0.3/x0.77, FACT +0.0/x0.90, KMIA +0.5/x0.86, RCSS +0.7/x0.92, CYYZ +0.5/x0.77, LLBG +0.2/x0.84, RJTT +0.3/x0.84, KSFO +0.0/x0.77, LIMC +0.6/x0.82, ZSPD +0.5/x0.92, WSSS +0.6/x0.78, LFPB -0.0/x1.11, NZWN +1.2/x0.93, EHAM -0.0/x0.69, EDDM -0.7/x1.12, KHOU +0.4/x0.85, EFHK +0.1/x0.72, ZUUU +0.3/x1.05, SAEZ +0.1/x0.92, EGLC +0.2/x0.79, ZBAA +0.5/x0.86, KLAX +0.1/x0.77, ZUCK -0.1/x0.86, WMKK +0.2/x1.00, KORD +0.2/x0.83, RKPK +0.2/x1.22, KATL +0.2/x0.78, KSEA +0.4/x0.78, OPKC +0.2/x0.86, ZHHH -0.1/x1.04, ZSQD -0.0/x0.95, MMMX -0.1/x0.76, LTAC +0.3/x0.90, UUWW +0.2/x0.78, KLGA +0.3/x0.79, ZGSZ -0.0/x0.86, RKSI +0.2/x0.78, RPLL +0.2/x1.02, VILK +0.0/x0.72, ZGGG +0.2/x1.07

**Livre principal:** 38 clos | réussite 37% | P&L $-80.20 | ROI -19.4%
**Livre exploration:** 22 clos | réussite 45% | P&L $+15.51 | ROI +35.2%
Exploration ouverte: 18 paris, $36.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=25, ROI -25.2% | >=0.10: n=35, ROI -2.6%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 19 | 58% | +24.6% | 0.7 |  |
| final | 0.03 | 17 | 53% | -4.3% | -0.2 |  |
| final | 0.05 | 11 | 55% | +2.1% | 0.1 |  |
| final | 0.08 | 7 | 43% | +5.1% | 0.1 |  |
| final | 0.12 | 3 | 0% | -100.0% | n/a |  |
| gemini | 0.02 | 12 | 67% | +9.1% | 0.3 |  |
| gemini | 0.03 | 11 | 64% | +1.7% | 0.1 |  |
| gemini | 0.05 | 10 | 70% | +11.9% | 0.4 |  |
| gemini | 0.08 | 7 | 71% | +2.1% | 0.1 |  |
| gemini | 0.12 | 4 | 75% | -0.7% | -0.0 |  |
| ml | 0.02 | 8 | 12% | -74.7% | -3.0 |  |
| ml | 0.03 | 7 | 14% | -71.1% | -2.5 |  |
| ml | 0.05 | 4 | 0% | -100.0% | n/a |  |
| ml | 0.08 | 1 | 0% | -100.0% | n/a |  |
| stat | 0.02 | 13 | 15% | -62.2% | -2.4 |  |
| stat | 0.03 | 12 | 17% | -59.0% | -2.1 |  |
| weather_L0 | 0.02 | 195 | 31% | -16.8% | -1.3 |  |
| weather_L0 | 0.03 | 190 | 32% | -14.6% | -1.1 |  |
| weather_L0 | 0.05 | 178 | 31% | -12.6% | -0.9 |  |
| weather_L0 | 0.08 | 150 | 28% | -11.5% | -0.7 |  |
| weather_L0 | 0.12 | 120 | 26% | -13.3% | -0.8 |  |
| weather | 0.02 | 195 | 31% | -16.8% | -1.3 |  |
| weather | 0.03 | 190 | 32% | -14.6% | -1.1 |  |
| weather | 0.05 | 178 | 31% | -12.6% | -0.9 |  |
| weather | 0.08 | 150 | 28% | -11.5% | -0.7 |  |
| weather | 0.12 | 120 | 26% | -13.3% | -0.8 |  |

**Niches détectées** (labo contrefactuel, 46 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.07; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather|e>.25 | 57 | -52.5% | À ÉVITER |
| weather_L0|e>.25 | 57 | -52.5% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_weather | 18 | +17.2% | +31.6% | +1.8 |
| weather | 37 | +9.6% | -21.7% | -2.3 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $33.98 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Will Bitcoin dip to $40,000 in December? | NO | $16.70 | 0.45 | $26.62 | 01-01 | Pari cohérent. Règles claires basées sur Binance 1m, liquidité suffisante ($80k), edge plausible et pas de doublon. Données cohérentes. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $26.29 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Russia military action against an EU country by December 31, 2026? | NO | $9.33 | 0.72 | $12.31 | 01-01 | Pari cohérent. Les règles définissent précisément les frappes militaires (air/surface). Le prix et l'edge de 8.4% sont plausibles vu la liquidité et l'horizon. Pas de doublon. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $13.49 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $2.23 | 01-01 | exploration gemini edge +0.102 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.21 | 01-01 | exploration gemini edge +0.082 |
| Kimberly Powell announced resignation or removal by December 31, 2026? | NO | $2.00 | 0.85 | $2.13 | 01-01 | exploration gemini edge +0.095 |
| Howard Lutnick out as Secretary of Commerce by December 31? | NO | $2.00 | 0.85 | $2.04 | 01-01 | exploration gemini edge +0.095 |
| Will the average Ornn H100 rental price in December 2026 be above $3.20? | NO | $2.00 | 0.89 | $2.15 | 01-01 | exploration gemini edge +0.065 |
| Will the average Ornn B200 rental price in December 2026 be above $8.60? | NO | $2.00 | 0.43 | $2.26 | 01-01 | exploration gemini edge +0.075 |
| Government shutdown by December 12? | NO | $2.00 | 0.79 | $2.50 | 12-13 | exploration gemini edge +0.165 |
| Marine Le Pen French presidential odds leader on December 31? | NO | $2.00 | 0.46 | $1.04 | 12-31 | exploration ml edge +0.081 |
| Will the average Ornn B300 rental price in December 2026 be above $11.00? | YES | $2.00 | 0.33 | $2.22 | 01-01 | exploration gemini edge +0.175 |
| Will Ethereum dip to $1,000 in December? | NO | $2.00 | 0.89 | $2.03 | 01-01 | exploration gemini edge +0.065 |
