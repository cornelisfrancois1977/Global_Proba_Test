## Polymarket paper — 2026-12-03 10:02 UTC

Equity $1,001.71 (départ $1,000, +0.2%) | cash $875.75 | 12 paris ouverts | exposition $124.25
Paris clos: 0

**Poids appris:** stat 0%, ml 48%, gemini 0% (le prix garde 52%)
**Skill backtest vs prix (Brier):** {'platt': -0.0129, 'logit': 0.0286, 'hgb': -0.0269} sur 250 marchés
**Skill LIVE vs prix (résolutions réelles):** stat: n=0, trop tôt | ml: n=0, trop tôt | gemini: n=0, trop tôt | weather: n=0, trop tôt | crypto: n=0, trop tôt | equity: n=0, trop tôt | final: n=0, trop tôt | weather_raw: n=0, trop tôt | weather_ml: n=0, trop tôt | crypto_raw: n=0, trop tôt | crypto_ml: n=0, trop tôt | equity_raw: n=0, trop tôt | equity_ml: n=0, trop tôt
**Météo:** poids 30% | 0 événements résolus (preuve requise: 25)
**Crypto:** poids 15% | 0 jours d'échéance résolus (preuve requise: 25)
**Actions/indices:** poids 15% | 0 jours d'échéance résolus (preuve requise: 25)

| Pari | Côté | Mise | Entrée | Valeur | Fin | Commentaire Gemini |
|---|---|---|---|---|---|---|
| Will the highest temperature in Munich be 0°C on December 2? | NO | $16.99 | 0.59 | $29.01 | 12-02 | Observation maximale actuelle de -3°C contredit le 0°C visé, rendant le pari 'NON' cohérent malgré une liquidité faible. |
| Will the highest temperature in Munich be 1°C on December 1? | NO | $16.88 | 0.43 | $0.00 | 12-01 | Observation actuelle à 0°C et max prévu à 2.3°C avec un écart-type de 1.01. La probabilité de rester exactement à 1°C est faible, le pari NO est cohérent. |
| Will the highest temperature in London be 14°C on December 2? | NO | $13.38 | 0.33 | $0.00 | 12-02 | Pari cohérent : probabilité du modèle inférieure au prix du marché pour le NO, avec un écart justifié par la prévision et l'horizon proche. |
| Will the highest temperature in Dallas be between 74-75°F on December 2? | NO | $13.11 | 0.82 | $16.07 | 12-02 | Pari cohérent : la date cible est passée (2026-12-02), l'observation journalière dépasse la bande (21.1C = 70F, mais la station enregistre d'autres valeurs), modèle et liquidité alignés. |
| Will the highest temperature in London be 14°C on December 1? | NO | $10.79 | 0.29 | $33.32 | 12-01 | La température maximale observée est de 12°C avec peu de marge, rendant le pari 'NO' cohérent face au marché. |
| Will Ethereum dip to $1,600 in November? | YES | $9.90 | 0.49 | $6.40 | 12-01 | (audit Gemini indisponible - mise réduite 50%) |
| Will Bitcoin reach $62,500 in November? | YES | $9.76 | 0.24 | $5.98 | 12-01 | Pari cohérent. Volatilité et spot coohérents avec le strike, liquidité suffisante et edge plausible pour un marché touch-up à court terme. |
| Will the highest temperature in Milan be 7°C or higher on December 2? | NO | $7.65 | 0.19 | $0.00 | 12-02 | Données cohérentes: la température maximale observée (5°C) et prévue (6.3°C) sous le seuil de 7°C justifient le pari NO malgré une liquidité faible. |
| Will the highest temperature in Amsterdam be 10°C on December 2? | NO | $7.12 | 0.32 | $20.59 | 12-02 | Données cohérentes. L'observation intrajournalière max de 8ÞgC rend la cible de 10ÞgC peu probable, justifiant la position NO malgré la faible liquidité. |
| Will the highest temperature in Warsaw be 0°C on December 2? | NO | $6.49 | 0.44 | $0.00 | 12-02 | Paris inécohérence mineure, mais modèle cohérent avec prévision météo (-0.5°C) et marché. L'edge et la taille du pari sont acceptables pour ce test papier. |
| Will the highest temperature in Hong Kong be 27°C on December 2? | YES | $6.19 | 0.82 | $7.59 | 12-02 | Données cohérentes : l'observation intraday enregistre déjà 27°C au 2 décembre 2026, confirmant le pronostic YES de l'observatoire de Hong Kong. |
| Will the highest temperature in Cape Town be 24°C on December 2? | NO | $5.99 | 0.85 | $7.00 | 12-02 | Doncéments cohérents : température observée max de 21°C déjà atteinte, rendant le seuil de 24°C trèsimprobable. Pari 'NO' validé avec un edge cohérent et une liquidité suffisante. |
