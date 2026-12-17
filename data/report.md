## Polymarket paper — 2026-12-17 16:01 UTC

Equity $943.23 (départ $1,000, -5.7%) | cash $822.42 | 19 paris ouverts | exposition $93.66
Paris clos: 90 | taux de réussite 37% | ROI sur mises -16.2%

**Poids appris:** stat 0%, ml 0%, gemini 0% (le prix garde 100%)
**Skill backtest vs prix (Brier):** {'platt': -0.011, 'logit': -0.0159, 'hgb': -0.0807} sur 570 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: -1.0% (n=34) | ml: -3.5% (n=34) | gemini: -33.7% (n=27) | weather: -257.9% (n=500) | final: +2.2% (n=500)
**Météo:** poids 0% | 767 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD +0.3/x1.25, KDAL +0.4/x0.81, LTFM +0.2/x0.75, VHHH +0.1/x0.83, MPMG +0.4/x0.75, KAUS +0.3/x0.83, OEJN +0.6/x0.70, KDEN +0.2/x0.91, SBGR -0.0/x0.82, EPWA +0.4/x0.82, FACT -0.0/x0.86, KMIA +0.4/x0.83, RCSS +0.9/x0.98, CYYZ +0.5/x0.73, LLBG +0.1/x0.88, RJTT +0.3/x0.77, KSFO -0.1/x0.75, LIMC +0.7/x0.77, ZSPD +0.3/x0.91, WSSS +0.7/x0.75, LFPB +0.2/x1.04, NZWN +1.4/x0.93, EHAM +0.0/x0.65, EDDM -0.3/x1.19, KHOU +0.5/x0.79, EFHK +0.0/x0.69, ZUUU +0.3/x0.96, SAEZ +0.2/x0.88, EGLC +0.3/x0.76, ZBAA +0.6/x0.82, KLAX +0.2/x0.72, ZUCK -0.1/x0.78, WMKK +0.4/x0.91, KORD +0.2/x0.79, RKPK +0.2/x1.08, KATL +0.1/x0.78, KSEA +0.3/x0.73, OPKC +0.3/x0.80, ZHHH -0.1/x0.93, ZSQD -0.0/x0.95, MMMX +0.0/x0.74, LTAC +0.4/x0.95, UUWW +0.1/x0.76, KLGA +0.2/x0.78, ZGSZ -0.1/x0.91, RKSI +0.3/x0.76, RPLL +0.2/x1.02, VILK -0.1/x0.76, ZGGG +0.2/x1.07

**Livre principal:** 38 clos | réussite 37% | P&L $-80.20 | ROI -19.4%
**Livre exploration:** 52 clos | réussite 37% | P&L $-3.72 | ROI -3.6%
Exploration ouverte: 14 paris, $28.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=25, ROI -25.2% | >=0.10: n=65, ROI -8.8%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 26 | 54% | +20.7% | 0.6 |  |
| final | 0.03 | 22 | 50% | +4.0% | 0.1 |  |
| final | 0.05 | 15 | 53% | +19.0% | 0.5 |  |
| final | 0.08 | 10 | 40% | +27.1% | 0.4 | ⚡ SIGNAL (n=10/30, t=0.4/1.0) |
| final | 0.12 | 6 | 17% | -10.9% | -0.1 |  |
| gemini | 0.02 | 20 | 60% | +9.7% | 0.3 |  |
| gemini | 0.03 | 19 | 58% | +5.4% | 0.2 |  |
| gemini | 0.05 | 18 | 61% | +11.3% | 0.4 |  |
| gemini | 0.08 | 13 | 54% | +5.9% | 0.1 |  |
| gemini | 0.12 | 9 | 56% | +17.7% | 0.3 | ⚡ SIGNAL (n=9/30, t=0.3/1.0) |
| ml | 0.02 | 15 | 20% | -14.8% | -0.3 |  |
| ml | 0.03 | 13 | 23% | -1.7% | -0.0 |  |
| ml | 0.05 | 6 | 17% | -9.9% | -0.1 |  |
| ml | 0.08 | 2 | 0% | -100.0% | n/a |  |
| ml | 0.12 | 1 | 0% | -100.0% | n/a |  |
| stat | 0.02 | 20 | 25% | -11.6% | -0.3 |  |
| stat | 0.03 | 18 | 28% | -1.8% | -0.0 |  |
| weather_L0 | 0.02 | 360 | 30% | -25.1% | -3.0 |  |
| weather_L0 | 0.03 | 346 | 30% | -23.6% | -2.8 |  |
| weather_L0 | 0.05 | 324 | 29% | -22.9% | -2.5 |  |
| weather_L0 | 0.08 | 282 | 27% | -21.9% | -2.2 |  |
| weather_L0 | 0.12 | 228 | 25% | -23.1% | -2.0 |  |
| weather_L1 | 0.02 | 2 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.03 | 2 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.05 | 1 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.08 | 1 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.12 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 362 | 30% | -25.5% | -3.1 |  |
| weather | 0.03 | 348 | 30% | -24.0% | -2.8 |  |
| weather | 0.05 | 325 | 29% | -23.1% | -2.6 |  |
| weather | 0.08 | 283 | 27% | -22.2% | -2.2 |  |
| weather | 0.12 | 229 | 25% | -23.4% | -2.1 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_weather | PROBATION | 5 paris restants, mise <= $2 |

