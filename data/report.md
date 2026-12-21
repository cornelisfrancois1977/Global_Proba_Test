## Polymarket paper — 2026-12-21 22:03 UTC

Equity $957.50 (départ $1,000, -4.2%) | cash $935.40 | 14 paris ouverts | exposition $22.99
Paris clos: 165 | taux de réussite 42% | ROI sur mises -9.4%

**Poids appris:** stat 0%, ml 38%, gemini 10% (le prix garde 52%)
**Skill backtest vs prix (Brier):** {'platt': -0.0085, 'logit': 0.0225, 'hgb': -0.0382} sur 254 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=4, trop tôt | ml: n=4, trop tôt | gemini: n=2, trop tôt | groq: n=0, trop tôt | openrouter: n=0, trop tôt | weather: -52.0% (n=500) | crypto: -10.8% (n=500) | equity: -43.2% (n=143) | final: +0.1% (n=500) | weather_raw: -278.2% (n=500) | weather_ml: +0.7% (n=500) | crypto_raw: +2.5% (n=406) | crypto_ml: -48.4% (n=406) | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 905 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.69, ZSQD -0.0/x0.95, EHAM +0.1/x0.64, EFHK +0.0/x0.67, KDAL +0.4/x0.79, RJTT +0.3/x0.75, EPWA +0.5/x0.78, WSSS +0.6/x0.79, WMKK +0.5/x0.78, NZWN +1.4/x0.94, VILK -0.3/x0.90, LTAC +0.6/x0.91, MPMG +0.3/x0.76, KORD +0.2/x0.77, LLBG +0.3/x0.88, RCSS +0.9/x0.93, KSFO -0.2/x0.78, KHOU +0.5/x0.78, ZGSZ -0.2/x0.88, ZSPD +0.4/x0.90, KAUS +0.2/x0.78, KMIA +0.4/x0.84, KDEN +0.2/x0.90, EGLC +0.2/x0.72, OEJN +0.7/x0.69, ZUUU +0.4/x0.94, ZUCK -0.1/x0.73, SAEZ +0.3/x0.94, ZGGG -0.0/x1.20, ZHHH +0.1/x0.90, RKPK +0.2/x1.07, VHHH +0.3/x0.89, KSEA +0.3/x0.72, LFPB +0.2/x0.97, OPKC +0.4/x0.80, SBGR +0.1/x0.86, RKSI +0.2/x0.74, ZBAA +0.7/x0.83, EDDM -0.5/x1.21, LTFM +0.3/x0.72, CYYZ +0.5/x0.69, KLGA +0.2/x0.81, UUWW +0.1/x0.72, FACT -0.0/x0.84, MMMX -0.1/x0.79, LIMC +0.6/x0.77, KATL +0.2/x0.78, LEMD +0.3/x1.16, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (10060 marchés, 23 dates) | crypto: ombre (1056 marchés, 23 dates) | equity: ombre (143 marchés, 8 dates)
**Crypto:** poids 0% | 23 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 8 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 152 clos | réussite 41% | P&L $-38.79 | ROI -12.9%
Exploration ouverte: 14 paris, $22.99 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=33, ROI +3.5% | 0.05-0.10: n=52, ROI +6.1% | >=0.10: n=80, ROI -23.0%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| crypto | 0.02 | 144 | 41% | -19.3% | -1.8 |  |
| crypto | 0.03 | 126 | 37% | -20.0% | -1.6 |  |
| crypto | 0.05 | 106 | 29% | -23.9% | -1.7 |  |
| crypto | 0.08 | 85 | 27% | -20.9% | -1.2 |  |
| crypto | 0.12 | 54 | 37% | +17.2% | 0.7 | ⚡ SIGNAL (n=54/30, t=0.7/1.0) |
| crypto | 0.25 | 9 | 22% | -47.4% | -1.3 |  |
| equity | 0.02 | 40 | 38% | -17.7% | -0.8 |  |
| equity | 0.03 | 33 | 30% | -29.7% | -1.3 |  |
| equity | 0.05 | 25 | 20% | -58.1% | -3.1 |  |
| equity | 0.08 | 19 | 16% | -70.4% | -4.1 |  |
| equity | 0.12 | 10 | 20% | -70.4% | -3.5 |  |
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
| weather_L0 | 0.02 | 235 | 41% | -18.6% | -2.0 |  |
| weather_L0 | 0.03 | 203 | 39% | -20.0% | -2.1 |  |
| weather_L0 | 0.05 | 152 | 38% | -21.9% | -2.0 |  |
| weather_L0 | 0.08 | 109 | 37% | -28.0% | -2.5 |  |
| weather_L0 | 0.12 | 83 | 30% | -33.2% | -2.4 |  |
| weather_L0 | 0.25 | 30 | 23% | -10.8% | -0.3 |  |
| weather_L1 | 0.02 | 2 | 50% | -42.9% | -0.8 |  |
| weather_L1 | 0.03 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 237 | 41% | -18.8% | -2.1 |  |
| weather | 0.03 | 204 | 39% | -20.4% | -2.1 |  |
| weather | 0.05 | 152 | 38% | -21.9% | -2.0 |  |
| weather | 0.08 | 109 | 37% | -28.0% | -2.5 |  |
| weather | 0.12 | 83 | 30% | -33.2% | -2.4 |  |
| weather | 0.25 | 30 | 23% | -10.8% | -0.3 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_crypto | QUARANTINED | encore 2637 min — ROI -7.6% < +0% sur 30 clos |
| explore_weather | QUARANTINED | encore 1437 min — ROI -45.1% < +0% sur 25 clos |

