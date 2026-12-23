# Kafka Node Microservices

[![CI](https://github.com/AdnapEngineering/kafka-node-microservices/actions/workflows/ci.yml/badge.svg)](https://github.com/AdnapEngineering/kafka-node-microservices/actions/workflows/ci.yml)

Two small Node.js services that talk through Kafka instead of calling each other. One takes orders over HTTP, and the other picks each order up from Kafka and logs a notification for it. I built it to learn event-driven services, so it's kept small enough to read in one sitting.

## How it works

```
POST /orders ──▶  order-service  ──order-created──▶  Kafka  ──▶  notification-service  ──▶  log
```

- **Order service** (`order-service/server.ts`): an Express API. It gives each order an ID, publishes an `order-created` event and answers `201` once Kafka has the event, or `500` if it can't publish it.
- **Notification service** (`notification-service/worker.ts`): a worker with no HTTP port. It reads `order-created` as part of the `notification-service-group` consumer group and logs each order. The first time it runs it starts from the oldest event, and after that from where it left off, so orders placed while it's down aren't missed.
- **Shared** (`shared/`): the Kafka client settings, and a script that creates the topic.

A few details worth a look:

- **Events are keyed by order ID.** The topic has two partitions, and Kafka keeps events with the same key in order. Each order has one event today, but later ones for the same order would arrive in order too.
- **Topics are created on purpose.** Automatic creation is off, so a misspelled topic name fails instead of quietly making a new topic.
- **Start order is enforced.** Docker Compose waits for Kafka to be healthy, then creates the topic, then starts the services.
- **Services shut down cleanly.** Both disconnect from Kafka on Ctrl+C and on `docker compose down`.

**Built with** Node.js, TypeScript, Express, KafkaJS, Kafka 4.1 (one node, no ZooKeeper) and Docker Compose.

## Run it

You need Docker. This starts Kafka, creates the topic and starts both services:

```bash
docker compose up --build
```

Then place an order from another terminal:

```bash
curl -X POST http://localhost:3000/orders \
  -H 'Content-Type: application/json' \
  -d '{"customerId":"c-1","items":[{"sku":"ABC-1","qty":1}],"total":9.99}'
```

The `notification-service` log shows the order arriving. `./scripts/smoke-test.sh` does the same check for you against the running services.

### Without Docker for the services

To work on the code with live reload, run only Kafka in Docker. You need Node 24, the version CI uses.

```bash
docker compose up -d --wait kafka
npm install
npm run init:topic          # create the topic; safe to run again
npm run dev:order           # in one terminal
npm run dev:notification    # in another
```

The `TimeoutNegativeWarning` that Node may print comes from KafkaJS, and orders still go through. `docker compose down` stops Kafka when you're done.

No settings are needed. To change the defaults, put any of these in a `.env` file, which git ignores:

| Variable             | Default          | What it sets                          |
| -------------------- | ---------------- | ------------------------------------- |
| `KAFKA_BROKER`       | `localhost:9092` | Where Kafka is                        |
| `KAFKA_CLIENT_ID`    | `kafkajs`        | The name the services give to Kafka   |
| `ORDER_SERVICE_PORT` | `3000`           | The port the order service listens on |

| Command                | What it does                                     |
| ---------------------- | ------------------------------------------------ |
| `npm run typecheck`    | Type check                                       |
| `npm run build`        | Compiles to `dist/`, which the Docker image runs |
| `npm run format`       | Formats the code with Prettier                   |
| `npm run format:check` | Checks the formatting without changing it        |

## Tests

There are no unit tests. On every pull request and every push to `master`, GitHub Actions checks types and formatting, builds, then starts everything with Docker Compose, places an order and fails unless the notification service receives it from Kafka.

## What it leaves out

This is a learning project, not a starting point for production:

- Orders aren't checked or saved. Whatever is posted goes to Kafka as it is.
- The notification is only a log line.
- Kafka can deliver an event more than once, and the worker doesn't look for repeats.
- An event the worker can't read is retried and holds up the ones behind it, because there's no dead-letter topic to move it to.
