# 0003: Use Redis Streams as the Local Event Bus

## What

Use Redis (`redis:7-alpine`) with Redis Streams as the local asynchronous event bus between `claims_api`, `ingestion`, `agent`, and `metering`, abstracted behind `libs/claimlens_common/src/claimlens_common/events/bus.py`.

## Why

- Lightweight, fast, and runs in a single small Docker container alongside Postgres.
- Supports consumer groups, acknowledgments, and replay semantics similar to production message brokers.
- Keeps domain handlers decoupled from the transport via the `events/bus.py` interface and service `adapters/` (`redis_consumer.py` vs. `lambda_handler.py`).

## Alternatives

- **Kafka / Redpanda**: Richer partitioning and retention, but heavy RAM/CPU footprint for local development.
- **RabbitMQ**: Mature AMQP broker, but heavier than Redis and less aligned with serverless AWS event patterns (SQS/SNS/EventBridge).
- **Direct synchronous HTTP calls**: Simpler initially, but couples upload/API latency to slow OCR/STT/LLM processing and loses retry/backpressure guarantees.

## What Breaks If Swapped

- Only the transport adapter implementations (`libs/claimlens_common/src/claimlens_common/events/bus.py` and `services/*/src/*/adapters/redis_consumer.py`) should change, provided domain logic depends only on `EventEnvelope` and typed event contracts.
- Local `compose.yaml` healthchecks and connection environment variables (`REDIS_URL`) would be replaced by the new broker's configuration.

## Cost

- **Local**: \$0.00 (Docker container).

## AWS Equivalent

- **Amazon EventBridge** + **Amazon SQS** (or **AWS Lambda** event source mappings / **AWS Step Functions** for orchestrated workflows).
