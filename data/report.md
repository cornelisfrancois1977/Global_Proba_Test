## Polymarket paper — 2026-12-08 18:05 UTC

Equity $1,001.97 (départ $1,000, +0.2%) | cash $971.06 | 25 paris ouverts | exposition $49.93
Paris clos: 44 | taux de réussite 59% | ROI sur mises +10.0%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -23.9% (n=500) | crypto: -32.8% (n=484) | equity: -96.7% (n=54) | final: -2.8% (n=500) | weather_raw: -73.1% (n=500) | weather_ml: +1.6% (n=500) | crypto_raw: n=0, trop tôt | crypto_ml: n=0, trop tôt | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 339 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.77, ZSQD -0.0/x0.95, EHAM -0.1/x0.78, EFHK +0.1/x0.76, KDAL +0.3/x0.96, RJTT +0.1/x0.89, EPWA +0.2/x0.82, WSSS +0.6/x0.87, WMKK +0.2/x0.88, NZWN +1.0/x0.98, VILK -0.1/x0.75, LTAC +0.3/x0.94, MPMG +0.4/x0.91, KORD +0.2/x0.91, LLBG +0.2/x0.90, RCSS +0.8/x0.91, KSFO +0.1/x0.79, KHOU +0.4/x0.96, ZGSZ +0.0/x0.87, ZSPD +0.5/x1.02, KAUS +0.1/x0.94, KMIA +0.5/x0.87, KDEN -0.0/x1.03, EGLC +0.0/x0.76, OEJN +0.5/x0.82, ZUUU +0.3/x1.11, ZUCK +0.1/x0.89, SAEZ +0.1/x0.97, ZGGG +0.2/x1.07, ZHHH -0.1/x1.11, RKPK +0.1/x1.33, VHHH +0.0/x0.87, KSEA +0.2/x0.82, LFPB -0.1/x1.22, OPKC +0.4/x0.84, SBGR -0.1/x0.79, RKSI +0.2/x0.81, ZBAA +0.4/x0.94, EDDM -0.9/x0.97, LTFM -0.1/x0.80, CYYZ +0.3/x0.81, KLGA +0.2/x0.80, UUWW +0.0/x0.85, FACT +0.0/x0.86, MMMX +0.0/x0.80, LIMC +0.6/x0.89, KATL +0.1/x0.88, LEMD -0.4/x1.31, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (3782 marchés, 10 dates) | crypto: ACTIF (484 marchés, 10 dates) | equity: ombre (54 marchés, 2 dates)
**Crypto:** poids 0% | 10 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 2 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 31 clos | réussite 61% | P&L $+23.85 | ROI +36.8%
Exploration ouverte: 25 paris, $49.93 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=7, ROI +27.5% | 0.05-0.10: n=18, ROI +52.5% | >=0.10: n=19, ROI -20.4%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| crypto | 0.02 | 3 | 67% | +17.5% | 0.3 |  |
| crypto | 0.03 | 2 | 100% | +76.3% | 6.2 |  |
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
| weather_L0 | 0.02 | 76 | 47% | -10.0% | -0.6 |  |
| weather_L0 | 0.03 | 68 | 47% | -6.0% | -0.3 |  |
| weather_L0 | 0.05 | 57 | 46% | -5.1% | -0.2 |  |
| weather_L0 | 0.08 | 42 | 43% | -23.7% | -1.3 |  |
| weather_L0 | 0.12 | 31 | 32% | -35.9% | -1.6 |  |
| weather_L0 | 0.25 | 14 | 14% | -42.4% | -0.9 |  |
| weather | 0.02 | 76 | 47% | -10.0% | -0.6 |  |
| weather | 0.03 | 68 | 47% | -6.0% | -0.3 |  |
| weather | 0.05 | 57 | 46% | -5.1% | -0.2 |  |
| weather | 0.08 | 42 | 43% | -23.7% | -1.3 |  |
| weather | 0.12 | 31 | 32% | -35.9% | -1.6 |  |
| weather | 0.25 | 14 | 14% | -42.4% | -0.9 |  |

**Niches détectées** (labo contrefactuel, 6 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=2.39; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 8 | +5.5% | +16.8% | +3.0 |
| explore_equity | 7 | +9.2% | +54.0% | +5.9 |
| explore_weather | 16 | +13.2% | +37.6% | +2.9 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the price of Ethereum be above $1,500 on December 9? | YES | $2.00 | 0.33 | $0.68 | 12-09 | exploration crypto edge +0.244 |
| Will the price of Bitcoin be between $50,000 and $52,000 on December 10? | YES | $2.00 | 0.12 | $1.57 | 12-10 | exploration crypto edge +0.242 |
| Will the price of Ethereum be between $1,600 and $1,700 on December 9? | YES | $2.00 | 0.11 | $0.19 | 12-09 | exploration crypto edge +0.199 |
| Will the price of Ethereum be above $1,600 on December 10? | YES | $2.00 | 0.15 | $0.53 | 12-10 | exploration crypto edge +0.198 |
| Will the price of Bitcoin be above $52,000 on December 9? | YES | $2.00 | 0.13 | $0.18 | 12-09 | exploration crypto edge +0.197 |
| Will the price of Bitcoin be between $38,000 and $40,000 on December 12? | YES | $2.00 | 0.12 | $0.35 | 12-12 | exploration crypto edge +0.191 |
| Will the price of Ethereum be above $1,400 on December 11? | YES | $2.00 | 0.65 | $1.83 | 12-11 | exploration crypto edge +0.096 |
| Will the price of Ethereum be between $1,400 and $1,500 on December 11? | YES | $2.00 | 0.32 | $2.03 | 12-11 | exploration crypto edge +0.249 |
| Will the price of Ethereum be between $1,500 and $1,600 on December 12? | YES | $2.00 | 0.21 | $1.40 | 12-12 | exploration crypto edge +0.189 |
| Will the price of Bitcoin be between $44,000 and $46,000 on December 13? | YES | $2.00 | 0.18 | $1.83 | 12-13 | exploration crypto edge +0.240 |
| Will the price of Bitcoin be above $54,000 on December 13? | YES | $2.00 | 0.12 | $0.80 | 12-13 | exploration crypto edge +0.142 |
| Will the highest temperature in Warsaw be 3°C on December 8? | NO | $2.00 | 0.33 | $0.00 | 12-08 | exploration weather edge +0.049 |
| Will the highest temperature in London be 10°C on December 8? | NO | $2.00 | 0.41 | $1.53 | 12-08 | exploration weather edge +0.050 |
| Will the highest temperature in Ankara be -1°C on December 8? | NO | $2.00 | 0.70 | $2.83 | 12-08 | exploration weather edge +0.082 |
| Will the highest temperature in Madrid be 13°C on December 8? | NO | $2.00 | 0.39 | $0.00 | 12-08 | exploration weather edge +0.126 |
