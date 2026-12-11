## Polymarket paper — 2026-12-11 12:01 UTC

Equity $960.47 (départ $1,000, -4.0%) | cash $827.24 | 22 paris ouverts | exposition $99.66
Paris clos: 53 | taux de réussite 40% | ROI sur mises -16.5%

**Poids appris:** stat 0%, ml 0%, gemini 25% (le prix garde 75%)
**Skill backtest vs prix (Brier):** {'platt': -0.0131, 'logit': -0.0165, 'hgb': -0.0786} sur 550 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: -10.0% (n=14) | ml: -12.5% (n=14) | gemini: -50.2% (n=10) | weather: -373.7% (n=500) | final: -0.6% (n=500)
**Météo:** poids 0% | 488 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD -0.1/x1.29, KDAL +0.4/x0.87, LTFM +0.1/x0.83, VHHH +0.1/x0.84, MPMG +0.5/x0.82, KAUS +0.2/x0.85, OEJN +0.5/x0.74, KDEN +0.0/x0.96, SBGR -0.2/x0.80, EPWA +0.3/x0.78, FACT +0.1/x0.86, KMIA +0.6/x0.79, RCSS +0.8/x0.92, CYYZ +0.5/x0.78, LLBG +0.1/x0.85, RJTT +0.2/x0.85, KSFO +0.0/x0.77, LIMC +0.6/x0.84, ZSPD +0.5/x0.91, WSSS +0.6/x0.80, LFPB -0.0/x1.14, NZWN +1.1/x0.93, EHAM -0.1/x0.69, EDDM -0.7/x1.12, KHOU +0.4/x0.87, EFHK +0.1/x0.72, ZUUU +0.3/x1.08, SAEZ -0.0/x0.86, EGLC +0.3/x0.73, ZBAA +0.6/x0.88, KLAX +0.1/x0.77, ZUCK -0.0/x0.86, WMKK +0.2/x1.03, KORD +0.1/x0.85, RKPK +0.1/x1.26, KATL +0.1/x0.80, KSEA +0.4/x0.78, OPKC +0.3/x0.83, ZHHH -0.1/x1.06, ZSQD -0.0/x0.95, MMMX -0.0/x0.78, LTAC +0.2/x0.91, UUWW +0.1/x0.80, KLGA +0.3/x0.81, ZGSZ +0.0/x0.86, RKSI +0.2/x0.77, RPLL +0.2/x1.02, VILK +0.1/x0.74, ZGGG +0.2/x1.07

**Livre principal:** 38 clos | réussite 37% | P&L $-80.20 | ROI -19.4%
**Livre exploration:** 15 clos | réussite 47% | P&L $+7.10 | ROI +23.7%
Exploration ouverte: 17 paris, $34.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=25, ROI -25.2% | >=0.10: n=28, ROI -6.8%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 18 | 56% | +23.4% | 0.6 |  |
| final | 0.03 | 16 | 50% | -7.5% | -0.3 |  |
| final | 0.05 | 10 | 50% | -2.3% | -0.1 |  |
| final | 0.08 | 6 | 33% | -1.7% | -0.0 |  |
| final | 0.12 | 3 | 0% | -100.0% | n/a |  |
| gemini | 0.02 | 10 | 60% | +4.9% | 0.2 |  |
| gemini | 0.03 | 9 | 56% | -4.6% | -0.1 |  |
| gemini | 0.05 | 8 | 62% | +7.4% | 0.2 |  |
| gemini | 0.08 | 6 | 67% | -5.2% | -0.2 |  |
| gemini | 0.12 | 3 | 67% | -16.2% | -0.4 |  |
| ml | 0.02 | 6 | 17% | -66.3% | -2.0 |  |
| ml | 0.03 | 6 | 17% | -66.3% | -2.0 |  |
| ml | 0.05 | 4 | 0% | -100.0% | n/a |  |
| ml | 0.08 | 1 | 0% | -100.0% | n/a |  |
| stat | 0.02 | 11 | 18% | -55.3% | -1.8 |  |
| stat | 0.03 | 11 | 18% | -55.3% | -1.8 |  |
| weather_L0 | 0.02 | 169 | 33% | -17.1% | -1.3 |  |
| weather_L0 | 0.03 | 164 | 34% | -14.5% | -1.1 |  |
| weather_L0 | 0.05 | 152 | 33% | -12.2% | -0.8 |  |
| weather_L0 | 0.08 | 125 | 30% | -8.5% | -0.5 |  |
| weather_L0 | 0.12 | 99 | 27% | -13.4% | -0.7 |  |
| weather | 0.02 | 169 | 33% | -17.1% | -1.3 |  |
| weather | 0.03 | 164 | 34% | -14.5% | -1.1 |  |
| weather | 0.05 | 152 | 33% | -12.2% | -0.8 |  |
| weather | 0.08 | 125 | 30% | -8.5% | -0.5 |  |
| weather | 0.12 | 99 | 27% | -13.4% | -0.7 |  |

**Niches détectées** (labo contrefactuel, 46 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.07; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather|spr>=.06 | 32 | -67.4% | À ÉVITER |
| weather_L0|spr>=.06 | 32 | -67.4% | À ÉVITER |
| weather|e>.25 | 47 | -56.9% | À ÉVITER |
| weather_L0|e>.25 | 47 | -56.9% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_weather | 12 | +17.3% | +4.0% | +0.2 |
| weather | 37 | +9.6% | -21.7% | -2.3 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $33.94 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Will Bitcoin dip to $40,000 in December? | NO | $16.70 | 0.45 | $23.52 | 01-01 | Pari cohérent. Règles claires basées sur Binance 1m, liquidité suffisante ($80k), edge plausible et pas de doublon. Données cohérentes. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $23.15 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Russia military action against an EU country by December 31, 2026? | NO | $9.33 | 0.72 | $12.16 | 01-01 | Pari cohérent. Les règles définissent précisément les frappes militaires (air/surface). Le prix et l'edge de 8.4% sont plausibles vu la liquidité et l'horizon. Pas de doublon. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $13.85 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $2.22 | 01-01 | exploration gemini edge +0.102 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.20 | 01-01 | exploration gemini edge +0.082 |
| Kimberly Powell announced resignation or removal by December 31, 2026? | NO | $2.00 | 0.85 | $2.13 | 01-01 | exploration gemini edge +0.095 |
| Howard Lutnick out as Secretary of Commerce by December 31? | NO | $2.00 | 0.85 | $2.06 | 01-01 | exploration gemini edge +0.095 |
| Will the average Ornn H100 rental price in December 2026 be above $3.20? | NO | $2.00 | 0.89 | $2.14 | 01-01 | exploration gemini edge +0.065 |
| Will the average Ornn B200 rental price in December 2026 be above $8.60? | NO | $2.00 | 0.43 | $2.54 | 01-01 | exploration gemini edge +0.075 |
| Government shutdown by December 12? | NO | $2.00 | 0.79 | $2.37 | 12-13 | exploration gemini edge +0.165 |
| Marine Le Pen French presidential odds leader on December 31? | NO | $2.00 | 0.46 | $0.89 | 12-31 | exploration ml edge +0.081 |
| Will the average Ornn B300 rental price in December 2026 be above $11.00? | YES | $2.00 | 0.33 | $2.34 | 01-01 | exploration gemini edge +0.175 |
| Will Vitality Win the PGL Major Singapore 2026? | YES | $2.00 | 0.35 | $0.06 | 12-15 | exploration ml edge +0.106 |
