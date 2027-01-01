## Polymarket paper — 2027-01-01 08:01 UTC

Equity $962.94 (départ $1,000, -3.7%) | cash $903.57 | 9 paris ouverts | exposition $48.49
Paris clos: 119 | taux de réussite 42% | ROI sur mises -8.0%

**Poids appris:** stat 0%, ml 0%, gemini 0% (le prix garde 100%)
**Skill backtest vs prix (Brier):** {'platt': -0.0079, 'logit': -0.0174, 'hgb': -0.0774} sur 788 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: -3.4% (n=252) | ml: -6.3% (n=252) | gemini: -89.4% (n=67) | groq: n=0, trop tôt | openrouter: n=0, trop tôt | weather: -610.0% (n=500) | final: -2.7% (n=500)
**Météo:** poids 0% | 1154 événements résolus (preuve requise: 25) | biais °C / échelle sigma: LEMD +0.4/x1.07, KDAL +0.4/x0.78, LTFM +0.3/x0.67, VHHH +0.2/x0.84, MPMG +0.3/x0.71, KAUS +0.3/x0.80, OEJN +0.8/x0.66, KDEN +0.2/x0.89, SBGR +0.2/x0.80, EPWA +0.6/x0.73, FACT -0.1/x0.81, KMIA +0.4/x0.82, RCSS +1.0/x0.89, CYYZ +0.6/x0.63, LLBG +0.4/x0.87, RJTT +0.4/x0.79, KSFO -0.1/x0.79, LIMC +0.5/x0.88, ZSPD +0.5/x0.85, WSSS +0.7/x0.81, LFPB +0.2/x0.91, NZWN +1.7/x0.95, EHAM +0.1/x0.60, EDDM -0.3/x1.16, KHOU +0.5/x0.76, EFHK +0.0/x0.64, ZUUU +0.2/x1.03, SAEZ +0.3/x0.90, EGLC +0.4/x0.64, ZBAA +0.9/x0.88, KLAX +0.2/x0.70, ZUCK -0.1/x0.72, WMKK +0.5/x0.88, KORD +0.2/x0.76, RKPK +0.3/x1.00, KATL +0.2/x0.76, KSEA +0.3/x0.71, OPKC +0.4/x0.78, ZHHH -0.0/x0.93, ZSQD -0.0/x0.95, MMMX -0.1/x0.75, LTAC +0.4/x0.89, UUWW +0.1/x0.67, KLGA +0.3/x0.82, ZGSZ -0.2/x0.89, RKSI +0.2/x0.72, RPLL +0.2/x1.02, VILK -0.5/x0.95, ZGGG -0.3/x1.35

**Livre principal:** 40 clos | réussite 40% | P&L $-35.52 | ROI -8.0%
**Livre exploration:** 79 clos | réussite 43% | P&L $-12.42 | ROI -7.9%
Exploration ouverte: 6 paris, $12.00 exposés
**ROI réalisé par edge d'entrée:** 0.05-0.10: n=33, ROI -24.5% | >=0.10: n=86, ROI +3.8%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 46 | 59% | +12.1% | 0.6 |  |
| final | 0.03 | 39 | 54% | +1.4% | 0.1 |  |
| final | 0.05 | 30 | 53% | +6.9% | 0.3 |  |
| final | 0.08 | 22 | 41% | +2.8% | 0.1 |  |
| final | 0.12 | 17 | 29% | -19.2% | -0.5 |  |
| gemini | 0.02 | 48 | 67% | +4.8% | 0.3 |  |
| gemini | 0.03 | 47 | 66% | +2.9% | 0.2 |  |
| gemini | 0.05 | 44 | 66% | +4.9% | 0.3 |  |
| gemini | 0.08 | 35 | 60% | +1.1% | 0.1 |  |
| gemini | 0.12 | 27 | 56% | +1.9% | 0.1 |  |
| ml | 0.02 | 111 | 24% | -12.9% | -0.7 |  |
| ml | 0.03 | 86 | 22% | -13.6% | -0.7 |  |
| ml | 0.05 | 15 | 13% | -53.1% | -1.4 |  |
| ml | 0.08 | 8 | 0% | -100.0% | n/a |  |
| ml | 0.12 | 6 | 0% | -100.0% | n/a |  |
| stat | 0.02 | 134 | 25% | -18.8% | -1.2 |  |
| stat | 0.03 | 103 | 22% | -23.5% | -1.4 |  |
| stat | 0.05 | 1 | 0% | -100.0% | n/a |  |
| weather_L0 | 0.02 | 696 | 30% | -29.5% | -5.2 |  |
| weather_L0 | 0.03 | 664 | 30% | -28.5% | -4.9 |  |
| weather_L0 | 0.05 | 614 | 28% | -29.3% | -4.7 |  |
| weather_L0 | 0.08 | 534 | 27% | -28.1% | -4.0 |  |
| weather_L0 | 0.12 | 435 | 23% | -30.2% | -3.8 |  |
| weather_L1 | 0.02 | 9 | 44% | -45.5% | -2.1 |  |
| weather_L1 | 0.03 | 8 | 50% | -38.7% | -1.6 |  |
| weather_L1 | 0.05 | 7 | 57% | -29.9% | -1.2 |  |
| weather_L1 | 0.08 | 4 | 25% | -71.4% | -2.5 |  |
| weather_L1 | 0.12 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 705 | 30% | -29.7% | -5.3 |  |
| weather | 0.03 | 672 | 30% | -28.6% | -4.9 |  |
| weather | 0.05 | 621 | 28% | -29.3% | -4.7 |  |
| weather | 0.08 | 538 | 27% | -28.4% | -4.1 |  |
| weather | 0.12 | 436 | 23% | -30.4% | -3.8 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_weather | PROBATION | -4 paris restants, mise <= $2 |

