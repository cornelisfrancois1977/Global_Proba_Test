## Polymarket paper — 2026-12-12 00:01 UTC

Equity $983.19 (départ $1,000, -1.7%) | cash $951.92 | 25 paris ouverts | exposition $49.75
Paris clos: 84 | taux de réussite 48% | ROI sur mises +0.6%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -16.9% (n=500) | crypto: -19.4% (n=500) | equity: -96.7% (n=54) | final: -0.0% (n=500) | weather_raw: -169.6% (n=500) | weather_ml: -5.7% (n=500) | crypto_raw: n=0, trop tôt | crypto_ml: n=0, trop tôt | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 489 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.76, ZSQD -0.0/x0.95, EHAM -0.0/x0.72, EFHK +0.1/x0.72, KDAL +0.4/x0.88, RJTT +0.2/x0.84, EPWA +0.3/x0.78, WSSS +0.6/x0.81, WMKK +0.2/x0.85, NZWN +1.2/x0.93, VILK +0.0/x0.71, LTAC +0.3/x0.90, MPMG +0.5/x0.83, KORD +0.1/x0.87, LLBG +0.2/x0.84, RCSS +0.8/x0.91, KSFO -0.0/x0.76, KHOU +0.4/x0.89, ZGSZ -0.0/x0.87, ZSPD +0.5/x0.95, KAUS +0.2/x0.87, KMIA +0.6/x0.81, KDEN +0.0/x0.97, EGLC +0.2/x0.74, OEJN +0.5/x0.77, ZUUU +0.4/x1.02, ZUCK -0.1/x0.86, SAEZ -0.0/x0.91, ZGGG +0.2/x1.07, ZHHH -0.1/x1.04, RKPK +0.2/x1.22, VHHH +0.1/x0.83, KSEA +0.4/x0.81, LFPB -0.0/x1.10, OPKC +0.3/x0.85, SBGR -0.1/x0.82, RKSI +0.2/x0.78, ZBAA +0.5/x0.87, EDDM -0.7/x1.12, LTFM +0.1/x0.81, CYYZ +0.5/x0.78, KLGA +0.2/x0.80, UUWW +0.1/x0.78, FACT +0.1/x0.88, MMMX -0.0/x0.78, LIMC +0.7/x0.82, KATL +0.1/x0.84, LEMD -0.1/x1.27, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (5422 marchés, 13 dates) | crypto: ACTIF (616 marchés, 13 dates) | equity: ombre (54 marchés, 2 dates)
**Crypto:** poids 0% | 13 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 2 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 71 clos | réussite 46% | P&L $+4.50 | ROI +3.1%
Exploration ouverte: 25 paris, $49.75 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=13, ROI +16.9% | 0.05-0.10: n=28, ROI +29.2% | >=0.10: n=43, ROI -19.5%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| crypto | 0.02 | 21 | 90% | +18.3% | 1.8 |  |
| crypto | 0.03 | 9 | 89% | +30.2% | 1.7 |  |
| crypto | 0.05 | 1 | 100% | +29.9% | n/a |  |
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
| weather_L0 | 0.02 | 123 | 41% | -18.6% | -1.5 |  |
| weather_L0 | 0.03 | 109 | 39% | -17.0% | -1.2 |  |
| weather_L0 | 0.05 | 92 | 38% | -15.2% | -1.0 |  |
| weather_L0 | 0.08 | 71 | 38% | -21.1% | -1.4 |  |
| weather_L0 | 0.12 | 56 | 30% | -26.3% | -1.4 |  |
| weather_L0 | 0.25 | 24 | 21% | -13.4% | -0.3 |  |
| weather | 0.02 | 123 | 41% | -18.6% | -1.5 |  |
| weather | 0.03 | 109 | 39% | -17.0% | -1.2 |  |
| weather | 0.05 | 92 | 38% | -15.2% | -1.0 |  |
| weather | 0.08 | 71 | 38% | -21.1% | -1.4 |  |
| weather | 0.12 | 56 | 30% | -26.3% | -1.4 |  |
| weather | 0.25 | 24 | 21% | -13.4% | -0.3 |  |

**Quarantaine:** famille/poche exclue après des pertes (le labo contrefactuel continue de tourner)

| Poche | État | Détail |
|---|---|---|
| explore_weather | QUARANTINED | encore 1319 min — ROI -36.3% < -20% sur 30 clos |

**Niches détectées** (labo contrefactuel, 38 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=3.01; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Zones à éviter** (exploration bloquée):

| Cellule | n | ROI | Statut |
|---|---|---|---|
| weather|spr<.06 | 20 | -79.0% | À ÉVITER |
| weather_L0|spr<.06 | 20 | -79.0% | À ÉVITER |

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 19 | +11.8% | +10.8% | +0.9 |
| explore_equity | 7 | +9.2% | +54.0% | +5.9 |
| explore_weather | 45 | +14.2% | -9.8% | -0.7 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the price of Bitcoin be between $38,000 and $40,000 on December 12? | YES | $2.00 | 0.12 | $0.03 | 12-12 | exploration crypto edge +0.191 |
| Will the price of Ethereum be between $1,500 and $1,600 on December 12? | YES | $2.00 | 0.21 | $0.17 | 12-12 | exploration crypto edge +0.189 |
| Will the price of Bitcoin be between $44,000 and $46,000 on December 13? | YES | $2.00 | 0.18 | $2.06 | 12-13 | exploration crypto edge +0.240 |
| Will the price of Bitcoin be above $54,000 on December 13? | YES | $2.00 | 0.12 | $0.06 | 12-13 | exploration crypto edge +0.142 |
| Will the price of Ethereum be between $1,300 and $1,400 on December 14? | YES | $2.00 | 0.26 | $1.33 | 12-14 | exploration crypto edge +0.250 |
| Will the price of Bitcoin be between $42,000 and $44,000 on December 14? | YES | $2.00 | 0.14 | $0.77 | 12-14 | exploration crypto edge +0.204 |
| Will the price of Bitcoin be above $50,000 on December 15? | NO | $2.00 | 0.44 | $3.91 | 12-15 | exploration crypto edge +0.161 |
| Will the price of Ethereum be above $1,500 on December 15? | NO | $2.00 | 0.52 | $2.80 | 12-15 | exploration crypto edge +0.093 |
| Will the price of Ethereum be between $1,600 and $1,700 on December 13? | YES | $2.00 | 0.15 | $0.01 | 12-13 | exploration crypto edge +0.049 |
| Will the price of Ethereum be above $1,300 on December 16? | NO | $2.00 | 0.16 | $0.77 | 12-16 | exploration crypto edge +0.115 |
| Will the price of Bitcoin be above $44,000 on December 16? | NO | $2.00 | 0.24 | $1.39 | 12-16 | exploration crypto edge +0.217 |
| Will the price of Bitcoin be above $48,000 on December 14? | NO | $2.00 | 0.59 | $2.29 | 12-14 | exploration crypto edge +0.145 |
| Will the highest temperature in London be 8°C on December 11? | NO | $2.00 | 0.12 | $0.00 | 12-11 | exploration weather edge +0.258 |
| Will the highest temperature in Madrid be 14°C on December 12? | NO | $2.00 | 0.56 | $1.12 | 12-12 | exploration weather edge +0.064 |
| Will the price of Ethereum be above $1,700 on December 14? | YES | $1.99 | 0.11 | $0.02 | 12-14 | exploration crypto edge +0.192 |
