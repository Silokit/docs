# Repositories and build order (locked)

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).  Marker: **(B)** blocked on legal review.

| Step | Repository / package | Gate |
| --- | --- | --- |
| 1 | `silokit/contracts` | 1 Foundation |
| 2 | `php-sdk/module-core-contracts` → `php-sdk/module-core` (incl. `bin/silokit`, Live Agent, registry) | 1 |
| 3 | `php-sdk/module-security` | 2 Security + financial engine |
| 4 | `php-sdk/module-ecommerce` | 2 |
| 5 | `php-sdk/module-domain` | 3 Domain, launch, ecosystem |
| 6 | `php-sdk/module-launch` | 3 |
| 7 | `php-sdk/module-gigs` | 3 |
| 8 | `php-sdk/module-platform` | 3 |
| 9 | `php-sdk/module-frontend` | 4 Frontend + deployment |
| 10 | `php-sdk/module-deploy` | 4 |
| 11 | `silokit/flutter-sdk` | 5 Multi-SDK, tooling, Cloud |
| 12 | `silokit/react-sdk` | 5 |
| 13 | `silokit/docs` | 5 |
| 14 | `silokit/mcp` | 5 |
| 15 | `silokit/modules` (+ `silokit/templates` split out) | 5 |
| 16 | Java, Python, Node and Go SDKs | 5 |
| 17 | `silokit/cloud` | 5 |
| 18 | `silokit/points-bot` | 5 |

**Placement of v12 repos that aren't in the order [[D9](../decisions.md#d9)]:**
- CLI: lives in `module-core/bin/silokit` until it's split into `silokit/cli` at Gate 5.
- Marketplace example: lives in `php-sdk/examples/marketplace` until it moves to `silokit/examples`.
- Templates: develop with frontend and launch, then split out at step 15.

**Developer Foundation v1** = Gates 1 + 2. It includes:
- contracts, Core, the Module Registry, security, the ecommerce financial foundation
- a working marketplace example
- CI, isolation tests, and contribution and licence docs

Payments are simulated only.

**Directive.** Don't scaffold every repository up front. Build, test, document and verify each stage.

## `php-sdk` monorepo

```
silokit/php-sdk/
├── module-core-contracts/   interfaces, DTOs, value objects, events, exceptions, extension interfaces — no logic
├── module-core/             thin orchestrator: SiloKit facade, Module Registry, Silo resolver, Policy/Audit hooks,
│                            idempotency, outbox, src/Core/Agent/ (Live Agent), bin/silokit
├── module-security/         Sniffer Dog
├── module-ecommerce/        catalog, orders, payments, fee, ledger, wallet, escrow
├── module-domain/  module-launch/  module-gigs/  module-platform/  module-frontend/  module-deploy/
├── module-stokvel/  module-clinic/  module-taxi/          domain-template modules
├── examples/marketplace/
├── silokit.yaml   composer.json (dev/CI)   README  SKILL  AGENTS  CONTRIBUTING  LICENSE  LICENSE-EXCEPTION
```

- **Dependencies:** `module-core` and every module depend only on `module-core-contracts` at build
  time. Core orchestrates them at runtime through the registry. Module→module dependencies are
  explicit, versioned and checked for cycles.
- **Versioning:** each package has its own SemVer and test suite (security ~10 s, ecommerce ~20 s,
  everything ~2 min). Core pins a tested combination. A fix ships as a module patch → Core bump →
  `composer update silokit/module-core`.
- **Module layout:** `composer.json`, `src/`, `database/migrations/`, `routes/api.php`, `tests/`,
  `README.md`, `SKILL.md`, `AGENTS.md`, `points.yaml`.

---
