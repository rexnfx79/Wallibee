# Wallibee beta plan

How to turn the existing private prototype into **Wallibee** ([wallibee.com](https://wallibee.com)): a family wall display that another family can run on their own machine (self-hosted) or use as **Wallibee Hosted**. This document is the product plan. It is not a changelog of deployed code.

**Status:** Dec 14, 2026. Domain and Cloudflare DNS are in place. Rename, editions and connectors are not shipped yet.
**Revision:** Dec 14, 2026, revised after an independent plan review. Restructured into two tracks, added a parity mechanism, and tightened security, then updated with the decisions recorded below. Items marked **Recommendation** are not decisions.

---

## Decisions log (Dec 14, 2026)

| # | Decision | Status | Detail |
|---|----------|--------|--------|
| 1 | **Name and domain** | Decided | The prototype becomes **Wallibee**. Domain **wallibee.com** is registered (Spaceship) and uses Cloudflare DNS (Free plan). No other Cloudflare changes (Pages, Workers, Email Routing, Zero Trust, tunnels or API tokens) without separate approval. |
| 2 | **Two editions, one codebase** | Decided | **(a) Wallibee self-hosted:** free, public on GitHub; families bring their own server and AI API key. **(b) Wallibee Hosted:** we run a secure multi-tenant server and handle all API keys and setup. Hosted requires **per-family isolation and encryption**. |
| 3 | **License (public edition)** | Decided | **AGPL-3.0**. The public repo includes the `LICENSE` file from its first commit. |
| 4 | **Public repo** | Decided | The public code lives in a **new repository, [rexnfx79/Wallibee](https://github.com/rexnfx79/Wallibee)**, seeded from a clean, privacy-scanned snapshot of the code. This replaces the earlier idea of scrubbing the private repo's git history or flipping its visibility. The private repo keeps its full history and is not made public. This repository starts with docs only (plan, license, security policy); code arrives after a privacy review. |
| 5 | **Edition pinned at build time** | Decided | Distributables are pinned to one edition when built: the self-hosted app is `selfhosted`, the Hosted image is `hosted`. The runtime override `WALLIBEE_EDITION` is honored only in dev/test builds. This replaces a runtime "edition switch" read at startup. |
| 6 | **Editing** | Decided (roadmap) | Editing is part of the roadmap. On the home network, parents edit from an iPad or laptop with the PIN. Hosted uses account login with roles (parents, relatives, wall). Google Calendar syncs both ways in Beta 0, with iCloud and Outlook two-way sync later. Chores, lists and meals are edited in the app the same way in both editions. The TV stays view-only. See [§4](#4-calendar-onboarding-and-editing). |
| — | **Standing rules** | Decided | Merging and deploying always require the owner's explicit say-so. Cloudflare/DNS changes need separate approval, each. No wall is ever put on a public tunnel or opened port by default. |

### Proposed or open

**Remote access: Proposed, awaiting owner decision** (replaces the earlier default of Cloudflare Tunnel + Access for every family):

| Edition | Proposed approach |
|---------|-------------------|
| **Self-hosted** | **Tailscale only.** Tailscale Serve, tailnet-only; device sharing for relatives. **Drop Cloudflare Tunnel** for this edition. Remote is **off by default**. |
| **Hosted** | Wall at **wallibee.com** with login + **2FA**. In-home local devices (Blue Iris, local cameras) reach Hosted via a small **outbound-only home connector** with a per-family revocable key. Camera video is end-to-end encrypted as defined in [§8.3](#83-hosted-proposal). Cloud cameras use official vendor accounts. |

Rationale for dropping Tunnel:
- Cloudflare's free-plan [video delivery terms](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/delivering-videos-with-cloudflare/) cover tunnel traffic.
- A tunnel creates a public hostname.
- Cloudflare terminates TLS.

**Recommendation (reviewer):** adopt the proposal with the hardening in [§8](#8-remote-access): a dedicated Serve listener, a Funnel check, and a typed-operation-only connector.

**Hosted school-portal logins via the home connector: Proposed.** The review recommended that Hosted never do portal logins. Instead, an opt-in Hosted feature would run school-portal logins (e.g. Genesis) **through the family's home connector**:
- The portal credentials are stored only on the family's own machine (OS keystore) and are never sent to Hosted.
- The login comes from the family's home internet connection, the same as a parent signing in themselves, rather than from cloud servers.
- Only the resulting grade data is sent to Hosted, over the connector's authenticated channel.

This would let Hosted families on portals without a parent API still get automatic grades, while Hosted never holds children's portal passwords. It stays off unless the family opts in. See [§6](#6-grades-for-any-school).

**LAN HTTPS for TVs and iPads: Open.** For Beta 0 the recommendation is view-only HTTP on the LAN for TVs, with PIN entry, editing and voice only on secure origins. See [§3.4](#34-lan-https).

---

## Table of contents

1. [Recommendation in one view](#recommendation-in-one-view)
2. [Architecture](#architecture)
3. [Editions and parity](#editions-and-parity)
4. [Rename to Wallibee](#1-rename-the-prototype-to-wallibee)
5. [Domain and Cloudflare](#2-domain-and-cloudflare-for-wallibeecom)
6. [Self-hosted: install, updates, pairing](#3-self-hosted-install-updates-and-pairing)
7. [Hosted: service design](#3h-hosted-service-design)
8. [Calendars](#4-calendar-onboarding-and-editing)
9. [Family email drop box](#5-family-email-drop-box)
10. [Grades](#6-grades-for-any-school)
11. [Cameras](#7-cameras)
12. [Remote access](#8-remote-access)
13. [Security and privacy](#9-security-and-privacy-rules)
14. [Cost model](#9c-cost-model)
15. [Support model](#9s-support-model)
16. [Roadmap](#10-roadmap-two-tracks)
17. [Proposed PR sequence](#proposed-pr-sequence)
18. [Open questions](#11-open-questions)
19. [Unverified / preliminary items](#unverified--preliminary-items)
20. [Sources](#sources)

---

## Recommendation in one view

**Shape:** one codebase, two editions, enforced by CI. **Self-hosted ships first; Hosted follows on its own track** and takes outside families only after a security review.

| Area | Approach | Main risk |
|------|----------|-----------|
| Editions | Ports-and-adapters core. Edition pinned at build time for distributables. Parity matrix and contract tests in CI. Shared monthly release train. | Drift; scattered edition `if`s. Mitigated by the `edition-boundary` lint and `parity-matrix` checks. |
| Rename | In place. Strings → packages → env fallback early. Data-dir move and launchd labels later, in one migrator with rollback. Existing CI job ids in the private repo are kept unchanged until its branch rules are updated. | Breaking existing installs. |
| Going public | **Decided:** new public repo rexnfx79/Wallibee seeded from a clean, privacy-scanned snapshot. AGPL `LICENSE`, SECURITY.md; DCO planned. Code is added after a privacy review. | Missed personal data; early support load. |
| Self-hosted install | Signed/notarized Mac app; Swift shell owns Keychain; Sparkle; wizard; QR pairing; LAN-only by default. | Apple signing of bundled binaries; LAN HTTPS. |
| Hosted | Multi-tenant Node app, managed Postgres with row-level security, per-family envelope encryption, passkeys/TOTP, managed AI with budgets, Go home connector, WebRTC video with enrolled viewers. | Isolation bugs; connector as LAN pivot; children's data. |
| Calendars | Beta 0: Google OAuth two-way + ICS. Then iCloud CalDAV, then Microsoft Graph. | Google verification and the 100-user cap shared across all installs. |
| Email drop box | Reuse `email-relay`; optional for self-hosted. | Spam; dependence on our relay. |
| Grades | Email recipe + Genesis (+ Canvas if needed) at Beta 0. Portal-login connectors are opt-in for self-hosted. **Proposed:** Hosted portal logins run through the home connector, with credentials kept at home. | Portal churn; ToS. |
| Cameras | go2rtc local brands + Blue Iris at Beta 0. Cloud brands official-only in Hosted. | Vendor API churn; TURN cost. |
| Remote access | **Proposed:** Tailscale (self-hosted), login+2FA + connector (Hosted). | Trust-boundary mistakes; Tailscale onboarding for relatives. |

---

## Architecture

### Shared ideas

- **Ports and adapters.** Domain services (calendar, chores, lists, meals, grades, invites, cameras, voice) depend only on port interfaces. Each edition supplies adapters. See [Editions and parity](#editions-and-parity).
- **Edition manifest.** An edition is a fixed set of adapters plus a capability set.
  - Distributables are **pinned at build**: the Mac app is `selfhosted`; the Hosted image is `hosted`.
  - The runtime override `WALLIBEE_EDITION` is honored only in dev/test builds.
  - Unknown or inconsistent configurations refuse to start.
- **wallibee.com** (when approved): marketing, privacy/help, Hosted accounts and app, pairing helper, optional email drop box. It never becomes a long-term store of self-hosted household data.
- **Displays:** TV/iPad paired by code/QR with a scoped, revocable device token (`wall:view`). Editors need the PIN (self-hosted) or an account (Hosted).
- **Shared data format:** `wallibee-export` vN (JSON + blobs, no secrets). It is used for backups, restore, and moving between editions.

### Self-hosted edition

```text
TV / iPad ──LAN──► Family Mac: Wallibee.app
                     │  Swift shell: menu bar, SMAppService, Keychain broker, Sparkle
                     │  Node server (selfhosted edition, pinned)
                     │    ├── LAN listener     (wall + PIN-gated editing on secure origins)
                     │    ├── Serve listener   (always classified "remote"; no admin)
                     │    ├── go2rtc on 127.0.0.1
                     │    ├── calendar: Google OAuth / CalDAV / Graph / ICS
                     │    └── AI: family-supplied key (Keychain)
                     └── Tailscale Serve (opt-in, proposed) ──► phones on tailnet
```

No inbound port from the internet. Funnel is detected and blocked.

### Hosted edition

```text
Browser / phone ──https──► app.wallibee.com  (passkey/TOTP)
TV / iPad (paired) ─https─►   │
                              ├── Node app (hosted edition, pinned), FamilyContext on every call
                              ├── Postgres (RLS by family_id), object storage (per-family DEK)
                              ├── KMS-wrapped secrets, managed AI with per-family budget
                              ├── Signaling service  ◄──WSS (outbound)── Home connector (Go)
                              └── TURN relay (sees only SRTP/DTLS)          │ local allowlist
                                                                            └── Blue Iris / RTSP cams
Viewer ◄══════ WebRTC media + data channel (E2E, enrolled keys) ══════► Home connector
```

Subdomain names are proposals. Each DNS record needs separate approval.

### Control-plane / mail (both editions, when approved)

```text
Family Mac or Hosted worker ──outbound──► api.wallibee.com
                                          Email Worker (in.wallibee.com) → encrypted KV → pull + ack
```

---

## Editions and parity

This section is the parity mechanism. It answers "how do both editions stay in sync as they're built?"

### P1. File layout (after rename Step B)

```text
app/
  backend/src/
    core/                              # domain services; import ports only (moved gradually)
    ports/                             # interfaces below; no implementations
      FamilyDataStore.ts
      BlobStore.ts
      SecretStore.ts
      AuthProvider.ts
      RemoteAccessProvider.ts
      AIProvider.ts
      CameraTransport.ts
      JobScheduler.ts
      Telemetry.ts
      FamilyContext.ts
    adapters/
      selfhosted/                      # fsStore, keychainBrokerSecrets, pinAuth, tailscaleRemote, byoKeyAI, go2rtcLocalCameras
      hosted/                          # pgStore, s3Blobs, kmsSecrets, accountAuth, connectorRemote, managedAI, webrtcConnectorCameras
      testing/                         # inMemoryStore, fakeSecrets, fakeAI (zero network) – CI only
    edition/
      capabilities.ts                  # Capability union + manifests
      selfhosted.ts                    # SelfhostedEdition manifest
      hosted.ts                        # HostedEdition manifest
      load.ts                          # build-time pin + dev override + fail-closed validation
    migrations/{selfhosted,hosted}/    # physical migrations per store; logical schema shared
  frontend/src/                        # reads capabilities from /api/edition; no edition string checks
shared/src/                            # @wallibee/shared: zod schemas, export format, Capability type
connector/                             # Go home connector (Hosted); embeds go2rtc
macos/                                 # Swift shell for Wallibee.app
invite-capture-service/  email-relay/  family-api/
parity/
  features.yaml                        # the parity matrix (source of truth)
  features.schema.json
harness/editions/                      # boots server per edition for contract tests
  selfhosted.ts                        # temp data dir, fake keychain broker, LAN + Serve listeners
  hosted.ts                            # Postgres service container, fake KMS, two seeded tenants
tests/contract/
  ports/                               # adapter contract suites (every adapter must pass)
  features/                            # feature contract suites (run in each edition harness)
  api/                                 # HTTP API contract (extends frontend apiContract.test.ts)
  fixtures/synthetic/                  # synthetic families only; never real data
scripts/parity/
  check-matrix.ts
  render-parity-md.ts
  scan-capabilities.ts
docs/PARITY.md                # generated from parity/features.yaml
```

If `harness/` already has another role, put this under `harness/editions/` without disturbing it.

### P2. Port interfaces (TypeScript, abridged)

```ts
// ports/FamilyContext.ts
export interface FamilyContext { familyId: FamilyId; principal: Principal; origin: RequestOrigin; edition: EditionId }

// ports/FamilyDataStore.ts
export interface FamilyDataStore {
  withFamily<T>(ctx: FamilyContext, fn: (tx: FamilyTx) => Promise<T>): Promise<T>;
  exportFamily(ctx: FamilyContext): AsyncIterable<ExportChunk>;     // wallibee-export vN
  importFamily(ctx: FamilyContext, src: AsyncIterable<ExportChunk>): Promise<void>;
  deleteFamily(ctx: FamilyContext): Promise<void>;                   // hosted: crypto-shred DEK
}
// ports/BlobStore.ts
export interface BlobStore { put(ctx, key: BlobKey, body: ReadableStream, meta: BlobMeta): Promise<void>; get(ctx, key): Promise<ReadableStream | null>; delete(ctx, key): Promise<void> }
// ports/SecretStore.ts
export interface SecretStore { get(ctx, name: SecretName): Promise<SecretValue | null>; set(ctx, name, v: SecretValue): Promise<void>; delete(ctx, name): Promise<void>; names(ctx): Promise<SecretName[]> }
// ports/AuthProvider.ts
export interface AuthProvider {
  authenticate(req: IncomingRequest): Promise<Principal | null>;
  require(principal: Principal, perm: Permission): void;            // throws
  issueDeviceToken(ctx, scope: 'wall:view'): Promise<DeviceTokenGrant>;
  revokeDeviceToken(ctx, id: DeviceTokenId): Promise<void>;
}
// ports/RemoteAccessProvider.ts
export interface RemoteAccessProvider {
  classify(req: IncomingRequest): RequestOrigin;                     // 'lan' | 'remote' | 'device'
  status(): Promise<RemoteStatus>;                                    // includes funnelDetected
  enable(ctx): Promise<void>; disable(ctx): Promise<void>;
}
// ports/AIProvider.ts
export interface AIProvider {
  id: AIProviderId;
  health(): Promise<AIHealth>;                                        // MUST use zero tokens
  complete(ctx, req: AIRequest, budget: BudgetTicket): Promise<AIResult>;
  usage(ctx, period: Month): Promise<AIUsage>;
}
// ports/CameraTransport.ts
export interface CameraTransport {
  list(ctx): Promise<CameraSummary[]>;
  openLive(ctx, cameraId: CameraId, viewer: ViewerIdentity): Promise<LiveSession>;
  snapshot(ctx, cameraId: CameraId, viewer: ViewerIdentity): Promise<SnapshotHandle>;
}
// ports/JobScheduler.ts  — every job carries FamilyContext
export interface JobScheduler { schedule(ctx, kind: JobKind, payload: unknown, opts?: JobOpts): Promise<JobId> }
// ports/Telemetry.ts     — allowlisted event names and fields only; no free text
export interface Telemetry { event(name: TelemetryEvent, fields: AllowlistedFields): void }
```

### P3. Capabilities and edition manifests

```ts
// edition/capabilities.ts
export type Capability =
  | 'calendar.google' | 'calendar.icloud' | 'calendar.graph' | 'calendar.ics'
  | 'grades.emailRecipe' | 'grades.genesis' | 'grades.canvas' | 'grades.portalLogin'
  | 'cameras.local' | 'cameras.blueIris' | 'cameras.cloudOfficial' | 'cameras.cloudUnofficial'
  | 'remote.tailscale' | 'remote.connector'
  | 'ai.byoKey' | 'ai.managed'
  | 'voice.serverStt' | 'voice.browserStt'
  | 'mail.dropbox' | 'settings.lanOnly' | 'tenancy.multi';

export interface EditionManifest {
  id: 'selfhosted' | 'hosted';
  capabilities: ReadonlySet<Capability>;
  adapters: AdapterFactories;   // one factory per port
  validate(env: EnvSnapshot): ValidationResult;   // e.g. hosted requires KMS + DB; selfhosted forbids tenancy.multi
}
```

Rules:
- Feature code asks `caps.has('grades.portalLogin')`, never `edition === 'hosted'`.
- The frontend gets the capability set from `GET /api/edition` and hides what's absent.

### P4. Parity matrix (`parity/features.yaml`)

```yaml
version: 1
features:
  - id: calendar.google.twoWay
    area: calendars
    capability: calendar.google
    selfhosted: { status: beta }
    hosted:     { status: planned }
    divergence:
      kind: sequencing            # sequencing | intentional | blocked-external
      reason: "Hosted track starts after Beta 0"
      review_by: 2027-03-31
    contract_tests: [tests/contract/features/calendar.google.spec.ts]
  - id: grades.portalLogin
    area: grades
    capability: grades.portalLogin
    selfhosted: { status: experimental }
    hosted:     { status: na }
    divergence:
      kind: intentional
      reason: "No central storage of children's portal credentials; ToS and IP-ban risk"
      review_by: 2027-09-30
    contract_tests: [tests/contract/features/grades.portalLogin.spec.ts]
```

Status values: `ga | beta | experimental | planned | na`.

`scripts/parity/check-matrix.ts` enforces:
1. Every feature has a status for both editions.
2. If statuses differ, a `divergence` with `kind`, `reason` and a future `review_by` is required. An expired `review_by` fails the job.
3. Every `Capability` in `capabilities.ts` appears in the matrix, and the reverse (via `scan-capabilities.ts`).
4. A manifest's capability set equals the set of features with status `experimental | beta | ga` for that edition.
5. Every feature at `beta`/`ga` in an edition lists at least one contract test, and that test file actually runs in that edition's job (checked from the test reporter's JSON output).
6. `docs/PARITY.md` is regenerated and unchanged (no diff).

### P5. Contract tests

- **Port contract suites** (`tests/contract/ports/*.contract.ts`) export `describeSecretStoreContract(factory)` and similar. Every adapter (selfhosted, hosted, testing) runs the same suite. Examples:
  - secrets never appear in logs (captured via a log sink);
  - `deleteFamily` makes all reads fail;
  - export → import round-trips.
- **Feature suites** (`tests/contract/features/*.spec.ts`) run through the HTTP API against a harness and skip only if the capability is absent in that edition. Mandatory suites:
  - auth: PIN/account, device token scope, revocation;
  - request classification: Serve listener ⇒ `remote`, never `lan`;
  - settings LAN-only (self-hosted);
  - AI health uses zero tokens (fake provider asserts no completion call);
  - export format parity;
  - log-redaction (no names, birthdays, PINs, tokens, IPs in captured logs).
- **Tenant isolation** (hosted only): seeds tenants A and B, then calls every registered route with A's session and B's IDs. Every call must return 404/403 with no data. The route list is enumerated from the router, so new routes are covered automatically.
- Synthetic data only, from `tests/contract/fixtures/synthetic/`.

### P6. CI jobs (`.github/workflows/`)

Existing required checks in the private repo keep their job ids until its branch rules are updated. New jobs start **non-required**. The owner promotes them in one approved branch-rules update.

| Job id | Trigger | Steps |
|---|---|---|
| `privacy-scan` | PR, push | checkout full depth for PR range → `gitleaks detect` → custom pattern scan (calendar IDs, student-ID formats, private IPs, ICS URLs, known household literals from an encrypted CI secret list) over diff and commit messages → fail with file:line, never echoing the match |
| `parity-matrix` | PR | `npm ci` → `tsx scripts/parity/check-matrix.ts` → `tsx scripts/parity/scan-capabilities.ts` → `tsx scripts/parity/render-parity-md.ts --check` |
| `edition-boundary` | PR | dependency-cruiser rules: `core/**` may not import `adapters/**`; `adapters/selfhosted/**` may not import hosted SDKs (pg, KMS, S3); `adapters/hosted/**` may not import Keychain broker or Tailscale; ESLint rule `no-edition-string-compare` outside `edition/**` |
| `contract-selfhosted` | PR | `npm ci` → build server → `WALLIBEE_EDITION=selfhosted vitest run tests/contract --reporter=json` → upload report artifact |
| `contract-hosted` | PR | services: postgres → run migrations → `WALLIBEE_EDITION=hosted vitest run tests/contract --reporter=json` (fake KMS, fake AI) → upload report |
| `tenant-isolation` | PR | hosted harness → `vitest run tests/contract/features/tenantIsolation.spec.ts` |
| `migrations` | PR | restore fixtures from versions N-1…N-3 for each edition → run migrations → run export-format parity check |
| `license-audit` | PR (deps change), weekly | `license-checker` / `go-licenses` / Swift package scan → fail on non-AGPL-compatible → regenerate `THIRD_PARTY_NOTICES` check |
| `connector` | PR (connector/**) | `go vet` → `go test ./...` → cross-build darwin/arm64, windows/amd64, linux/arm64 → allowlist fuzz test |
| `mac-app` | tag `v*` | macOS runner → build Node bundle (edition pinned selfhosted) → `xcodebuild` → codesign bundled binaries → notarize → staple → `.dmg` → sign Sparkle appcast entry. Publishing is gated by environment `sparkle-beta`/`sparkle-stable` (owner reviewer) |
| `agpl-source-offer` | release | verify the hosted image label `org.opencontainers.image.revision` equals the tag commit and that the commit is reachable in the public repo |

### P7. Release trains

- **Cadence:** monthly train, version `YYYY.M.patch` (e.g. `2027.2.0`), shared by both editions. One tag yields both a Mac app build and a Hosted image.
- **Cut:** first Monday, branch `release/YYYY.M`. Only fixes land on it after the cut. Both contract jobs must be green.
- **Stages,** each a GitHub environment with the **owner as required reviewer**:
  - `hosted-staging`: synthetic tenants only.
  - `sparkle-beta`: maintainer's Mac and opted-in families.
  - After a 7-day soak: `hosted-prod` and `sparkle-stable`.
- **No train-skipping in Hosted:** production deploys only from train tags. Work in progress stays behind capability status `planned` (absent from manifests).
- **Security fixes** ship to both editions in the same patch. The matrix may not hold a `divergence` on a security fix.
- A train can't be tagged while `parity-matrix` reports an expired `review_by`.

---

## 1. Rename the prototype to Wallibee

The private prototype has many references to its old internal name: user-facing strings, env vars, package names, service labels and the data directory.

### Rename steps

1. **Step A: user-visible strings.** UI copy, titles, PWA manifest, default wake name, docs.
2. **Step B: packages and folders.** Old package and folder names → `@wallibee/*` and `app/`. One PR, no behavior change. CI job ids unchanged.
3. **Step C1: env vars and cookies.** Read `WALLIBEE_*` first, fall back to the old prefix for one release, and log a deprecation count (names only, never values).
4. **Step C2/D: data dir and service labels.** Done by **one migrator** with rollback, preferably run by the first Wallibee.app launch on an existing install:
   - Manual backup.
   - Stop services.
   - Move on the same volume to `~/Library/Application Support/Wallibee`, leaving a symlink at the old path for one release.
   - Register `SMAppService` items, then health-check.
   - On failure, restore the old service definitions.

### Notes

| Topic | Detail |
|-------|--------|
| CI checks | Keep existing required check names through the rename. Rename them, and add new required checks, in one PR together with an approved update to branch rules. |
| Existing installs | Move, not copy (disk may be nearly full). Keep old service definitions for rollback. |
| Household split | Household-specific defaults (school district, portal URL, camera host, etc.) come from **setup files**, never code. `privacy-scan` enforces this. |
| Alexa | Out of product. |
| Public repo | Code is brought into rexnfx79/Wallibee as a clean, privacy-scanned snapshot after the rename; the private prototype keeps its history. |

---

## 2. Domain and Cloudflare for wallibee.com

### Registrar (answered)

Spaceship (chosen; purchased). Nameservers point at Cloudflare.

### Subdomain layout (planned; each record needs approval)

| Name | Role | Edition |
|------|------|---------|
| `wallibee.com` / `www` | Marketing, privacy policy, help, appcast | Both |
| `api.wallibee.com` | Control plane (pairing helper, mail pull/ack) | Both |
| `in.wallibee.com` | Email drop box | Both (optional for self-hosted) |
| `app.wallibee.com` | Hosted application | Hosted |
| `connect.wallibee.com` | Connector signaling (WSS, outbound from homes) | Hosted |
| `turn.wallibee.com` | TURN relay (our servers; carries only encrypted media) | Hosted |
| `lan.wallibee.com` | Possible per-install LAN certificates (see [§3.4](#34-lan-https)) | Self-hosted, undecided |
| ~~`*.home.wallibee.com`~~ | Dropped: no per-family tunnel hostnames | — |

### Cloudflare actions

**Already done (Dec 14, 2026):**
1. wallibee.com registered (Spaceship).
2. Added to Cloudflare Free. DNS only.

**Proposed later. Each item needs a separate owner yes:**
1. DNSSEC; CAA records for the CAs actually used.
2. Pages `wallibee-site`: apex + `www`, privacy policy, help, `appcast.xml`.
3. Email Routing for `in.wallibee.com`; catch-all → Email Worker; DMARC `p=reject` on apex.
4. Workers `wallibee-mail` (from `email-relay/src/worker.mjs`) and `wallibee-api` with KV/D1/Queue and secrets. Workers Paid (~$5/mo) when traffic warrants.
5. Turnstile for waitlist/sign-up.
6. DNS for `app`, `connect`, `turn` when the Hosted track reaches H4 (records point at Hosted infra; proxy settings decided then).
7. Optional: wallibee.app defensive registration.

**Not built by default:** per-family tunnels, a standing tunnel-creating API token, per-family Access apps, bundled `cloudflared`.

---

## 3. Self-hosted: install, updates and pairing

### 3.1 What families see today → replacement

| Where | Today | Replace with |
|-------|-------|--------------|
| AI sections / invite capture | Claude/Codex/Grok CLIs; API key last fallback | API key only (2 providers at Beta 0). CLI providers removed from family builds (dev-only). "AI off" mode supported. |
| Invite capture copy | "sign in to a CLI on the server" | "Add an AI key in Settings" |
| Tailscale | Hand-installed; Shortcut uses tailnet URL | Opt-in guided setup in the app ([§8.2](#82-self-hosted-proposal--recommended-hardening)) |
| Voice / scripts | "on the server Mac" | "on this Mac"; secure origin via Serve or Mac-local |
| Google Apps Script | Paste script | Sign in with Google |
| Deploy/update | git pull every 15 min, Terminal | Sparkle; scripts remain dev tools |
| Install docs | Terminal | wallibee.com/help |

### 3.2 Wallibee.app

1. **Shell:** Swift menu-bar app. It bundles the Node runtime and built server (edition pinned `selfhosted`), go2rtc (bound to `127.0.0.1`), and the birthdays helper. `SMAppService` login items. Menu: Open Wallibee, Pair a screen, Pause cameras, Remote access…, Quit.
2. **Keychain broker:** the shell owns all Keychain reads and writes. The Node server gets secrets over a Unix socket authenticated with a per-launch token (`SecretStore` adapter `keychainBrokerSecrets`). No secrets in JSON, env files or logs.
3. **Signing and updates:** Developer ID, hardened runtime, every bundled binary signed, notarized `.dmg`. Sparkle 2 with an EdDSA-signed appcast, `beta` and `stable` channels.
4. **First run (every step skippable):**
   - Set PIN.
   - Home city, people.
   - Calendars.
   - AI key with provider disclosure and monthly budget.
   - Email address (optional).
   - Grades, cameras.
   - Pair screens.
   - Remote access shown as "Off" with a "Set up later" link.
5. **Pairing:** 6-character code + QR on the Mac → device token (`wall:view`, rotating, revocable in Settings → Screens).
6. **Backups:** nightly `wallibee-export` to a family-chosen folder (external disk or iCloud Drive folder). Re-downloadable model blobs are omitted. A night is skipped when free space is below a threshold. Restore is tested in CI (`migrations` job).
7. **Migrations:** automatic backup before migrating. Forward-only, tested from N-3. Rollback means restoring the pre-migration backup.
8. **Diagnostics:** "Copy redacted diagnostics" (versions, connector health, last-sync times, error codes; no names, data or IPs). No phone-home telemetry. Crash reports are opt-in only.
9. **Uninstall:** removes data dir, Keychain items and login items after confirmation.
10. **Platform:** macOS 13+ on Apple silicon for beta. Prevent-sleep while serving. Low-disk warnings.

### 3.3 Bring-your-own AI key

- Providers behind `AIProvider`; two at Beta 0, chosen at S1.
- Health check uses zero tokens.
- Local monthly usage meter with a family-set soft cap and a warning at 80%.
- Disclosure: "Invites, emails and grade emails you choose are sent to <provider> under your account."
- AI off → manual entry paths still work.

### 3.4 LAN HTTPS

**Recommendation, needs owner decision.**
- **Beta 0:** TVs show the view-only wall over LAN HTTP with a device token. PIN entry, editing and voice are offered only on secure origins: the Tailscale Serve URL, or `localhost` on the Mac.
- **Post-Beta 0:** evaluate per-install certificates under `lan.wallibee.com` via DNS-01. That requires a Cloudflare API token on the control plane, so it needs separate approval. Account for router DNS-rebinding protection and hostnames appearing in CT logs.

### 3.5 Bring-your-own server

Mac-only for beta. The port/adapter design keeps a Linux container image possible later. That would be community-supported and is not promised before Beta 1.

### 3.6 Public repo readiness

- **Decided:** the public code lives in the new repository [rexnfx79/Wallibee](https://github.com/rexnfx79/Wallibee), seeded from a clean, privacy-scanned snapshot. The private repo is not made public and keeps its history.
- This repo starts with docs only. Code is added after a privacy review.
- Scan: `privacy-scan` patterns + gitleaks/trufflehog over the snapshot, plus manual review of `docs/`, test fixtures and setup examples.
- `LICENSE` (AGPL-3.0) and `SECURITY.md` are included from the start. Planned: `CONTRIBUTING.md` with DCO, `THIRD_PARTY_NOTICES`, and an issue template stating there is no support SLA.

---

## 3H. Hosted: service design

### 3H.1 Infrastructure

**Recommendation.** One region, one provider:
- containers for the Node app, signaling and workers;
- managed Postgres;
- object storage;
- KMS.

Cloudflare Workers remain for mail and the control plane only. Infrastructure config lives in a private ops repo; all application code is in the public repo (AGPL).

### 3H.2 Tenancy and encryption

- `FamilyContext` is required by every store, blob, secret, job and AI call. There are no ambient globals.
- Postgres row-level security on `family_id`, set per transaction from `FamilyContext`. The app role cannot bypass RLS.
- **Envelope encryption:** a per-family data key (DEK) wrapped by KMS. Sensitive columns and blobs are encrypted with the DEK. A separate per-family secrets DEK covers OAuth refresh tokens and API tokens.
- **Deletion** = delete rows + destroy DEKs (crypto-shred), so backups become unreadable for that family. Export is available before deletion.
- **Honest scope:** the Hosted server can read calendars, lists, mail and grades in order to provide the service. The privacy policy says so. Only camera media is end-to-end encrypted.

### 3H.3 Accounts and auth

- Passkeys + TOTP; recovery codes; no SMS.
- Roles: `owner`, `parent`, `relative` (view), `wall` (device token, view-only). No child accounts in beta.
- Walls pair with a code from a signed-in parent. PIN acts as a local kid-lock for editing on the wall.
- Short sessions for editing; re-auth for destructive actions.

### 3H.4 Managed AI

- Our provider account with a DPA; zero-retention options where available; providers listed as subprocessors.
- Per-family monthly token budget, hard cap, visible in Settings.
- Prompts never include credentials. Recipe parses are cached.

### 3H.5 Hosted capability limits (beta)

| Capability | Hosted beta | Why |
|---|---|---|
| `grades.portalLogin` | **na** on Hosted servers; **Proposed** as opt-in via the home connector (see [§6](#6-grades-for-any-school)) | No central storage of children's portal credentials; ToS/IP-ban risk. The connector approach keeps credentials at home and logs in from the home connection. |
| `cameras.cloudUnofficial` | **na** | Same; vendor bans would hit all families |
| `voice.serverStt` | **na**; `voice.browserStt` only, or off | Children's voice must not leave the home pending counsel review |
| Smart-home control | na | Out of scope for beta (both editions) |

### 3H.6 Home connector

- **Form:** a single Go binary for Windows (Blue Iris hosts), macOS and Linux/arm64. It embeds go2rtc and runs as a service.
- **Enrollment:**
  1. A parent gets a one-time code.
  2. The connector generates an Ed25519 keypair.
  3. The server pins the public key.
  4. Mutual auth on every WSS connect to `connect.wallibee.com`.
- **Revoke:** from Settings or locally. Plus a server-side kill switch for all connectors.
- **Scope:** typed operations only: `listCameras`, `openLive`, `snapshot`.
  - Targets come from a **local allowlist** edited on the home machine.
  - No generic TCP/HTTP proxy; no PTZ or admin by default.
  - Blue Iris and camera passwords are stored locally (OS keystore) and never sent to the cloud.
- **Updates:** signed. The connector verifies signatures before replacing itself. Staged rollout follows the release train.
- **Health:** heartbeat with version and per-camera reachability (booleans), no IPs.

### 3H.7 End-to-end encrypted video

1. Viewer devices (browser/PWA) generate a keypair at enrollment. An existing family admin device approves new viewers, and the connector receives the approved viewer key list signed by the admin device.
2. Our signaling server relays SDP offers and answers. Each side signs its DTLS fingerprint. The connector rejects sessions whose fingerprint isn't signed by an approved viewer key, and the viewer rejects connectors not matching the enrolled connector key.
3. Media and the data channel go P2P when possible, else through our TURN relay, which sees only DTLS/SRTP.
4. Camera list, snapshots and alerts use the data channel. The server never receives plaintext frames. No server-side AI on camera frames.
5. Live sessions auto-stop after a set time; per-family relay-minute cap.
6. Marketing says "end-to-end encrypted" only after design review and pentest. Until then it says "encrypted in transit."

### 3H.8 Operations

- Backups with a quarterly restore drill.
- Incident response and breach-notification runbook; `security.txt`.
- Logs: allowlisted fields only (IDs, counts, codes). Redaction is contract-tested.
- **Production access:** break-glass only, logged, owner-approved, time-boxed. No production credentials in any AI coding-agent environment. Support uses consented, redacted diagnostics.
- External pentest before the first outside Hosted family, and before major changes.
- Offline: the service worker caches the last rendered day and shows an offline state.

### 3H.9 Legal

Before any outside Hosted family:
- privacy policy, ToS (free beta may end), subprocessors list;
- data-deletion path;
- counsel review for COPPA and state privacy laws;
- parental-consent design.

---

## 4. Calendar onboarding and editing

| Provider | Connect | Read | Write | Notes | Beta 0 |
|---|---|---|---|---|---|
| Google | OAuth loopback + PKCE (self-hosted desktop client); web client (Hosted, separate GCP project) | Yes | Two-way on chosen calendars | Sensitive scopes; verification needs homepage, policy, demo video; unverified cap of 100 users is **shared across all self-hosted installs**; Testing mode expires refresh tokens in 7 days | **Yes** |
| ICS/webcal | Paste/scan | Yes | No | Built (`ics.ts`) | **Yes** |
| Apple iCloud | CalDAV + app-specific password | Yes | Yes | Wizard deep-links to the password page; SecretStore | After Beta 0 |
| Microsoft | Graph OAuth `Calendars.ReadWrite` | Yes | Yes | Entra app + publisher verification | After iCloud |

- Edits go to one calendar per person; ETag/sync tokens; proposal → approve flow; deletes need PIN/parent role; 10-second undo; per-family audit trail.
- Self-hosted advanced setting: bring your own Google OAuth client.
- Submit Google verification as soon as the privacy policy is live. Run "In production, unverified" meanwhile, and gate beta size on the cap.
- Never commit real calendar IDs or ICS URLs (`privacy-scan`).

---

## 5. Family email drop box

1. **Address:** one random handle per family (e.g. `maple-otter-4821@in.wallibee.com`), shown once, rotatable. It auto-rotates and notifies the family if unknown-sender volume hits the cap.
2. **Receive:** Email Routing catch-all → `wallibee-mail`. Address → family ID. Mail over 25 MiB rejected.
3. **Verify and hold:** per `trust.js`. Trust the top Authentication-Results from `mx.cloudflare.net`; DKIM aligned with From; dedupe; daily cap. Encrypt to the family public key; KV hold ≤ 7 days or until ack.
4. **Pull:** `/v1/pull`, `/v1/ack` over outbound HTTPS with a device token. No inbound port.
5. **Parse:** on the family Mac (self-hosted) or a Hosted worker. MIME → AI extractor → review inbox. First-time senders wait; allowlist after approval.

**Self-hosted:** optional. Help docs explain running `email-relay` on the family's own Cloudflare account instead.
**Privacy:** no bodies or sender names in logs; nothing kept after ack. The IMAP-password bridge is alpha-only and ruled out for beta.

---

## 6. Grades for any school

| Platform | US K-12 share (approx.) | Parent API? | Self-hosted | Hosted |
|---|---|---|---|---|
| PowerSchool | 23% | No | Email recipe; portal experimental later | Email recipe |
| FACTS | 15% | None found | Email recipe | Email recipe |
| Infinite Campus | 10% | No | Experimental opt-in | Email recipe |
| Skyward | 7% | No | Experimental, later | Email recipe |
| Blackbaud | 3% | SKY API (school approval) | Skip | Skip |
| Synergy (ParentVUE) | 3% | No public | Experimental | Email recipe |
| Aeries | 2% | District cert | Email recipe | Email recipe |
| Genesis | regional | No | **Existing connector (Beta 0)**; rate-limited; last-sync shown | Email recipe; portal login via home connector **Proposed** (opt-in) |
| Canvas | LMS | Yes (observer/token if allowed) | Official connector (Beta 0 if needed) | Official connector |
| Schoology | LMS | OAuth (school-dependent) | Test with a beta family | Same |
| Google Classroom | LMS | Guardian emails | Email recipe | Email recipe |
| Veracross | Private | School-level only | Email recipe | Email recipe |

Shares from ListEdTech 2025 (preliminary).

Genesis is a portal-login connector. Hosted servers do not log into portals themselves; Hosted families get the email recipe. **Proposed:** an opt-in Hosted feature runs portal logins (e.g. Genesis) in the home connector. Credentials stay in the family's OS keystore on their own machine, the login comes from the home connection, and only the grade results are sent to Hosted.

- **Connector design:** `GradeSource { id, authKind, discover(), fetch(), health() }`. Runs in the invite-capture child process with timeout, rate limit, cache and visible last-sync. In Hosted, jobs carry `FamilyContext`.
- **Credentials:** `SecretStore` only. Student IDs are never committed or logged.
- **Universal path:** the grade-email recipe maps one sample to columns; later mail parses without AI.
- **Picker:** school name or portal URL → suggested connector by host pattern. Shows only capabilities present in the edition.

---

## 7. Cameras

| Brand | Route | Self-hosted | Hosted | Beta 0 |
|---|---|---|---|---|
| RTSP/ONVIF | Local, go2rtc | Yes | Via connector | **Yes** |
| Reolink | RTSP/ONVIF/CGI | Yes | Via connector | **Yes** |
| UniFi Protect | RTSPS | Yes | Via connector | **Yes** |
| TP-Link Tapo | Account RTSP, go2rtc `tapo` | Yes | Via connector | **Yes** |
| Blue Iris | JSON/stream API | Existing connector | Via connector (Windows) | **Yes** |
| Google Nest | SDM API | Family's own Device Access project | Planned, pending commercial access (unverified) | No |
| Ring | Official program / `ring-client-api` | Unofficial experimental | Official program only | No |
| Eufy / Arlo / Blink | Community clients | Experimental after Beta 0 | na | No |
| Wyze | API key | Later | Later | No |

- Self-hosted: go2rtc on `127.0.0.1`; ONVIF discovery or pasted URL. Remote viewing only via tailnet (if enabled).
- Hosted: connector + WebRTC per [§3H.7](#3h7-end-to-end-encrypted-video).
- Never log camera passwords or device IPs. Battery cameras use tap-to-view.

---

## 8. Remote access

### 8.1 Status: proposed, awaiting owner decision

This replaces the earlier Cloudflare Tunnel + Access default. Recommendations below are the reviewer's, not decisions.

| Option | Security model | Fit |
|---|---|---|
| **Tailscale Serve (self-hosted, proposed)** | Private tailnet; no public hostname | Matches "no public exposure" |
| **Outbound connector + login/2FA (Hosted, proposed)** | Outbound WSS, pinned keys, typed ops, E2E media | Brings LAN cams to Hosted without inbound ports |
| Cloudflare Tunnel + Access (not recommended) | Public hostname; CF terminates TLS | Free-plan video terms; public exposure |
| Headscale + tsnet | Private network | Large effort |
| Own WebRTC relay for self-hosted | E2E | Large effort; revisit after Hosted builds it |

### 8.2 Self-hosted (proposal + recommended hardening)

- **Off by default.** LAN-only is a fully supported mode.
- Guided setup:
  1. Detect Tailscale.
  2. Suggest a neutral machine name (cert names appear in public CT logs).
  3. Run Serve **tailnet-only**.
  4. Show a sharing QR for relatives.
- Serve proxies to a **dedicated listener** that `RemoteAccessProvider.classify()` always marks `remote`. Loopback is never treated as LAN. Admin is not mounted on that listener.
- Funnel check on startup and every hour. If Funnel is enabled for any Wallibee port, remote mode is disabled and the family is alerted.
- Remote view needs PIN and short sessions; settings are LAN-only.
- Re-verify the Tailscale free-tier user count and how shared users count.

### 8.3 Hosted (proposal)

- Wall at `app.wallibee.com` with passkey/TOTP. Walls pair with device tokens.
- Home connector per [§3H.6](#3h6-home-connector); video per [§3H.7](#3h7-end-to-end-encrypted-video).
- Cloud cameras via official vendor accounts only.

### 8.4 Rule change the owner must approve

The alpha rule is "tailnet-only / no public exposure."
- Self-hosted keeps that rule.
- Hosted introduces a public login-gated service at wallibee.com, but **no family wall or home device is ever publicly addressable**.

---

## 9. Security and privacy rules

- [ ] No secrets, PINs, tokens or camera passwords in logs, chat, docs or commits. `SecretStore` only (Keychain broker / KMS-wrapped). *(Contract-tested)*
- [ ] Contact names and birthdays never logged. Voice recordings not stored; transcripts and names not logged. *(Contract-tested)*
- [ ] Student IDs, tokens and photos never committed; portal credentials and grade data never printed. *(`privacy-scan`)*
- [ ] Self-hosted: settings/admin LAN listener only; Serve traffic is always `remote`; Funnel blocked. Hosted: role checks; re-auth for destructive actions. *(Contract-tested)*
- [ ] No published ports or public tunnels for any wall. *(Standing rule)*
- [ ] wallibee.com stores no long-term self-hosted household data; mail is encrypted to the family key and deleted on ack.
- [ ] Hosted: RLS + per-family DEKs; crypto-shred deletion; tenant-isolation suite green; external pentest before the first outside family.
- [ ] Hosted: connector exposes typed ops only, uses a local allowlist, and keeps credentials at home.
- [ ] Hosted: no portal-login on Hosted servers and no unofficial-cloud connectors; no server-side STT of household voice in beta. (Proposed opt-in portal logins run only in the home connector, with credentials kept at home.)
- [ ] Synthetic data only in CI and trials. No smart-home control in trials. AI health checks use zero tokens.
- [ ] Dependabot on *(done)*; signed/notarized builds; EdDSA-signed updates; signed connector updates; `license-audit`.
- [ ] Privacy policy, subprocessors list and data-deletion path live before any outside family. COPPA/state-law counsel review before the Hosted beta.
- [ ] Production data access: break-glass only, logged, owner-approved. No production credentials in AI agent environments.
- [ ] Public release in the new repo rexnfx79/Wallibee from a clean, privacy-scanned snapshot (decided); code added only after a privacy review.

---

## 9C. Cost model

Track per-family monthly cost before Hosted beta. The rule: no outside Hosted family until a dashboard shows these numbers.

| Driver | Edition | Control |
|---|---|---|
| AI tokens | Hosted (us); self-hosted (family) | Hard per-family cap (Hosted); soft cap + meter (self-hosted) |
| TURN bandwidth | Hosted | Prefer P2P; session timeout; relay-minute cap |
| Blob storage | Hosted | Quota; resize on upload |
| DB, KMS, compute, backups | Hosted | Single region; monthly review |
| Mail relay | Both | Per-family daily cap |
| Apple Developer (annual); Workers Paid (~$5/mo when needed) | Shared | Fixed |
| Pentest, counsel | Hosted | One-time per major milestone |

Hosted stays free during beta, with caps and a ToS stating the beta may end. Pricing is decided before Beta 1 expands Hosted.

---

## 9S. Support model

- **Metric:** support touches per family per week. Target ≤ 1 after week 2. This replaces "low support load."
- **Tools:** redacted diagnostics bundle; in-app health page (last sync per source, connector status, AI budget, remote status).
- **Help:** articles at wallibee.com/help for the top 10 failure modes before Beta 1.
- **Public repo:** issue template with no SLA for self-hosted; security reports via `SECURITY.md`.
- **Beta size:** gated by the Google unverified cap and the support metric.

---

## 10. Roadmap (two tracks)

Phases are ordering guidance, not calendar commitments.

### Self-hosted track (to Beta 0)

| Phase | Deliverables | Exit check |
|---|---|---|
| S0. Decisions + accounts | Remote-access decision; beta-0 family chosen (school system, cameras); AI providers; LAN HTTPS approach; Apple Developer (LLC vs individual); Google Cloud project | Answers recorded in this file |
| S1. Rename A–B + C1 + CI scaffolding | Strings; packages/folders; env fallback; `privacy-scan`, `parity-matrix`, `edition-boundary` (non-required) | Existing required checks green; existing installs unchanged |
| S2. Ports + editions | Port interfaces; self-hosted adapters wrapping existing code; Hosted manifest refuses to start; `contract-selfhosted`; household defaults moved to setup files | Contract suite green; no edition string checks outside `edition/` |
| S3. Wallibee.app | Swift shell, Keychain broker, Sparkle channels, wizard, QR pairing, backups/export, diagnostics; existing installs migrated (C2/D) via the app with rollback | Clean Mac → wall without Terminal; existing installs migrated |
| S4. Control plane + mail (if approved) | `wallibee-api`, `wallibee-mail` | Test address → inbox; pull/ack |
| S5. Beta 0 connectors | Google two-way + ICS; email recipe + Genesis (+ Canvas if needed); local cameras + Blue Iris; guided Tailscale with hardening | Synthetic-portal tests pass; live view on TV; Serve classification test green |
| S6. Public readiness | Code snapshot for rexnfx79/Wallibee, CONTRIBUTING (DCO), notices | Scan + manual review clean |
| **Beta 0** | One friend family, self-hosted | Two weeks with ≤ 1 support touch/week; no one touching their install |

### Hosted track

| Phase | Deliverables | Exit check |
|---|---|---|
| H0. Design (parallel with S1–S3, docs only) | Threat model; infra choice; connector protocol; E2E video design; data classification | Owner sign-off on docs |
| H1. Multi-tenant core | Hosted adapters (pg+RLS, blobs, KMS secrets, account auth, managed AI); `contract-hosted`, `tenant-isolation`, `migrations` | All contract suites green in both editions |
| H2. Connector + video | Go connector (Win/mac/Linux), enrollment/revoke, allowlist, signaling, TURN, viewer enrollment | Fuzzed allowlist; E2E fingerprint verification test; Blue Iris on Windows works |
| H3. Readiness | External pentest + fixes; counsel review; privacy policy/ToS/subprocessors; backup restore drill; deletion verified; cost dashboard | All closed |
| H4. Hosted alpha | Synthetic tenants + internal test tenant on `hosted-staging` → `hosted-prod` (owner approves; DNS approved separately) | Two weeks stable |
| H5. Hosted beta | 1–3 outside families | Support metric met; costs within caps |

**Beta 1** (after Beta 0 and H5): about 10 families, mostly self-hosted, with at most 3 on Hosted. Adds iCloud and other connectors as named families need them. Code is published to rexnfx79/Wallibee after a privacy review.

### Checklist

- [x] Dependabot alerts enabled *(Dec 14)*
- [x] Nightly local backup on the development install *(Dec 14)*
- [x] Email relay Stage 0 code with Cloudflare adapter *(in repo, off by default)*
- [x] Buy wallibee.com *(Spaceship; Dec 14)*
- [x] Add wallibee.com to Cloudflare Free *(DNS only; Dec 14)*
- [ ] Owner decides remote access proposal
- [ ] Owner decides LAN HTTPS approach for Beta 0
- [ ] Beta-0 family chosen (school system + cameras known)
- [ ] Cloudflare Pages / Email Routing / Workers / Hosted DNS *(approval each)*
- [ ] Apple Developer Program enrollment
- [ ] Google Cloud projects (desktop + web) + verification submission
- [ ] Trademark knockout search before public marketing
- [ ] Parity scaffolding + ports PRs
- [ ] Rename PRs (merge/deploy only on owner say-so)
- [ ] Wallibee.app first signed build
- [x] New public repo rexnfx79/Wallibee created (docs only) *(Dec 14)*
- [ ] Code snapshot added to rexnfx79/Wallibee after privacy review
- [ ] Hosted threat model (H0)
- [ ] Hosted external pentest + counsel review (H3)
- [ ] Branch-rules update: rename job ids + promote new checks to required *(owner)*

---

## Proposed PR sequence

Merge and deploy only on the owner's explicit say-so.

0. **Public repo seed (done):** rexnfx79/Wallibee created with `README.md`, `LICENSE` (AGPL-3.0), `SECURITY.md`, `docs/PLAN.md` and `docs/PARITY.md`. No code.
1. **CI scaffolding:** `privacy-scan`, `parity/features.yaml` seed + schema, `scripts/parity/*`, `parity-matrix`, `edition-boundary` (all non-required).
2. **Rename Step A:** user-visible strings.
3. **Rename Step B:** packages/folders → `@wallibee/*`, `app/`; CI job ids unchanged.
4. **Rename Step C1:** `WALLIBEE_*` with `KINWALL_*` fallback.
5. **Ports + edition manifests:** interfaces; self-hosted adapters wrapping current code; Hosted manifest that refuses to start; `contract-selfhosted`; Serve-listener classification test.
6. **Household neutralization:** defaults moved to setup files; scan patterns extended.
7. **Wallibee.app:** Swift shell, Keychain broker, Sparkle, wizard, pairing, export/backups; includes the C2/D migrator with rollback.
8. **Beta 0 connectors** (Google, ICS, email recipe, Genesis, local cameras, Tailscale hardening). One PR per connector.
9. **Control plane + mail** (after Cloudflare approvals).
10. **Public readiness:** CONTRIBUTING (DCO), THIRD_PARTY_NOTICES, `license-audit`; privacy-scanned code snapshot added to rexnfx79/Wallibee.
11. **Hosted adapters** (H1), `contract-hosted`, `tenant-isolation`, `migrations`.
12. **Connector + video** (H2), `connector` job.
13. **Release-train workflows:** environments with owner as required reviewer; `mac-app`, `agpl-source-offer`.
14. **Branch-rules PR:** rename job ids, promote new checks to required (same-day owner approval).

---

## 11. Open questions

### Answered (Dec 14, 2026)

1. **Where does household data live?** Two editions: self-hosted on the family's machine; Hosted multi-tenant with isolation and encryption.
2. **Registrar?** Spaceship (done); Cloudflare Free DNS (done).
3. **License?** AGPL-3.0.
4. **Public release method?** A new public repo, rexnfx79/Wallibee, seeded from a clean privacy-scanned snapshot. No history rewrite, no visibility flip of the private repo.
5. **Edition selection?** Pinned at build time for distributables; `WALLIBEE_EDITION` override for dev/test only.
6. **Editing?** In the roadmap (see decision 6).

### Still open

1. **Remote access (Proposed):** adopt the proposal (Tailscale self-hosted; login+2FA + connector Hosted)? Reviewer recommends yes, with the [§8](#8-remote-access) hardening.
2. **LAN HTTPS for Beta 0 (Open):** view-only HTTP for TVs + secure origins for editing (recommended), or invest in `lan.wallibee.com` certificates now?
3. **Apple Developer as LLC (D-U-N-S) or individual?** Default lean: LLC.
4. **Google sign-in:** run unverified (warning, 100-user cap shared across installs) while verification is pending? Default lean: yes.
5. **Platforms:** Mac-only (macOS 13+, Apple silicon) for self-hosted beta? Connector on Windows/macOS/Linux for Hosted?
6. **Beta-0 family:** which school system and cameras? This drives S5 scope.
7. **AI providers at Beta 0:** which two?
8. **Grades:** portal-login connectors opt-in for self-hosted? For Hosted, adopt the proposed opt-in portal logins through the home connector?
9. **Cameras:** unofficial Eufy/Arlo/Blink self-hosted experimental after Beta 0; Hosted `na`?
10. **Email address style:** random handle (default lean).
11. **Hosted infrastructure provider:** single-region containers + managed Postgres + KMS (recommended); which provider?
12. **Hosted pricing:** free beta with caps (default lean); price decided before Beta 1 expands Hosted.
13. **Hosted voice:** browser STT only, or off, until counsel review?
14. **Alexa:** out of product (default lean); check kept until the branch-rules update.
15. **Trademark:** knockout search before public marketing (recommended).
16. **CLA:** DCO only (recommended), unless relicensing might be wanted later.

---

## Unverified / preliminary items

Re-check at implementation time:

- K-12 SIS shares (ListEdTech 2025) and "no parent API" claims.
- Community portal and camera libraries: stability and ToS status.
- Cloudflare Email Routing 25 MiB limit; Workers pricing; Zero Trust caps.
- Google OAuth: sensitive-scope verification, 7-day Testing expiry, unverified 100-user cap (and whether it is per project).
- Nest Device Access fee; whether a multi-user Hosted service needs commercial/partner approval.
- Ring official developer program availability.
- Cloudflare free-plan video/tunnel terms (basis for dropping Tunnel).
- Tailscale free-tier user count; how shared-device recipients count; Serve identity headers for shared users.
- Tailscale Serve cert names appearing in CT logs.
- Router DNS-rebinding behavior for private-IP answers (if `lan.wallibee.com` is pursued).
- COPPA and state privacy law applicability to Hosted (counsel).
- Licenses of bundled voice models and weights.
- Trademark proximity of WALLIBEE vs WALLABEE.

---

## Sources

- [The 2025 K-12 SIS Market](https://listedtech.com/blog/the-2025-k-12-sis-market/) (ListEdTech)
- [PowerSchool plugin and OAuth credentials](https://help.schoolday.com/knowledge/manage-the-powerschool-plugin)
- [Infinite Campus OneRoster API](https://kb.infinitecampus.com/help/oneroster-api)
- [ic_parent_api (unofficial)](https://github.com/schwartzpub/ic_parent_api)
- [skyward-rest (unofficial)](https://github.com/Kaelinator/skyward-rest)
- [StudentVue.py](https://github.com/StudentVue/StudentVue.py)
- [Aeries API certificate](https://support.aeries.com/support/solutions/articles/14000040339-how-to-generate-an-aeries-api-certificate)
- [Genesis 3rd-party interfaces](https://support-sis.genesisedu.com/support/solutions/articles/151000076866-list-of-3rd-party-interfaces)
- [Canvas User Observees API](https://canvas.instructure.com/doc/api/user_observees.html)
- [Schoology API authentication](https://developers.schoology.com/api-documentation/authentication/)
- [Google Classroom guardians](https://developers.google.com/workspace/classroom/guides/manage-guardians)
- [Blackbaud SKY API authorization](https://developer.blackbaud.com/skyapi/docs/authorization)
- [Veracross API overview](https://community.veracross.com/s/article/Veracross-API-Overview)
- [Google sensitive scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification)
- [OAuth refresh token expiration](https://developers.google.com/identity/protocols/oauth2#expiration)
- [Unverified app 100-account cap (Nylas notes)](https://developer.nylas.com/docs/cookbook/use-cases/build/fix-google-access-denied/)
- [iCloud app-specific passwords](https://support.apple.com/en-us/121539)
- [Microsoft Graph: list calendars](https://learn.microsoft.com/en-us/graph/api/user-list-calendars?view=graph-rest-1.0)
- [Developer ID signing](https://developer.apple.com/developer-id/)
- [Sparkle](https://sparkle-project.org/)
- [Ring Developer](https://developer.ring.com/)
- [ring-client-api refresh tokens](https://github.com/dgreif/ring/wiki/Refresh-Tokens)
- [eufy-security-client](https://github.com/bropat/eufy-security-client)
- [Nest Device Access registration](https://developers.google.com/nest/device-access/registration)
- [Wyze API key](https://support.wyze.com/hc/en-us/articles/16129834216731-Creating-an-API-Key)
- [pyaarlo](https://github.com/twrecked/pyaarlo)
- [blinkpy](https://pypi.org/project/blinkpy/)
- [Reolink CGI/RTSP/ONVIF](https://support.reolink.com/articles/900000617826-Which-Reolink-Products-Support-CGI-RTSP-ONVIF/)
- [UniFi Protect RTSPS](https://www.smartrtsp.com/cameras/ubiquiti)
- [go2rtc](https://github.com/AlexxIT/go2rtc)
- [Scrypted HomeKit](https://docs.scrypted.app/homekit.html)
- [Email Routing limits](https://developers.cloudflare.com/email-routing/limits/)
- [Cloudflare One account limits](https://developers.cloudflare.com/cloudflare-one/account-limits/)
- [Delivering videos with Cloudflare](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/delivering-videos-with-cloudflare/)
- [tsnet](https://github.com/tailscale/tailscale/blob/main/tsnet/README.md)