**Niches détectées** (labo contrefactuel, 54 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.11; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather|NO&px<.15 | 43 | -84.1% | À ÉVITER |
| weather_L0|NO&px<.15 | 43 | -84.1% | À ÉVITER |
| weather|spr<.03 | 30 | -55.4% | À ÉVITER |
| weather_L0|spr<.03 | 30 | -55.4% | À ÉVITER |
| weather|e<.05 | 29 | -52.1% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_gemini | 6 | +11.2% | +45.5% | +4.1 |
| explore_weather | 45 | +17.6% | -8.0% | -0.5 |
| weather | 37 | +9.6% | -21.7% | -2.3 |

**Gouvernance des signaux** (PROMOTED / ACTIVE / CONTAINED / STOPPED):

| Poche | État | Mult | Raison |
|---|---|---|---|
| explore_gemini | STOPPED | x0.00 | skill gemini -33.7% < -15% (n=27) |
| explore_ml | CONTAINED | x0.65 | skill incertain ml -3.5% (n=34) |
| explore_weather | STOPPED | x0.00 | skill weather -305.1% < -15% (n=100) |
| generic | ACTIVE | x1.00 | active |
| weather | STOPPED | x0.00 | skill weather -305.1% < -15% (n=100) |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $33.98 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Will Bitcoin dip to $40,000 in December? | NO | $16.70 | 0.45 | $23.48 | 01-01 | Pari cohérent. Règles claires basées sur Binance 1m, liquidité suffisante ($80k), edge plausible et pas de doublon. Données cohérentes. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $23.26 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Russia military action against an EU country by December 31, 2026? | NO | $9.33 | 0.72 | $12.19 | 01-01 | Pari cohérent. Les règles définissent précisément les frappes militaires (air/surface). Le prix et l'edge de 8.4% sont plausibles vu la liquidité et l'horizon. Pas de doublon. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $0.47 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $2.25 | 01-01 | exploration gemini edge +0.102 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.23 | 01-01 | exploration gemini edge +0.082 |
| Kimberly Powell announced resignation or removal by December 31, 2026? | NO | $2.00 | 0.85 | $2.18 | 01-01 | exploration gemini edge +0.095 |
| Howard Lutnick out as Secretary of Commerce by December 31? | NO | $2.00 | 0.85 | $2.13 | 01-01 | exploration gemini edge +0.095 |
| Will the average Ornn H100 rental price in December 2026 be above $3.20? | NO | $2.00 | 0.89 | $2.24 | 01-01 | exploration gemini edge +0.065 |
| Will the average Ornn B200 rental price in December 2026 be above $8.60? | NO | $2.00 | 0.43 | $3.15 | 01-01 | exploration gemini edge +0.075 |
| Marine Le Pen French presidential odds leader on December 31? | NO | $2.00 | 0.46 | $0.73 | 12-31 | exploration ml edge +0.081 |
| Will the average Ornn B300 rental price in December 2026 be above $11.00? | YES | $2.00 | 0.33 | $0.23 | 01-01 | exploration gemini edge +0.175 |
| Will Ethereum dip to $1,000 in December? | NO | $2.00 | 0.89 | $2.10 | 01-01 | exploration gemini edge +0.065 |
| Will the U.S. invade Cuba in 2026? | NO | $2.00 | 0.91 | $2.10 | 01-01 | exploration gemini edge +0.066 |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-17 16:01 UTC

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

Réglages actifs: GEMINI_MODE=blend, GEMINI_PROBS=False, GEMINI_AUDIT=True, GEMINI_HARM_SKILL=-0.3, EXPLORE_BANDIT=True, EXPLORE_ANTI_NICHE=True, EXPLORE_QUARANTINE=True, EXPLORE_BREAKER=True, EXPLORE_AUDIT=True, EXPLORE_AUDIT_SRCS={'equity'}, WEATHER_BLOCK_SKILL=-0.15, HIST_MAX=25, GENERIC_ENABLED=True, STRATEGY_VERSION=2026-12-08-learn1
Dernier cycle (2026-12-17 16:01 UTC): marchés scorés 206/338, génériques 43/43, nouveaux paris principal 0 + exploration 0
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-16; aujourd'hui rien; hier {'probs:CACHE': 878, 'probs:OK': 19, 'postmortem:OK': 7, 'probs:ERR': 3}
Vetos d'exploration en attente de résolution: 0
Familles d'exploration (grappes, 45 j): explore_gemini: keep (n=6, grappes=6<10); explore_ml: keep (n=1, grappes=1<10); explore_weather: keep (n=45 grappes=45 ROI/grappe -8% IC95 unilat [-52%, +36%])
