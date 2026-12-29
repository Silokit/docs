# Repositories and build order (locked)

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).  Marker: **(B)** blocked on legal review.

| Step | Repository / package | Gate |
| --- | --- | --- |
| 1 | `silokit/contracts` | 1 Foundation |
| 2 | `Silokit/module-core-contracts` → `Silokit/module-core` (incl. `bin/silokit`, Live Agent, registry) | 1 |
| 3 | `Silokit/module-security` | 2 Security + financial engine |
| 4 | `Silokit/module-ecommerce` | 2 |
| 5 | `Silokit/module-domain` | 3 Domain, launch, ecosystem |
| 6 | `Silokit/module-launch` | 3 |
| 7 | `Silokit/module-gigs` | 3 |
| 8 | `Silokit/module-platform` | 3 |
| 9 | `Silokit/module-frontend` | 4 Frontend + deployment |
| 10 | `Silokit/module-deploy` | 4 |
| 11 | `silokit/flutter-sdk` | Unscheduled [[D34](../decisions.md#d34)] |
| 12 | `silokit/react-sdk` | Unscheduled [D34] |
| 13 | `silokit/docs` | 5 Ecosystem tooling and Cloud |
| 14 | `silokit/mcp` (brought forward, [D73](../decisions.md#d73)) | 5 |
| 15 | `silokit/modules` (+ `silokit/templates` split out) | 5 |
| 16 | Java, Python, Node and Go SDKs | Unscheduled [D34] |
| 17 | `silokit/cloud` | 5 |
| 18 | `silokit/points-bot` | 5 |

**Steps 3 and 4 run in parallel** [[D28](../decisions.md#d28)]: security and ecommerce meet only through
interfaces in `module-core-contracts`, and Gate 2 passes only when both pass the simulated-transaction
test together. The order itself is unchanged.

**Gates 3 and 4 run in parallel** [[D29](../decisions.md#d29)], once Gate 2 has passed: their
shared touchpoints (domain connection, readiness checks) are contracts first, and Gate 4 passes only
after `module-domain` exists. Those contracts are drafted (2 Dec 2026, for review):
[`contracts/docs/gates-3-4-touchpoints.md`](https://github.com/Silokit/contracts/blob/main/docs/gates-3-4-touchpoints.md),
with PHP interfaces in `module-core-contracts` (`Readiness\`, `Domain\DomainConnections`).

**Gate contents changed [[D33](../decisions.md#d33), [D34](../decisions.md#d34)]:**
- Gate 4 also takes `module-gateway`, `module-observability`, `module-storage`, `module-cache`,
  `module-content-delivery`, `module-channels` and `module-communications`.
- Gate 5 is **Ecosystem tooling and Cloud**: steps 13, 14, 15, 17, 18 plus `module-infrastructure`,
  `module-database`, `module-networking`, `module-backup` and `module-disaster-recovery`. Its acceptance
  test: each deliverable passes its own tests, and Cloud provisions, scales and recovers a multi-Silo
  test deployment.
- The SDKs (steps 11, 12, 16) are unscheduled. The **Application Platform milestone** (after
  Developer Foundation v1) holds conversation, memory, context, agent, workflow, evidence and
  configuration.
- All 19 were approved and scaffolded as skeleton repositories on 3 Dec 2026
  [[D37](../decisions.md#d37)]; see the [module catalogue](module-catalogue.md). Gates are unchanged.

**Adoption track [[D38](../decisions.md#d38)]**, beside the gates and in parallel with Gate 3, so
applications that already run their own platform code can adopt SiloKit (FAKA iAction first, D31 C12).
Gates, their contents and acceptance tests are unchanged; a module built early still counts in its gate.
Contracts first, general only, no real money. In order:
- **T1 Integration:** `Silokit/symfony-bundle` (new; Core gains no framework dependency), Hub API for
  PERSONs, PERSONAs and Policy documents, atomic idempotency completion and Hub-scoped keys, a broker
  publisher, person-data erasure.
- **T2 Money, test mode:** Paystack adapter, service escrow, payee-allocated provider fees,
  service-principal payouts, amount-based Sniffer Dog rules, settlement status and chargeback webhooks,
  a production `Restorer`, KYC basics (`module-launch`, step 6, brought forward).
- **T3 General modules:** storage, communications, configuration, observability, cache, conversation,
  evidence, workflow; translations ([D47](../decisions.md#d47), at the front of the track under D40).
- **T4 Operations:** `module-deploy` (step 10, brought forward), the Gate 4 and 5 infrastructure
  modules, module-declared admin pages.
- **T5 MySQL 8.4** as a second database [[D39](../decisions.md#d39)], proven by the same tests.

An adopter's **immediate need goes first** [[D40](../decisions.md#d40)]: a general capability an
adopting app needs now moves to the front of the track (or is added to it); the adopter builds none of its own.

Acceptance: a Symfony app in `Silokit/examples`, through the bundle, runs a simulated service sale on
the Paystack test mode (payment, delivery, hold period, release, fee, payout, and rejection and expiry
refunds) and passes every Gate 2 financial invariant. Amendment:
[v12.1.10](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.10-d38-adoption-track.md).

**Placement of v12 repos that aren't in the order [[D9](../decisions.md#d9)]:**
- CLI: lives in `module-core/bin/silokit` until it's split into `silokit/cli` at Gate 5.
- Marketplace example: `Silokit/examples` (needed for Foundation v1) [[D27](../decisions.md#d27)].
- Templates: develop with frontend and launch, then split out at step 15.

**Developer Foundation v1** = Gates 1 + 2. It includes:
- contracts, Core, the Module Registry, security, the ecommerce financial foundation
- a working marketplace example
- CI, isolation tests, and contribution and licence docs

Payments are simulated only.

**Directive.** Don't scaffold every repository up front. Build, test, document and verify each stage.

## PHP packages: one repository each [[D27](../decisions.md#d27)]

Each PHP package is its own repository, with its own versions, releases, issues, CI, maintainers and
access. Composer names don't change (`silokit/module-core` …). Applications still require only
`silokit/module-core`.

| Repository | Contents |
| --- | --- |
| `Silokit/module-core-contracts` | Interfaces, DTOs, value objects, lifecycles, exceptions, extension interfaces. No storage or engines |
| `Silokit/module-core` | Thin orchestrator: SiloKit facade, Module Registry, Silo resolver, Policy/Audit hooks, idempotency, outbox, `src/Core/Agent/` (Live Agent), `bin/silokit` |
| `Silokit/module-security` | Sniffer Dog |
| `Silokit/module-ecommerce` | Catalogue, orders, payments, fee, ledger, wallet, escrow |
| `Silokit/module-domain`, `-launch`, `-gigs`, `-platform`, `-frontend`, `-deploy` | Optional modules |
| `Silokit/module-channels`, `-communications`, `-gateway`, `-observability`, `-storage`, `-cache`, `-content-delivery` | SK-ARCH-13 optional modules, Gate 4 (skeletons, D37) |
| `Silokit/module-infrastructure`, `-database`, `-networking`, `-backup`, `-disaster-recovery` | SK-ARCH-13 optional modules, Gate 5 (skeletons, D37) |
| `Silokit/module-conversation`, `-memory`, `-context`, `-agent`, `-workflow`, `-evidence`, `-configuration` | SK-ARCH-13 optional modules, Application Platform milestone (skeletons, D37) |
| `Silokit/module-stokvel`, `-clinic`, `-taxi` … | Domain-template modules |
| `Silokit/symfony-bundle` | Framework integration for Symfony (adoption track T1.1, [D38](../decisions.md#d38)): an adapter over Core's public interfaces; Core never depends on it. Created 4 Dec 2026, not yet published |
| `Silokit/examples` | Marketplace example |

- **Dependencies:** every module depends at build time only on `module-core-contracts`. Core
  orchestrates modules at runtime through the registry. Module→module dependencies are explicit,
  versioned and checked for cycles.
- **Versioning:** each repository has its own SemVer and test suite. Core pins a **tested
  combination** of exact module versions and tests them together. A fix ships as a module patch →
  Core bump → `composer update silokit/module-core`.
- **Keeping repositories in step:**
  - Each repo pins contracts in `contracts.lock.json`, and conformance fails on mismatch.
  - CI comes from the shared workflow `Silokit/.github/.github/workflows/php-package.yml`, which also
    warns when a pin lags the latest contracts release.
  - Org rulesets enforce the review rules everywhere.
- **Repository layout:** `composer.json`, `contracts.lock.json`, `src/`, `database/migrations/`,
  `routes/api.php`, `tests/`, `README.md`, `SKILL.md`, `AGENTS.md`, `points.yaml`,
  `.github/workflows/ci.yml`.

---
