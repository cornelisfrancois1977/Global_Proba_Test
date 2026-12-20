## Polymarket paper — 2026-12-20 23:02 UTC

Equity $957.84 (départ $1,000, -4.2%) | cash $926.46 | 19 paris ouverts | exposition $31.98
Paris clos: 152 | taux de réussite 42% | ROI sur mises -9.9%

**Poids appris:** stat 0%, ml 38%, gemini 10% (le prix garde 52%)
**Skill backtest vs prix (Brier):** {'platt': -0.0085, 'logit': 0.0225, 'hgb': -0.0382} sur 254 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=4, trop tôt | ml: n=4, trop tôt | gemini: n=2, trop tôt | groq: n=0, trop tôt | openrouter: n=0, trop tôt | weather: -30.0% (n=500) | crypto: -9.0% (n=500) | equity: -42.1% (n=109) | final: +0.3% (n=500) | weather_raw: -129.3% (n=500) | weather_ml: -1.2% (n=500) | crypto_raw: +2.8% (n=362) | crypto_ml: -45.7% (n=362) | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 871 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.69, ZSQD -0.0/x0.95, EHAM +0.0/x0.63, EFHK +0.0/x0.67, KDAL +0.4/x0.79, RJTT +0.2/x0.76, EPWA +0.5/x0.79, WSSS +0.6/x0.79, WMKK +0.5/x0.78, NZWN +1.5/x0.94, VILK -0.3/x0.91, LTAC +0.5/x0.93, MPMG +0.4/x0.73, KORD +0.2/x0.77, LLBG +0.3/x0.88, RCSS +0.9/x0.95, KSFO -0.2/x0.78, KHOU +0.5/x0.78, ZGSZ -0.2/x0.90, ZSPD +0.4/x0.91, KAUS +0.2/x0.78, KMIA +0.4/x0.84, KDEN +0.2/x0.90, EGLC +0.2/x0.73, OEJN +0.7/x0.69, ZUUU +0.4/x0.96, ZUCK -0.1/x0.72, SAEZ +0.2/x0.93, ZGGG +0.2/x1.07, ZHHH +0.1/x0.91, RKPK +0.2/x1.07, VHHH +0.1/x0.84, KSEA +0.3/x0.72, LFPB +0.2/x0.98, OPKC +0.4/x0.82, SBGR +0.1/x0.87, RKSI +0.2/x0.74, ZBAA +0.7/x0.79, EDDM -0.6/x1.23, LTFM +0.3/x0.73, CYYZ +0.5/x0.70, KLGA +0.2/x0.81, UUWW +0.1/x0.73, FACT -0.0/x0.84, MMMX -0.1/x0.77, LIMC +0.6/x0.78, KATL +0.2/x0.78, LEMD +0.3/x1.18, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (9664 marchés, 22 dates) | crypto: ombre (1012 marchés, 22 dates) | equity: ombre (109 marchés, 7 dates)
**Crypto:** poids 30% | 22 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 7 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 139 clos | réussite 41% | P&L $-38.74 | ROI -14.0%
Exploration ouverte: 19 paris, $31.98 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=28, ROI +2.9% | 0.05-0.10: n=49, ROI +7.0% | >=0.10: n=75, ROI -23.9%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| crypto | 0.02 | 144 | 41% | -19.3% | -1.8 |  |
| crypto | 0.03 | 126 | 37% | -20.0% | -1.6 |  |
| crypto | 0.05 | 106 | 29% | -23.9% | -1.7 |  |
| crypto | 0.08 | 85 | 27% | -20.9% | -1.2 |  |
| crypto | 0.12 | 54 | 37% | +17.2% | 0.7 | ⚡ SIGNAL (n=54/30, t=0.7/1.0) |
| crypto | 0.25 | 9 | 22% | -47.4% | -1.3 |  |
| equity | 0.02 | 26 | 54% | +21.9% | 0.7 |  |
| equity | 0.03 | 21 | 48% | +10.4% | 0.3 |  |
| equity | 0.05 | 14 | 36% | -25.2% | -0.8 |  |
| equity | 0.08 | 8 | 38% | -29.7% | -0.8 |  |
| equity | 0.12 | 7 | 29% | -57.7% | -2.0 |  |
| equity | 0.25 | 3 | 0% | -100.0% | n/a |  |
| final | 0.02 | 24 | 38% | -30.2% | -1.1 |  |
| final | 0.03 | 19 | 37% | -25.8% | -0.8 |  |
| final | 0.05 | 13 | 38% | -9.9% | -0.2 |  |
| final | 0.08 | 9 | 22% | -65.0% | -2.8 |  |
| final | 0.12 | 5 | 20% | -73.3% | -2.8 |  |
| final | 0.25 | 3 | 0% | -100.0% | n/a |  |
| gemini | 0.02 | 2 | 0% | -100.0% | n/a |  |
| gemini | 0.03 | 2 | 0% | -100.0% | n/a |  |
| gemini | 0.05 | 2 | 0% | -100.0% | n/a |  |
| gemini | 0.08 | 2 | 0% | -100.0% | n/a |  |
| gemini | 0.12 | 2 | 0% | -100.0% | n/a |  |
| ml | 0.02 | 3 | 100% | +25.6% | 3.6 |  |
| ml | 0.03 | 3 | 100% | +25.6% | 3.6 |  |
| ml | 0.05 | 2 | 100% | +31.9% | 5.2 |  |
| stat | 0.02 | 4 | 100% | +22.4% | 3.7 |  |
| stat | 0.03 | 3 | 100% | +25.6% | 3.6 |  |
| weather_L0 | 0.02 | 230 | 40% | -18.5% | -2.0 |  |
| weather_L0 | 0.03 | 198 | 39% | -19.9% | -2.0 |  |
| weather_L0 | 0.05 | 150 | 37% | -22.7% | -2.0 |  |
| weather_L0 | 0.08 | 108 | 36% | -28.6% | -2.5 |  |
| weather_L0 | 0.12 | 83 | 30% | -33.2% | -2.4 |  |
| weather_L0 | 0.25 | 30 | 23% | -10.8% | -0.3 |  |
| weather_L1 | 0.02 | 2 | 50% | -42.9% | -0.8 |  |
| weather_L1 | 0.03 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 232 | 41% | -18.7% | -2.0 |  |
| weather | 0.03 | 199 | 39% | -20.3% | -2.1 |  |
| weather | 0.05 | 150 | 37% | -22.7% | -2.0 |  |
| weather | 0.08 | 108 | 36% | -28.6% | -2.5 |  |
| weather | 0.12 | 83 | 30% | -33.2% | -2.4 |  |
| weather | 0.25 | 30 | 23% | -10.8% | -0.3 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_crypto | PROBATION | -7 paris restants, mise <= $2 |
| explore_weather | QUARANTINED | encore 2818 min — ROI -45.1% < +0% sur 25 clos |

