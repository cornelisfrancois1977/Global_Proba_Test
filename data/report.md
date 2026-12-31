## Polymarket paper — 2026-12-31 17:04 UTC

Equity $943.34 (départ $1,000, -5.7%) | cash $926.53 | 16 paris ouverts | exposition $29.18
Paris clos: 175 | taux de réussite 43% | ROI sur mises -9.6%

**Poids appris:** stat 0%, ml 34%, gemini 0% (le prix garde 66%)
**Skill backtest vs prix (Brier):** {'platt': -0.0072, 'logit': 0.0201, 'hgb': -0.0307} sur 259 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: +3.7% (n=9) | ml: +7.6% (n=9) | gemini: -26.6% (n=6) | groq: n=0, trop tôt | openrouter: n=0, trop tôt | weather: -28.2% (n=500) | crypto: -16.8% (n=500) | equity: -37.8% (n=165) | final: -0.8% (n=500) | weather_raw: -58.2% (n=500) | weather_ml: -0.2% (n=500) | crypto_raw: -3.9% (n=500) | crypto_ml: -82.6% (n=500) | equity_raw: +7.1% (n=11) | equity_ml: +5.4% (n=11)
**Météo:** poids 0% | 949 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.69, ZSQD -0.0/x0.95, EHAM +0.1/x0.63, EFHK +0.0/x0.66, KDAL +0.4/x0.79, RJTT +0.2/x0.75, EPWA +0.6/x0.77, WSSS +0.7/x0.80, WMKK +0.5/x0.78, NZWN +1.5/x0.94, VILK -0.3/x0.88, LTAC +0.5/x0.96, MPMG +0.3/x0.76, KORD +0.2/x0.77, LLBG +0.3/x0.87, RCSS +0.9/x0.92, KSFO -0.2/x0.78, KHOU +0.5/x0.78, ZGSZ -0.2/x0.90, ZSPD +0.4/x0.93, KAUS +0.2/x0.78, KMIA +0.4/x0.84, KDEN +0.2/x0.90, EGLC +0.3/x0.71, OEJN +0.7/x0.69, ZUUU +0.3/x0.97, ZUCK -0.1/x0.72, SAEZ +0.2/x0.92, ZGGG -0.0/x1.20, ZHHH +0.0/x0.92, RKPK +0.2/x1.07, VHHH +0.2/x0.88, KSEA +0.3/x0.72, LFPB +0.2/x0.95, OPKC +0.4/x0.80, SBGR +0.2/x0.85, RKSI +0.2/x0.74, ZBAA +0.8/x0.83, EDDM -0.5/x1.20, LTFM +0.3/x0.71, CYYZ +0.5/x0.67, KLGA +0.2/x0.81, UUWW +0.1/x0.72, FACT +0.0/x0.83, MMMX -0.1/x0.79, LIMC +0.6/x0.77, KATL +0.2/x0.78, LEMD +0.3/x1.12, RPLL +0.2/x1.02
**Crypto:** poids 0% | 30 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 9 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 162 clos | réussite 43% | P&L $-41.47 | ROI -13.1%
Exploration ouverte: 16 paris, $29.18 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=36, ROI +2.2% | 0.05-0.10: n=55, ROI +7.1% | >=0.10: n=84, ROI -24.0%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| crypto | 0.02 | 176 | 41% | -24.2% | -2.7 |  |
| crypto | 0.03 | 149 | 37% | -24.7% | -2.4 |  |
| crypto | 0.05 | 120 | 29% | -28.3% | -2.2 |  |
| crypto | 0.08 | 94 | 27% | -25.4% | -1.7 |  |
| crypto | 0.12 | 62 | 35% | +6.7% | 0.3 |  |
| crypto | 0.25 | 14 | 14% | -66.2% | -2.8 |  |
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
| gemini | 0.02 | 3 | 33% | -64.0% | -1.8 |  |
| gemini | 0.03 | 2 | 0% | -100.0% | n/a |  |
| gemini | 0.05 | 2 | 0% | -100.0% | n/a |  |
| gemini | 0.08 | 2 | 0% | -100.0% | n/a |  |
| gemini | 0.12 | 2 | 0% | -100.0% | n/a |  |
| ml | 0.02 | 4 | 100% | +46.8% | 2.1 |  |
| ml | 0.03 | 4 | 100% | +46.8% | 2.1 |  |
| ml | 0.05 | 2 | 100% | +31.9% | 5.2 |  |
| stat | 0.02 | 6 | 100% | +17.3% | 3.4 |  |
| stat | 0.03 | 3 | 100% | +25.6% | 3.6 |  |
| weather_L0 | 0.02 | 255 | 41% | -20.3% | -2.4 |  |
| weather_L0 | 0.03 | 220 | 40% | -21.2% | -2.4 |  |
| weather_L0 | 0.05 | 163 | 37% | -24.0% | -2.3 |  |
| weather_L0 | 0.08 | 114 | 38% | -27.5% | -2.5 |  |
| weather_L0 | 0.12 | 86 | 31% | -32.2% | -2.4 |  |
| weather_L0 | 0.25 | 32 | 25% | -11.3% | -0.4 |  |
| weather_L1 | 0.02 | 2 | 50% | -42.9% | -0.8 |  |
| weather_L1 | 0.03 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 257 | 41% | -20.5% | -2.4 |  |
| weather | 0.03 | 221 | 40% | -21.6% | -2.4 |  |
| weather | 0.05 | 163 | 37% | -24.0% | -2.3 |  |
| weather | 0.08 | 114 | 38% | -27.5% | -2.5 |  |
| weather | 0.12 | 86 | 31% | -32.2% | -2.4 |  |
| weather | 0.25 | 32 | 25% | -11.3% | -0.4 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_crypto | PROBATION | 5 paris restants, mise <= $2 |
| explore_weather | PROBATION | 5 paris restants, mise <= $2 |

