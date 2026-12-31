## Polymarket paper — 2026-12-31 23:17 UTC

Equity $942.83 (départ $1,000, -5.7%) | cash $929.47 | 9 paris ouverts | exposition $16.21
Paris clos: 184 | taux de réussite 43% | ROI sur mises -11.4%

**Poids appris:** stat 0%, ml 21%, gemini 0% (le prix garde 79%)
**Skill backtest vs prix (Brier):** {'platt': -0.0067, 'logit': 0.0126, 'hgb': -0.0601} sur 272 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: +9.3% (n=22) | ml: +10.7% (n=22) | gemini: -15.2% (n=11) | groq: n=0, trop tôt | openrouter: n=0, trop tôt | weather: -51.7% (n=500) | crypto: -15.3% (n=500) | equity: -38.1% (n=171) | final: -0.3% (n=500) | weather_raw: -58.2% (n=500) | weather_ml: -0.2% (n=500) | crypto_raw: -3.9% (n=500) | crypto_ml: -82.6% (n=500) | equity_raw: +7.1% (n=11) | equity_ml: +5.4% (n=11)
**Météo:** poids 0% | 954 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.69, ZSQD -0.0/x0.95, EHAM +0.1/x0.63, EFHK +0.0/x0.66, KDAL +0.4/x0.79, RJTT +0.2/x0.75, EPWA +0.6/x0.77, WSSS +0.7/x0.80, WMKK +0.5/x0.78, NZWN +1.5/x0.94, VILK -0.3/x0.87, LTAC +0.5/x0.95, MPMG +0.3/x0.76, KORD +0.2/x0.77, LLBG +0.3/x0.86, RCSS +0.9/x0.92, KSFO -0.2/x0.78, KHOU +0.5/x0.78, ZGSZ -0.2/x0.90, ZSPD +0.4/x0.93, KAUS +0.2/x0.78, KMIA +0.4/x0.84, KDEN +0.2/x0.90, EGLC +0.3/x0.71, OEJN +0.7/x0.69, ZUUU +0.3/x0.97, ZUCK -0.1/x0.72, SAEZ +0.2/x0.92, ZGGG -0.0/x1.20, ZHHH +0.0/x0.92, RKPK +0.2/x1.07, VHHH +0.2/x0.88, KSEA +0.3/x0.72, LFPB +0.2/x0.95, OPKC +0.4/x0.80, SBGR +0.2/x0.85, RKSI +0.2/x0.74, ZBAA +0.8/x0.83, EDDM -0.5/x1.20, LTFM +0.3/x0.69, CYYZ +0.5/x0.67, KLGA +0.2/x0.81, UUWW +0.1/x0.71, FACT +0.0/x0.83, MMMX -0.1/x0.79, LIMC +0.6/x0.77, KATL +0.2/x0.78, LEMD +0.3/x1.12, RPLL +0.2/x1.02
**Crypto:** poids 0% | 32 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 10 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 171 clos | réussite 42% | P&L $-51.50 | ROI -15.4%
Exploration ouverte: 9 paris, $16.21 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=37, ROI +2.5% | 0.05-0.10: n=59, ROI +1.6% | >=0.10: n=88, ROI -24.4%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| crypto | 0.02 | 182 | 41% | -24.9% | -2.8 |  |
| crypto | 0.03 | 155 | 37% | -25.5% | -2.5 |  |
| crypto | 0.05 | 124 | 29% | -29.0% | -2.3 |  |
| crypto | 0.08 | 96 | 27% | -24.9% | -1.7 |  |
| crypto | 0.12 | 63 | 37% | +8.1% | 0.4 |  |
| crypto | 0.25 | 15 | 20% | -55.2% | -2.2 |  |
| equity | 0.02 | 42 | 36% | -21.6% | -1.0 |  |
| equity | 0.03 | 35 | 29% | -33.8% | -1.6 |  |
| equity | 0.05 | 27 | 19% | -61.2% | -3.6 |  |
| equity | 0.08 | 19 | 16% | -70.4% | -4.1 |  |
| equity | 0.12 | 10 | 20% | -70.4% | -3.5 |  |
| equity | 0.25 | 3 | 0% | -100.0% | n/a |  |
| final | 0.02 | 27 | 44% | -23.9% | -1.0 |  |
| final | 0.03 | 20 | 40% | -23.0% | -0.7 |  |
| final | 0.05 | 13 | 38% | -9.9% | -0.2 |  |
| final | 0.08 | 9 | 22% | -65.0% | -2.8 |  |
| final | 0.12 | 5 | 20% | -73.3% | -2.8 |  |
| final | 0.25 | 3 | 0% | -100.0% | n/a |  |
| gemini | 0.02 | 5 | 60% | -26.3% | -0.9 |  |
| gemini | 0.03 | 4 | 50% | -34.9% | -0.9 |  |
| gemini | 0.05 | 4 | 50% | -34.9% | -0.9 |  |
| gemini | 0.08 | 4 | 50% | -34.9% | -0.9 |  |
| gemini | 0.12 | 3 | 33% | -56.5% | -1.3 |  |
| ml | 0.02 | 7 | 100% | +34.7% | 2.6 |  |
| ml | 0.03 | 6 | 100% | +39.5% | 2.7 |  |
| ml | 0.05 | 2 | 100% | +31.9% | 5.2 |  |
| stat | 0.02 | 13 | 100% | +17.1% | 5.6 |  |
| stat | 0.03 | 5 | 100% | +25.3% | 5.9 |  |
| stat | 0.05 | 1 | 100% | +30.2% | n/a |  |
| weather_L0 | 0.02 | 263 | 41% | -21.8% | -2.6 |  |
| weather_L0 | 0.03 | 228 | 39% | -23.0% | -2.7 |  |
| weather_L0 | 0.05 | 171 | 37% | -26.2% | -2.6 |  |
| weather_L0 | 0.08 | 120 | 37% | -30.2% | -2.9 |  |
| weather_L0 | 0.12 | 91 | 30% | -35.9% | -2.8 |  |
| weather_L0 | 0.25 | 33 | 24% | -14.0% | -0.5 |  |
| weather_L1 | 0.02 | 2 | 50% | -42.9% | -0.8 |  |
| weather_L1 | 0.03 | 1 | 0% | -100.0% | n/a |  |
| weather | 0.02 | 265 | 41% | -22.0% | -2.7 |  |
| weather | 0.03 | 229 | 39% | -23.3% | -2.7 |  |
| weather | 0.05 | 171 | 37% | -26.2% | -2.6 |  |
| weather | 0.08 | 120 | 37% | -30.2% | -2.9 |  |
| weather | 0.12 | 91 | 30% | -35.9% | -2.8 |  |
| weather | 0.25 | 33 | 24% | -14.0% | -0.5 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_crypto | PROBATION | 1 paris restants, mise <= $2 |
| explore_weather | PROBATION | 3 paris restants, mise <= $2 |

