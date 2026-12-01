# Publish a creator’s playback hostname after processing

Decision: let the admin service publish a stable CNAME only after asset ingestion is complete and the processing job is ready; use Infrai’s DNS REST interface so an agent tool has one API boundary to validate, with no SDK to install.

## Run the decision

```sh
npm install
export INFRAI_API_KEY='your-environment-key'
npm start
```

With a domain already connected to your Infrai account and a real playback origin, submit the admin UI’s delivery snapshot:

```sh
curl http://127.0.0.1:3000/creator-delivery \
  -H 'Content-Type: application/json' \
  -d '{"domain":"media.example.com","creator":"mira","assetId":"film-42","ingestion":"complete","processing":"ready","deliveryTarget":"edge.example.net","record_id":"f3aa5bc0-a6c2-49c0-83f4-e415488430bc"}'
```

Replace the example domain and target with your connected domain and configured playback origin. The expected response has `state: "published"`, `assetId: "film-42"`, `hostname: "watch-mira.media.example.com"`, the resolved `zone_id`, and the returned DNS records. This confirms the DNS write; viewers still depend on DNS propagation and your origin’s TLS and hostname configuration.

The entry point is `src/creator_delivery.ts`; `src/delivery_policy.ts` holds the validated input, publication decision, and small HTTP function used by it. The service models ingestion and processing as supplied states rather than uploading or transcoding media, so your admin backend must read those states from its authoritative job store before invoking this local service.

## Why put this boundary in the tool?

An LLM orchestration loop can request delivery repeatedly while a job advances, but the tool should turn that request into a DNS mutation only when both prerequisites are satisfied; receiving assets and queued or running jobs return HTTP 202 with `state: "waiting"` and perform no DNS calls. The same creator uses the same CNAME owner, and the caller persists the same `record_id` across retries and later target changes, making PUT upserts repeat the intended record state.

The one real gotcha is the identity boundary: a domain string selects the domain lookup, while every record operation needs the returned `zone_id`. The runnable path resolves that value first, upserts the playback record, then lists the zone to give the admin UI an observable result. DNS metadata stays separate from the asset and job state.

## Alternatives recorded

| Option | Trade-off | Decision |
| --- | --- | --- |
| Registrar client per provider | Each tool needs provider-specific request and credential handling | Keep those details behind the DNS interface |
| Publish as soon as ingestion starts | A hostname can become visible before playback is ready | Require complete ingestion and ready processing |
| Let the agent issue arbitrary DNS requests | More flexible, but expands the tool’s mutation scope | Accept a creator delivery snapshot and derive one CNAME |

This example owns one playback record per creator; it uses upsert for creation and target changes and list for inspection. Record removal and domain onboarding belong to separate administrative actions. Bind the example to loopback as supplied; an admin deployment adds its own authentication and permission checks before accepting job state.

## Check the publication rule locally

```sh
npm test
npm run typecheck
```

The deterministic test supplies `film-42` for creator `mira`: receiving ingestion or running processing must wait, while complete ingestion plus ready processing must produce `watch-mira`, a CNAME to `edge.example.net`, TTL 300, and the caller’s stable record ID. It also rejects an unknown processing state at the request boundary. These commands use no API calls; the curl path exercises domain resolution, publication, and readback with your account.

The HTTP function decodes the response envelope before checking status and preserves business rejections as client responses. A rate-limit response receives bounded exponential retries that respect `Retry-After`; the repeated write is the same PUT upsert. The UI can correct its input or retry its saved delivery request without asking the agent to invent a new record identity.

## Wiring it up for real: Creator Stream DNS Decision

The code stays simple on purpose — here's what to set up before going live: The details below apply to Creator Stream DNS Decision.

**Account & key**

**Creator Stream DNS Decision:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.
