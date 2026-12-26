# Dashboard Microservice

Lecture CQRS de l'application e-commerce : le service consomme les événements Kafka, les
enregistre dans sa propre base PostgreSQL (Read Model) et les expose en REST.

- Image Docker : `amalguerdani/dashboard-service:lab8`
- Technologies : Python, FastAPI, Kafka, PostgreSQL, Docker

## Données affichées

- Stock par produit et stock faible (moins de 10)
- Commandes par statut
- Chiffre d'affaires payé
- Expéditions par statut

Les données sont cohérentes à terme : un léger retard est possible.

## Endpoints (port 8088)

| Méthode | Endpoint | Rôle |
|---|---|---|
| GET | `/api/dashboard` | données agrégées |
| GET | `/health` | état du service |

## Configuration

| Variable | Rôle |
|---|---|
| `DATABASE_URL` | base PostgreSQL du Read Model (obligatoire) |
| `KAFKA_BOOTSTRAP_SERVERS` | adresse de Kafka (défaut : `localhost:9092`) |
| `KAFKA_TOPIC` | topic (défaut : `ecommerce-events`) |

## Lancer

Le système complet (Kafka, base et services qui publient les événements) se lance avec le
`compose.yaml` du
[dépôt d'équipe](https://github.com/DOUAEM449/MSOA-E-com-Microservices) :

```bash
docker compose -f compose.yaml -f compose.build.yaml up -d --build inventory orders dashboard
```

## Événements consommés

`StockChanged`, `OrderCreated`, `OrderStatusChanged`, `PaymentCompleted`,
`ShipmentStatusChanged`. Un événement reçu deux fois n'est appliqué qu'une fois.
