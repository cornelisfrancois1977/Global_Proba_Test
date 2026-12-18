## Polymarket paper — 2026-12-18 21:01 UTC

Equity $966.39 (départ $1,000, -3.4%) | cash $936.99 | 25 paris ouverts | exposition $42.34
Paris clos: 126 | taux de réussite 44% | ROI sur mises -5.6%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | groq: n=0, trop tôt | openrouter: n=0, trop tôt | weather: +1.3% (n=500) | crypto: -4.6% (n=500) | equity: -42.7% (n=103) | final: -0.0% (n=500) | weather_raw: -75.8% (n=500) | weather_ml: +0.4% (n=500) | crypto_raw: +3.4% (n=274) | crypto_ml: -31.6% (n=274) | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 795 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.69, ZSQD -0.0/x0.95, EHAM +0.0/x0.66, EFHK +0.0/x0.68, KDAL +0.4/x0.80, RJTT +0.2/x0.76, EPWA +0.4/x0.80, WSSS +0.7/x0.74, WMKK +0.5/x0.78, NZWN +1.4/x0.91, VILK -0.3/x0.90, LTAC +0.4/x0.93, MPMG +0.4/x0.74, KORD +0.2/x0.78, LLBG +0.2/x0.91, RCSS +0.9/x0.95, KSFO -0.1/x0.76, KHOU +0.5/x0.79, ZGSZ -0.1/x0.89, ZSPD +0.4/x0.93, KAUS +0.2/x0.79, KMIA +0.4/x0.83, KDEN +0.2/x0.92, EGLC +0.3/x0.75, OEJN +0.6/x0.71, ZUUU +0.3/x0.93, ZUCK -0.1/x0.75, SAEZ +0.1/x0.93, ZGGG +0.2/x1.07, ZHHH +0.0/x0.94, RKPK +0.2/x1.07, VHHH +0.1/x0.84, KSEA +0.3/x0.73, LFPB +0.2/x1.02, OPKC +0.4/x0.84, SBGR +0.0/x0.82, RKSI +0.3/x0.74, ZBAA +0.6/x0.80, EDDM -0.4/x1.18, LTFM +0.2/x0.74, CYYZ +0.5/x0.72, KLGA +0.2/x0.77, UUWW +0.1/x0.76, FACT +0.0/x0.83, MMMX +0.0/x0.74, LIMC +0.7/x0.75, KATL +0.1/x0.79, LEMD +0.2/x1.22, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ombre (8787 marchés, 20 dates) | crypto: ombre (924 marchés, 20 dates) | equity: ombre (103 marchés, 6 dates)
**Crypto:** poids 30% | 20 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 6 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 113 clos | réussite 43% | P&L $-17.84 | ROI -7.9%
Exploration ouverte: 25 paris, $42.34 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=22, ROI +11.5% | 0.05-0.10: n=40, ROI +19.4% | >=0.10: n=64, ROI -24.6%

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
| weather_L0 | 0.02 | 198 | 42% | -12.4% | -1.2 |  |
| weather_L0 | 0.03 | 172 | 41% | -13.2% | -1.2 |  |
| weather_L0 | 0.05 | 132 | 39% | -17.6% | -1.4 |  |
| weather_L0 | 0.08 | 94 | 37% | -25.5% | -2.0 |  |
| weather_L0 | 0.12 | 72 | 29% | -32.9% | -2.1 |  |
| weather_L0 | 0.25 | 27 | 22% | -11.9% | -0.3 |  |
| weather_L1 | 0.02 | 2 | 50% | -42.9% | -0.8 |  |
| weather_L1 | 0.03 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 200 | 42% | -12.7% | -1.2 |  |
| weather | 0.03 | 173 | 41% | -13.7% | -1.3 |  |
| weather | 0.05 | 132 | 39% | -17.6% | -1.4 |  |
| weather | 0.08 | 94 | 37% | -25.5% | -2.0 |  |
| weather | 0.12 | 72 | 29% | -32.9% | -2.1 |  |
| weather | 0.25 | 27 | 22% | -11.9% | -0.3 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_crypto | PROBATION | -1 paris restants, mise <= $2 |
| explore_weather | PROBATION | -4 paris restants, mise <= $2 |

