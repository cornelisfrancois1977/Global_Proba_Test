## Polymarket paper — 2026-12-09 20:03 UTC

Equity $1,001.76 (départ $1,000, +0.2%) | cash $958.32 | 26 paris ouverts | exposition $51.89
Paris clos: 55 | taux de réussite 53% | ROI sur mises +4.4%

**Poids appris:** stat 0%, ml 48%, gemini 0% (le prix garde 52%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: +3.6% (n=500) | crypto: -29.5% (n=500) | equity: -96.7% (n=54) | final: +0.4% (n=500) | weather_raw: -39.1% (n=500) | weather_ml: +0.9% (n=500) | crypto_raw: n=0, trop tôt | crypto_ml: n=0, trop tôt | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 386 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.1/x0.77, ZSQD -0.0/x0.95, EHAM -0.1/x0.75, EFHK +0.1/x0.73, KDAL +0.4/x0.94, RJTT +0.1/x0.87, EPWA +0.2/x0.80, WSSS +0.6/x0.85, WMKK +0.2/x0.88, NZWN +1.1/x0.96, VILK +0.0/x0.75, LTAC +0.3/x0.91, MPMG +0.4/x0.88, KORD +0.1/x0.90, LLBG +0.2/x0.88, RCSS +0.9/x0.88, KSFO +0.1/x0.77, KHOU +0.3/x0.94, ZGSZ +0.0/x0.87, ZSPD +0.5/x0.97, KAUS +0.1/x0.91, KMIA +0.5/x0.86, KDEN -0.0/x1.00, EGLC +0.1/x0.74, OEJN +0.5/x0.79, ZUUU +0.3/x1.08, ZUCK -0.0/x0.88, SAEZ +0.0/x0.96, ZGGG +0.2/x1.07, ZHHH -0.1/x1.09, RKPK +0.1/x1.29, VHHH +0.1/x0.86, KSEA +0.3/x0.79, LFPB -0.1/x1.18, OPKC +0.3/x0.82, SBGR -0.0/x0.77, RKSI +0.2/x0.78, ZBAA +0.4/x0.91, EDDM -1.0/x0.93, LTFM -0.1/x0.77, CYYZ +0.4/x0.79, KLGA +0.3/x0.79, UUWW +0.1/x0.83, FACT +0.1/x0.85, MMMX -0.0/x0.78, LIMC +0.6/x0.86, KATL +0.1/x0.86, LEMD -0.3/x1.30, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (4289 marchés, 11 dates) | crypto: ACTIF (528 marchés, 11 dates) | equity: ombre (54 marchés, 2 dates)
**Crypto:** poids 0% | 11 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 0% | 2 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 42 clos | réussite 52% | P&L $+13.06 | ROI +15.1%
Exploration ouverte: 26 paris, $51.89 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=9, ROI +13.3% | 0.05-0.10: n=21, ROI +46.9% | >=0.10: n=25, ROI -23.1%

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
| weather_L0 | 0.02 | 87 | 46% | -12.1% | -0.8 |  |
| weather_L0 | 0.03 | 77 | 45% | -10.5% | -0.6 |  |
| weather_L0 | 0.05 | 62 | 45% | -6.5% | -0.3 |  |
| weather_L0 | 0.08 | 46 | 43% | -22.0% | -1.3 |  |
| weather_L0 | 0.12 | 34 | 32% | -34.5% | -1.6 |  |
| weather_L0 | 0.25 | 15 | 20% | -30.1% | -0.7 |  |
| weather | 0.02 | 87 | 46% | -12.1% | -0.8 |  |
| weather | 0.03 | 77 | 45% | -10.5% | -0.6 |  |
| weather | 0.05 | 62 | 45% | -6.5% | -0.3 |  |
| weather | 0.08 | 46 | 43% | -22.0% | -1.3 |  |
| weather | 0.12 | 34 | 32% | -34.5% | -1.6 |  |
| weather | 0.25 | 15 | 20% | -30.1% | -0.7 |  |

**Niches détectées** (labo contrefactuel, 14 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=2.69; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_crypto | 11 | +9.9% | +12.9% | +1.3 |
| explore_equity | 7 | +9.2% | +54.0% | +5.9 |
| explore_weather | 24 | +12.2% | +2.2% | +0.2 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the price of Bitcoin be between $50,000 and $52,000 on December 10? | YES | $2.00 | 0.12 | $5.39 | 12-10 | exploration crypto edge +0.242 |
| Will the price of Ethereum be above $1,600 on December 10? | YES | $2.00 | 0.15 | $0.89 | 12-10 | exploration crypto edge +0.198 |
| Will the price of Bitcoin be between $38,000 and $40,000 on December 12? | YES | $2.00 | 0.12 | $0.09 | 12-12 | exploration crypto edge +0.191 |
| Will the price of Ethereum be above $1,400 on December 11? | YES | $2.00 | 0.65 | $2.60 | 12-11 | exploration crypto edge +0.096 |
| Will the price of Ethereum be between $1,400 and $1,500 on December 11? | YES | $2.00 | 0.32 | $2.41 | 12-11 | exploration crypto edge +0.249 |
| Will the price of Ethereum be between $1,500 and $1,600 on December 12? | YES | $2.00 | 0.21 | $2.79 | 12-12 | exploration crypto edge +0.189 |
| Will the price of Bitcoin be between $44,000 and $46,000 on December 13? | YES | $2.00 | 0.18 | $0.80 | 12-13 | exploration crypto edge +0.240 |
| Will the price of Bitcoin be above $54,000 on December 13? | YES | $2.00 | 0.12 | $1.76 | 12-13 | exploration crypto edge +0.142 |
| Will the price of Ethereum be between $1,300 and $1,400 on December 14? | YES | $2.00 | 0.26 | $1.18 | 12-14 | exploration crypto edge +0.250 |
| Will the price of Bitcoin be between $42,000 and $44,000 on December 14? | YES | $2.00 | 0.14 | $0.59 | 12-14 | exploration crypto edge +0.204 |
| Will the highest temperature in Paris be 12°C on December 9? | NO | $2.00 | 0.44 | $0.00 | 12-09 | exploration weather edge +0.307 |
| Will the highest temperature in Warsaw be 1°C on December 9? | NO | $2.00 | 0.26 | $0.01 | 12-09 | exploration weather edge +0.255 |
| Will the highest temperature in Ankara be -1°C on December 9? | NO | $2.00 | 0.71 | $0.00 | 12-09 | exploration weather edge +0.183 |
| Will the highest temperature in London be 12°C on December 9? | NO | $2.00 | 0.39 | $5.19 | 12-09 | exploration weather edge +0.149 |
| Will the price of Bitcoin be above $50,000 on December 15? | NO | $2.00 | 0.44 | $2.25 | 12-15 | exploration crypto edge +0.161 |
