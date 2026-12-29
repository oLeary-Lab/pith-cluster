# 0005. Add Open Notebook and its SurrealDB database

Status: accepted (staging)
Date: 2026-12-25

## Context

The cluster is a single-node k3s homelab. ADR-0001 established the layered edge
(Cloudflare Tunnel in front of Traefik) and the `<area>/<env>/<tier>/<component>`
layout; ADR-0003 established the `restricted` Pod Security profile, targeted
NetworkPolicies, and the PR validation gate. `linkding` is the reference
component for an app. We want to add Open Notebook
([lfnovo/open-notebook](https://github.com/lfnovo/open-notebook)), a self-hosted
NotebookLM alternative, reachable at `notai.olearylab.com`.

Facts that shape the response:

- Open Notebook is not a single container. Upstream ships a Compose file with two
  services: `open_notebook` (a Next.js frontend on `8502`, a FastAPI API on
  `5055`, and the background worker, all supervised by `supervisord` in one
  image) and `surrealdb` (SurrealDB on `8000`, RocksDB on disk). There is no
  official Helm chart or Kubernetes manifest upstream.
- The app holds credentials. It encrypts stored AI-provider API keys with a
  Fernet key derived from `OPEN_NOTEBOOK_ENCRYPTION_KEY`; losing or rotating that
  key makes saved keys undecryptable. It also holds research content (sources,
  notes, podcast audio).
- Authentication is a single shared password (`OPEN_NOTEBOOK_PASSWORD`); unset
  means authentication is off, and once a password is set CORS defaults to `*`.
- A reverse proxy only needs port `8502`: the Next.js server forwards `/api/*`
  to the API (`INTERNAL_API_URL`), so the API port need not be published.
- The published app image runs as root by default; SurrealDB's image runs as
  UID `65532`.
- Verified locally (2026-12-22) against the published images: both run as
  non-root with an owned data volume, and both tolerate
  `readOnlyRootFilesystem: true` given `emptyDir` mounts at `/tmp` and
  `/app/frontend/.next/cache`; `GET :5055/health` and `GET :8000/health` both
  answer 200.
- Node capacity: 15.34 GiB RAM, 8 CPU, ~904 GiB free disk. Existing memory
  requests are 980Mi (6%) and limits 5290Mi (33%).
- Upstream pins `surrealdb:v2` (currently 2.7.0); upstream SurrealDB is v4, but
  the app is built against 2.x.
- A partial copy of the linkding manifests exists at HEAD. It is not deployable
  (empty `image`/`containerPort`), the staging overlay's `kustomization.yaml` is
  empty, and CI's roots list does not yet name the overlay. This ADR records the
  decision that replaces that stub.

## Decision

1. **Layout follows `linkding`.** Reusable manifests live in
   `apps/base/open-notebook/`; environment manifests live in
   `apps/staging/open-notebook/`. The SurrealDB manifests live in the same
   component directory (it is exclusively this app's database) under
   `surrealdb-*` names. The currently empty staging `kustomization.yaml` is
   filled in.
2. **Two Deployments**, each `replicas: 1` with `strategy: Recreate` and one
   `ReadWriteOnce` PVC: the app at `/app/data` (10Gi) and the database at
   `/mydata` (5Gi). `Recreate` avoids a rolling update deadlocking on a RWO
   volume. The sizes carry headroom because k3s `local-path` volumes cannot be
   expanded in place.
3. **Both workloads meet the ADR-0003 `restricted` profile**, including
   `readOnlyRootFilesystem: true` (verified), with `emptyDir` mounts at `/tmp`
   and `/app/frontend/.next/cache`, `runAsNonRoot` with app UID/GID/`fsGroup`
   `1000` and database UID/GID/`fsGroup` `65532`,
   `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`,
   `seccompProfile: RuntimeDefault`, `automountServiceAccountToken: false`, and
   resource requests/limits. The app gets a 4Gi memory limit and no CPU limit;
   the database gets 512Mi. Sizing: the node has 15.34 GiB with 33% of limits
   already committed, so adding 4.5 GiB of limits leaves ~5.7 GiB worst-case
   headroom.
4. **Probes are `exec`, not `httpGet`.** An `exec` probe runs inside the
   container and is unaffected by the pod's own ingress NetworkPolicy, which
   under k3s's network-policy controller can otherwise block kubelet probe
   traffic (ADR-0003 records this hazard). The app uses
   `exec curl -sf http://localhost:5055/health` for readiness and liveness.
   SurrealDB's image is distroless (no shell or `curl`), so it gets no probe.
5. **Secrets and config are split by sensitivity.** One SOPS-encrypted Secret,
   `open-notebook-dotenv`, holds `OPEN_NOTEBOOK_ENCRYPTION_KEY`,
   `OPEN_NOTEBOOK_PASSWORD`, `SURREAL_USER` and `SURREAL_PASSWORD`; the database
   container maps its `SURREAL_USER`/`SURREAL_PASS` from the same two keys via
   `secretKeyRef`, so the credentials are defined once. Non-secret,
   host-specific values (`API_URL`, `CORS_ORIGINS`) live in a staging ConfigMap,
   `open-notebook-config`; the base Deployment `envFrom`s both by name, so no
   environment hostname leaks into base (ADR-0001 Rejected #1).
6. **Only port `8502` is published.** The Service and Ingress expose `8502`; the
   API on `5055` stays pod-local and is reached through the Next.js `/api/*`
   proxy. `API_URL` is `https://notai.olearylab.com` (no `/api` suffix) and
   `CORS_ORIGINS` is the same origin.
7. **NetworkPolicy is targeted**, in the base tier next to the workloads. The
   app allows ingress only from the `traefik` namespace on TCP/8502, and egress
   to DNS, to the SurrealDB pod on TCP/8000, and to the public internet on
   TCP/80 and 443 with the pod, service, link-local and loopback CIDRs excluded.
   SurrealDB allows ingress only from the app pod on TCP/8000, and egress DNS
   only.
8. **The app is private.** `notai.olearylab.com` is added to the Cloudflare
   Tunnel ingress allowlist and gets an Ingress `host` rule, but the tunnel entry
   does not go live until a Cloudflare Access policy exists, per ADR-0001. The
   app's own password is set as well, so access requires both the edge identity
   gate and the app password.
9. **Images are pinned by `tag@sha256`** under the repo's 14-day release-age
   floor: `lfnovo/open_notebook:1.16.0@sha256:c68615cc01ce2c6fc1b57ef368e114bd9dc7eff8ff555f3100e3e9986dc356a6`
   and
   `surrealdb/surrealdb:v2.7.0@sha256:e5d7387e3727bbe2f7cd6d869e48cd34777272258572ead37c9656b25f745723`.
   The explicit `v2.7.0` (not the floating `v2` or `v1-latest`) lets Renovate
   track patches; the app requires SurrealDB 2.x.
10. **CI covers the overlay.** `apps/staging/open-notebook` is added to the
    `validate` workflow's `roots` list, because `apps/staging` resolves to both
    app overlays.

## Consequences

1. The cluster gains a second credential-bearing app and its first stateful
   database. The encryption key is un-rotatable by design: it must be backed up
   with the database, or stored provider keys are lost.
2. Storage is on k3s `local-path`, which cannot be expanded in place. The
   10Gi/5Gi sizes were chosen with headroom; growing later means a new PVC and a
   data copy.
3. `readOnlyRootFilesystem` holds only because the optional heavy runtimes are
   disabled (Deferred #3). Enabling them requires a writable root filesystem or
   a derived image.
4. The app is unreachable from the internet except through Cloudflare Access.
   The in-cluster caveat from ADR-0001 Consequence #5 still applies: any pod or
   `port-forward` can send `Host: notai.olearylab.com` to the Traefik Service.
5. No backup or monitoring is added here (Deferred #1, #2); the risks recorded
   for `linkding` apply equally.
6. Egress is coarse (ADR-0003 Consequence #3): `0.0.0.0/0` on 80/443 is required
   for AI providers, URL sources and the GitHub update check, and is not an
   exfiltration firewall.

## Rejected

1. **The single-container image.** Upstream's single-container variant is
   deprecated (removed in v2) and would still bundle SurrealDB and the app in one
   pod, complicating volume and probe design.
2. **A StatefulSet for SurrealDB.** Correct in general, but heavier than the
   repo's established single-instance Deployment+PVC shape; revisit if the
   database needs stable identity or multiple replicas.
3. **Exposing the API port `5055`.** The browser reaches the API through the
   Next.js `/api/*` proxy on `8502`, so publishing `5055` would widen the surface
   for no benefit.
4. **A public hostname with only the app's shared password.** The app stores
   provider keys and research data; an edge identity gate is required
   (ADR-0001).
5. **`httpGet` probes.** Blocked by the pod's own ingress NetworkPolicy under
   k3s's controller (ADR-0003); `exec` probes avoid node-origin traffic
   entirely.
6. **Leaking `API_URL`/`CORS_ORIGINS` into base.** Environment hostnames belong
   in the environment overlay (ADR-0001 Rejected #1).

## Deferred

1. **Backups** for `/app/data` and `/mydata`, including the encryption key.
   Neither PVC is backed up by this change.
2. **Monitoring.** No ServiceMonitor or alerts; the app exposes no Prometheus
   metrics today.
3. **Optional heavy runtimes** (`OPEN_NOTEBOOK_ENABLE_DOCLING`,
   `OPEN_NOTEBOOK_ENABLE_CRAWL4AI`). Disabled. They install at container start
   (`uv pip install`, and `apt` for Crawl4AI's Chromium), which conflicts with
   `readOnlyRootFilesystem` and makes pod start slow and network-dependent. The
   clean path is a small derived image with the runtime baked in, or a remote
   Crawl4AI server via `CRAWL4AI_API_URL`. Separate ADR.
4. **SurrealDB upgrade path.** The app requires 2.x; a major bump needs an
   upstream-compatibility check and a data migration.
5. **FQDN-scoped egress** (ADR-0003 Deferred #1) for the AI-provider endpoints.
6. **Traefik response timeout.** Upstream suggests ≥600 s for slow models; the
   default is effectively unlimited, so no `serversTransport` is added unless
   verification shows 502/504s.
