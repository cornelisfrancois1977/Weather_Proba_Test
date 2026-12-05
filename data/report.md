## Polymarket paper — 2026-12-05 22:01 UTC

Equity $914.02 (départ $1,000, -8.6%) | cash $857.82 | 9 paris ouverts | exposition $59.81
Paris clos: 33 | taux de réussite 33% | ROI sur mises -22.2%

**Poids appris:** stat 0%, ml 0%, gemini 25% (le prix garde 75%)
**Skill backtest vs prix (Brier):** {'platt': -0.0051, 'logit': -0.0118, 'hgb': -0.0727} sur 536 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -323.3% (n=500) | final: +4.7% (n=500)
**Météo:** poids 0% | 233 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD -0.2/x0.97, KDAL +0.1/x0.92, LTFM -0.1/x0.88, VHHH +0.2/x0.93, MPMG +0.2/x0.93, KAUS +0.2/x0.86, OEJN +0.3/x0.82, KDEN -0.0/x0.98, SBGR -0.0/x0.82, EPWA +0.2/x0.84, FACT +0.1/x0.88, KMIA +0.5/x0.93, RCSS +0.7/x1.00, CYYZ +0.2/x0.88, LLBG +0.2/x0.86, RJTT +0.2/x0.84, KSFO +0.1/x0.85, LIMC +0.3/x0.93, ZSPD +0.4/x1.03, WSSS +0.5/x0.93, LFPB +0.2/x1.08, NZWN +0.8/x1.10, EHAM +0.0/x0.78, EDDM -0.6/x0.95, KHOU +0.4/x1.04, EFHK +0.1/x0.87, ZUUU -0.1/x1.11, SAEZ +0.2/x0.95, EGLC +0.3/x0.80, ZBAA +0.6/x0.93, KLAX +0.1/x0.85, ZUCK +0.1/x0.95, WMKK +0.2/x1.03, KORD +0.1/x0.93, RKPK -0.1/x1.35, KATL +0.0/x0.85, KSEA +0.2/x0.84, OPKC +0.3/x0.90, ZHHH +0.1/x1.20, ZSQD -0.0/x0.95, MMMX +0.0/x0.86, LTAC +0.1/x0.86, UUWW -0.0/x0.91, KLGA +0.3/x0.87, ZGSZ +0.1/x0.96, RKSI +0.2/x0.86, RPLL +0.2/x1.02, VILK -0.1/x0.82, ZGGG +0.2/x1.07

**Livre principal:** 33 clos | réussite 33% | P&L $-82.36 | ROI -22.2%
**Livre exploration:** 0 clos
Exploration ouverte: 3 paris, $6.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=18, ROI -37.8% | >=0.10: n=15, ROI -5.4%

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will James Talarico be TIME Person of the Year 2026? | NO | $18.29 | 0.77 | $18.12 | 12-31 | Pari cohérent. Le prix implicite intègre une probabilité excessive pour un outsider politique local, l'edge est modeste et la liquidité suffisante pour ce test en paper trading. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $12.47 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Will the highest temperature in Ankara be 5°C on December 5? | NO | $6.53 | 0.56 | $11.75 | 12-05 | Pari cohérent. Données météo cohérentes, station LTAC correcte, échéance très proche (décembre 2026 est probablement une coquille dans l'énoncé mais la date cible 2026-12-05 concorde avec les règles). |
| Will the highest temperature in Milan be 11°C on December 5? | NO | $6.00 | 0.76 | $7.94 | 12-05 | Donnees coherentes. Station LIMC, date 2026-12-05, temperature 11°C, ecart-type et previsions meteorologiques plausibles. Pas d'aberration detectee. |
| Will the highest temperature in Munich be -1°C on December 5? | NO | $5.43 | 0.16 | $0.00 | 12-05 | Pari cohérent. Modèle aligné avec les données météo (station EDDM, prévision 0.3°C), risque et liquidité maîtrisés pour ce test en paper trading. |
| Will the highest temperature in London be 10°C on December 5? | NO | $5.09 | 0.15 | $0.00 | 12-05 | Pari cohérent. Les règles météo (EGLC, Celsius, METAR) sont respectées et l'écart avec le modèle reste plausible pour cette liquidité. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $1.96 | 01-01 | exploration gemini edge +0.102 |
| Will FUT Win the PGL Major Singapore 2026? | NO | $2.00 | 0.86 | $1.95 | 12-15 | exploration gemini edge +0.086 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.00 | 01-01 | exploration gemini edge +0.082 |
