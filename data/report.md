## Polymarket paper — 2026-12-19 05:01 UTC

Equity $968.30 (départ $1,000, -3.2%) | cash $942.15 | 18 paris ouverts | exposition $28.78
Paris clos: 134 | taux de réussite 44% | ROI sur mises -7.5%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | groq: n=0, trop tôt | openrouter: n=0, trop tôt | weather: -1.8% (n=500) | crypto: -4.6% (n=500) | equity: -42.1% (n=109) | final: -0.0% (n=500) | weather_raw: -26.5% (n=500) | weather_ml: +0.3% (n=500) | crypto_raw: +3.4% (n=274) | crypto_ml: -31.6% (n=274) | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 811 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.69, ZSQD -0.0/x0.95, EHAM +0.0/x0.64, EFHK +0.0/x0.67, KDAL +0.4/x0.80, RJTT +0.2/x0.76, EPWA +0.5/x0.80, WSSS +0.7/x0.74, WMKK +0.5/x0.78, NZWN +1.4/x0.91, VILK -0.3/x0.90, LTAC +0.5/x0.92, MPMG +0.4/x0.74, KORD +0.2/x0.78, LLBG +0.2/x0.89, RCSS +0.9/x0.95, KSFO -0.1/x0.76, KHOU +0.5/x0.79, ZGSZ -0.1/x0.89, ZSPD +0.4/x0.93, KAUS +0.2/x0.79, KMIA +0.4/x0.83, KDEN +0.2/x0.92, EGLC +0.3/x0.74, OEJN +0.6/x0.71, ZUUU +0.3/x0.93, ZUCK -0.1/x0.75, SAEZ +0.1/x0.91, ZGGG +0.2/x1.07, ZHHH +0.0/x0.94, RKPK +0.2/x1.07, VHHH +0.1/x0.84, KSEA +0.3/x0.73, LFPB +0.2/x1.00, OPKC +0.4/x0.84, SBGR +0.1/x0.88, RKSI +0.3/x0.74, ZBAA +0.6/x0.80, EDDM -0.5/x1.23, LTFM +0.2/x0.73, CYYZ +0.5/x0.72, KLGA +0.2/x0.77, UUWW +0.1/x0.74, FACT +0.0/x0.82, MMMX +0.0/x0.74, LIMC +0.6/x0.77, KATL +0.1/x0.79, LEMD +0.2/x1.20, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (8963 marchés, 20 dates) | crypto: ombre (924 marchés, 20 dates) | equity: ombre (109 marchés, 7 dates)
**Crypto:** poids 30% | 20 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 7 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 121 clos | réussite 43% | P&L $-26.24 | ROI -10.8%
Exploration ouverte: 18 paris, $28.78 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=26, ROI +5.7% | 0.05-0.10: n=44, ROI +13.7% | >=0.10: n=64, ROI -24.6%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| crypto | 0.02 | 127 | 39% | -17.5% | -1.5 |  |
| crypto | 0.03 | 109 | 34% | -18.1% | -1.3 |  |
| crypto | 0.05 | 91 | 26% | -21.5% | -1.3 |  |
| crypto | 0.08 | 74 | 26% | -16.9% | -0.9 |  |
| crypto | 0.12 | 46 | 39% | +30.6% | 1.1 | ✔ VALIDÉ |
| crypto | 0.25 | 4 | 25% | -27.5% | -0.4 |  |
| equity | 0.02 | 26 | 54% | +21.9% | 0.7 |  |
| equity | 0.03 | 21 | 48% | +10.4% | 0.3 |  |
| equity | 0.05 | 14 | 36% | -25.2% | -0.8 |  |
| equity | 0.08 | 8 | 38% | -29.7% | -0.8 |  |
| equity | 0.12 | 7 | 29% | -57.7% | -2.0 |  |
| equity | 0.25 | 3 | 0% | -100.0% | n/a |  |
| final | 0.02 | 22 | 32% | -35.9% | -1.2 |  |
| final | 0.03 | 19 | 37% | -25.8% | -0.8 |  |
| final | 0.05 | 13 | 38% | -9.9% | -0.2 |  |
| final | 0.08 | 9 | 22% | -65.0% | -2.8 |  |
| final | 0.12 | 5 | 20% | -73.3% | -2.8 |  |
| final | 0.25 | 3 | 0% | -100.0% | n/a |  |
| weather_L0 | 0.02 | 207 | 42% | -14.3% | -1.4 |  |
| weather_L0 | 0.03 | 179 | 41% | -15.2% | -1.4 |  |
| weather_L0 | 0.05 | 136 | 38% | -18.9% | -1.6 |  |
| weather_L0 | 0.08 | 96 | 38% | -25.6% | -2.1 |  |
| weather_L0 | 0.12 | 74 | 30% | -32.7% | -2.2 |  |
| weather_L0 | 0.25 | 27 | 22% | -11.9% | -0.3 |  |
| weather_L1 | 0.02 | 2 | 50% | -42.9% | -0.8 |  |
| weather_L1 | 0.03 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 209 | 42% | -14.5% | -1.4 |  |
| weather | 0.03 | 180 | 41% | -15.6% | -1.5 |  |
| weather | 0.05 | 136 | 38% | -18.9% | -1.6 |  |
| weather | 0.08 | 96 | 38% | -25.6% | -2.1 |  |
| weather | 0.12 | 74 | 30% | -32.7% | -2.2 |  |
| weather | 0.25 | 27 | 22% | -11.9% | -0.3 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_crypto | PROBATION | -1 paris restants, mise <= $2 |
| explore_weather | PROBATION | -12 paris restants, mise <= $2 |

