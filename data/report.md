## Polymarket paper — 2026-12-10 16:05 UTC

Equity $1,001.96 (départ $1,000, +0.2%) | cash $947.47 | 30 paris ouverts | exposition $59.83
Paris clos: 61 | taux de réussite 51% | ROI sur mises +3.0%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -58.1% (n=500) | crypto: -29.5% (n=500) | equity: -96.7% (n=54) | final: +0.4% (n=500) | weather_raw: -223.0% (n=500) | weather_ml: -4.9% (n=500) | crypto_raw: n=0, trop tôt | crypto_ml: n=0, trop tôt | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 419 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.1/x0.75, ZSQD -0.0/x0.95, EHAM -0.1/x0.73, EFHK +0.1/x0.73, KDAL +0.4/x0.91, RJTT +0.1/x0.87, EPWA +0.2/x0.77, WSSS +0.6/x0.85, WMKK +0.2/x0.88, NZWN +1.1/x0.93, VILK +0.0/x0.75, LTAC +0.3/x0.91, MPMG +0.4/x0.85, KORD +0.1/x0.87, LLBG +0.2/x0.85, RCSS +0.9/x0.88, KSFO +0.0/x0.76, KHOU +0.3/x0.91, ZGSZ +0.1/x0.86, ZSPD +0.5/x0.97, KAUS +0.1/x0.89, KMIA +0.6/x0.83, KDEN -0.0/x0.98, EGLC +0.1/x0.75, OEJN +0.5/x0.77, ZUUU +0.3/x1.08, ZUCK -0.0/x0.88, SAEZ -0.0/x0.93, ZGGG +0.2/x1.07, ZHHH -0.1/x1.09, RKPK +0.1/x1.26, VHHH +0.1/x0.86, KSEA +0.3/x0.77, LFPB -0.0/x1.16, OPKC +0.3/x0.82, SBGR -0.0/x0.77, RKSI +0.3/x0.77, ZBAA +0.4/x0.91, EDDM -0.9/x1.01, LTFM +0.0/x0.81, CYYZ +0.4/x0.76, KLGA +0.3/x0.76, UUWW +0.1/x0.82, FACT +0.2/x0.85, MMMX -0.1/x0.78, LIMC +0.6/x0.85, KATL +0.1/x0.85, LEMD -0.2/x1.27, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ombre (4662 marchés, 12 dates) | crypto: ACTIF (528 marchés, 11 dates) | equity: ombre (54 marchés, 2 dates)
**Crypto:** poids 0% | 11 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 2 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 48 clos | réussite 50% | P&L $+10.14 | ROI +10.3%
Exploration ouverte: 30 paris, $59.83 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=9, ROI +13.3% | 0.05-0.10: n=21, ROI +46.9% | >=0.10: n=31, ROI -23.3%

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
| weather_L0 | 0.02 | 98 | 45% | -15.2% | -1.1 |  |
| weather_L0 | 0.03 | 86 | 43% | -14.6% | -1.0 |  |
| weather_L0 | 0.05 | 71 | 42% | -12.0% | -0.7 |  |
| weather_L0 | 0.08 | 55 | 40% | -26.5% | -1.7 |  |
| weather_L0 | 0.12 | 42 | 31% | -36.2% | -1.9 |  |
| weather_L0 | 0.25 | 18 | 17% | -41.8% | -1.1 |  |
| weather | 0.02 | 98 | 45% | -15.2% | -1.1 |  |
| weather | 0.03 | 86 | 43% | -14.6% | -1.0 |  |
| weather | 0.05 | 71 | 42% | -12.0% | -0.7 |  |
| weather | 0.08 | 55 | 40% | -26.5% | -1.7 |  |
| weather | 0.12 | 42 | 31% | -36.2% | -1.9 |  |
| weather | 0.25 | 18 | 17% | -41.8% | -1.1 |  |

**Niches détectées** (labo contrefactuel, 20 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=2.81; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 11 | +9.9% | +12.9% | +1.3 |
| explore_equity | 7 | +9.2% | +54.0% | +5.9 |
| explore_weather | 30 | +14.1% | -3.1% | -0.2 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the price of Bitcoin be between $50,000 and $52,000 on December 10? | YES | $2.00 | 0.12 | $0.02 | 12-10 | exploration crypto edge +0.242 |
| Will the price of Ethereum be above $1,600 on December 10? | YES | $2.00 | 0.15 | $0.03 | 12-10 | exploration crypto edge +0.198 |
| Will the price of Bitcoin be between $38,000 and $40,000 on December 12? | YES | $2.00 | 0.12 | $0.12 | 12-12 | exploration crypto edge +0.191 |
| Will the price of Ethereum be above $1,400 on December 11? | YES | $2.00 | 0.65 | $2.57 | 12-11 | exploration crypto edge +0.096 |
| Will the price of Ethereum be between $1,400 and $1,500 on December 11? | YES | $2.00 | 0.32 | $3.68 | 12-11 | exploration crypto edge +0.249 |
| Will the price of Ethereum be between $1,500 and $1,600 on December 12? | YES | $2.00 | 0.21 | $2.23 | 12-12 | exploration crypto edge +0.189 |
| Will the price of Bitcoin be between $44,000 and $46,000 on December 13? | YES | $2.00 | 0.18 | $1.94 | 12-13 | exploration crypto edge +0.240 |
| Will the price of Bitcoin be above $54,000 on December 13? | YES | $2.00 | 0.12 | $0.13 | 12-13 | exploration crypto edge +0.142 |
| Will the price of Ethereum be between $1,300 and $1,400 on December 14? | YES | $2.00 | 0.26 | $1.65 | 12-14 | exploration crypto edge +0.250 |
| Will the price of Bitcoin be between $42,000 and $44,000 on December 14? | YES | $2.00 | 0.14 | $1.30 | 12-14 | exploration crypto edge +0.204 |
| Will the highest temperature in Ankara be -1°C on December 9? | NO | $2.00 | 0.71 | $0.00 | 12-09 | exploration weather edge +0.183 |
| Will the price of Bitcoin be above $50,000 on December 15? | NO | $2.00 | 0.44 | $3.37 | 12-15 | exploration crypto edge +0.161 |
| Will the price of Ethereum be above $1,500 on December 15? | NO | $2.00 | 0.52 | $2.41 | 12-15 | exploration crypto edge +0.093 |
| Will the price of Ethereum be between $1,600 and $1,700 on December 13? | YES | $2.00 | 0.15 | $0.52 | 12-13 | exploration crypto edge +0.049 |
| Will the highest temperature in Amsterdam be 12°C on December 10? | YES | $2.00 | 0.11 | $0.02 | 12-10 | exploration weather edge +0.205 |
