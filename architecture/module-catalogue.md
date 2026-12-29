# Module catalogue

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).

Every SiloKit module, built, approved or proposed, in one place ([D31](../decisions.md#d31), C1). A
module gets its own repository when it is **verified and assigned a build step**, or, for the
SK-ARCH-13 modules, when the BDFL approves it for scaffolding ([D37](../decisions.md#d37)).
Statuses follow SK-ARCH-13 Appendix B:

`PROPOSED → VERIFIED → APPROVED → SCAFFOLDED → IN DEVELOPMENT → IMPLEMENTED → TESTED/CONFORMANT → APPROVED FOR RELEASE → PRODUCTION-APPROVED`

No module is production-approved. **No real money** anywhere (v12.1.1 §19). Last updated 4 Dec 2026.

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

## SK-ARCH-13 modules (approved and scaffolded, D37)

Approved by the BDFL on 3 Dec 2026 and scaffolded the same day ([D37](../decisions.md#d37)). Gates
assigned by [D33](../decisions.md#d33); none has a build step yet. Each repository is a **skeleton**: a
Registry entry, a least-privilege manifest, CI, and a README in SK-ARCH-13 Appendix A form (purpose,
boundaries, consumers, dependencies, where to start). No functionality is built.

| Module | Platform | Status | Gate (D33) | Repository | Owns | Does not own |
| --- | --- | --- | --- | --- | --- | --- |
| `module-channels` | Application | SCAFFOLDED | 4 | [Silokit/module-channels](https://github.com/Silokit/module-channels) | Inbound channel connections, webhooks, normalization | Outbound delivery; access decisions from a channel id |
| `module-conversation` | Application | SCAFFOLDED | App Platform milestone | [Silokit/module-conversation](https://github.com/Silokit/module-conversation) | Threads, messages, participants | Long-term memory; authorization |
| `module-memory` | Application | SCAFFOLDED | App Platform milestone | [Silokit/module-memory](https://github.com/Silokit/module-memory) | Governed memory with provenance, retention, deletion | Business records |
| `module-context` | Application | SCAFFOLDED | App Platform milestone | [Silokit/module-context](https://github.com/Silokit/module-context) | Assembling bounded context from authorized sources | Granting data access |
| `module-agent` | Application | SCAFFOLDED | App Platform milestone | [Silokit/module-agent](https://github.com/Silokit/module-agent) | Application agents and governed capability calls | Live Agent (stays in Core, D31 C9) |
| `module-workflow` | Application | SCAFFOLDED | App Platform milestone | [Silokit/module-workflow](https://github.com/Silokit/module-workflow) | General application workflows | Deploy, infrastructure, recovery or financial state |
| `module-evidence` | Application | SCAFFOLDED | App Platform milestone | [Silokit/module-evidence](https://github.com/Silokit/module-evidence) | Non-financial evidence and links to audit | Financial evidence (financial engine, D31 C8) |
| `module-configuration` | Application | SCAFFOLDED | App Platform milestone | [Silokit/module-configuration](https://github.com/Silokit/module-configuration) | Application and Silo runtime settings | `silokit.yaml` and its production rules (Core, D31 C11) |
| `module-communications` | Application | SCAFFOLDED | 4 | [Silokit/module-communications](https://github.com/Silokit/module-communications) | Outbound delivery, consent and suppression at dispatch, typed non-executable templates | Inbound channels; source business domains |
| `module-infrastructure` | Infrastructure | SCAFFOLDED | 5 | [Silokit/module-infrastructure](https://github.com/Silokit/module-infrastructure) | Infrastructure resource lifecycle | Software deployment, recovery |
| `module-gateway` | Infrastructure | SCAFFOLDED | 4 | [Silokit/module-gateway](https://github.com/Silokit/module-gateway) | Ingress routes, safe reload, last-known-good rollback | Tenant routing authority (Core) |
| `module-database` | Infrastructure | SCAFFOLDED | 5 | [Silokit/module-database](https://github.com/Silokit/module-database) | Database provisioning and lifecycle metadata | Tenant routing and access (Core); running migrations (Core) |
| `module-storage` | Infrastructure | SCAFFOLDED | 4 | [Silokit/module-storage](https://github.com/Silokit/module-storage) | Object and file storage contracts and adapters | Authorization of uploads (Policy) |
| `module-backup` | Infrastructure | SCAFFOLDED | 5 | [Silokit/module-backup](https://github.com/Silokit/module-backup) | Backup schedules, verification, restore points, independent key recovery | Restore authority and the money gate (Core, D31 C4) |
| `module-disaster-recovery` | Infrastructure | SCAFFOLDED | 5 | [Silokit/module-disaster-recovery](https://github.com/Silokit/module-disaster-recovery) | Recovery plans, drills, failover orchestration | As above (Core) |
| `module-observability` | Infrastructure | SCAFFOLDED | 4 | [Silokit/module-observability](https://github.com/Silokit/module-observability) | Logs, metrics, traces, health, with redaction | Audit (Core) |
| `module-networking` | Infrastructure | SCAFFOLDED | 5 | [Silokit/module-networking](https://github.com/Silokit/module-networking) | Networks, firewalls, DNS and certificate integration | Domains (`module-domain`) |
| `module-cache` | Infrastructure | SCAFFOLDED | 4 | [Silokit/module-cache](https://github.com/Silokit/module-cache) | Cache contracts, classification (unknown = not cacheable), Silo-scoped keys | Any authoritative state |
| `module-content-delivery` | Infrastructure | SCAFFOLDED | 4 | [Silokit/module-content-delivery](https://github.com/Silokit/module-content-delivery) | CDN and edge delivery, purge, public-only caching | Application content |

## Adoption track (D38)

The [adoption track](repositories.md) builds these ahead of their gates, contracts first; each still
counts in its gate. Order: T1 integration, T2 money (test mode), T3 general modules, T4 operations,
T5 MySQL ([D39](../decisions.md#d39)).

| Package | Track item | Status | Repository | Owns | Does not own |
| --- | --- | --- | --- | --- | --- |
| `symfony-bundle` | T1.1 | IN DEVELOPMENT (agents and the MCP endpoint built 29 Dec 2026, [D73](../decisions.md#d73)) | [Silokit/symfony-bundle](https://github.com/Silokit/symfony-bundle) | Wiring SiloKit into Symfony: services, the hand-off from the app's authentication to Silo and PERSONA resolution, Messenger as the outbox broker | Any Core logic; Core never depends on Symfony |
| `mcp` | Step 14, brought forward ([D73](../decisions.md#d73) MC2) | IN DEVELOPMENT (built 29 Dec 2026; MCP revision 2026-07-28) | [Silokit/mcp](https://github.com/Silokit/mcp) | The MCP server runtime the bundle mounts: the stateless HTTP transport, header and revision checks, `server/discover`, `tools/list`, `tools/call`, input-schema checks | The tools themselves (the application's handlers); who may call them (the delegation and Policy, D73 MC4) |
| `module-launch` | T2.8 (step 6, brought forward) | APPROVED, not started | (at T2.8) | KYC basics for payouts | |
| `module-deploy` | T4.1 (step 10, brought forward) | APPROVED, not started | (at T4.1) | As above | |
| Storage, communications, configuration, observability, cache, conversation, evidence, workflow | T3 | SCAFFOLDED | As above | As above | |
| `module-localization` | Front of the track ([D47](../decisions.md#d47), [D50](../decisions.md#d50)); Gate 4 | APPROVED, not started; contracts written (localization 0.1.0) | (created when its build starts) | Locale resolution, message catalogues and fallback, CLDR formatting, text direction | The application's own text and languages; message templates (D46 C6) |
| `module-auth` | Front of the track ([D40](../decisions.md#d40), [D52](../decisions.md#d52)) | IN DEVELOPMENT (PostgreSQL-tested 11 Dec 2026) | [Silokit/module-auth](https://github.com/Silokit/module-auth) | Phone sign-in, purpose-bound one-time codes and grants, sessions and refresh rotation, devices and "was it you?", phone-change recovery | Who a PERSON is and what they may do (Core: PERSON, resolver, Policy); delivery (`module-communications`) |

Commerce depth from SK-ARCH-13 §9 (cart, checkout orchestration, inventory and reservations,
fulfilment, returns, tax) belongs to `module-ecommerce` and needs contracts before code.

## Where to start

- **Built modules:** each repository's README has a "Not built yet" list and test instructions; CI
  runs PostgreSQL integration tests.
- **Approved modules (steps 5–10):** contracts first. Draft the module's schemas, events and state
  machines in `Silokit/contracts`, then its interfaces in `module-core-contracts`. For Gates 3 and 4,
  the shared touchpoints (domain connection, readiness checks) come first (D29).
- **SK-ARCH-13 modules (scaffolded):** start from the module README's "Where to start". Contracts
  first, as above; Gate 4 modules before Gate 5 and the Application Platform milestone. Open an ADR in
  the module's `docs/decisions/` before changing a boundary.

## Adopters

| Adopter | Relationship |
| --- | --- |
| `examples/marketplace` ("Faka") | The open proof app for Developer Foundation v1 and the Simulated Day Test (vision; D9) |
| **FAKA iAction** | A **separate product** that adopts SiloKit once SiloKit is ready (D31 C12). Its own repositories and business rules stay its own |
| Rankini | An app built on SiloKit; second reference app (D26) |