**Niches détectées** (labo contrefactuel, 65 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.17; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather_L0|liq<2k | 36 | -55.4% | À ÉVITER |
| weather|liq<2k | 37 | -53.6% | À ÉVITER |
| weather|e.12-.25 | 38 | -48.9% | À ÉVITER |
| weather_L0|e.12-.25 | 38 | -48.9% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 48 | +13.1% | -10.5% | -0.8 |
| explore_equity | 15 | +7.4% | +34.0% | +4.6 |
| explore_weather | 73 | +13.3% | -25.4% | -1.9 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Nicolás Maduro be the leader of Venezuela end of 2026? | YES | $1.94 | 0.85 | $1.97 | 01-01 | exploration ml edge +0.041 |
| Will the price of Ethereum be between $1,500 and $1,600 on December 21? | YES | $1.92 | 0.56 | $1.76 | 12-21 | exploration crypto edge +0.041 |
| Will the price of Ethereum be above $1,600 on December 21? | NO | $1.92 | 0.78 | $2.14 | 12-21 | exploration crypto edge +0.049 |
| Will the highest temperature in Warsaw be 11°C on December 20? | NO | $1.92 | 0.86 | $2.22 | 12-20 | exploration weather edge +0.046 |
| Will the highest temperature in Munich be 6°C on December 20? | NO | $1.92 | 0.72 | $2.65 | 12-20 | exploration weather edge +0.065 |
| Will the highest temperature in Milan be 7°C on December 20? | NO | $1.92 | 0.83 | $2.31 | 12-20 | exploration weather edge +0.064 |
| Will the price of Bitcoin be between $44,000 and $46,000 on December 21? | YES | $1.91 | 0.21 | $3.38 | 12-21 | exploration crypto edge +0.113 |
| Will the price of Ethereum be between $1,600 and $1,700 on December 22? | NO | $1.91 | 0.78 | $2.10 | 12-22 | exploration crypto edge +0.064 |
| Will the price of Bitcoin be above $50,000 on December 24? | NO | $1.91 | 0.82 | $2.06 | 12-24 | exploration crypto edge +0.073 |
| Will the price of Bitcoin be between $48,000 and $50,000 on December 23? | NO | $1.91 | 0.80 | $2.02 | 12-23 | exploration crypto edge +0.040 |
| Will the price of Bitcoin be between $46,000 and $48,000 on December 22? | YES | $1.91 | 0.35 | $1.66 | 12-22 | exploration crypto edge +0.048 |
| Will Bitcoin dip to $35,000 by December 31, 2026? | NO | $1.47 | 0.84 | $1.62 | 01-01 | exploration gemini edge +0.105 |
| Will Texas Longhorns win the 2027 CFP National Championship? | YES | $1.46 | 0.11 | $1.38 | 01-26 | exploration gemini edge +0.145 |
| David Lisnard French presidential odds leader on December 31? | NO | $1.46 | 0.77 | $1.81 | 12-31 | exploration gemini edge +0.183 |
| Will the price of Bitcoin be above $40,000 on December 22? | NO | $1.30 | 0.28 | $0.07 | 12-22 | exploration crypto edge +0.227 (cellule SIM prouvée, mise x2) |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-20 23:02 UTC

Bot: bot2_multifamily | version stratégie: 2026-12-08-learn1

Alertes automatiques: 
- Vetos d'exploration résolus: n=5, ROI hypothétique moyen -100% (négatif = le veto a évité des pertes).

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
Dernier cycle (2026-12-20 23:02 UTC): marchés scorés 301/456, génériques 21/21, nouveaux paris principal 0 + exploration 0
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-17; aujourd'hui {'postmortem:OK': 12}; hier {'audit:REJECT': 3, 'postmortem:OK': 12}
Vetos d'exploration en attente de résolution: 6
Familles d'exploration (grappes, 45 j): explore_crypto: keep (n=48 grappes=29 ROI/grappe -9% IC95 unilat [-40%, +22%]); explore_equity: keep (n=15 grappes=15 ROI/grappe +47% IC95 unilat [-31%, +125%]); explore_gemini: keep (n=2, grappes=2<10); explore_ml: keep (n=1, grappes=1<10); explore_weather: keep (n=73 grappes=73 ROI/grappe -25% IC95 unilat [-54%, +3%])
