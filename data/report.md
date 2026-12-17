## Polymarket paper — 2026-12-17 11:03 UTC

Equity $972.50 (départ $1,000, -2.8%) | cash $955.26 | 17 paris ouverts | exposition $26.77
Paris clos: 116 | taux de réussite 43% | ROI sur mises -5.1%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -4.7% (n=500) | crypto: -2.9% (n=500) | equity: -46.6% (n=99) | final: -0.0% (n=500) | weather_raw: -128.1% (n=500) | weather_ml: -1.4% (n=500) | crypto_raw: +3.3% (n=186) | crypto_ml: -30.1% (n=186) | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 734 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.70, ZSQD -0.0/x0.95, EHAM +0.0/x0.67, EFHK +0.0/x0.68, KDAL +0.3/x0.82, RJTT +0.2/x0.78, EPWA +0.4/x0.82, WSSS +0.7/x0.75, WMKK +0.4/x0.79, NZWN +1.5/x0.88, VILK -0.1/x0.75, LTAC +0.4/x0.94, MPMG +0.4/x0.76, KORD +0.2/x0.80, LLBG +0.1/x0.88, RCSS +0.8/x0.99, KSFO -0.2/x0.73, KHOU +0.5/x0.81, ZGSZ -0.1/x0.91, ZSPD +0.3/x0.92, KAUS +0.2/x0.81, KMIA +0.4/x0.85, KDEN +0.2/x0.92, EGLC +0.2/x0.77, OEJN +0.6/x0.72, ZUUU +0.4/x0.93, ZUCK -0.1/x0.78, SAEZ +0.2/x0.91, ZGGG +0.2/x1.07, ZHHH -0.1/x0.93, RKPK +0.1/x1.10, VHHH +0.1/x0.84, KSEA +0.3/x0.74, LFPB +0.2/x1.04, OPKC +0.3/x0.79, SBGR +0.0/x0.83, RKSI +0.3/x0.76, ZBAA +0.5/x0.81, EDDM -0.3/x1.19, LTFM +0.2/x0.75, CYYZ +0.5/x0.74, KLGA +0.1/x0.77, UUWW +0.1/x0.76, FACT -0.0/x0.84, MMMX +0.0/x0.75, LIMC +0.7/x0.76, KATL +0.1/x0.80, LEMD +0.2/x1.24, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (8116 marchés, 18 dates) | crypto: ACTIF (836 marchés, 18 dates) | equity: ombre (99 marchés, 5 dates)
**Crypto:** poids 0% | 18 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 5 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 103 clos | réussite 42% | P&L $-15.14 | ROI -7.3%
Exploration ouverte: 17 paris, $26.77 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=19, ROI +12.5% | 0.05-0.10: n=36, ROI +21.8% | >=0.10: n=61, ROI -24.2%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| crypto | 0.02 | 102 | 34% | -19.3% | -1.3 |  |
| crypto | 0.03 | 87 | 28% | -20.5% | -1.2 |  |
| crypto | 0.05 | 73 | 21% | -23.3% | -1.2 |  |
| crypto | 0.08 | 59 | 20% | -17.6% | -0.8 |  |
| crypto | 0.12 | 32 | 38% | +52.0% | 1.4 | ✔ VALIDÉ |
| equity | 0.02 | 25 | 52% | +20.4% | 0.7 |  |
| equity | 0.03 | 20 | 45% | +8.0% | 0.2 |  |
| equity | 0.05 | 13 | 31% | -31.5% | -1.0 |  |
| equity | 0.08 | 8 | 38% | -29.7% | -0.8 |  |
| equity | 0.12 | 7 | 29% | -57.7% | -2.0 |  |
| equity | 0.25 | 3 | 0% | -100.0% | n/a |  |
| final | 0.02 | 22 | 32% | -35.9% | -1.2 |  |
| final | 0.03 | 19 | 37% | -25.8% | -0.8 |  |
| final | 0.05 | 13 | 38% | -9.9% | -0.2 |  |
| final | 0.08 | 9 | 22% | -65.0% | -2.8 |  |
| final | 0.12 | 5 | 20% | -73.3% | -2.8 |  |
| final | 0.25 | 3 | 0% | -100.0% | n/a |  |
| weather_L0 | 0.02 | 183 | 40% | -16.9% | -1.6 |  |
| weather_L0 | 0.03 | 163 | 40% | -12.7% | -1.1 |  |
| weather_L0 | 0.05 | 128 | 38% | -17.2% | -1.4 |  |
| weather_L0 | 0.08 | 91 | 36% | -26.2% | -2.0 |  |
| weather_L0 | 0.12 | 70 | 29% | -32.9% | -2.1 |  |
| weather_L0 | 0.25 | 27 | 22% | -11.9% | -0.3 |  |
| weather_L1 | 0.02 | 2 | 50% | -42.9% | -0.8 |  |
| weather_L1 | 0.03 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 185 | 40% | -17.2% | -1.7 |  |
| weather | 0.03 | 164 | 40% | -13.2% | -1.2 |  |
| weather | 0.05 | 128 | 38% | -17.2% | -1.4 |  |
| weather | 0.08 | 91 | 36% | -26.2% | -2.0 |  |
| weather | 0.12 | 70 | 29% | -32.9% | -2.1 |  |
| weather | 0.25 | 27 | 22% | -11.9% | -0.3 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_crypto | PROBATION | 5 paris restants, mise <= $2 |
| explore_weather | PROBATION | -1 paris restants, mise <= $2 |

**Niches détectées** (labo contrefactuel, 60 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.14; 2 moitiés chronologiques positives requises)

