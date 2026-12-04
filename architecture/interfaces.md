# Interfaces

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).  Marker: **(B)** blocked on legal review.

**HTTP API (`/api/v1`, contracts are canonical) [[D18](../decisions.md#d18)].**

| Area | Paths |
| --- | --- |
| Identity | `/persons`, `/personas` |
| Silos | `/silos/{id}/suspend`, `/reactivate`, `/deletion` |
| Platform | `/modules/installations`, `/policy/documents`, `/audit/records`, `/idempotency/...`, `/events` |
| Commerce | `/products`; `/orders` + `/deliver`, `/confirm`, `/cancel`, `/fee-quote`; `/fee-entitlements` |
| Money | `/payment-intents`, `/refunds`, `/payouts`, `/ledger/journals`, `/wallets` |
| Escrow | `/escrows` + `/release-legs`, `/refund-legs`, `/disputes`; `/disputes/{id}/resolution`, `/withdrawal` |
| Security | `/security/freezes` |
| Optional modules | `/gigs`, `/domains` |
| Change control | `/changes`, `/deployments` |
| Frontends and webhooks | `/frontend/clients`, `/webhooks/{ref}` |
| Arriving at their gates | `comms/*`, `platform/*`, security threats and scans |

v12 verb-style paths are SDK method names, not separate endpoints. Every call is checked for Policy,
Silo, audit, idempotency and rate limits.

**CLI (`silokit`).**
- Project: `create`, `dev`, `test`
- Modules: `module install|list`
- Domains and gigs: `domain …`, `gigs …`
- Operations: `deploy`, `admin`, `backup`, `restore`
- Secrets: `secrets rotate` (creates a change)
- Agent and security: `agent check|fix`, `security scan|threats`
- Platform: `platform link|experts`

**Admin.**
- Dashboard per Silo: GMV, orders, escrow, fees, payouts, disputes.
- Pages: Live Agent, Deploy, Changes awaiting approval, Modules, Domain, Gigs, Catalogue, Orders,
  Wallets, Users, Launch, Security.
- Look: [Tabler](https://github.com/tabler/tabler) (`@tabler/core`, MIT), pinned and self-hosted;
  presentation only, every action through Core's API, Policy and Audit [[D30](../decisions.md#d30)].
- Where it lives: the Admin UI is a client in `module-frontend` (Gate 4). Core serves its API, Policy,
  audit, approvals and Live Agent. Each module declares its own pages (`Module\ProvidesAdminPages`
  in `module-core-contracts`): title, route, section, and the Policy action needed to see the page.
  `Module\AdminMenu` builds the menu from what is installed, so a page appears only when its module
  is installed and Policy allows the viewer.

**Events.** Transactional outbox: business change and event commit atomically → worker publishes →
idempotent consumer → retry → dead-letter queue. The event catalogue lives in `contracts/events/`.

---
