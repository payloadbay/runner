# Payload Bay Runner (development)

Outbound-only delivery to a private local receiver. The local service does not
need a public port: Payload Bay receives webhooks and the Runner claims work over
an outbound authenticated connection.

Tracking: [Core #18](https://github.com/payloadbay/payloadbay/issues/18).

**Unreleased development agent.** It matches the Core Runner transport (Core
pull request #19) and the Runner target kind for forwarding (Core issue #30). Neither
is in a published Core release. Do not point this prototype at production or treat it
as a general ngrok reverse proxy.

Node 22.23.5 or newer is required. No runtime dependency or install token is
required. Run `bun install` to install the development-only push hook;
`bun run check` runs the syntax checks and the tests with an 80% line and function
coverage minimum, and matches the hook and CI.

## Run

Configuration is environment only. The server URL, local target and credential are
never command-line arguments, and none of them is written to logs.

| Variable                          | Required | Default | Meaning                                                                                               |
| --------------------------------- | -------- | ------- | ----------------------------------------------------------------------------------------------------- |
| `PAYLOADBAY_URL`                  | yes      |         | Payload Bay HTTPS origin, no path. Plain HTTP is accepted only on loopback, for development.          |
| `PAYLOADBAY_RUNNER_TARGET`        | yes      |         | The local HTTP(S) URL deliveries are sent to. The server can never change it.                         |
| `PAYLOADBAY_RUNNER_TOKEN`         | yes      |         | Runner credential (`pabr_...`) from Core. Keep it in local secret storage.                            |
| `PAYLOADBAY_RUNNER_POLL_INTERVAL_MS` | no    | 2000    | Pause between polls while idle (250 to 60000). Keep it well under Core's presence window, see below. |
| `PAYLOADBAY_RUNNER_TIMEOUT_MS`    | no       | 15000   | Longest wait for the local receiver (1000 to 60000), further bounded by the lease.                    |
| `PAYLOADBAY_RUNNER_MAX_BACKOFF_MS` | no      | 30000   | Cap on the reconnect backoff after transport failures (1000 to 300000).                               |
| `PAYLOADBAY_RUNNER_GRACE_MS`      | no       | 10000   | How long a delivery in flight may finish after a stop signal (0 to 120000).                           |

```sh
export PAYLOADBAY_URL=https://payloadbay.example
export PAYLOADBAY_RUNNER_TARGET=http://localhost:3000/webhooks
export PAYLOADBAY_RUNNER_TOKEN=...   # from your secret store
bun run start
```

## Behavior

- **Polling is the connection.** The Runner calls `POST /api/v1/runner/claim`
  repeatedly. An idle poll returns 204 and is the heartbeat: a Runner target in
  Core is healthy only while its Runner keeps polling. When a delivery is waiting
  the Runner takes it and immediately polls again, so a backlog drains without the
  idle pause.
- **Reconnect.** A failed poll or acknowledgement is retried with exponential
  backoff and full jitter (starting at the poll interval, capped at
  `PAYLOADBAY_RUNNER_MAX_BACKOFF_MS`) and the delay resets after any success. A
  rejected credential (401 or 403, for example after revocation) is permanent: the
  Runner stops with exit code 1 instead of retrying.
- **Graceful shutdown.** On `SIGINT` or `SIGTERM` the Runner stops claiming new
  work, lets the delivery in flight finish and report (up to
  `PAYLOADBAY_RUNNER_GRACE_MS`) and exits 0. If the receiver is still busy after the
  grace period the delivery is cancelled and never reported as a success; its lease
  expires and Core redelivers or fails over. A second signal exits immediately
  with code 130.
- **Bytes and redirects.** Original request bytes go to the fixed target, local
  redirects are not followed and up to 64 KiB of the response is reported. Larger
  responses are reported as a delivery failure. The server cannot select the
  target, and `host` and hop-by-hop headers are dropped.
- **At least once.** If the receiver acted but the acknowledgement was lost, a
  later lease may deliver again. Receivers should deduplicate on
  `x-payloadbay-delivery-id`; this is at-least-once transport, never exactly-once.

## Protocol

`POST /api/v1/runner/claim` with `Authorization: Bearer <token>` returns 204 when
idle, or a bounded JSON delivery with `id`, `leaseToken`, `leaseExpiresAt`,
`method`, `headers`, `bodyBase64` and a stable `idempotencyKey` shared across
retries of the same logical send. `POST /api/v1/runner/deliveries/:id/complete`
reports the lease and a bounded response (`status`, `bodyBase64`, `contentType`) or
`{ "networkError": "local_delivery_failed" }`. Acknowledgements are fenced by the
lease: an expired, superseded or foreign lease is rejected.

The same two endpoints serve a credential created for a Core destination and one
created for a Runner target in a forwarding target group; the agent cannot tell
them apart and needs no configuration for either. See the Core documentation for
creating the credential and for health and failover behavior.

## Layout

- `src/agent.mjs` validates configuration and performs one claim, local delivery
  and acknowledgement (`runOnce`).
- `src/loop.mjs` is the polling loop with backoff and graceful stop (`runLoop`).
- `src/cli.mjs` is the entry point and signal handling.
- `tests/` use real local HTTP servers for Core and the receiver.