**Niches détectées** (labo contrefactuel, 89 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.26; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather|e.12-.25 | 60 | -52.1% | À ÉVITER |
| weather_L0|e.12-.25 | 60 | -52.1% | À ÉVITER |
| weather|liq<2k | 60 | -42.1% | À ÉVITER |
| weather_L0|liq<2k | 60 | -42.1% | À ÉVITER |
| weather|e<.05 | 60 | -35.7% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_gemini | 13 | +9.6% | +29.0% | +3.0 |
| explore_weather | 63 | +21.1% | -11.1% | -0.5 |
| weather | 37 | +9.6% | -21.7% | -2.3 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Satoshi move any Bitcoin in 2026? | NO | $18.23 | 0.53 | $34.43 | 01-01 | Pari cohérent. Les règles de résolution via Arkham sont claires, la liquidité est bonne et l'horizon temporel est valide. Aucun signal aberrant détecté. |
| Russia military action against an EU country by December 31, 2026? | NO | $9.33 | 0.72 | $12.93 | 01-01 | Pari cohérent. Les règles définissent précisément les frappes militaires (air/surface). Le prix et l'edge de 8.4% sont plausibles vu la liquidité et l'horizon. Pas de doublon. |
| Will Spider-Man: Brand New Day be the top grossing movie of 2026? | NO | $8.93 | 0.24 | $0.00 | 01-08 | Pari cohérent avec une liquidité suffisante et un edge fondé. Pas d'aberration réglementaire ou de source détectée. |
| Will the average Ornn H100 rental price in December 2026 be above $3.20? | NO | $2.00 | 0.89 | $2.26 | 01-01 | exploration gemini edge +0.065 |
| Will the average Ornn B200 rental price in December 2026 be above $8.60? | NO | $2.00 | 0.43 | $4.64 | 01-01 | exploration gemini edge +0.075 |
| Will the average Ornn B300 rental price in December 2026 be above $11.00? | YES | $2.00 | 0.33 | $0.06 | 01-01 | exploration gemini edge +0.175 |
| Will Peter Obi win the 2027 Nigerian Presidential Election? | YES | $2.00 | 0.15 | $1.29 | 01-17 | exploration gemini edge +0.095 |
| Will the Fed Pause-Hike-Pause in the next three decisions (Oct-Dec-Jan)? | NO | $2.00 | 0.80 | $2.29 | 01-27 | exploration gemini edge +0.155 |
| Will Marco Rubio announce a presidential run before 2028? | YES | $2.00 | 0.71 | $1.48 | 12-31 | exploration gemini edge +0.135 |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2027-01-01 08:01 UTC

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

Réglages actifs: GEMINI_MODE=shadow, GEMINI_PROBS=False, GEMINI_AUDIT=True, GEMINI_HARM_SKILL=-0.3, EXPLORE_BANDIT=True, EXPLORE_ANTI_NICHE=True, EXPLORE_QUARANTINE=True, EXPLORE_BREAKER=True, EXPLORE_AUDIT=True, EXPLORE_AUDIT_SRCS={'gemini', 'ml', 'equity', 'crypto', 'weather'}, WEATHER_BLOCK_SKILL=-0.15, HIST_MAX=25, GENERIC_ENABLED=True, STRATEGY_VERSION=2026-12-08-learn1
Dernier cycle (2027-01-01 08:00 UTC): marchés scorés 34/34, génériques 34/34, nouveaux paris principal 0 + exploration 0
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-16; aujourd'hui {'postmortem:OK': 8}; hier {'postmortem:OK': 2}
Vetos d'exploration en attente de résolution: 0
Familles d'exploration (grappes, 45 j): explore_gemini: keep (n=13 grappes=12 ROI/grappe +30% IC95 unilat [-2%, +62%]); explore_ml: keep (n=3, grappes=3<10); explore_weather: keep (n=63 grappes=63 ROI/grappe -11% IC95 unilat [-44%, +22%]) [PROBATION]
