## Polymarket paper — 2026-12-05 22:01 UTC

Equity $997.12 (départ $1,000, -0.3%) | cash $997.12 | 0 paris ouverts | exposition $0.00
Paris clos: 13 | taux de réussite 54% | ROI sur mises -2.0%

**Poids appris:** stat 0%, ml 48%, gemini 10% (le prix garde 42%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: -116.8% (n=500) | crypto: -65.8% (n=352) | equity: +4.6% (n=8) | final: -0.3% (n=500) | weather_raw: n=0, trop tôt | weather_ml: n=0, trop tôt | crypto_raw: n=0, trop tôt | crypto_ml: n=0, trop tôt | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 0% | 209 événements résolus (preuve requise: 25) | biais °C / échelle sigma: KLAX +0.2/x0.83, ZSQD -0.0/x0.95, EHAM -0.0/x0.83, EFHK +0.1/x0.84, KDAL +0.1/x0.96, RJTT +0.1/x0.86, EPWA +0.2/x0.84, WSSS +0.5/x0.96, WMKK +0.2/x0.88, NZWN +0.8/x1.10, VILK -0.1/x0.82, LTAC +0.1/x0.86, MPMG +0.2/x0.93, KORD +0.1/x0.97, LLBG +0.2/x0.86, RCSS +0.7/x1.00, KSFO +0.0/x0.86, KHOU +0.4/x1.08, ZGSZ +0.1/x0.96, ZSPD +0.4/x1.03, KAUS +0.2/x0.89, KMIA +0.5/x0.97, KDEN +0.0/x1.02, EGLC +0.1/x0.81, OEJN +0.3/x0.88, ZUUU +0.1/x1.12, ZUCK +0.1/x0.95, SAEZ +0.2/x0.98, ZGGG +0.2/x1.07, ZHHH +0.1/x1.20, RKPK -0.1/x1.35, VHHH +0.2/x0.93, KSEA +0.2/x0.87, LFPB +0.2/x1.08, OPKC +0.3/x0.90, SBGR +0.0/x0.84, RKSI +0.2/x0.86, ZBAA +0.5/x0.95, EDDM -0.6/x0.94, LTFM -0.1/x0.88, CYYZ +0.2/x0.91, KLGA +0.2/x0.88, UUWW -0.0/x0.91, FACT +0.1/x0.85, MMMX +0.1/x0.86, LIMC +0.3/x0.93, KATL +0.1/x0.92, LEMD -0.3/x0.93, RPLL +0.2/x1.02
**ML familles (apprend puis agit si validé hors échantillon):** weather: ombre (2363 marchés, 7 dates) | crypto: ombre (352 marchés, 7 dates) | equity: ombre (8 marchés, 1 dates)
**Crypto:** poids 30% | 7 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 30% | 1 jours d'échéance résolus (preuve requise: 25)

**Livre principal:** 13 clos | réussite 54% | P&L $-2.87 | ROI -2.0%
**Livre exploration:** 0 clos
Exploration ouverte: 0 paris, $0.00 exposés
**ROI réalisé par edge d'entrée:** <0.05: n=1, ROI +9.4% | 0.05-0.10: n=5, ROI +11.5% | >=0.10: n=7, ROI -11.2%

**Laboratoire contrefactuel** (1$ par marché résolu, premier instantané, jusqu'au règlement; ✔ = n≥30, ROI≥3%, t≥1.0)

| Source | Edge ≥ | n | Réussite | ROI | t | |
|---|---|---|---|---|---|---|
| weather_L0 | 0.02 | 1 | 100% | +2.9% | n/a |  |
| weather | 0.02 | 1 | 100% | +2.9% | n/a |  |
