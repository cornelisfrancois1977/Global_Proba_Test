## Polymarket paper — 2026-12-13 00:50 UTC

Equity $969.31 (départ $1,000, -3.1%) | cash $944.15 | 24 paris ouverts | exposition $47.54
Paris clos: 89 | taux de réussite 45% | ROI sur mises -2.8%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -10.2% (n=500) | crypto: -16.0% (n=500) | equity: -96.7% (n=54) | final: -0.0% (n=500) | weather_raw: -65.6% (n=500) | weather_ml: -1.0% (n=500) | crypto_raw: +0.9% (n=10) | crypto_ml: -22.0% (n=10) | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 533 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.1/x0.76, ZSQD -0.0/x0.95, EHAM -0.0/x0.70, EFHK +0.1/x0.72, KDAL +0.4/x0.86, RJTT +0.2/x0.85, EPWA +0.3/x0.76, WSSS +0.6/x0.80, WMKK +0.3/x0.84, NZWN +1.3/x0.93, VILK -0.1/x0.78, LTAC +0.4/x0.95, MPMG +0.5/x0.80, KORD +0.2/x0.85, LLBG +0.2/x0.82, RCSS +0.8/x0.89, KSFO -0.0/x0.75, KHOU +0.4/x0.87, ZGSZ -0.2/x0.96, ZSPD +0.5/x0.92, KAUS +0.2/x0.85, KMIA +0.5/x0.88, KDEN +0.1/x0.96, EGLC +0.1/x0.79, OEJN +0.5/x0.76, ZUUU +0.4/x1.00, ZUCK -0.1/x0.84, SAEZ +0.1/x0.96, ZGGG +0.2/x1.07, ZHHH -0.1/x1.01, RKPK +0.1/x1.20, VHHH +0.1/x0.83, KSEA +0.3/x0.80, LFPB +0.0/x1.08, OPKC +0.2/x0.83, SBGR -0.1/x0.83, RKSI +0.3/x0.78, ZBAA +0.4/x0.87, EDDM -0.6/x1.14, LTFM +0.2/x0.81, CYYZ +0.5/x0.76, KLGA +0.2/x0.78, UUWW +0.1/x0.81, FACT +0.0/x0.86, MMMX -0.1/x0.76, LIMC +0.7/x0.82, KATL +0.2/x0.82, LEMD -0.0/x1.25, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (5926 marchés, 14 dates) | crypto: ACTIF (660 marchés, 14 dates) | equity: ombre (54 marchés, 2 dates)
**Crypto:** poids 0% | 14 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 2 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 76 clos | réussite 43% | P&L $-5.48 | ROI -3.5%
Exploration ouverte: 24 paris, $47.54 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=14, ROI +11.8% | 0.05-0.10: n=29, ROI +26.3% | >=0.10: n=46, ROI -22.4%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| crypto | 0.02 | 30 | 73% | +16.7% | 0.8 |  |
| crypto | 0.03 | 18 | 61% | +21.5% | 0.7 |  |
| crypto | 0.05 | 8 | 38% | +27.5% | 0.4 |  |
| crypto | 0.08 | 7 | 29% | +27.2% | 0.3 | ⚡ SIGNAL (n=7/30, t=0.3/1.0) |
| crypto | 0.12 | 7 | 29% | +27.2% | 0.3 | ⚡ SIGNAL (n=7/30, t=0.3/1.0) |
| equity | 0.02 | 15 | 47% | +19.6% | 0.4 |  |
| equity | 0.03 | 12 | 33% | -10.5% | -0.2 |  |
| equity | 0.05 | 9 | 22% | -57.5% | -1.9 |  |
| equity | 0.08 | 7 | 29% | -45.4% | -1.2 |  |
| equity | 0.12 | 6 | 17% | -80.7% | -4.2 |  |
| equity | 0.25 | 3 | 0% | -100.0% | n/a |  |
| final | 0.02 | 22 | 32% | -35.9% | -1.2 |  |
| final | 0.03 | 19 | 37% | -25.8% | -0.8 |  |
| final | 0.05 | 13 | 38% | -9.9% | -0.2 |  |
| final | 0.08 | 9 | 22% | -65.0% | -2.8 |  |
| final | 0.12 | 5 | 20% | -73.3% | -2.8 |  |
| final | 0.25 | 3 | 0% | -100.0% | n/a |  |
| weather_L0 | 0.02 | 134 | 41% | -17.9% | -1.5 |  |
| weather_L0 | 0.03 | 120 | 40% | -16.4% | -1.3 |  |
| weather_L0 | 0.05 | 99 | 38% | -16.1% | -1.1 |  |
| weather_L0 | 0.08 | 74 | 36% | -24.3% | -1.6 |  |
| weather_L0 | 0.12 | 59 | 29% | -30.1% | -1.7 |  |
| weather_L0 | 0.25 | 24 | 21% | -13.4% | -0.3 |  |
| weather_L1 | 0.02 | 2 | 50% | -42.9% | -0.8 |  |
| weather_L1 | 0.03 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 136 | 41% | -18.3% | -1.6 |  |
| weather | 0.03 | 121 | 40% | -17.1% | -1.3 |  |
| weather | 0.05 | 99 | 38% | -16.1% | -1.1 |  |
| weather | 0.08 | 74 | 36% | -24.3% | -1.6 |  |
| weather | 0.12 | 59 | 29% | -30.1% | -1.7 |  |
| weather | 0.25 | 24 | 21% | -13.4% | -0.3 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_weather | QUARANTINED | encore 1449 min — ROI -24.9% < -20% sur 12 clos |

