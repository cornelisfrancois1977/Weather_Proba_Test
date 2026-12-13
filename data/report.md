## Polymarket paper — 2026-12-13 01:01 UTC

Equity $993.25 (départ $1,000, -0.7%) | cash $839.81 | 20 paris ouverts | exposition $95.66
Paris clos: 69 | taux de réussite 42% | ROI sur mises -13.6%

**Poids appris:** stat 0%, ml 0%, gemini 25% (le prix garde 75%)
**Skill backtest vs prix (Brier):** {'platt': -0.0132, 'logit': -0.0158, 'hgb': -0.0869} sur 557 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: -7.2% (n=21) | ml: -9.3% (n=21) | gemini: -5.8% (n=17) | weather: -399.5% (n=500) | final: +0.1% (n=500)
**Météo:** poids 0% | 560 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD +0.0/x1.27, KDAL +0.4/x0.84, LTFM +0.2/x0.81, VHHH +0.1/x0.84, MPMG +0.5/x0.80, KAUS +0.2/x0.83, OEJN +0.5/x0.73, KDEN +0.1/x0.95, SBGR -0.1/x0.81, EPWA +0.3/x0.76, FACT -0.0/x0.89, KMIA +0.5/x0.86, RCSS +0.8/x0.90, CYYZ +0.5/x0.77, LLBG +0.2/x0.82, RJTT +0.3/x0.84, KSFO +0.0/x0.77, LIMC +0.6/x0.82, ZSPD +0.5/x0.89, WSSS +0.6/x0.77, LFPB +0.0/x1.08, NZWN +1.3/x0.94, EHAM +0.0/x0.68, EDDM -0.6/x1.14, KHOU +0.4/x0.85, EFHK +0.1/x0.72, ZUUU +0.3/x1.03, SAEZ +0.1/x0.92, EGLC +0.2/x0.78, ZBAA +0.5/x0.86, KLAX +0.1/x0.77, ZUCK -0.1/x0.84, WMKK +0.3/x0.97, KORD +0.2/x0.83, RKPK +0.2/x1.20, KATL +0.2/x0.78, KSEA +0.4/x0.77, OPKC +0.2/x0.84, ZHHH -0.1/x1.01, ZSQD -0.0/x0.95, MMMX -0.1/x0.76, LTAC +0.4/x0.95, UUWW +0.1/x0.82, KLGA +0.3/x0.79, ZGSZ -0.2/x0.96, RKSI +0.3/x0.78, RPLL +0.2/x1.02, VILK -0.1/x0.79, ZGGG +0.2/x1.07

**Livre principal:** 38 clos | réussite 37% | P&L $-80.20 | ROI -19.4%
**Livre exploration:** 31 clos | réussite 48% | P&L $+15.67 | ROI +25.3%
Exploration ouverte: 15 paris, $30.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=25, ROI -25.2% | >=0.10: n=44, ROI -2.3%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 20 | 60% | +23.8% | 0.7 |  |
| final | 0.03 | 17 | 53% | -4.3% | -0.2 |  |
| final | 0.05 | 11 | 55% | +2.1% | 0.1 |  |
| final | 0.08 | 7 | 43% | +5.1% | 0.1 |  |
| final | 0.12 | 3 | 0% | -100.0% | n/a |  |
| gemini | 0.02 | 13 | 69% | +9.2% | 0.4 |  |
| gemini | 0.03 | 12 | 67% | +2.4% | 0.1 |  |
| gemini | 0.05 | 11 | 73% | +11.7% | 0.4 |  |
| gemini | 0.08 | 7 | 71% | +2.1% | 0.1 |  |
| gemini | 0.12 | 4 | 75% | -0.7% | -0.0 |  |
| ml | 0.02 | 9 | 11% | -77.6% | -3.5 |  |
| ml | 0.03 | 8 | 12% | -74.7% | -3.0 |  |
| ml | 0.05 | 4 | 0% | -100.0% | n/a |  |
| ml | 0.08 | 1 | 0% | -100.0% | n/a |  |
| stat | 0.02 | 14 | 14% | -64.9% | -2.7 |  |
| stat | 0.03 | 12 | 17% | -59.0% | -2.1 |  |
| weather_L0 | 0.02 | 217 | 31% | -16.8% | -1.4 |  |
| weather_L0 | 0.03 | 208 | 32% | -15.1% | -1.2 |  |
| weather_L0 | 0.05 | 194 | 31% | -12.4% | -1.0 |  |
| weather_L0 | 0.08 | 164 | 29% | -11.2% | -0.8 |  |
| weather_L0 | 0.12 | 131 | 27% | -10.7% | -0.6 |  |
| weather_L1 | 0.02 | 2 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.03 | 2 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.05 | 1 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.08 | 1 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.12 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 219 | 31% | -17.6% | -1.5 |  |
| weather | 0.03 | 210 | 31% | -15.9% | -1.3 |  |
| weather | 0.05 | 195 | 31% | -12.9% | -1.0 |  |
| weather | 0.08 | 165 | 28% | -11.7% | -0.8 |  |
| weather | 0.12 | 132 | 27% | -11.4% | -0.7 |  |

