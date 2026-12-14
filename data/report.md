## Polymarket paper — 2026-12-14 13:01 UTC

Equity $970.66 (départ $1,000, -2.9%) | cash $820.03 | 29 paris ouverts | exposition $113.66
Paris clos: 79 | taux de réussite 41% | ROI sur mises -13.4%

**Poids appris:** stat 0%, ml 0%, gemini 25% (le prix garde 75%)
**Skill backtest vs prix (Brier):** {'platt': -0.0141, 'logit': -0.0161, 'hgb': -0.0776} sur 561 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: -5.0% (n=25) | ml: -5.2% (n=25) | gemini: -9.5% (n=21) | weather: -704.6% (n=500) | final: -1.6% (n=500)
**Météo:** poids 0% | 626 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD +0.1/x1.28, KDAL +0.4/x0.86, LTFM +0.2/x0.80, VHHH +0.1/x0.82, MPMG +0.4/x0.78, KAUS +0.1/x0.82, OEJN +0.5/x0.74, KDEN +0.2/x0.93, SBGR +0.0/x0.86, EPWA +0.3/x0.75, FACT +0.0/x0.88, KMIA +0.5/x0.83, RCSS +0.9/x1.01, CYYZ +0.6/x0.77, LLBG +0.2/x0.81, RJTT +0.3/x0.83, KSFO +0.0/x0.73, LIMC +0.6/x0.82, ZSPD +0.5/x0.87, WSSS +0.6/x0.75, LFPB +0.0/x1.06, NZWN +1.5/x0.93, EHAM -0.0/x0.67, EDDM -0.6/x1.12, KHOU +0.5/x0.84, EFHK +0.1/x0.70, ZUUU +0.3/x1.01, SAEZ +0.1/x0.88, EGLC +0.3/x0.77, ZBAA +0.5/x0.85, KLAX +0.2/x0.76, ZUCK -0.1/x0.82, WMKK +0.3/x0.97, KORD +0.1/x0.81, RKPK +0.1/x1.17, KATL +0.2/x0.75, KSEA +0.3/x0.78, OPKC +0.2/x0.83, ZHHH -0.1/x0.99, ZSQD -0.0/x0.95, MMMX -0.0/x0.76, LTAC +0.4/x0.93, UUWW +0.1/x0.80, KLGA +0.3/x0.75, ZGSZ -0.2/x0.94, RKSI +0.2/x0.79, RPLL +0.2/x1.02, VILK -0.0/x0.77, ZGGG +0.2/x1.07

**Livre principal:** 38 clos | réussite 37% | P&L $-80.20 | ROI -19.4%
**Livre exploration:** 41 clos | réussite 44% | P&L $+13.88 | ROI +16.9%
Exploration ouverte: 24 paris, $48.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=25, ROI -25.2% | >=0.10: n=54, ROI -2.8%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 22 | 59% | +18.4% | 0.6 |  |
| final | 0.03 | 19 | 53% | -7.7% | -0.3 |  |
| final | 0.05 | 12 | 58% | +4.2% | 0.1 |  |
| final | 0.08 | 7 | 43% | +5.1% | 0.1 |  |
| final | 0.12 | 3 | 0% | -100.0% | n/a |  |
| gemini | 0.02 | 16 | 69% | +3.7% | 0.2 |  |
| gemini | 0.03 | 15 | 67% | -2.1% | -0.1 |  |
| gemini | 0.05 | 14 | 71% | +4.9% | 0.2 |  |
| gemini | 0.08 | 9 | 67% | -6.4% | -0.3 |  |
| gemini | 0.12 | 5 | 80% | +4.9% | 0.2 |  |
| ml | 0.02 | 13 | 15% | -42.9% | -1.0 |  |
| ml | 0.03 | 11 | 18% | -32.5% | -0.6 |  |
| ml | 0.05 | 5 | 20% | +8.1% | 0.1 |  |
| ml | 0.08 | 1 | 0% | -100.0% | n/a |  |
| stat | 0.02 | 18 | 17% | -42.6% | -1.2 |  |
| stat | 0.03 | 16 | 19% | -35.5% | -0.9 |  |
| weather_L0 | 0.02 | 250 | 30% | -20.3% | -1.9 |  |
| weather_L0 | 0.03 | 239 | 30% | -18.2% | -1.6 |  |
| weather_L0 | 0.05 | 225 | 30% | -16.1% | -1.4 |  |
| weather_L0 | 0.08 | 192 | 28% | -14.3% | -1.1 |  |
| weather_L0 | 0.12 | 152 | 26% | -13.7% | -0.9 |  |
| weather_L1 | 0.02 | 2 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.03 | 2 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.05 | 1 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.08 | 1 | 0% | -100.0% | n/a |  |
| weather_L1 | 0.12 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 252 | 29% | -20.9% | -2.0 |  |
| weather | 0.03 | 241 | 30% | -18.9% | -1.7 |  |
| weather | 0.05 | 226 | 30% | -16.5% | -1.4 |  |
| weather | 0.08 | 193 | 27% | -14.7% | -1.1 |  |
| weather | 0.12 | 153 | 26% | -14.3% | -0.9 |  |

