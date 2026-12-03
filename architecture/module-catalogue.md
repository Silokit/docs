# Module catalogue

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).

Every SiloKit module, built, approved or proposed, in one place ([D31](../decisions.md#d31), C1). A
module gets its own repository when it is **verified and assigned a build step**; until then it lives
here. Statuses follow SK-ARCH-13 Appendix B:

`PROPOSED → VERIFIED → APPROVED → SCAFFOLDED → IN DEVELOPMENT → IMPLEMENTED → TESTED/CONFORMANT → APPROVED FOR RELEASE → PRODUCTION-APPROVED`

No module is production-approved. **No real money** anywhere (v12.1.1 §19). Last updated 3 Dec 2026.

## Built or in the locked build order

| Module | Step / gate | Status | Repository | Owns | Does not own |
| --- | --- | --- | --- | --- | --- |
| `contracts` | 1 / Gate 1 | TESTED/CONFORMANT (0.2.0 draft) | [Silokit/contracts](https://github.com/Silokit/contracts) | Schemas, events, state machines, conformance | Any implementation |
| `module-core-contracts` | 2a / Gate 1 | IN DEVELOPMENT, conforms to contracts 0.2.0 | [Silokit/module-core-contracts](https://github.com/Silokit/module-core-contracts) | PHP value objects and interfaces every module builds on | Logic, storage |
| `module-core` | 2b / Gate 1 | TESTED/CONFORMANT for Gate 1 (PostgreSQL 16) | [Silokit/module-core](https://github.com/Silokit/module-core) | Facade, Silo isolation, Policy, Audit, idempotency, outbox, Module Registry, Silo lifecycle, restore and the money gate, migrations, Live Agent | Domain logic of any module |
| `module-security` | 3 / Gate 2 | TESTED/CONFORMANT for Gate 2 (PostgreSQL 16) | [Silokit/module-security](https://github.com/Silokit/module-security) | Sniffer Dog: freezes, emergency controls, runtime rules, install and supply-chain scans | Policy decisions |
| `module-ecommerce` | 4 / Gate 2 | TESTED/CONFORMANT for Gate 2 (PostgreSQL 16) | [Silokit/module-ecommerce](https://github.com/Silokit/module-ecommerce) | **Financial engine** (Ledger, wallets, escrow, payments, withdrawals, reconciliation) and commerce (products, orders), behind an internal boundary (D31 C3) | A second ledger anywhere; provider SDKs in domain code |
| `module-domain` | 5 / Gate 3 | IN DEVELOPMENT | [Silokit/module-domain](https://github.com/Silokit/module-domain) | Domains, DNS, SSL, registrar adapters | Deployment |
| `module-launch` | 6 / Gate 3 | APPROVED, not started | (at step 6) | Legal, KYC, onboarding, readiness checks | Deployment |
| `module-gigs` | 7 / Gate 3 | APPROVED, not started | (at step 7) | Community gigs with escrow | Money authority (uses the financial engine) |
| `module-platform` | 8 / Gate 3 | APPROVED, not started | (at step 8) | Platform link, experts, marketplace, dashboard | Tenant data |
| `module-frontend` | 9 / Gate 4 (parallel with Gate 3, D29) | APPROVED, not started | (at step 9) | Client UIs: web, Flutter connection, WhatsApp/SMS clients; Admin on Tabler (D30) | Inbound transport, outbound delivery (D31 C10) |
| `module-deploy` | 10 / Gate 4 (D29) | APPROVED, not started | (at step 10) | Releases, rollout, rollback; plans migrations (Core runs them, D31 C5) | Infrastructure lifecycle, recovery |

## Proposed by SK-ARCH-13 (gates assigned, not yet verified)

Each needs verification (purpose, boundaries, contracts, dependencies) and a gate before it gets a
repository. Gates assigned by [D33](../decisions.md#d33) (3 Dec 2026).

| Module | Platform | Status | Gate (D33) | Owns | Does not own |
| --- | --- | --- | --- | --- | --- |
| `module-channels` | Application | PROPOSED | 4 | Inbound channel connections, webhooks, normalization | Outbound delivery; access decisions from a channel id |
| `module-conversation` | Application | PROPOSED | App Platform milestone | Threads, messages, participants | Long-term memory; authorization |
| `module-memory` | Application | PROPOSED | App Platform milestone | Governed memory with provenance, retention, deletion | Business records |
| `module-context` | Application | PROPOSED | App Platform milestone | Assembling bounded context from authorized sources | Granting data access |
| `module-agent` | Application | PROPOSED | App Platform milestone | Application agents and governed capability calls | Live Agent (stays in Core, D31 C9) |
| `module-workflow` | Application | PROPOSED | App Platform milestone | General application workflows | Deploy, infrastructure, recovery or financial state |
| `module-evidence` | Application | PROPOSED | App Platform milestone | Non-financial evidence and links to audit | Financial evidence (financial engine, D31 C8) |
| `module-configuration` | Application | PROPOSED | App Platform milestone | Application and Silo runtime settings | `silokit.yaml` and its production rules (Core, D31 C11) |
| `module-communications` | Application | PROPOSED | 4 | Outbound delivery, consent and suppression at dispatch, typed non-executable templates | Inbound channels; source business domains |
| `module-infrastructure` | Infrastructure | PROPOSED | 5 | Infrastructure resource lifecycle | Software deployment, recovery |
| `module-gateway` | Infrastructure | PROPOSED | 4 | Ingress routes, safe reload, last-known-good rollback | Tenant routing authority (Core) |
| `module-database` | Infrastructure | PROPOSED | 5 | Database provisioning and lifecycle metadata | Tenant routing and access (Core); running migrations (Core) |
| `module-storage` | Infrastructure | PROPOSED | 4 | Object and file storage contracts and adapters | Authorization of uploads (Policy) |
| `module-backup` | Infrastructure | PROPOSED | 5 | Backup schedules, verification, restore points, independent key recovery | Restore authority and the money gate (Core, D31 C4) |
| `module-disaster-recovery` | Infrastructure | PROPOSED | 5 | Recovery plans, drills, failover orchestration | As above (Core) |
| `module-observability` | Infrastructure | PROPOSED | 4 | Logs, metrics, traces, health, with redaction | Audit (Core) |
| `module-networking` | Infrastructure | PROPOSED | 5 | Networks, firewalls, DNS and certificate integration | Domains (`module-domain`) |
| `module-cache` | Infrastructure | PROPOSED | 4 | Cache contracts, classification (unknown = not cacheable), Silo-scoped keys | Any authoritative state |
| `module-content-delivery` | Infrastructure | PROPOSED | 4 | CDN and edge delivery, purge, public-only caching | Application content |

Commerce depth from SK-ARCH-13 §9 (cart, checkout orchestration, inventory and reservations,
fulfilment, returns, tax) belongs to `module-ecommerce` and needs contracts before code.

## Where to start

- **Built modules:** each repository's README has a "Not built yet" list and test instructions; CI
  runs PostgreSQL integration tests.
- **Approved modules (steps 5–10):** contracts first. Draft the module's schemas, events and state
  machines in `Silokit/contracts`, then its interfaces in `module-core-contracts`. For Gates 3 and 4,
  the shared touchpoints (domain connection, readiness checks) come first (D29).
- **Proposed modules:** verification first. Write a one-page proposal for one module (purpose, owns /
  does not own, contracts, events, data and Silo scope, dependencies, tests) against SK-ARCH-13 and
  this catalogue, for BDFL review. No repository until it is verified and given a build step.

## Adopters

| Adopter | Relationship |
| --- | --- |
| `examples/marketplace` ("Faka") | The open proof app for Developer Foundation v1 and the Simulated Day Test (vision; D9) |
| **FAKA iAction** | A **separate product** that adopts SiloKit once SiloKit is ready (D31 C12). Its own repositories and business rules stay its own |
| Rankini | An app built on SiloKit; second reference app (D26) |
