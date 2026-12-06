## Polymarket paper — 2026-12-06 14:01 UTC

Equity $932.77 (départ $1,000, -6.7%) | cash $823.68 | 13 paris ouverts | exposition $90.62
Paris clos: 37 | taux de réussite 35% | ROI sur mises -21.7%

**Poids appris:** stat 0%, ml 0%, gemini 25% (le prix garde 75%)
**Skill backtest vs prix (Brier):** {'platt': -0.0051, 'logit': -0.0118, 'hgb': -0.0727} sur 536 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -294.7% (n=500) | final: +1.3% (n=500)
**Météo:** poids 0% | 264 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD -0.6/x1.26, KDAL +0.2/x0.95, LTFM -0.1/x0.85, VHHH +0.2/x0.93, MPMG +0.2/x0.89, KAUS +0.3/x0.88, OEJN +0.3/x0.81, KDEN -0.1/x1.01, SBGR -0.1/x0.80, EPWA +0.3/x0.84, FACT +0.0/x0.87, KMIA +0.5/x0.89, RCSS +0.7/x1.00, CYYZ +0.3/x0.85, LLBG +0.0/x0.91, RJTT +0.2/x0.84, KSFO +0.1/x0.84, LIMC +0.4/x0.90, ZSPD +0.4/x1.03, WSSS +0.5/x0.93, LFPB +0.2/x1.07, NZWN +0.9/x1.06, EHAM -0.0/x0.77, EDDM -0.7/x0.91, KHOU +0.4/x1.00, EFHK +0.2/x0.84, ZUUU -0.1/x1.11, SAEZ +0.1/x0.97, EGLC +0.3/x0.78, ZBAA +0.6/x0.93, KLAX +0.1/x0.82, ZUCK +0.1/x0.95, WMKK +0.2/x1.03, KORD +0.2/x0.90, RKPK -0.1/x1.35, KATL +0.1/x0.85, KSEA +0.2/x0.81, OPKC +0.3/x0.90, ZHHH +0.1/x1.20, ZSQD -0.0/x0.95, MMMX +0.0/x0.82, LTAC +0.2/x0.95, UUWW -0.0/x0.91, KLGA +0.3/x0.84, ZGSZ +0.1/x0.96, RKSI +0.2/x0.86, RPLL +0.2/x1.02, VILK -0.1/x0.79, ZGGG +0.2/x1.07

**Livre principal:** 37 clos | réussite 35% | P&L $-85.69 | ROI -21.7%
**Livre exploration:** 0 clos
Exploration ouverte: 8 paris, $16.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=21, ROI -33.6% | >=0.10: n=16, ROI -8.2%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 14 | 50% | +32.4% | 0.6 | ⚡ SIGNAL (n=14/30, t=0.6/1.0) |
| final | 0.03 | 13 | 46% | -5.5% | -0.2 |  |
| final | 0.05 | 7 | 43% | +3.7% | 0.1 |  |
| final | 0.08 | 5 | 40% | +18.0% | 0.2 | ⚡ SIGNAL (n=5/30, t=0.2/1.0) |
| final | 0.12 | 2 | 0% | -100.0% | n/a |  |
| weather_L0 | 0.02 | 26 | 46% | -4.3% | -0.1 |  |
| weather_L0 | 0.03 | 25 | 48% | -0.5% | -0.0 |  |
| weather_L0 | 0.05 | 22 | 41% | -4.6% | -0.1 |  |
| weather_L0 | 0.08 | 17 | 35% | +2.7% | 0.1 |  |
| weather_L0 | 0.12 | 14 | 43% | +24.7% | 0.5 | ⚡ SIGNAL (n=14/30, t=0.5/1.0) |
| weather | 0.02 | 26 | 46% | -4.3% | -0.1 |  |
| weather | 0.03 | 25 | 48% | -0.5% | -0.0 |  |
| weather | 0.05 | 22 | 41% | -4.6% | -0.1 |  |
| weather | 0.08 | 17 | 35% | +2.7% | 0.1 |  |
| weather | 0.12 | 14 | 43% | +24.7% | 0.5 | ⚡ SIGNAL (n=14/30, t=0.5/1.0) |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will James Talarico be TIME Person of the Year 2026? | NO | $18.29 | 0.77 | $18.08 | 12-31 | Pari cohérent. Le prix implicite intègre une probabilité excessive pour un outsider politique local, l'edge est modeste et la liquidité suffisante pour ce test en paper trading. |
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $32.74 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Will Bitcoin dip to $40,000 in December? | NO | $16.70 | 0.45 | $17.22 | 01-01 | Pari cohérent. Règles claires basées sur Binance 1m, liquidité suffisante ($80k), edge plausible et pas de doublon. Données cohérentes. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $16.93 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $8.02 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $2.06 | 01-01 | exploration gemini edge +0.102 |
| Will FUT Win the PGL Major Singapore 2026? | NO | $2.00 | 0.86 | $1.95 | 12-15 | exploration gemini edge +0.086 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.15 | 01-01 | exploration gemini edge +0.082 |
| Kimberly Powell announced resignation or removal by December 31, 2026? | NO | $2.00 | 0.85 | $1.94 | 01-01 | exploration gemini edge +0.095 |
| Howard Lutnick out as Secretary of Commerce by December 31? | NO | $2.00 | 0.85 | $1.89 | 01-01 | exploration gemini edge +0.095 |
| Will the average Ornn H100 rental price in December 2026 be above $3.20? | NO | $2.00 | 0.89 | $2.10 | 01-01 | exploration gemini edge +0.065 |
| Will the average Ornn B200 rental price in December 2026 be above $8.60? | NO | $2.00 | 0.43 | $2.07 | 01-01 | exploration gemini edge +0.075 |
| Will Paris Saint-Germain FC win on 2026-12-08? | NO | $2.00 | 0.49 | $1.94 | 12-08 | exploration gemini edge +0.085 |
