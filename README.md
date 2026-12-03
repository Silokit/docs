# SiloKit documentation

*Vibe it. Silo keeps it safe.*

SiloKit lets anyone with an idea build a real business application with AI, including applications
that handle money. The AI builds the app; the SiloKit SDK provides the skeleton (identity, Silo
isolation, Policy, Audit, Ledger, Escrow, security, deploy) that the AI must not invent.

**Status (1 Dec 2026):**
- Architecture: **ratified**.
- `silokit/contracts`: **0.2.0** draft, git-initialised, 464 tests passing.
- PHP SDK: one repository per package (D27). `module-core-contracts` conforms to contracts 0.2.0.
  `module-core` covers Gate 1 logic (isolation, Policy, audit, idempotency, outbox and events,
  lifecycle, restore); all of it passes against PostgreSQL 16, including the Gate 1 acceptance flow.
  **Gate 2's acceptance test passes** on PostgreSQL 16 (`module-core`): a complete simulated sale,
  partial settlement and recovery, with Sniffer Dog and the financial engine (Ledger, wallets, escrow,
  disputes, payments, withdrawals, reconciliation), **now with fees (F2) and chargebacks (F3)**
  ([D32](decisions.md#d32)). All 14 Gate 2 proof tests are met. **Gate 2 passes** (3 Dec 2026).
- Gates 1 and 2 pass. **Now building `module-domain`** (step 5, Gate 3): domains, DNS changes under
  approval, domain connections (D29), the domain readiness check.
- The marketplace example is a **thin app** ([D36](decisions.md#d36)) and is built: it installs SiloKit
  with Composer, boots from `silokit.yaml` (Core's new `Boot`, with module service providers) and
  runs a complete simulated sale through the facade, tested on PostgreSQL in CI
  ([Silokit/examples](https://github.com/Silokit/examples)), next to the **Blank** template (Core only,
  the application's own Silo-isolated tables). `module-gigs` is deferred (BDFL, 3 Dec), so
  Gate 3 stays open: its acceptance test is unchanged.
- No real money.

## Reading order

| # | Page | For |
| --- | --- | --- |
| 1 | [vision.md](vision.md) | Everyone: mission, One-Stop Workshop, Day Test, licence, brand, reference apps |
| 2 | [architecture/building-an-app.md](architecture/building-an-app.md) | Vibe coders and coding agents: the SDK is the skeleton, one import, facade |
| 3 | [architecture/core-model.md](architecture/core-model.md) | Everyone: PERSON, PERSONA, SILO, HUB, Policy, Audit, Ledger, Wallet, Escrow, Never Raw |
| 4 | [architecture/repositories.md](architecture/repositories.md) | Builders: locked build order, gates, one repository per PHP package |
| 5 | [architecture/modules.md](architecture/modules.md) | Module authors: classes, trust, Domain, Launch, Gigs, Platform, Frontend, Deploy |
| 6 | [architecture/security.md](architecture/security.md) | Security: Sniffer Dog, 12 smells, modes, freeze authority |
| 7 | [architecture/agents-and-change-control.md](architecture/agents-and-change-control.md) | Coding Agent, Live Agent, Deployment Controller |
| 8 | [architecture/money.md](architecture/money.md) | Financial engine, lifecycles, evidence, real-money gate, revenue |
| 9 | [architecture/interfaces.md](architecture/interfaces.md) | HTTP API, CLI, Admin, events |
| 10 | [architecture/operations-and-testing.md](architecture/operations-and-testing.md) | Scale, infrastructure, recovery, test suites |
| 11 | [governance.md](governance.md) | Contributors: levels, reviews, CLA, points, pool |
| — | [architecture/module-catalogue.md](architecture/module-catalogue.md) | Every module, built or proposed: status, boundaries, where to start |
| — | [architecture/sk-arch-13-review.md](architecture/sk-arch-13-review.md) | SK-ARCH-13 platform expansion: what fits, 12 conflicts resolved by [D31](decisions.md#d31) |
| — | [decisions.md](decisions.md) | Register D1–D31: every resolved conflict and its status |
| — | [open-items.md](open-items.md) | What is still blocked or pending |
| — | [glossary.md](glossary.md) | Terms |
| — | [spec/](spec/) | Source specifications |

## Authority

When documents disagree, the higher one wins:

1. **v12.1.1:** approved engineering reference ([spec/silokit-v12.1.1.txt](spec/silokit-v12.1.1.txt)).
2. **v12:** locked product vision, wherever v12.1.1 doesn't amend it ([spec/silokit-v12.md](spec/silokit-v12.md)).
3. **BDFL decisions** recorded in [decisions.md](decisions.md) and
   [`contracts/docs/amendments/v12.1.2-decisions.md`](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.2-decisions.md).
4. **`silokit/contracts`:** source of truth for shapes, operations and lifecycles. SDKs follow it.
Proposals (the v12.1.2 items still held, and [SK-ARCH-13](architecture/sk-arch-13-review.md) apart from its
19 modules, approved by [D37](decisions.md#d37)) are not in force until the BDFL approves them; until then the sources above win.

5. **These docs:** explain and connect the above. If a page contradicts a source above it, the page
   is wrong.

Changing an approved invariant, financial rule, security boundary, build order or public contract
requires a documented amendment and BDFL approval.

## Layout

| Repository | Contents |
| --- | --- |
| [Silokit/contracts](https://github.com/Silokit/contracts) | OpenAPI, schemas, events, state machines, conformance (build step 1; 0.2.0) |
| [Silokit/module-core-contracts](https://github.com/Silokit/module-core-contracts) | PHP contracts package (build step 2a) |
| [Silokit/module-core](https://github.com/Silokit/module-core) | PHP Core: facade, Module Registry, Policy (build step 2b) |
| [Silokit/module-security](https://github.com/Silokit/module-security) | Sniffer Dog (build step 3, Gate 2) |
| [Silokit/module-ecommerce](https://github.com/Silokit/module-ecommerce) | Financial engine and commerce (build step 4, Gate 2; in parallel with step 3 under D28) |
| [Silokit/docs](https://github.com/Silokit/docs) | This documentation (build step 13; architecture docs published early) |

For agents: read [AGENTS.md](AGENTS.md) and [SKILL.md](SKILL.md).