**Niches détectées** (labo contrefactuel, 71 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.19; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather_L0|liq<2k | 38 | -57.8% | À ÉVITER |
| weather|liq<2k | 39 | -55.9% | À ÉVITER |
| weather|e.12-.25 | 39 | -46.9% | À ÉVITER |
| weather_L0|e.12-.25 | 39 | -46.9% | À ÉVITER |
| weather|spr<.03 | 28 | -40.9% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 61 | +12.6% | -7.9% | -0.6 |
| explore_equity | 22 | +7.7% | +13.5% | +1.8 |
| explore_weather | 76 | +13.0% | -23.5% | -1.8 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will Nicolás Maduro be the leader of Venezuela end of 2026? | YES | $1.94 | 0.85 | $2.27 | 01-01 | exploration ml edge +0.041 |
| Will the price of Bitcoin be between $50,000 and $52,000 on December 31? | YES | $1.91 | 0.56 | $0.03 | 12-31 | exploration crypto edge +0.110 |
| WTI Crude Oil (WTI) closes above $79 on December 31? | NO | $1.91 | 0.47 | $0.04 | 12-31 | exploration equity edge +0.062 |
| Will the price of Bitcoin be above $50,000 on December 31? | YES | $1.91 | 0.82 | $0.02 | 12-31 | exploration crypto edge +0.057 |
| Will the highest temperature in Tokyo be 16°C on January 1? | NO | $1.91 | 0.79 | $1.70 | 01-01 | exploration weather edge +0.081 |
| Will the price of Ethereum be between $1,600 and $1,700 on December 31? | YES | $1.91 | 0.83 | $0.02 | 12-31 | exploration crypto edge +0.056 |
| Will the highest temperature in Ankara be 5°C on December 31? | YES | $1.91 | 0.35 | $0.05 | 12-31 | exploration weather edge +0.315 |
| Will the highest temperature in London be 8°C on December 31? | NO | $1.91 | 0.32 | $0.01 | 12-31 | exploration weather edge +0.275 |
| Will the highest temperature in Tel Aviv be 18°C on December 31? | NO | $1.91 | 0.30 | $0.00 | 12-31 | exploration weather edge +0.067 |
| US x Cuba effective ceasefire continues through January 5, 2027? | YES | $1.90 | 0.80 | $1.84 | 01-06 | exploration ml edge +0.051 |
| Will the price of Ethereum be between $1,600 and $1,700 on January 3? | NO | $1.89 | 0.57 | $2.04 | 01-03 | exploration crypto edge +0.045 |
| Will the price of Bitcoin be between $48,000 and $50,000 on January 3? | NO | $1.89 | 0.61 | $1.89 | 01-03 | exploration crypto edge +0.053 |
| Will the price of Bitcoin be above $48,000 on January 3? | NO | $1.89 | 0.28 | $1.89 | 01-03 | exploration crypto edge +0.050 |
| Will Bitcoin dip to $35,000 by December 31, 2026? | NO | $1.47 | 0.84 | $1.74 | 01-01 | exploration gemini edge +0.105 |
| Will Texas Longhorns win the 2027 CFP National Championship? | YES | $1.46 | 0.11 | $1.35 | 01-26 | exploration gemini edge +0.145 |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-31 17:04 UTC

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

Réglages actifs: GEMINI_MODE=shadow, GEMINI_PROBS=False, GEMINI_AUDIT=True, GEMINI_HARM_SKILL=-0.3, EXPLORE_BANDIT=True, EXPLORE_ANTI_NICHE=True, EXPLORE_QUARANTINE=True, EXPLORE_BREAKER=True, EXPLORE_AUDIT=True, EXPLORE_AUDIT_SRCS={'gemini', 'crypto', 'ml', 'weather', 'equity'}, WEATHER_BLOCK_SKILL=-0.15, HIST_MAX=25, GENERIC_ENABLED=True, STRATEGY_VERSION=2026-12-08-learn1
Dernier cycle (2026-12-31 17:04 UTC): marchés scorés 464/519, génériques 30/30, nouveaux paris principal 0 + exploration 2
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-17; aujourd'hui {'audit:APPROVE': 11, 'audit:REJECT': 1, 'postmortem:OK': 9}; hier {'audit:REJECT': 18, 'audit:APPROVE': 4, 'postmortem:OK': 14}
Vetos d'exploration en attente de résolution: 3
Familles d'exploration (grappes, 45 j): explore_crypto: keep (n=61 grappes=33 ROI/grappe -5% IC95 unilat [-34%, +24%]) [PROBATION]; explore_equity: keep (n=22 grappes=22 ROI/grappe +20% IC95 unilat [-38%, +79%]); explore_gemini: keep (n=2, grappes=2<10); explore_ml: keep (n=1, grappes=1<10); explore_weather: keep (n=76 grappes=76 ROI/grappe -23% IC95 unilat [-50%, +4%]) [PROBATION]
