# Parity between the self-hosted and hosted editions

> Stub. This file will be generated from `parity/features.yaml` once the parity tooling exists (see [PLAN.md](PLAN.md#editions-and-parity)).

Wallibee ships two editions from one codebase: **self-hosted** and **hosted**. The goal is that a feature is built once in the shared core and works in both editions unless there is a recorded reason it differs.

## Approach

- **Ports and adapters.** Domain services (calendar, chores, lists, meals, grades, cameras, voice) depend only on port interfaces such as storage, secrets, auth, remote access, AI and cameras. Each edition provides its own adapters.
- **Capabilities, not edition checks.** Feature code asks whether a capability is available (for example `caps.has('grades.portalLogin')`), never which edition it is running in. The frontend hides features whose capability is absent.
- **Edition pinned at build time.** Distributables are pinned to one edition when built. The `WALLIBEE_EDITION` override is for dev/test builds only.
- **Parity matrix.** `parity/features.yaml` lists every feature with a status (`ga | beta | experimental | planned | na`) for each edition. If the statuses differ, the entry must record a divergence kind (`sequencing | intentional | blocked-external`), a reason and a future review date. CI fails the check when a review date has passed.
- **Contract tests.** The same port and feature contract suites run against both editions; a suite is skipped only when that edition lacks the capability. Hosted adds a tenant-isolation suite.
- **One release train.** Both editions are released together on a shared monthly train, and security fixes ship to both in the same patch.

## Matrix (planned format)

| Feature | Self-hosted | Hosted | Divergence |
|---|---|---|---|
| Google Calendar two-way | beta | planned | sequencing: hosted track starts after Beta 0 |
