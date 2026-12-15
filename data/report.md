## Polymarket paper — 2026-12-15 16:08 UTC

Equity $978.12 (départ $1,000, -2.2%) | cash $953.39 | 15 paris ouverts | exposition $29.61
Paris clos: 104 | taux de réussite 43% | ROI sur mises -5.2%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: +6.1% (n=500) | crypto: -7.6% (n=500) | equity: -50.9% (n=89) | final: -0.0% (n=500) | weather_raw: -51.6% (n=500) | weather_ml: +0.7% (n=500) | crypto_raw: +2.8% (n=98) | crypto_ml: -47.1% (n=98) | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 646 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.73, ZSQD -0.0/x0.95, EHAM +0.0/x0.69, EFHK +0.0/x0.71, KDAL +0.3/x0.85, RJTT +0.2/x0.80, EPWA +0.3/x0.73, WSSS +0.6/x0.76, WMKK +0.3/x0.84, NZWN +1.5/x0.90, VILK -0.1/x0.78, LTAC +0.4/x0.92, MPMG +0.4/x0.79, KORD +0.1/x0.82, LLBG +0.2/x0.80, RCSS +0.9/x1.00, KSFO -0.1/x0.73, KHOU +0.5/x0.83, ZGSZ -0.2/x0.94, ZSPD +0.4/x0.92, KAUS +0.2/x0.82, KMIA +0.5/x0.82, KDEN +0.2/x0.92, EGLC +0.2/x0.77, OEJN +0.6/x0.75, ZUUU +0.4/x0.96, ZUCK -0.1/x0.81, SAEZ +0.1/x0.90, ZGGG +0.2/x1.07, ZHHH -0.1/x0.97, RKPK +0.1/x1.12, VHHH +0.1/x0.80, KSEA +0.3/x0.77, LFPB +0.1/x1.06, OPKC +0.3/x0.83, SBGR +0.1/x0.85, RKSI +0.3/x0.77, ZBAA +0.5/x0.83, EDDM -0.5/x1.13, LTFM +0.2/x0.78, CYYZ +0.5/x0.77, KLGA +0.2/x0.72, UUWW +0.1/x0.78, FACT +0.1/x0.84, MMMX +0.0/x0.75, LIMC +0.6/x0.80, KATL +0.1/x0.78, LEMD +0.1/x1.24, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (7149 marchés, 17 dates) | crypto: ombre (748 marchés, 16 dates) | equity: ombre (89 marchés, 3 dates)
**Crypto:** poids 30% | 16 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 3 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 91 clos | réussite 42% | P&L $-14.16 | ROI -7.7%
Exploration ouverte: 15 paris, $29.61 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=18, ROI +16.6% | 0.05-0.10: n=33, ROI +22.4% | >=0.10: n=53, ROI -26.6%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| crypto | 0.02 | 70 | 37% | -25.5% | -1.7 |  |
| crypto | 0.03 | 57 | 26% | -31.5% | -1.7 |  |
| crypto | 0.05 | 44 | 16% | -37.8% | -1.6 |  |
| crypto | 0.08 | 34 | 18% | -23.4% | -0.8 |  |
| crypto | 0.12 | 18 | 33% | +44.8% | 0.9 | ⚡ SIGNAL (n=18/30, t=0.9/1.0) |
| equity | 0.02 | 24 | 50% | +18.0% | 0.6 |  |
| equity | 0.03 | 19 | 42% | +4.3% | 0.1 |  |
| equity | 0.05 | 12 | 25% | -40.8% | -1.2 |  |
| equity | 0.08 | 7 | 29% | -45.4% | -1.2 |  |
| equity | 0.12 | 6 | 17% | -80.7% | -4.2 |  |
| equity | 0.25 | 3 | 0% | -100.0% | n/a |  |
| final | 0.02 | 22 | 32% | -35.9% | -1.2 |  |
| final | 0.03 | 19 | 37% | -25.8% | -0.8 |  |
| final | 0.05 | 13 | 38% | -9.9% | -0.2 |  |
| final | 0.08 | 9 | 22% | -65.0% | -2.8 |  |
| final | 0.12 | 5 | 20% | -73.3% | -2.8 |  |
| final | 0.25 | 3 | 0% | -100.0% | n/a |  |
| weather_L0 | 0.02 | 162 | 40% | -17.2% | -1.5 |  |
| weather_L0 | 0.03 | 143 | 40% | -12.9% | -1.0 |  |
| weather_L0 | 0.05 | 117 | 38% | -16.0% | -1.2 |  |
| weather_L0 | 0.08 | 82 | 38% | -23.5% | -1.7 |  |
| weather_L0 | 0.12 | 63 | 30% | -30.2% | -1.8 |  |
| weather_L0 | 0.25 | 26 | 19% | -20.0% | -0.5 |  |
| weather_L1 | 0.02 | 2 | 50% | -42.9% | -0.8 |  |
| weather_L1 | 0.03 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 164 | 40% | -17.5% | -1.6 |  |
| weather | 0.03 | 144 | 40% | -13.5% | -1.1 |  |
| weather | 0.05 | 117 | 38% | -16.0% | -1.2 |  |
| weather | 0.08 | 82 | 38% | -23.5% | -1.7 |  |
| weather | 0.12 | 63 | 30% | -30.2% | -1.8 |  |
| weather | 0.25 | 26 | 19% | -20.0% | -0.5 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_crypto | QUARANTINED | encore 1552 min — ROI -22.1% < -20% sur 27 clos |
| explore_weather | PROBATION | 5 paris restants, mise <= $2 |