**Niches détectées** (labo contrefactuel, 54 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.11; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather|e<.05 | 21 | -73.2% | À ÉVITER |
| weather_L0|e<.05 | 20 | -71.9% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_gemini | 5 | +10.7% | +74.6% | +6.9 |
| explore_weather | 35 | +17.0% | +12.0% | +0.7 |
| weather | 37 | +9.6% | -21.7% | -2.3 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $33.94 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Will Bitcoin dip to $40,000 in December? | NO | $16.70 | 0.45 | $26.24 | 01-01 | Pari cohérent. Règles claires basées sur Binance 1m, liquidité suffisante ($80k), edge plausible et pas de doublon. Données cohérentes. |
| Will Bitcoin dip to $40,000 by December 31, 2026? | NO | $12.47 | 0.34 | $25.93 | 01-01 | Pari cohérent. Les règles de Binance sont claires, la liquidité est suffisante et l'horizon temporel correspond. Pas d'aberration détectée. |
| Russia military action against an EU country by December 31, 2026? | NO | $9.33 | 0.72 | $12.03 | 01-01 | Pari cohérent. Les règles définissent précisément les frappes militaires (air/surface). Le prix et l'edge de 8.4% sont plausibles vu la liquidité et l'horizon. Pas de doublon. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $14.94 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Jensen Huang announced resignation or removal again by December 31, 2026? | NO | $2.00 | 0.85 | $2.25 | 01-01 | exploration gemini edge +0.102 |
| Will Ethereum dip to $800 by December 31, 2026? | NO | $2.00 | 0.87 | $2.22 | 01-01 | exploration gemini edge +0.082 |
| Kimberly Powell announced resignation or removal by December 31, 2026? | NO | $2.00 | 0.85 | $2.18 | 01-01 | exploration gemini edge +0.095 |
| Howard Lutnick out as Secretary of Commerce by December 31? | NO | $2.00 | 0.85 | $2.06 | 01-01 | exploration gemini edge +0.095 |
| Will the average Ornn H100 rental price in December 2026 be above $3.20? | NO | $2.00 | 0.89 | $2.18 | 01-01 | exploration gemini edge +0.065 |
| Will the average Ornn B200 rental price in December 2026 be above $8.60? | NO | $2.00 | 0.43 | $2.54 | 01-01 | exploration gemini edge +0.075 |
| Marine Le Pen French presidential odds leader on December 31? | NO | $2.00 | 0.46 | $0.99 | 12-31 | exploration ml edge +0.081 |
| Will the average Ornn B300 rental price in December 2026 be above $11.00? | YES | $2.00 | 0.33 | $1.48 | 01-01 | exploration gemini edge +0.175 |
| Will Ethereum dip to $1,000 in December? | NO | $2.00 | 0.89 | $2.05 | 01-01 | exploration gemini edge +0.065 |
| Will the U.S. invade Cuba in 2026? | NO | $2.00 | 0.91 | $2.11 | 01-01 | exploration gemini edge +0.066 |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-14 13:01 UTC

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
Dernier cycle (2026-12-14 13:01 UTC): marchés scorés 305/316, génériques 39/39, nouveaux paris principal 0 + exploration 1
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-14; aujourd'hui {'probs:CACHE': 412, 'probs:OK': 27, 'probs:ERR': 2, 'postmortem:OK': 5}; hier {'probs:CACHE': 816, 'probs:OK': 13, 'postmortem:OK': 11}
Vetos d'exploration en attente de résolution: 0
Familles d'exploration (grappes, 45 j): explore_gemini: keep (n=5, grappes=5<10); explore_ml: keep (n=1, grappes=1<10); explore_weather: keep (n=35 grappes=35 ROI/grappe +12% IC95 unilat [-43%, +67%])
