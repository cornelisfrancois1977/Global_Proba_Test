## Polymarket paper — 2026-12-06 14:02 UTC

Equity $992.60 (départ $1,000, -0.7%) | cash $952.41 | 21 paris ouverts | exposition $44.71
Paris clos: 13 | taux de réussite 54% | ROI sur mises -2.0%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -68.9% (n=500) | crypto: -65.8% (n=352) | equity: +4.6% (n=8) | final: -1.0% (n=500) | weather_raw: n=0, trop tôt | weather_ml: n=0, trop tôt | crypto_raw: n=0, trop tôt | crypto_ml: n=0, trop tôt | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 240 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.80, ZSQD -0.0/x0.95, EHAM -0.1/x0.81, EFHK +0.2/x0.81, KDAL +0.2/x0.99, RJTT +0.1/x0.86, EPWA +0.3/x0.83, WSSS +0.5/x0.96, WMKK +0.2/x0.88, NZWN +0.9/x1.06, VILK -0.1/x0.79, LTAC +0.2/x0.95, MPMG +0.2/x0.89, KORD +0.2/x0.94, LLBG +0.0/x0.91, RCSS +0.7/x1.00, KSFO +0.1/x0.84, KHOU +0.4/x1.04, ZGSZ +0.1/x0.96, ZSPD +0.4/x1.03, KAUS +0.3/x0.91, KMIA +0.5/x0.93, KDEN -0.1/x1.04, EGLC +0.1/x0.79, OEJN +0.4/x0.86, ZUUU +0.1/x1.12, ZUCK +0.1/x0.95, SAEZ +0.1/x1.00, ZGGG +0.2/x1.07, ZHHH +0.1/x1.20, RKPK -0.1/x1.35, VHHH +0.2/x0.93, KSEA +0.2/x0.84, LFPB +0.2/x1.07, OPKC +0.3/x0.90, SBGR -0.0/x0.82, RKSI +0.2/x0.86, ZBAA +0.5/x0.95, EDDM -0.7/x0.91, LTFM -0.1/x0.85, CYYZ +0.3/x0.87, KLGA +0.2/x0.84, UUWW -0.0/x0.91, FACT +0.1/x0.84, MMMX +0.0/x0.82, LIMC +0.4/x0.90, KATL +0.2/x0.92, LEMD -0.6/x1.21, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (2674 marchés, 8 dates) | crypto: ombre (352 marchés, 7 dates) | equity: ombre (8 marchés, 1 dates)
**Crypto:** poids 0% | 7 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 30% | 1 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 0 clos
Exploration ouverte: 21 paris, $44.71 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=1, ROI +9.4% | 0.05-0.10: n=5, ROI +11.5% | >=0.10: n=7, ROI -11.2%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 17 | 35% | -23.8% | -0.6 |  |
| final | 0.03 | 14 | 43% | -7.5% | -0.2 |  |
| final | 0.05 | 8 | 50% | +32.0% | 0.4 | ⚡ SIGNAL (n=8/30, t=0.4/1.0) |
| final | 0.08 | 5 | 40% | -37.0% | -0.9 |  |
| final | 0.12 | 2 | 50% | -33.3% | -0.5 |  |
| weather_L0 | 0.02 | 25 | 36% | -31.1% | -1.2 |  |
| weather_L0 | 0.03 | 24 | 33% | -32.5% | -1.2 |  |
| weather_L0 | 0.05 | 23 | 30% | -35.2% | -1.2 |  |
| weather_L0 | 0.08 | 16 | 31% | -25.9% | -0.6 |  |
| weather_L0 | 0.12 | 14 | 29% | -24.6% | -0.5 |  |
| weather_L0 | 0.25 | 7 | 29% | +15.3% | 0.2 | ⚡ SIGNAL (n=7/30, t=0.2/1.0) |
| weather | 0.02 | 25 | 36% | -31.1% | -1.2 |  |
| weather | 0.03 | 24 | 33% | -32.5% | -1.2 |  |
| weather | 0.05 | 23 | 30% | -35.2% | -1.2 |  |
| weather | 0.08 | 16 | 31% | -25.9% | -0.6 |  |
| weather | 0.12 | 14 | 29% | -24.6% | -0.5 |  |
| weather | 0.25 | 7 | 29% | +15.3% | 0.2 | ⚡ SIGNAL (n=7/30, t=0.2/1.0) |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will NVIDIA (NVDA) close above $140 on December 7? | YES | $5.00 | 0.24 | $4.68 | 12-07 | exploration equity edge +0.192 |
| Will the price of Bitcoin be above $48,000 on December 7? | NO | $1.99 | 0.88 | $1.63 | 12-07 | exploration crypto edge +0.047 |
| Will the price of Bitcoin be above $48,000 on December 10? | NO | $1.99 | 0.80 | $1.60 | 12-10 | exploration crypto edge +0.042 |
| Will the price of Ethereum be above $1,200 on December 8? | YES | $1.99 | 0.85 | $2.10 | 12-08 | exploration crypto edge +0.046 |
| Will the highest temperature in Warsaw be 0°C on December 6? | NO | $1.99 | 0.59 | $0.03 | 12-06 | exploration weather edge +0.122 |
| Will the price of Bitcoin be above $40,000 on December 11? | YES | $1.99 | 0.73 | $2.22 | 12-11 | exploration crypto edge +0.047 |
| Will the price of Bitcoin be above $50,000 on December 8? | NO | $1.99 | 0.89 | $1.81 | 12-08 | exploration crypto edge +0.045 |
| Will the price of Ethereum be above $1,400 on December 6? | YES | $1.99 | 0.41 | $3.71 | 12-06 | exploration crypto edge +0.045 |
| Will the highest temperature in London be 9°C on December 6? | NO | $1.99 | 0.48 | $0.49 | 12-06 | exploration weather edge +0.220 |
| Will the highest temperature in Paris be 6°C on December 6? | YES | $1.99 | 0.12 | $3.29 | 12-06 | exploration weather edge +0.187 |
| Will the highest temperature in Seoul (Incheon) be 13°C on December 6? | YES | $1.99 | 0.24 | $0.06 | 12-06 | exploration weather edge +0.085 |
| Will the highest temperature in Munich be -3°C on December 6? | NO | $1.99 | 0.84 | $0.64 | 12-06 | exploration weather edge +0.150 |
| Will the highest temperature in Lucknow be 25°C on December 6? | NO | $1.99 | 0.82 | $2.44 | 12-06 | exploration weather edge +0.097 |
| Will the highest temperature in Tel Aviv be 17°C on December 6? | YES | $1.99 | 0.12 | $0.03 | 12-06 | exploration weather edge +0.063 |
| Will the highest temperature in Ankara be 2°C on December 6? | NO | $1.99 | 0.39 | $4.39 | 12-06 | exploration weather edge +0.062 |