**Niches détectées** (labo contrefactuel, 45 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.06; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather_L0|spr<.06 | 25 | -71.6% | À ÉVITER |
| weather|spr<.06 | 26 | -68.3% | À ÉVITER |
| weather_L0|liq<2k | 22 | -54.6% | À ÉVITER |
| weather|e.12-.25 | 24 | -53.2% | À ÉVITER |
| weather_L0|e.12-.25 | 24 | -53.2% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 22 | +12.1% | -4.3% | -0.4 |
| explore_equity | 7 | +9.2% | +54.0% | +5.9 |
| explore_weather | 47 | +14.2% | -13.6% | -1.0 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the price of Bitcoin be between $44,000 and $46,000 on December 13? | YES | $2.00 | 0.18 | $0.27 | 12-13 | exploration crypto edge +0.240 |
| Will the price of Bitcoin be above $54,000 on December 13? | YES | $2.00 | 0.12 | $0.02 | 12-13 | exploration crypto edge +0.142 |
| Will the price of Ethereum be between $1,300 and $1,400 on December 14? | YES | $2.00 | 0.26 | $0.86 | 12-14 | exploration crypto edge +0.250 |
| Will the price of Bitcoin be between $42,000 and $44,000 on December 14? | YES | $2.00 | 0.14 | $0.25 | 12-14 | exploration crypto edge +0.204 |
| Will the price of Bitcoin be above $50,000 on December 15? | NO | $2.00 | 0.44 | $3.69 | 12-15 | exploration crypto edge +0.161 |
| Will the price of Ethereum be above $1,500 on December 15? | NO | $2.00 | 0.52 | $2.64 | 12-15 | exploration crypto edge +0.093 |
| Will the price of Ethereum be between $1,600 and $1,700 on December 13? | YES | $2.00 | 0.15 | $0.04 | 12-13 | exploration crypto edge +0.049 |
| Will the price of Ethereum be above $1,300 on December 16? | NO | $2.00 | 0.16 | $0.52 | 12-16 | exploration crypto edge +0.115 |
| Will the price of Bitcoin be above $44,000 on December 16? | NO | $2.00 | 0.24 | $0.82 | 12-16 | exploration crypto edge +0.217 |
| Will the price of Bitcoin be above $48,000 on December 14? | NO | $2.00 | 0.59 | $1.88 | 12-14 | exploration crypto edge +0.145 |
| Will the price of Ethereum be above $1,700 on December 14? | YES | $1.99 | 0.11 | $0.02 | 12-14 | exploration crypto edge +0.192 |
| Will the price of Ethereum be between $1,200 and $1,300 on December 15? | YES | $1.99 | 0.14 | $0.16 | 12-15 | exploration crypto edge +0.045 |
| Will the price of Ethereum be between $1,400 and $1,500 on December 17? | NO | $1.98 | 0.71 | $1.77 | 12-17 | exploration crypto edge +0.049 |
| Will the price of Ethereum be above $1,400 on December 13? | NO | $1.98 | 0.19 | $0.03 | 12-13 | exploration crypto edge +0.194 |
| Will the price of Bitcoin be above $42,000 on December 17? | NO | $1.98 | 0.12 | $0.95 | 12-17 | exploration crypto edge +0.231 |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-13 00:50 UTC

Bot: bot2_multifamily | version stratégie: 2026-12-08-learn1

Alertes automatiques: 
- Scan générique vide (0 marché lu): GENERIC désactivé dans le workflow (GENERIC=0) ou API Gamma muette. Aucun marché générique -> ni stat, ni ML, ni Gemini-probabilités.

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

Réglages actifs: GEMINI_MODE=blend, GEMINI_PROBS=True, GEMINI_AUDIT=True, GEMINI_HARM_SKILL=-0.3, EXPLORE_BANDIT=True, EXPLORE_ANTI_NICHE=True, EXPLORE_QUARANTINE=True, EXPLORE_BREAKER=True, EXPLORE_AUDIT=True, EXPLORE_AUDIT_SRCS={'equity'}, WEATHER_BLOCK_SKILL=-0.5, HIST_MAX=40, GENERIC_ENABLED=False, STRATEGY_VERSION=2026-12-08-learn1
Dernier cycle (2026-12-13 00:50 UTC): marchés scorés 431/508, génériques 0/0, nouveaux paris principal 0 + exploration 0
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-08; aujourd'hui {'postmortem:OK': 1}; hier {'audit:REJECT': 3, 'audit:APPROVE': 2, 'postmortem:OK': 6}
Vetos d'exploration en attente de résolution: 0
Familles d'exploration (grappes, 45 j): explore_crypto: keep (n=22 grappes=13 ROI/grappe -10% IC95 unilat [-45%, +25%]); explore_equity: keep (n=7, grappes=7<10); explore_weather: keep (n=47 grappes=47 ROI/grappe -13% IC95 unilat [-54%, +27%])
