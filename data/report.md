## Polymarket paper — 2026-12-07 00:01 UTC

Equity $1,007.85 (départ $1,000, +0.8%) | cash $956.49 | 27 paris ouverts | exposition $56.78
Paris clos: 21 | taux de réussite 57% | ROI sur mises +8.3%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -100.3% (n=500) | crypto: -49.0% (n=396) | equity: +4.6% (n=8) | final: -1.4% (n=500) | weather_raw: -297796.3% (n=47) | weather_ml: -251.3% (n=47) | crypto_raw: n=0, trop tôt | crypto_ml: n=0, trop tôt | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 263 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.80, ZSQD -0.0/x0.95, EHAM -0.1/x0.81, EFHK +0.1/x0.78, KDAL +0.2/x0.99, RJTT +0.1/x0.83, EPWA +0.2/x0.85, WSSS +0.5/x0.92, WMKK +0.2/x0.88, NZWN +0.9/x1.06, VILK -0.1/x0.77, LTAC +0.2/x0.94, MPMG +0.2/x0.89, KORD +0.2/x0.94, LLBG +0.1/x0.91, RCSS +0.7/x0.96, KSFO +0.1/x0.84, KHOU +0.4/x1.04, ZGSZ +0.0/x0.93, ZSPD +0.5/x1.06, KAUS +0.3/x0.91, KMIA +0.5/x0.93, KDEN -0.1/x1.04, EGLC +0.1/x0.79, OEJN +0.4/x0.85, ZUUU +0.1/x1.09, ZUCK +0.1/x0.92, SAEZ +0.1/x1.00, ZGGG +0.2/x1.07, ZHHH +0.0/x1.17, RKPK +0.1/x1.42, VHHH +0.2/x0.93, KSEA +0.2/x0.84, LFPB +0.1/x1.04, OPKC +0.3/x0.87, SBGR -0.0/x0.82, RKSI +0.2/x0.84, ZBAA +0.5/x0.92, EDDM -0.7/x0.91, LTFM -0.1/x0.82, CYYZ +0.3/x0.87, KLGA +0.2/x0.84, UUWW +0.0/x0.88, FACT +0.1/x0.82, MMMX +0.0/x0.82, LIMC +0.4/x0.90, KATL +0.2/x0.92, LEMD -0.5/x1.23, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ACTIF (2927 marchés, 8 dates) | crypto: ACTIF (396 marchés, 8 dates) | equity: ombre (8 marchés, 1 dates)
**Crypto:** poids 0% | 8 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 30% | 1 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 8 clos | réussite 62% | P&L $+16.14 | ROI +101.5%
Exploration ouverte: 27 paris, $56.78 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=2, ROI +21.9% | 0.05-0.10: n=10, ROI +43.4% | >=0.10: n=9, ROI -15.2%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ VALIDÉ = n≥30, ROI≥3%, t≥1.0; ⚡ SIGNAL = ROI≥15%, n≥5, edge≥0.12)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| final | 0.02 | 17 | 35% | -23.8% | -0.6 |  |
| final | 0.03 | 14 | 43% | -7.5% | -0.2 |  |
| final | 0.05 | 8 | 50% | +32.0% | 0.4 |  |
| final | 0.08 | 5 | 40% | -37.0% | -0.9 |  |
| final | 0.12 | 2 | 50% | -33.3% | -0.5 |  |
| weather_L0 | 0.02 | 41 | 44% | -2.2% | -0.1 |  |
| weather_L0 | 0.03 | 38 | 42% | +0.1% | 0.0 |  |
| weather_L0 | 0.05 | 34 | 35% | -10.1% | -0.3 |  |
| weather_L0 | 0.08 | 25 | 32% | -35.1% | -1.3 |  |
| weather_L0 | 0.12 | 19 | 21% | -44.4% | -1.3 |  |
| weather_L0 | 0.25 | 9 | 22% | -10.4% | -0.1 |  |
| weather | 0.02 | 41 | 44% | -2.2% | -0.1 |  |
| weather | 0.03 | 38 | 42% | +0.1% | 0.0 |  |
| weather | 0.05 | 34 | 35% | -10.1% | -0.3 |  |
| weather | 0.08 | 25 | 32% | -35.1% | -1.3 |  |
| weather | 0.12 | 19 | 21% | -44.4% | -1.3 |  |
| weather | 0.25 | 9 | 22% | -10.4% | -0.1 |  |

**Niches détectées** (labo contrefactuel, 0 cellules évaluées; ROI par $ au prix d'achat; confiance corrigée des tests multiples z=1.64; 2 moitiés chronologiques positives requises)

Aucune niche ne passe encore les seuils (normal tant que n est faible: il faut ≥15 événements par cellule).

**Edge prédit vs ROI réalisé** (paris réels; ratio < 0 = le modèle voit un avantage qui n'existe pas):

| Famille | n | Edge moyen prédit | ROI réalisé | Ratio |
|---|---|---|---|---|
| explore_weather | 6 | +10.3% | +108.6% | +10.6 |
| weather | 10 | +9.5% | +14.3% | +1.5 |

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will NVIDIA (NVDA) close above $140 on December 7? | YES | $5.00 | 0.24 | $10.00 | 12-07 | exploration equity edge +0.192 |
| Will the price of Ethereum be above $1,500 on December 9? | YES | $2.00 | 0.33 | $1.66 | 12-09 | exploration crypto edge +0.244 |
| Will the price of Bitcoin be between $50,000 and $52,000 on December 10? | YES | $2.00 | 0.12 | $1.57 | 12-10 | exploration crypto edge +0.242 |
| Will the price of Ethereum be between $1,600 and $1,700 on December 9? | YES | $2.00 | 0.11 | $0.38 | 12-09 | exploration crypto edge +0.199 |
| Will the price of Ethereum be above $1,600 on December 10? | YES | $2.00 | 0.15 | $1.42 | 12-10 | exploration crypto edge +0.198 |
| Will the price of Bitcoin be above $52,000 on December 9? | YES | $2.00 | 0.13 | $1.70 | 12-09 | exploration crypto edge +0.197 |
| Will the price of Bitcoin be between $38,000 and $40,000 on December 12? | YES | $2.00 | 0.12 | $1.04 | 12-12 | exploration crypto edge +0.191 |
| Will the price of Ethereum be above $1,400 on December 11? | YES | $2.00 | 0.65 | $1.77 | 12-11 | exploration crypto edge +0.096 |
| Will the price of Ethereum be between $1,400 and $1,500 on December 11? | YES | $2.00 | 0.32 | $1.59 | 12-11 | exploration crypto edge +0.249 |
| Will Tesla (TSLA) close above $400 on December 7? | NO | $2.00 | 0.16 | $0.65 | 12-07 | exploration equity edge +0.082 |
| Will the highest temperature in New York City be between 54-55°F on December 6? | NO | $2.00 | 0.59 | $1.44 | 12-06 | exploration weather edge +0.285 |
| S&P 500 (SPY) closes above $720 on December 7? | YES | $2.00 | 0.86 | $1.99 | 12-07 | exploration equity edge +0.130 |
| Will Google (GOOGL) close above $280 on December 7? | NO | $2.00 | 0.19 | $0.72 | 12-07 | exploration equity edge +0.065 |
| Will the price of Bitcoin be above $48,000 on December 7? | NO | $1.99 | 0.88 | $1.62 | 12-07 | exploration crypto edge +0.047 |
| Will the price of Bitcoin be above $48,000 on December 10? | NO | $1.99 | 0.80 | $1.58 | 12-10 | exploration crypto edge +0.042 |
