## Polymarket paper — 2026-12-07 23:01 UTC

Equity $1,015.67 (départ $1,000, +1.6%) | cash $975.69 | 23 paris ouverts | exposition $45.89
Paris clos: 36 | taux de réussite 61% | ROI sur mises +11.2%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -169.2% (n=500) | crypto: -38.8% (n=440) | equity: -96.7% (n=54) | final: -8.3% (n=500) | weather_raw: -145.8% (n=442) | weather_ml: -3.2% (n=442) | crypto_raw: n=0, trop tôt | crypto_ml: n=0, trop tôt | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 305 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.1/x0.79, ZSQD -0.0/x0.95, EHAM -0.0/x0.79, EFHK +0.1/x0.76, KDAL +0.3/x0.99, RJTT +0.2/x0.81, EPWA +0.2/x0.85, WSSS +0.6/x0.89, WMKK +0.2/x0.88, NZWN +1.0/x1.02, VILK -0.1/x0.75, LTAC +0.3/x0.94, MPMG +0.3/x0.88, KORD +0.2/x0.94, LLBG +0.1/x0.91, RCSS +0.7/x0.93, KSFO +0.1/x0.81, KHOU +0.4/x1.00, ZGSZ +0.0/x0.90, ZSPD +0.5/x1.02, KAUS +0.2/x0.95, KMIA +0.5/x0.89, KDEN -0.1/x1.01, EGLC +0.0/x0.78, OEJN +0.5/x0.82, ZUUU +0.3/x1.14, ZUCK +0.1/x0.89, SAEZ +0.1/x0.97, ZGGG +0.2/x1.07, ZHHH -0.0/x1.15, RKPK +0.1/x1.37, VHHH +0.1/x0.89, KSEA +0.2/x0.83, LFPB +0.1/x1.04, OPKC +0.4/x0.84, SBGR -0.1/x0.81, RKSI +0.2/x0.82, ZBAA +0.4/x0.95, EDDM -0.8/x0.92, LTFM -0.1/x0.80, CYYZ +0.3/x0.85, KLGA +0.2/x0.82, UUWW +0.0/x0.85, FACT +0.0/x0.86, MMMX -0.0/x0.81, LIMC +0.5/x0.93, KATL +0.1/x0.91, LEMD -0.5/x1.23, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ombre (3388 marchés, 9 dates) | crypto: ACTIF (440 marchés, 9 dates) | equity: ombre (54 marchés, 2 dates)
**Crypto:** poids 0% | 9 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 2 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 23 clos | réussite 65% | P&L $+24.43 | ROI +50.1%
Exploration ouverte: 23 paris, $45.89 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=5, ROI +29.3% | 0.05-0.10: n=15, ROI +55.1% | >=0.10: n=16, ROI -18.9%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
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
| weather_L0 | 0.02 | 56 | 45% | -10.8% | -0.5 |  |
| weather_L0 | 0.03 | 50 | 44% | -6.3% | -0.3 |  |
| weather_L0 | 0.05 | 46 | 39% | -14.4% | -0.6 |  |
| weather_L0 | 0.08 | 36 | 36% | -33.6% | -1.7 |  |
| weather_L0 | 0.12 | 29 | 31% | -37.1% | -1.6 |  |
| weather_L0 | 0.25 | 14 | 14% | -42.4% | -0.9 |  |
| weather | 0.02 | 56 | 45% | -10.8% | -0.5 |  |
| weather | 0.03 | 50 | 44% | -6.3% | -0.3 |  |
| weather | 0.05 | 46 | 39% | -14.4% | -0.6 |  |
| weather | 0.08 | 36 | 36% | -33.6% | -1.7 |  |
| weather | 0.12 | 29 | 31% | -37.1% | -1.6 |  |
| weather | 0.25 | 14 | 14% | -42.4% | -0.9 |  |

**Niches détectées** (labo contrefactuel, 6 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=2.39; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 5 | +6.0% | +41.0% | +6.8 |
| explore_equity | 7 | +9.2% | +54.0% | +5.9 |
| explore_weather | 11 | +13.9% | +51.1% | +3.7 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the price of Ethereum be above $1,500 on December 9? | YES | $2.00 | 0.33 | $1.78 | 12-09 | exploration crypto edge +0.244 |
| Will the price of Bitcoin be between $50,000 and $52,000 on December 10? | YES | $2.00 | 0.12 | $2.26 | 12-10 | exploration crypto edge +0.242 |
| Will the price of Ethereum be between $1,600 and $1,700 on December 9? | YES | $2.00 | 0.11 | $0.57 | 12-09 | exploration crypto edge +0.199 |
| Will the price of Ethereum be above $1,600 on December 10? | YES | $2.00 | 0.15 | $1.29 | 12-10 | exploration crypto edge +0.198 |
| Will the price of Bitcoin be above $52,000 on December 9? | YES | $2.00 | 0.13 | $1.13 | 12-09 | exploration crypto edge +0.197 |
| Will the price of Bitcoin be between $38,000 and $40,000 on December 12? | YES | $2.00 | 0.12 | $0.49 | 12-12 | exploration crypto edge +0.191 |
| Will the price of Ethereum be above $1,400 on December 11? | YES | $2.00 | 0.65 | $2.02 | 12-11 | exploration crypto edge +0.096 |
| Will the price of Ethereum be between $1,400 and $1,500 on December 11? | YES | $2.00 | 0.32 | $1.78 | 12-11 | exploration crypto edge +0.249 |
| Will the price of Ethereum be between $1,500 and $1,600 on December 12? | YES | $2.00 | 0.21 | $1.95 | 12-12 | exploration crypto edge +0.189 |
| Will the highest temperature in Warsaw be 1°C on December 7? | NO | $2.00 | 0.32 | $0.00 | 12-07 | exploration weather edge +0.058 |
| Will the highest temperature in Paris be 1°C on December 7? | NO | $2.00 | 0.61 | $3.25 | 12-07 | exploration weather edge +0.130 |
| Will the highest temperature in London be 8°C on December 7? | NO | $2.00 | 0.27 | $7.54 | 12-07 | exploration weather edge +0.055 |
| Will the highest temperature in Munich be -3°C on December 7? | NO | $2.00 | 0.66 | $0.00 | 12-07 | exploration weather edge +0.162 |
| Will the price of Bitcoin be between $44,000 and $46,000 on December 13? | YES | $2.00 | 0.18 | $1.49 | 12-13 | exploration crypto edge +0.240 |
| Will the price of Bitcoin be above $54,000 on December 13? | YES | $2.00 | 0.12 | $1.44 | 12-13 | exploration crypto edge +0.142 |
