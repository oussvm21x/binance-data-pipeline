# Binance Data Pipeline

Pipeline de données de bout en bout sur les marchés crypto : chargement de
l'historique par lots, flux Kafka, stockage PostgreSQL et Redis, tableau de
bord Streamlit.

Projet final du module *Bases de Données Relationnelles et NoSQL*,
Master 1 IASI, 2026-2027. Travail individuel : [@oussvm21x](https://github.com/oussvm21x).

## L'API utilisée : Binance Spot, données de marché publiques

| | |
|---|---|
| **Fournisseur** | Binance |
| **URL de base** | `https://data-api.binance.vision` |
| **Documentation** | https://developers.binance.com/en/docs/products/spot/faqs/market_data_only |
| **Authentification** | Aucune (endpoints publics, pas de clé d'API) |
| **Données** | Prix, volumes et bougies (klines) par paire de trading |
| **Données personnelles** | Aucune |

Endpoints utilisés :

| Usage | Endpoint |
|---|---|
| Historique par lots et flux | `GET /api/v3/klines` |
| Indicateurs (variation et volume sur 24 h) | `GET /api/v3/ticker/24hr` |
| Validation des symboles | `GET /api/v3/exchangeInfo` |

Pourquoi cette API :
- gratuite et bien documentée, sans clé ;
- historique interrogeable par dates (nécessaire pour le chargement par lots) ;
- données mises à jour en continu, ce qui permet de démontrer le flux ;
- aucune donnée personnelle.

- Limites de débit : l'API limite par adresse IP (et non par clé d'API) via un
  système de « poids » : chaque route a un poids, et les routes plus lourdes
  ou portant sur plusieurs symboles coûtent plus cher. Le poids consommé est
  indiqué dans l'en-tête `X-MBX-USED-WEIGHT-1M` de chaque réponse, et les
  limites en vigueur sont lisibles via `/api/v3/exchangeInfo`.
- Dépassement : réponse HTTP 429 ; il faut ralentir. En cas de violations
  répétées, l'IP est bannie automatiquement (HTTP 418), pour une durée allant
  de 2 minutes à 3 jours. Les réponses 429 et 418 contiennent un en-tête
  `Retry-After` (secondes à attendre).
- Notre gestion : le producteur et le chargement par lots lisent `Retry-After`
  et attendent avant de réessayer, avec un nombre maximal de tentatives et un
  délai maximal par requête (timeout). Les erreurs 5xx sont réessayées avec
  attente croissante.