**Niches détectées** (labo contrefactuel, 63 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.16; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather|e.12-.25 | 32 | -52.2% | À ÉVITER |
| weather_L0|e.12-.25 | 32 | -52.2% | À ÉVITER |
| weather_L0|liq<2k | 32 | -49.9% | À ÉVITER |
| weather|liq<2k | 33 | -47.9% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 42 | +13.1% | -12.4% | -0.9 |
| explore_equity | 15 | +7.4% | +34.0% | +4.6 |
| explore_weather | 56 | +14.0% | -16.8% | -1.2 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the price of Ethereum be between $1,400 and $1,500 on December 20? | NO | $2.00 | 0.41 | $2.52 | 12-20 | exploration crypto edge +0.121 (cellule SIM prouvée, mise x2) |
| Will the price of Bitcoin be between $44,000 and $46,000 on December 19? | NO | $2.00 | 0.35 | $2.00 | 12-19 | exploration crypto edge +0.122 (cellule SIM prouvée, mise x2) |
| Will Manchester United FC win on 2026-12-20? | YES | $1.95 | 0.14 | $1.88 | 12-20 | exploration gemini edge +0.145 |
| Will FC Barcelona win on 2026-12-19? | NO | $1.95 | 0.14 | $1.88 | 12-19 | exploration gemini edge +0.215 |
| Will Manchester City FC win on 2026-12-19? | YES | $1.95 | 0.80 | $1.91 | 12-19 | exploration ml edge +0.060 |
| Will the highest temperature in Milan be 6°C on December 18? | NO | $1.95 | 0.72 | $0.01 | 12-18 | exploration weather edge +0.045 |
| Will the highest temperature in Warsaw be 5°C on December 18? | NO | $1.95 | 0.69 | $1.46 | 12-18 | exploration weather edge +0.040 |
| Will the highest temperature in Ankara be 5°C on December 18? | NO | $1.95 | 0.56 | $0.00 | 12-18 | exploration weather edge +0.060 |
| Will the highest temperature in Munich be 3°C on December 18? | NO | $1.95 | 0.76 | $2.50 | 12-18 | exploration weather edge +0.050 |
| Will Nicolás Maduro be the leader of Venezuela end of 2026? | YES | $1.94 | 0.85 | $1.93 | 01-01 | exploration ml edge +0.041 |
| Will the highest temperature in London be 12°C on December 18? | NO | $1.94 | 0.78 | $2.50 | 12-18 | exploration weather edge +0.086 |
| Will the highest temperature in Madrid be 11°C on December 18? | NO | $1.94 | 0.40 | $0.05 | 12-18 | exploration weather edge +0.081 |
| Will the highest temperature in Amsterdam be 10°C on December 18? | YES | $1.94 | 0.15 | $0.13 | 12-18 | exploration weather edge +0.071 |
| Will the highest temperature in Tel Aviv be 19°C on December 18? | NO | $1.94 | 0.93 | $2.08 | 12-18 | exploration weather edge +0.040 |
| Will the price of Ethereum be above $1,300 on December 19? | NO | $1.50 | 0.42 | $0.01 | 12-19 | exploration crypto edge +0.181 (cellule SIM prouvée, mise x2) |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-18 21:01 UTC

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
Dernier cycle (2026-12-18 21:01 UTC): marchés scorés 428/525, génériques 22/22, nouveaux paris principal 0 + exploration 1
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-17; aujourd'hui {'postmortem:OK': 6, 'postmortem:EMPTY': 1}; hier {'probs:OK': 25, 'audit:REJECT': 9, 'audit:APPROVE': 8, 'probs:CACHE': 273, 'probs:ERR': 3, 'postmortem:OK': 4}
Vetos d'exploration en attente de résolution: 7
Familles d'exploration (grappes, 45 j): explore_crypto: keep (n=42 grappes=25 ROI/grappe -12% IC95 unilat [-44%, +21%]); explore_equity: keep (n=15 grappes=15 ROI/grappe +47% IC95 unilat [-31%, +125%]); explore_weather: keep (n=56 grappes=56 ROI/grappe -17% IC95 unilat [-52%, +18%])
