## Polymarket paper — 2026-12-08 11:01 UTC

Equity $942.93 (départ $1,000, -5.7%) | cash $803.50 | 18 paris ouverts | exposition $107.95
Paris clos: 40 | taux de réussite 35% | ROI sur mises -22.1%

**Poids appris:** stat 0%, ml 0%, gemini 25% (le prix garde 75%)
**Skill backtest vs prix (Brier):** {'platt': -0.0065, 'logit': -0.0108, 'hgb': -0.0659} sur 537 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=1, trop tôt | ml: n=1, trop tôt | gemini: n=0, trop tôt | weather: -356.9% (n=500) | final: -0.0% (n=500)
**Météo:** poids 0% | 353 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD -0.3/x1.35, KDAL +0.3/x0.93, LTFM -0.1/x0.80, VHHH +0.0/x0.87, MPMG +0.4/x0.90, KAUS +0.1/x0.91, OEJN +0.4/x0.78, KDEN -0.1/x1.00, SBGR -0.1/x0.77, EPWA +0.2/x0.83, FACT -0.0/x0.89, KMIA +0.5/x0.84, RCSS +0.7/x0.93, CYYZ +0.3/x0.81, LLBG +0.2/x0.90, RJTT +0.3/x0.80, KSFO +0.2/x0.79, LIMC +0.5/x0.88, ZSPD +0.5/x0.99, WSSS +0.5/x0.86, LFPB -0.1/x1.22, NZWN +1.0/x1.02, EHAM -0.0/x0.74, EDDM -0.9/x0.97, KHOU +0.4/x0.94, EFHK +0.2/x0.78, ZUUU +0.1/x1.16, SAEZ +0.0/x0.91, EGLC +0.2/x0.76, ZBAA +0.5/x0.94, KLAX +0.1/x0.79, ZUCK +0.1/x0.89, WMKK +0.2/x1.03, KORD +0.1/x0.88, RKPK +0.1/x1.37, KATL +0.1/x0.83, KSEA +0.3/x0.79, OPKC +0.4/x0.84, ZHHH -0.0/x1.15, ZSQD -0.0/x0.95, MMMX +0.0/x0.80, LTAC +0.3/x0.94, UUWW +0.0/x0.85, KLGA +0.3/x0.80, ZGSZ +0.0/x0.90, RKSI +0.2/x0.82, RPLL +0.2/x1.02, VILK -0.1/x0.75, ZGGG +0.2/x1.07

**Livre principal:** 37 clos | réussite 35% | P&L $-85.69 | ROI -21.7%
**Livre exploration:** 3 clos | réussite 33% | P&L $-2.85 | ROI -47.5%
Exploration ouverte: 12 paris, $24.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=21, ROI -33.6% | >=0.10: n=19, ROI -9.4%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 14 | 50% | +32.4% | 0.6 |  |
| final | 0.03 | 13 | 46% | -5.5% | -0.2 |  |
| final | 0.05 | 7 | 43% | +3.7% | 0.1 |  |
| final | 0.08 | 5 | 40% | +18.0% | 0.2 | ⚡ SIGNAL (n=5/30, t=0.2/1.0) |
| final | 0.12 | 2 | 0% | -100.0% | n/a |  |
| weather_L0 | 0.02 | 90 | 40% | -3.1% | -0.2 |  |
| weather_L0 | 0.03 | 89 | 40% | -2.0% | -0.1 |  |
| weather_L0 | 0.05 | 83 | 39% | -1.5% | -0.1 |  |
| weather_L0 | 0.08 | 68 | 37% | +7.2% | 0.3 |  |
| weather_L0 | 0.12 | 55 | 35% | +2.0% | 0.1 |  |
| weather | 0.02 | 90 | 40% | -3.1% | -0.2 |  |
| weather | 0.03 | 89 | 40% | -2.0% | -0.1 |  |
| weather | 0.05 | 83 | 39% | -1.5% | -0.1 |  |
| weather | 0.08 | 68 | 37% | +7.2% | 0.3 |  |
| weather | 0.12 | 55 | 35% | +2.0% | 0.1 |  |

**Niches détectées** (labo contrefactuel, 18 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=2.77; 2 moitiés chronologiques positives requises)

| Cellule | n | Réussite | ROI | Borne basse | 1re moitié | 2e moitié | Statut |
|---|---|---|---|---|---|---|---|
| weather|px.50-.70 | 15 | 80% | +38.5% | -14.1% | +22.6% | +52.4% | CANDIDATE |
| weather|NO&px.50-.70 | 15 | 80% | +38.5% | -14.1% | +22.6% | +52.4% | CANDIDATE |
| weather_L0|px.50-.70 | 15 | 80% | +38.5% | -14.1% | +22.6% | +52.4% | CANDIDATE |
| weather_L0|NO&px.50-.70 | 15 | 80% | +38.5% | -14.1% | +22.6% | +52.4% | CANDIDATE |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| weather | 37 | +9.6% | -21.7% | -2.3 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will James Talarico be TIME Person of the Year 2026? | NO | $18.29 | 0.77 | $17.31 | 12-31 | Pari cohérent. Le prix implicite intègre une probabilité excessive pour un outsider politique local, l'edge est modeste et la liquidité suffisante pour ce test en paper trading. |
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $33.39 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Will Bitcoin dip to $40,000 in December? | NO | $16.70 | 0.45 | $22.40 | 01-01 | Pari cohérent. Règles claires basées sur Binance 1m, liquidité suffisante ($80k), edge plausible et pas de doublon. Données cohérentes. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $22.01 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Russia military action against an EU country by December 31, 2026? | NO | $9.33 | 0.72 | $11.92 | 01-01 | Pari cohérent. Les règles définissent précisément les frappes militaires (air/surface). Le prix et l'edge de 8.4% sont plausibles vu la liquidité et l'horizon. Pas de doublon. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $10.57 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $2.10 | 01-01 | exploration gemini edge +0.102 |
| Will FUT Win the PGL Major Singapore 2026? | NO | $2.00 | 0.86 | $1.97 | 12-15 | exploration gemini edge +0.086 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.15 | 01-01 | exploration gemini edge +0.082 |
| Kimberly Powell announced resignation or removal by December 31, 2026? | NO | $2.00 | 0.85 | $2.06 | 01-01 | exploration gemini edge +0.095 |
| Howard Lutnick out as Secretary of Commerce by December 31? | NO | $2.00 | 0.85 | $1.89 | 01-01 | exploration gemini edge +0.095 |
| Will the average Ornn H100 rental price in December 2026 be above $3.20? | NO | $2.00 | 0.89 | $2.06 | 01-01 | exploration gemini edge +0.065 |
| Will the average Ornn B200 rental price in December 2026 be above $8.60? | NO | $2.00 | 0.43 | $1.93 | 01-01 | exploration gemini edge +0.075 |
| Will Paris Saint-Germain FC win on 2026-12-08? | NO | $2.00 | 0.49 | $2.10 | 12-08 | exploration gemini edge +0.085 |
| Will Real Madrid CF win on 2026-12-09? | YES | $2.00 | 0.35 | $1.80 | 12-09 | exploration gemini edge +0.075 |
**ML familles (apprend puis agit si validé hors échantillon):** weather: ombre (845 marchés, 4 dates)
