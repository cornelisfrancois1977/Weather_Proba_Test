## Polymarket paper — 2026-12-06 00:01 UTC

Equity $911.67 (départ $1,000, -8.8%) | cash $838.43 | 11 paris ouverts | exposition $79.01
Paris clos: 35 | taux de réussite 34% | ROI sur mises -21.5%

**Poids appris:** stat 0%, ml 0%, gemini 25% (le prix garde 75%)
**Skill backtest vs prix (Brier):** {'platt': -0.0051, 'logit': -0.0118, 'hgb': -0.0727} sur 536 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -167.3% (n=500) | final: +5.0% (n=500)
**Météo:** poids 0% | 242 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD -0.6/x1.26, KDAL +0.1/x0.92, LTFM -0.1/x0.88, VHHH +0.2/x0.93, MPMG +0.2/x0.93, KAUS +0.2/x0.86, OEJN +0.3/x0.82, KDEN -0.0/x0.98, SBGR -0.0/x0.82, EPWA +0.2/x0.84, FACT +0.0/x0.87, KMIA +0.5/x0.93, RCSS +0.7/x1.00, CYYZ +0.2/x0.88, LLBG +0.0/x0.91, RJTT +0.2/x0.84, KSFO +0.1/x0.85, LIMC +0.3/x0.93, ZSPD +0.4/x1.03, WSSS +0.5/x0.93, LFPB +0.2/x1.07, NZWN +0.8/x1.10, EHAM -0.0/x0.77, EDDM -0.7/x0.91, KHOU +0.4/x1.04, EFHK +0.2/x0.84, ZUUU -0.1/x1.11, SAEZ +0.2/x0.95, EGLC +0.3/x0.80, ZBAA +0.6/x0.93, KLAX +0.1/x0.85, ZUCK +0.1/x0.95, WMKK +0.2/x1.03, KORD +0.1/x0.93, RKPK -0.1/x1.35, KATL +0.0/x0.85, KSEA +0.2/x0.84, OPKC +0.3/x0.90, ZHHH +0.1/x1.20, ZSQD -0.0/x0.95, MMMX +0.0/x0.86, LTAC +0.2/x0.95, UUWW -0.0/x0.91, KLGA +0.3/x0.87, ZGSZ +0.1/x0.96, RKSI +0.2/x0.86, RPLL +0.2/x1.02, VILK -0.1/x0.79, ZGGG +0.2/x1.07

**Livre principal:** 35 clos | réussite 34% | P&L $-82.55 | ROI -21.5%
**Livre exploration:** 0 clos
Exploration ouverte: 5 paris, $10.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=19, ROI -33.9% | >=0.10: n=16, ROI -8.2%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ = n≥30, ROI≥3%, t≥1.0)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 10 | 60% | +71.8% | 1.1 |  |
| final | 0.03 | 9 | 56% | +21.4% | 0.5 |  |
| final | 0.05 | 4 | 50% | +47.5% | 0.5 |  |
| final | 0.08 | 4 | 50% | +47.5% | 0.5 |  |
| final | 0.12 | 2 | 0% | -100.0% | n/a |  |
| weather_L0 | 0.02 | 17 | 59% | +32.1% | 0.8 |  |
| weather_L0 | 0.03 | 16 | 62% | +40.3% | 0.9 |  |
| weather_L0 | 0.05 | 14 | 57% | +40.1% | 0.8 |  |
| weather_L0 | 0.08 | 10 | 50% | +60.9% | 0.9 |  |
| weather_L0 | 0.12 | 9 | 56% | +78.8% | 1.1 |  |
| weather | 0.02 | 17 | 59% | +32.1% | 0.8 |  |
| weather | 0.03 | 16 | 62% | +40.3% | 0.9 |  |
| weather | 0.05 | 14 | 57% | +40.1% | 0.8 |  |
| weather | 0.08 | 10 | 50% | +60.9% | 0.9 |  |
| weather | 0.12 | 9 | 56% | +78.8% | 1.1 |  |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will James Talarico be TIME Person of the Year 2026? | NO | $18.29 | 0.77 | $18.08 | 12-31 | Pari cohérent. Le prix implicite intègre une probabilité excessive pour un outsider politique local, l'edge est modeste et la liquidité suffisante pour ce test en paper trading. |
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $18.23 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $10.13 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $8.93 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Will the highest temperature in Milan be 11°C on December 5? | NO | $6.00 | 0.76 | $7.94 | 12-05 | Donnees coherentes. Station LIMC, date 2026-12-05, temperature 11°C, ecart-type et previsions meteorologiques plausibles. Pas d'aberration detectee. |
| Will the highest temperature in London be 10°C on December 5? | NO | $5.09 | 0.15 | $0.00 | 12-05 | Pari cohérent. Les règles météo (EGLC, Celsius, METAR) sont respectées et l'écart avec le modèle reste plausible pour cette liquidité. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $1.96 | 01-01 | exploration gemini edge +0.102 |
| Will FUT Win the PGL Major Singapore 2026? | NO | $2.00 | 0.86 | $1.97 | 12-15 | exploration gemini edge +0.086 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.01 | 01-01 | exploration gemini edge +0.082 |
| Kimberly Powell announced resignation or removal by December 31, 2026? | NO | $2.00 | 0.85 | $2.00 | 01-01 | exploration gemini edge +0.095 |
| Howard Lutnick out as Secretary of Commerce by December 31? | NO | $2.00 | 0.85 | $2.00 | 01-01 | exploration gemini edge +0.095 |