**Niches détectées** (labo contrefactuel, 48 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.08; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_weather | 27 | +17.0% | +21.3% | +1.3 |
| weather | 37 | +9.6% | -21.7% | -2.3 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $33.91 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Will Bitcoin dip to $40,000 in December? | NO | $16.70 | 0.45 | $27.14 | 01-01 | Pari cohérent. Règles claires basées sur Binance 1m, liquidité suffisante ($80k), edge plausible et pas de doublon. Données cohérentes. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $26.81 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Russia military action against an EU country by December 31, 2026? | NO | $9.33 | 0.72 | $12.11 | 01-01 | Pari cohérent. Les règles définissent précisément les frappes militaires (air/surface). Le prix et l'edge de 8.4% sont plausibles vu la liquidité et l'horizon. Pas de doublon. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $14.58 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $2.25 | 01-01 | exploration gemini edge +0.102 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.21 | 01-01 | exploration gemini edge +0.082 |
| Kimberly Powell announced resignation or removal by December 31, 2026? | NO | $2.00 | 0.85 | $2.13 | 01-01 | exploration gemini edge +0.095 |
| Howard Lutnick out as Secretary of Commerce by December 31? | NO | $2.00 | 0.85 | $2.04 | 01-01 | exploration gemini edge +0.095 |
| Will the average Ornn H100 rental price in December 2026 be above $3.20? | NO | $2.00 | 0.89 | $2.12 | 01-01 | exploration gemini edge +0.065 |
| Will the average Ornn B200 rental price in December 2026 be above $8.60? | NO | $2.00 | 0.43 | $2.26 | 01-01 | exploration gemini edge +0.075 |
| Government shutdown by December 12? | NO | $2.00 | 0.79 | $2.54 | 12-13 | exploration gemini edge +0.165 |
| Marine Le Pen French presidential odds leader on December 31? | NO | $2.00 | 0.46 | $0.79 | 12-31 | exploration ml edge +0.081 |
| Will the average Ornn B300 rental price in December 2026 be above $11.00? | YES | $2.00 | 0.33 | $1.97 | 01-01 | exploration gemini edge +0.175 |
| Will Ethereum dip to $1,000 in December? | NO | $2.00 | 0.89 | $2.03 | 01-01 | exploration gemini edge +0.065 |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-13 01:01 UTC

Bot: bot1_weather_generic | version stratégie: 2026-12-08-learn1

Alertes automatiques: aucune

Changements livrés (dates de livraison, pas forcément de déploiement):
- 2026-12-11 — Coupe/boost des familles d'exploration par GRAPPES (sous-jacent x jour de clôture), pas par pari [EXPLORE_BANDIT=0]
- 2026-12-11 — Anti-niche et quarantaine d'exploration actives par défaut en paper [EXPLORE_ANTI_NICHE=0, EXPLORE_QUARANTINE=0]
- 2026-12-11 — Bot 2: HIST_MAX 40->25 et SCORE_TIMEOUT 90 s (diagnostic: scoring générique vide) [HIST_MAX, SCORE_TIMEOUT]
- 2026-12-11 — Appels Gemini de probabilité désactivables (Bot 3: coupés par défaut); arrêt auto si skill live < -30 % (n>=30) [GEMINI_PROBS, GEMINI_HARM_SKILL]
- 2026-12-11 — Niches: borne de Wilson du taux de réussite vs prix de rentabilité (16/16 ne suffit plus) [-]
- 2026-12-11 — Mise <= 0,5 % de l'equity si prix d'entrée > 0.75; plafond 0,6 % par sous-jacent et jour de résolution [-]
- 2026-12-11 — Livre principal: plus de pari météo si skill météo live < -50 % (n>=100) [WEATHER_BLOCK_SKILL]
- 2026-12-11 — Veto Gemini aussi sur l'exploration (familles listées, défaut: equity) [EXPLORE_AUDIT=0, EXPLORE_AUDIT_SRCS]
- 2026-12-12 — Vetos d'exploration suivis en contrefactuel (veto_results[].explore=True) [-]
- 2026-12-12 — Skill gate: mise plafonnée à la probation si skill live de la source < -15 % (n>=30, fenêtre 100); ne bloque pas, se libère seul [SKILL_GATE=0]

Réglages actifs: GEMINI_MODE=blend, GEMINI_PROBS=True, GEMINI_AUDIT=True, GEMINI_HARM_SKILL=-0.3, EXPLORE_BANDIT=True, EXPLORE_ANTI_NICHE=True, EXPLORE_QUARANTINE=True, EXPLORE_BREAKER=True, EXPLORE_AUDIT=True, EXPLORE_AUDIT_SRCS={'equity'}, WEATHER_BLOCK_SKILL=-0.5, HIST_MAX=25, GENERIC_ENABLED=True, STRATEGY_VERSION=2026-12-08-learn1
Dernier cycle (2026-12-13 01:01 UTC): marchés scorés 209/244, génériques 35/35, nouveaux paris principal 0 + exploration 0
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-13; aujourd'hui {'probs:CACHE': 62, 'probs:OK': 6, 'postmortem:OK': 6}; hier {'probs:CACHE': 830, 'probs:OK': 20, 'postmortem:OK': 6}
Vetos d'exploration en attente de résolution: 0
Familles d'exploration (grappes, 45 j): explore_gemini: keep (n=3, grappes=3<10); explore_ml: keep (n=1, grappes=1<10); explore_weather: keep (n=27 grappes=27 ROI/grappe +21% IC95 unilat [-39%, +81%])