**Niches détectées** (labo contrefactuel, 73 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.20; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather_L0|liq<2k | 39 | -58.9% | À ÉVITER |
| weather|liq<2k | 40 | -57.0% | À ÉVITER |
| weather|e.12-.25 | 42 | -50.7% | À ÉVITER |
| weather_L0|e.12-.25 | 42 | -50.7% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 65 | +12.5% | -11.6% | -0.9 |
| explore_equity | 23 | +7.6% | +9.0% | +1.2 |
| explore_weather | 78 | +13.2% | -25.4% | -1.9 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the highest temperature in Tokyo be 16°C on January 1? | NO | $1.91 | 0.79 | $1.58 | 01-01 | exploration weather edge +0.081 |
| Will the highest temperature in London be 8°C on December 31? | NO | $1.91 | 0.32 | $0.00 | 12-31 | exploration weather edge +0.275 |
| US x Cuba effective ceasefire continues through January 5, 2027? | YES | $1.90 | 0.80 | $1.86 | 01-06 | exploration ml edge +0.051 |
| Will the price of Ethereum be between $1,600 and $1,700 on January 3? | NO | $1.89 | 0.57 | $1.84 | 01-03 | exploration crypto edge +0.045 |
| Will the price of Bitcoin be between $48,000 and $50,000 on January 3? | NO | $1.89 | 0.61 | $1.69 | 01-03 | exploration crypto edge +0.053 |
| Will the price of Bitcoin be above $48,000 on January 3? | NO | $1.89 | 0.28 | $1.44 | 01-03 | exploration crypto edge +0.050 |
| Will FC Barcelona win on 2027-01-02? | YES | $1.89 | 0.85 | $1.86 | 01-02 | exploration ml edge +0.050 |
| Will Bitcoin dip to $35,000 by December 31, 2026? | NO | $1.47 | 0.84 | $1.74 | 01-01 | exploration gemini edge +0.105 |
| Will Texas Longhorns win the 2027 CFP National Championship? | YES | $1.46 | 0.11 | $1.35 | 01-26 | exploration gemini edge +0.145 |

## Contexte d'analyse (à coller avec le rapport dans Claude)

Consigne: Tu analyses un rapport de paper trading Polymarket (3 bots comparés ou un seul). Règles: (1) échantillons petits: ne conclus rien sur n<30 grappes; (2) les paris d'une même grappe (même sous-jacent, même jour) comptent pour un seul résultat; (3) sépare ce que les changements listés ci-dessous ont pu modifier de ce qui est antérieur; (4) traite les « Alertes automatiques » en premier; (5) ne propose aucun réglage automatique de seuil: suggestions à valider par un humain. Termine par 3 actions priorisées et ce qu'il faudra regarder dans le prochain rapport.

Généré: 2026-12-31 23:17 UTC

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

Réglages actifs: GEMINI_MODE=shadow, GEMINI_PROBS=False, GEMINI_AUDIT=True, GEMINI_HARM_SKILL=-0.3, EXPLORE_BANDIT=True, EXPLORE_ANTI_NICHE=True, EXPLORE_QUARANTINE=True, EXPLORE_BREAKER=True, EXPLORE_AUDIT=True, EXPLORE_AUDIT_SRCS={'ml', 'weather', 'gemini', 'crypto', 'equity'}, WEATHER_BLOCK_SKILL=-0.15, HIST_MAX=25, GENERIC_ENABLED=True, STRATEGY_VERSION=2026-12-08-learn1
Dernier cycle (2026-12-31 23:17 UTC): marchés scorés 395/477, génériques 27/27, nouveaux paris principal 0 + exploration 0
Gemini (usage brut): dernier jour avec appels de probabilités 2026-12-17; aujourd'hui {'audit:APPROVE': 13, 'audit:REJECT': 1, 'postmortem:OK': 18}; hier {'audit:REJECT': 18, 'audit:APPROVE': 4, 'postmortem:OK': 14}
Vetos d'exploration en attente de résolution: 3
Familles d'exploration (grappes, 45 j): explore_crypto: keep (n=65 grappes=33 ROI/grappe -6% IC95 unilat [-35%, +23%]) [PROBATION]; explore_equity: keep (n=23 grappes=23 ROI/grappe +15% IC95 unilat [-41%, +72%]); explore_gemini: keep (n=3, grappes=3<10); explore_ml: keep (n=2, grappes=2<10); explore_weather: keep (n=78 grappes=78 ROI/grappe -25% IC95 unilat [-52%, +1%]) [PROBATION]
