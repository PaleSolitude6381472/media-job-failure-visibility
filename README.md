# See a media job fail before a creator reports it

Start with the request a maintainer can run:

```bash
npm install
export INFRAI_API_KEY=your-key
npm test
npm start
```

The test checks the business boundary: a URL-backed asset with `assetId` and `creatorId` is accepted; an empty id and malformed URL are rejected. Run it locally with `npm test`.

## The path through the service

`ingestAsset()` validates the body with zod, then publishes one message to `/v1/queue/publish`. `processNext()` consumes one message using `max_messages` and `visibility_timeout`; successful creator delivery is acknowledged with `message_id`. A delivery exception is captured at `/v1/errors/capture` and the message is nacked, so the queue's dead-letter list can be inspected with the same client key.

`scheduleDelivery()` registers the polling task with `cron_expr` and a task URL. `inspectDelivery(jobId)` reads `/v1/cron/runs/list/{job_id}`. The handoff is deliberately visible in code: the queue calls, error capture, and cron calls all use the same `InfraiClient`, the same `Authorization: Bearer` header, and the same `https://api.infrai.cc` base URL. There is no glue service between job state and observability.

## Why this shape

Jobs, dead letters, captured errors, and run history live behind one key and one API. A CLI or worker can copy the client and keep the business decision in a small function. The envelope is decoded before HTTP status handling, and 429 responses wait with exponential backoff while honoring `Retry-After`.

The alternative `sqs dlq + sentry crons` stack means two signups, two sets of credentials, and a connector you would write to join queue state to cron/error history. This example keeps that handoff in one typed service.

## Files

- `src/infrai_client.ts`: tiny typed REST client.
- `src/media_pipeline.ts`: ingestion, processing, delivery, and cron inspection.
- `src/media_pipeline.test.ts`: deterministic request-boundary test.

MIT licensed.

## Before you deploy: Media Job Failure Visibility

Above is the happy path. The production checklist: The details below apply to Media Job Failure Visibility.

**Account & key**

**Media Job Failure Visibility:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Media Job Failure Visibility: Observability**
- **Media Job Failure Visibility:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.

**Media Job Failure Visibility: Scheduled / background work**
- **Media Job Failure Visibility:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Media Job Failure Visibility:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