**Niches détectées** (labo contrefactuel, 66 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.17; 2 moitiés chronologiques positives requises)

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
| explore_crypto | 52 | +12.9% | -5.5% | -0.4 |
| explore_equity | 21 | +7.7% | +12.1% | +1.6 |
| explore_weather | 76 | +13.0% | -23.5% | -1.8 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Nicolás Maduro be the leader of Venezuela end of 2026? | YES | $1.94 | 0.85 | $2.03 | 01-01 | exploration ml edge +0.041 |
| Will the price of Ethereum be between $1,600 and $1,700 on December 22? | NO | $1.91 | 0.78 | $2.39 | 12-22 | exploration crypto edge +0.064 |
| Will the price of Bitcoin be above $50,000 on December 24? | NO | $1.91 | 0.82 | $2.26 | 12-24 | exploration crypto edge +0.073 |
| Will the price of Bitcoin be between $48,000 and $50,000 on December 23? | NO | $1.91 | 0.80 | $2.26 | 12-23 | exploration crypto edge +0.040 |
| Will the price of Bitcoin be between $46,000 and $48,000 on December 22? | YES | $1.91 | 0.35 | $0.94 | 12-22 | exploration crypto edge +0.048 |
| Will the price of Bitcoin be above $42,000 on December 25? | YES | $1.91 | 0.82 | $1.94 | 12-25 | exploration crypto edge +0.048 |
| WTI Crude Oil (WTI) closes above $81 on December 21? | YES | $1.91 | 0.69 | $2.79 | 12-21 | exploration equity edge +0.058 |
| Will Bitcoin dip to $35,000 by December 31, 2026? | NO | $1.47 | 0.84 | $1.61 | 01-01 | exploration gemini edge +0.105 |
| Will Texas Longhorns win the 2027 CFP National Championship? | YES | $1.46 | 0.11 | $1.36 | 01-26 | exploration gemini edge +0.145 |
| David Lisnard French presidential odds leader on December 31? | NO | $1.46 | 0.77 | $1.83 | 12-31 | exploration gemini edge +0.183 |
| Will the price of Bitcoin be above $40,000 on December 22? | NO | $1.30 | 0.28 | $0.03 | 12-22 | exploration crypto edge +0.227 (cellule SIM prouvée, mise x2) |
| Will the price of Ethereum be above $1,200 on December 22? | NO | $1.30 | 0.20 | $0.01 | 12-22 | exploration crypto edge +0.188 (cellule SIM prouvée, mise x2) |
| Will the price of Bitcoin be above $48,000 on December 23? | NO | $1.30 | 0.78 | $1.56 | 12-23 | exploration crypto edge +0.149 (cellule SIM prouvée, mise x2) |
| Will the price of Ethereum be above $1,500 on December 23? | NO | $1.30 | 0.77 | $1.07 | 12-23 | exploration crypto edge +0.138 (cellule SIM prouvée, mise x2) |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-21 22:03 UTC

Bot: bot2_multifamily | version stratégie: 2026-12-08-learn1

Alertes automatiques: 
- Vetos d'exploration résolus: n=13, ROI hypothétique moyen -87% (négatif = le veto a évité des pertes).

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
Dernier cycle (2026-12-21 22:03 UTC): marchés scorés 354/466, génériques 18/18, nouveaux paris principal 0 + exploration 0
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-17; aujourd'hui {'audit:REJECT': 18, 'audit:APPROVE': 4, 'postmortem:OK': 13}; hier {'postmortem:OK': 12}
Vetos d'exploration en attente de résolution: 2
Familles d'exploration (grappes, 45 j): explore_crypto: keep (n=52 grappes=31 ROI/grappe -4% IC95 unilat [-34%, +27%]); explore_equity: keep (n=21 grappes=21 ROI/grappe +19% IC95 unilat [-42%, +81%]); explore_gemini: keep (n=2, grappes=2<10); explore_ml: keep (n=1, grappes=1<10); explore_weather: keep (n=76 grappes=76 ROI/grappe -23% IC95 unilat [-50%, +4%])