| Cellule | n | Réussite | ROI | Borne basse | 1re moitié | 2e moitié | Statut |
|---|---|---|---|---|---|---|---|
| crypto|px>.70 | 16 | 100% | +19.2% | +10.4% | +21.2% | +17.2% | CANDIDATE |

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather|e.12-.25 | 30 | -53.5% | À ÉVITER |
| weather_L0|e.12-.25 | 30 | -53.5% | À ÉVITER |
| weather_L0|liq<2k | 29 | -52.3% | À ÉVITER |
| weather|liq<2k | 30 | -50.1% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 36 | +13.3% | -10.0% | -0.8 |
| explore_equity | 14 | +7.3% | +42.5% | +5.8 |
| explore_weather | 53 | +14.6% | -19.9% | -1.4 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

**Gouvernance des signaux** (PROMOTED / ACTIVE / CONTAINED / STOPPED):

| Poche | État | Mult | Raison |
|---|---|---|---|
| crypto | CONTAINED | x0.65 | skill incertain crypto -0.2% (n=100) |
| explore_crypto | STOPPED | x0.00 | ROI explore_crypto -15.4% < -15% (n=30) |
| explore_equity | STOPPED | x0.00 | skill equity -46.6% < -15% (n=99) |
| explore_weather | STOPPED | x0.00 | ROI explore_weather -40.3% < -15% (n=30) |
| weather | PROMOTED | x1.50 | skill weather +32.9% & ROI +14.3% |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the price of Ethereum be between $1,400 and $1,500 on December 17? | NO | $1.98 | 0.71 | $0.58 | 12-17 | exploration crypto edge +0.049 |
| Will the price of Bitcoin be above $42,000 on December 17? | NO | $1.98 | 0.12 | $0.11 | 12-17 | exploration crypto edge +0.231 |
| Will Manchester United FC win on 2026-12-20? | YES | $1.95 | 0.14 | $1.88 | 12-20 | exploration gemini edge +0.145 |
| Will FC Barcelona win on 2026-12-19? | NO | $1.95 | 0.14 | $1.73 | 12-19 | exploration gemini edge +0.215 |
| Will the price of Ethereum be between $1,500 and $1,600 on December 18? | NO | $1.94 | 0.79 | $2.26 | 12-18 | exploration crypto edge +0.086 |
| Will the price of Bitcoin be above $52,000 on December 18? | NO | $1.94 | 0.85 | $2.24 | 12-18 | exploration crypto edge +0.083 |
| Will the price of Ethereum be above $1,300 on December 19? | NO | $1.50 | 0.42 | $0.14 | 12-19 | exploration crypto edge +0.181 (cellule SIM prouvée, mise x2) |
| Will the price of Bitcoin be between $42,000 and $44,000 on December 17? | YES | $1.50 | 0.41 | $0.29 | 12-17 | exploration crypto edge +0.121 (cellule SIM prouvée, mise x2) |
| Will Bitcoin dip to $35,000 by December 31, 2026? | NO | $1.47 | 0.84 | $1.54 | 01-01 | exploration gemini edge +0.105 |
| Will Texas Longhorns win the 2027 CFP National Championship? | YES | $1.46 | 0.11 | $1.25 | 01-26 | exploration gemini edge +0.145 |
| Will the price of Bitcoin be above $40,000 on December 22? | NO | $1.30 | 0.28 | $0.38 | 12-22 | exploration crypto edge +0.227 (cellule SIM prouvée, mise x2) |
| Will the price of Ethereum be above $1,200 on December 22? | NO | $1.30 | 0.20 | $0.19 | 12-22 | exploration crypto edge +0.188 (cellule SIM prouvée, mise x2) |
| Will the price of Bitcoin be above $44,000 on December 21? | NO | $1.30 | 0.65 | $0.54 | 12-21 | exploration crypto edge +0.183 (cellule SIM prouvée, mise x2) |
| Will the price of Ethereum be above $1,400 on December 20? | NO | $1.30 | 0.70 | $0.57 | 12-20 | exploration crypto edge +0.120 (cellule SIM prouvée, mise x2) |
| Will the price of Bitcoin be above $46,000 on December 20? | NO | $1.30 | 0.77 | $0.92 | 12-20 | exploration crypto edge +0.124 (cellule SIM prouvée, mise x2) |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-17 11:03 UTC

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

Réglages actifs: GEMINI_MODE=blend, GEMINI_PROBS=True, GEMINI_AUDIT=True, GEMINI_HARM_SKILL=-0.3, EXPLORE_BANDIT=True, EXPLORE_ANTI_NICHE=True, EXPLORE_QUARANTINE=True, EXPLORE_BREAKER=True, EXPLORE_AUDIT=True, EXPLORE_AUDIT_SRCS={'equity'}, WEATHER_BLOCK_SKILL=-0.15, HIST_MAX=25, GENERIC_ENABLED=True, STRATEGY_VERSION=2026-12-08-learn1
Dernier cycle (2026-12-17 11:03 UTC): marchés scorés 398/665, génériques 17/17, nouveaux paris principal 0 + exploration 2
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-17; aujourd'hui {'probs:OK': 24, 'audit:REJECT': 9, 'audit:APPROVE': 6, 'probs:CACHE': 192}; hier {'postmortem:OK': 6, 'postmortem:EMPTY': 1, 'audit:APPROVE': 4, 'audit:REJECT': 4}
Vetos d'exploration en attente de résolution: 7
Familles d'exploration (grappes, 45 j): explore_crypto: keep (n=36 grappes=21 ROI/grappe -8% IC95 unilat [-45%, +29%]); explore_equity: keep (n=14 grappes=14 ROI/grappe +58% IC95 unilat [-24%, +139%]); explore_weather: keep (n=53 grappes=53 ROI/grappe -20% IC95 unilat [-57%, +17%])