**Niches détectées** (labo contrefactuel, 63 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.16; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather_L0|liq<2k | 34 | -52.8% | À ÉVITER |
| weather|liq<2k | 35 | -50.9% | À ÉVITER |
| weather|e.12-.25 | 34 | -50.7% | À ÉVITER |
| weather_L0|e.12-.25 | 34 | -50.7% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 42 | +13.1% | -12.4% | -0.9 |
| explore_equity | 15 | +7.4% | +34.0% | +4.6 |
| explore_weather | 64 | +13.0% | -21.3% | -1.6 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the price of Ethereum be between $1,400 and $1,500 on December 20? | NO | $2.00 | 0.41 | $4.30 | 12-20 | exploration crypto edge +0.121 (cellule SIM prouvée, mise x2) |
| Will the price of Bitcoin be between $44,000 and $46,000 on December 19? | NO | $2.00 | 0.35 | $5.01 | 12-19 | exploration crypto edge +0.122 (cellule SIM prouvée, mise x2) |
| Will the price of Bitcoin be between $46,000 and $48,000 on December 20? | NO | $2.00 | 0.44 | $1.98 | 12-20 | exploration crypto edge +0.148 (cellule SIM prouvée, mise x2) |
| Will Manchester United FC win on 2026-12-20? | YES | $1.95 | 0.14 | $1.88 | 12-20 | exploration gemini edge +0.145 |
| Will FC Barcelona win on 2026-12-19? | NO | $1.95 | 0.14 | $2.02 | 12-19 | exploration gemini edge +0.215 |
| Will Manchester City FC win on 2026-12-19? | YES | $1.95 | 0.80 | $1.94 | 12-19 | exploration ml edge +0.060 |
| Will Nicolás Maduro be the leader of Venezuela end of 2026? | YES | $1.94 | 0.85 | $1.94 | 01-01 | exploration ml edge +0.041 |
| Will the price of Ethereum be above $1,300 on December 19? | NO | $1.50 | 0.42 | $0.01 | 12-19 | exploration crypto edge +0.181 (cellule SIM prouvée, mise x2) |
| Will Bitcoin dip to $35,000 by December 31, 2026? | NO | $1.47 | 0.84 | $1.64 | 01-01 | exploration gemini edge +0.105 |
| Will Texas Longhorns win the 2027 CFP National Championship? | YES | $1.46 | 0.11 | $1.39 | 01-26 | exploration gemini edge +0.145 |
| David Lisnard French presidential odds leader on December 31? | NO | $1.46 | 0.77 | $1.75 | 12-31 | exploration gemini edge +0.183 |
| Will the price of Bitcoin be above $40,000 on December 22? | NO | $1.30 | 0.28 | $0.14 | 12-22 | exploration crypto edge +0.227 (cellule SIM prouvée, mise x2) |
| Will the price of Ethereum be above $1,200 on December 22? | NO | $1.30 | 0.20 | $0.05 | 12-22 | exploration crypto edge +0.188 (cellule SIM prouvée, mise x2) |
| Will the price of Bitcoin be above $44,000 on December 21? | NO | $1.30 | 0.65 | $0.16 | 12-21 | exploration crypto edge +0.183 (cellule SIM prouvée, mise x2) |
| Will the price of Ethereum be above $1,400 on December 20? | NO | $1.30 | 0.70 | $0.02 | 12-20 | exploration crypto edge +0.120 (cellule SIM prouvée, mise x2) |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-19 05:01 UTC

Bot: bot2_multifamily | version stratégie: 2026-12-08-learn1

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
Dernier cycle (2026-12-19 05:01 UTC): marchés scorés 399/507, génériques 23/23, nouveaux paris principal 0 + exploration 0
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-17; aujourd'hui {'audit:REJECT': 2, 'postmortem:OK': 6}; hier {'postmortem:OK': 8, 'postmortem:EMPTY': 1}
Vetos d'exploration en attente de résolution: 9
Familles d'exploration (grappes, 45 j): explore_crypto: keep (n=42 grappes=25 ROI/grappe -12% IC95 unilat [-44%, +21%]); explore_equity: keep (n=15 grappes=15 ROI/grappe +47% IC95 unilat [-31%, +125%]); explore_weather: keep (n=64 grappes=64 ROI/grappe -21% IC95 unilat [-52%, +10%])