**Niches détectées** (labo contrefactuel, 50 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.09; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather_L0|spr<.06 | 35 | -68.8% | À ÉVITER |
| weather|spr<.06 | 36 | -66.5% | À ÉVITER |
| weather_L0|liq<2k | 28 | -54.5% | À ÉVITER |
| weather|liq<2k | 29 | -52.2% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 30 | +13.6% | -24.2% | -1.8 |
| explore_equity | 14 | +7.3% | +42.5% | +5.8 |
| explore_weather | 47 | +14.2% | -13.6% | -1.0 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the price of Bitcoin be above $50,000 on December 15? | NO | $2.00 | 0.44 | $4.49 | 12-15 | exploration crypto edge +0.161 |
| Will the price of Ethereum be above $1,500 on December 15? | NO | $2.00 | 0.52 | $3.87 | 12-15 | exploration crypto edge +0.093 |
| Will the price of Ethereum be above $1,300 on December 16? | NO | $2.00 | 0.16 | $0.92 | 12-16 | exploration crypto edge +0.115 |
| Will the price of Bitcoin be above $44,000 on December 16? | NO | $2.00 | 0.24 | $2.29 | 12-16 | exploration crypto edge +0.217 |
| Will the price of Ethereum be between $1,200 and $1,300 on December 15? | YES | $1.99 | 0.14 | $0.06 | 12-15 | exploration crypto edge +0.045 |
| Will the price of Ethereum be between $1,400 and $1,500 on December 17? | NO | $1.98 | 0.71 | $1.69 | 12-17 | exploration crypto edge +0.049 |
| Will the price of Bitcoin be above $42,000 on December 17? | NO | $1.98 | 0.12 | $2.22 | 12-17 | exploration crypto edge +0.231 |
| Will the highest temperature in Paris be 12°C on December 15? | YES | $1.98 | 0.33 | $0.06 | 12-15 | exploration weather edge +0.094 |
| Will the highest temperature in Munich be 10°C on December 15? | NO | $1.97 | 0.22 | $0.02 | 12-15 | exploration weather edge +0.249 |
| Will the highest temperature in Madrid be 14°C on December 15? | NO | $1.97 | 0.81 | $0.01 | 12-15 | exploration weather edge +0.104 |
| Will the highest temperature in Ankara be 3°C on December 15? | NO | $1.96 | 0.14 | $0.01 | 12-15 | exploration weather edge +0.180 |
| Will the highest temperature in Warsaw be 3°C on December 15? | NO | $1.96 | 0.56 | $1.96 | 12-15 | exploration weather edge +0.253 |
| Will the price of Bitcoin be between $48,000 and $50,000 on December 15? | NO | $1.94 | 0.72 | $2.67 | 12-15 | exploration crypto edge +0.088 |
| Will the price of Ethereum be between $1,500 and $1,600 on December 18? | NO | $1.94 | 0.79 | $2.27 | 12-18 | exploration crypto edge +0.086 |
| Will the price of Bitcoin be above $52,000 on December 18? | NO | $1.94 | 0.85 | $2.20 | 12-18 | exploration crypto edge +0.083 |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-15 16:08 UTC

Bot: bot2_multifamily | version stratégie: 2026-12-08-learn1

Alertes automatiques: 
- Scoring générique vide (0/13): aucun marché générique scoré, donc ni stat, ni ML, ni Gemini-probabilités. Vérifier les historiques de prix (HIST_MAX, SCORE_TIMEOUT).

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
Dernier cycle (2026-12-15 16:08 UTC): marchés scorés 430/636, génériques 0/13, nouveaux paris principal 0 + exploration 1
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-08; aujourd'hui rien; hier {'postmortem:OK': 5}
Vetos d'exploration en attente de résolution: 0
Familles d'exploration (grappes, 45 j): explore_crypto: keep (n=30 grappes=17 ROI/grappe -26% IC95 unilat [-56%, +4%]); explore_equity: keep (n=14 grappes=14 ROI/grappe +58% IC95 unilat [-24%, +139%]); explore_weather: keep (n=47 grappes=47 ROI/grappe -13% IC95 unilat [-54%, +27%])
