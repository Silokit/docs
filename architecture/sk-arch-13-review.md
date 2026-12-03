# SK-ARCH-13 review: proposed platform expansion

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).

**Proposal:** [SK-ARCH-13 v13.0 Revision 3](../spec/sk-arch-13-r3-PROPOSED.md), 2 Dec 2026.
**Status:** conflicts C1–C12 **resolved as recommended** by [D31](../decisions.md#d31) (BDFL, 2 Dec
2026). SK-ARCH-13's new modules stay **PROPOSED** until each is verified and given a build step; they
are listed in the [module catalogue](module-catalogue.md). **Reviewed:** 2 Dec 2026.

> **Update, 3 Dec 2026 ([D36](../decisions.md#d36)):** the BDFL approved all 19 new modules and they are
> scaffolded as skeleton repositories; see the [module catalogue](module-catalogue.md).

SK-ARCH-13 expands SiloKit from the v12 module set into three platforms (Application, Commerce,
Infrastructure) with about 25 modules, and requires every approved module to be published as a
documented skeleton repository. It cites two sources not in these docs: **v12.2** and
**SK-COM-ARCH-001 v1.0.0**. They need adding before review can be complete.

## 1. What fits the ratified architecture

These match what is ratified and, in several cases, already built:

| SK-ARCH-13 | Ratified / built |
| --- | --- |
| Person, Persona, Silo, Hub; Hub never stores orders, money or wallets (§5.1) | Core model; Silo isolation with forced row-level security (Gate 1, built) |
| Policy deny-by-default, append-only tamper-evident Audit, idempotency, Outbox (§5.2) | Core (built, verified on PostgreSQL 16) |
| Financial engine is the sole authority for Ledger, Wallet, Escrow, payments, refunds, payouts; Wallet derives from Ledger (§5.2, §9.2) | `module-ecommerce` (built): Wallet balances follow the Ledger by database trigger and can't be edited |
| One Import Rule; modules talk through contracts, never private internals (§5.4) | D6, D27; modules depend only on `module-core-contracts` |
| Discovery never grants permission (§7.3) | Policy on every action; Registry only checks compatibility |
| Provider-neutral ports and adapters; adapters can't weaken guarantees (§14) | Payments: `ProviderAdapter`, test provider only; live mode blocked (§19 of v12.1.1) |
| Cache never authoritative; financial state never decided from cache (§10.10) | Nothing financial reads a cache today |
| Proposed / verified / scaffolded / implemented / tested / approved are separate states (§19.7, App. B) | Same honesty rule the READMEs already follow |
| Module skeletons must not claim functionality they lack (§19.3) | Same |

## 2. Conflicts that need a BDFL decision

| # | SK-ARCH-13 says | Ratified says | Recommendation |
| --- | --- | --- | --- |
| **C1** | Create and push skeleton repositories for **every** approved module, then implement (§19, §23.3 steps 1–2) | Repositories are created only when their build step starts (v12.1.1 §23; v12.1.3); the 18-step order is locked (§20) | Publish **one module catalogue** now (every proposed module, its status, owner, boundaries and "where to start"), and create a module's repository only when it is verified **and** assigned a build step. That gives contributors the map §19 wants without locking unverified boundaries into repositories. Needs an amendment if you want repositories now |
| **C2** | About 19 new modules: channels, conversation, memory, context, agent, workflow, evidence, configuration, communications, infrastructure, gateway, database, storage, backup, disaster-recovery, observability, networking, cache, content-delivery | Not in the 18-step build order or any gate | Assign each verified module to a gate by amendment. Suggested: Application Platform with Gates 3–5; cache, content delivery, gateway, networking, backup, observability with Gate 4 (deploy); infrastructure and DR with Gate 5 (Cloud) |
| **C3** | "The financial engine" is an authority separate from `module-ecommerce`; commerce only requests financial operations (§9.1–9.2) | `module-ecommerce` *is* Gate 2's financial engine: catalogue, orders, payments, fee, Ledger, Wallet, escrow (repositories.md); built that way | Keep the financial engine inside `module-ecommerce` for Foundation v1, behind an explicit internal boundary (commerce code calls the Ledger, Wallet, Escrow and Payout services, never their tables, which the database already enforces). Splitting out a `module-finance` repository later is a separate amendment |
| **C4** | `module-backup` and `module-disaster-recovery` own backup, restore and recovery orchestration (§10.5–10.6) | Core owns Silo restore and the recovery gate: `SiloRestore`, recovery reports, `FinancialRecovery`, `RecoveryPause` (v12.1.1 §12.2; built) | Core keeps restore authority and the money gate. The new modules orchestrate infrastructure backups and drills and plug in through Core's `Restorer` port |
| **C5** | `module-deploy` owns migration lifecycle (§10.9, §17.1) | Core's `Migrator` is the only migration executor and enforces "migrations only add" and Silo isolation (built) | `module-deploy` plans and schedules migrations; Core's `Migrator` still runs them and enforces the rules |
| **C6** | FAKA: MySQL primary on Server 02; shared MySQL initially (§17.3) | **PostgreSQL only** for Foundation v1; MySQL later with its own conformance tests (D2). Forced row-level security is PostgreSQL | SiloKit Hub and Silo data stay on PostgreSQL. FAKA may use MySQL only for FAKA's own data outside SiloKit, until MySQL conformance exists |
| **C7** | FAKA initial targets: RPO ≤ 15 min, RTO ≤ 4 h, non-HA (§17.3) | Production: RPO ≤ 5 min, RTO ≤ 1 h, proven by tests (v12.1.1 §12.2) | FAKA's initial targets apply only before production (no real money). Production keeps the approved targets, or needs an amendment |
| **C8** | `module-evidence` stores evidence for decisions and disputes (§8.7) | Money-movement evidence belongs to the financial engine (v12.1.1 §6.7; built, used once, held to the Ledger) | Financial evidence stays with the financial engine. `module-evidence` holds non-financial evidence and may link to financial evidence by reference |
| **C9** | `module-agent`: governed agent execution (§8.5) | Coding Agent, Live Agent and Deployment Controller are defined in v12.1.1 §11 and D10; Live Agent lives in Core | `module-agent` covers application agents only; Live Agent stays in Core |
| **C10** | `module-channels` (inbound) and `module-communications` (outbound) | `module-frontend` (step 9) covers web, Flutter, WhatsApp and SMS clients | Draw the line explicitly: `module-frontend` = client UIs; `module-channels` = inbound transport; `module-communications` = outbound delivery |
| **C11** | `module-configuration`: scoped runtime configuration (§8.8) | `silokit.yaml` and `AppConfig` are Core's, with production rules (Sniffer Dog `guard_dog`, no `real_money` toggle) | `silokit.yaml` stays Core's. `module-configuration` handles application and Silo runtime settings and can never weaken Core's rules |
| **C12** | FAKA iAction is an external adopter with its own repositories (`faka-control-plane`, `faka-data-plane`, `faka-infrastructure`) (§23.4) | "Faka" is the marketplace example, the Foundation v1 proof app, in `Silokit/examples` (vision; D9; D27) | Confirm whether FAKA iAction is the same product as the example. Recommended: keep `examples/marketplace` as the open proof app; FAKA iAction is a separate product built on SiloKit |

## 3. Additions with no conflict

- **Adapter Registry and Capability Registry** beside the Module Registry (§7): new Core work.
  Registry changes authorized and audited; no silent fallback to a weaker adapter.
- **Commerce depth** (§9): cart, checkout orchestration, inventory and reservations, fulfilment,
  returns, tax snapshots and independent state machines. Today `module-ecommerce` has products,
  orders, checkout to escrow, payments, withdrawals and reconciliation. These need contracts first
  (contracts repository), then code.
- **Public/private cache classification** (§11), defaulting to not cacheable. It fits the existing
  isolation model; nothing caches today.
- **Template safety** (§8.9.1): typed variables, escaped output, no code execution.
- **Consent and suppression at dispatch time** (§12.4).
- **Backup key recovery independent of the server** (§10.5, §17.3).
- **A second unrelated adopter** to prove reuse (§23.2).

## 4. Gaps in the proposal

- **Build order and gates.** The new modules have no build steps or gate acceptance tests (C2).
- **Contracts first.** v12.1.1 §4 puts contracts before code; SK-ARCH-13 lists the domains but no
  contract artifacts (schemas, events, state machines) for them.
- **Missing sources.** v12.2 and SK-COM-ARCH-001 are cited but not provided.
- **ADRs.** It proposes SK-ADR-001 to 018. SiloKit records decisions as D-numbers in
  [decisions.md](../decisions.md), with amendments in the contracts repository. Recommended: keep
  one register, mapping each SK-ADR topic to a D-number when decided.

## 5. Decisions (D31, 2 Dec 2026)

All recommendations in §2 were adopted. C12: **FAKA iAction is a separate product that adopts
SiloKit once SiloKit is ready.** The questions as they were put:

1. **C1:** module catalogue now and repositories at their build step (recommended), or skeleton
   repositories for every approved module now (amendment)?
2. **C3:** financial engine stays inside `module-ecommerce` for Foundation v1 (recommended)?
3. **C6, C7:** SiloKit data on PostgreSQL; FAKA's MySQL and 15 min / 4 h targets only pre-production?
4. **C12:** is FAKA iAction the same product as the `examples/marketplace` proof app?
5. Approve, change or defer SK-ARCH-13 as a whole, and which modules are in the first milestone after
   Developer Foundation v1.

Gates assigned by [D33](../decisions.md#d33) (3 Dec 2026), and the SDKs left Gate 5 ([D34](../decisions.md#d34)).
Still open: verifying each proposed module (purpose, boundaries, contracts), and the missing v12.2 and
SK-COM-ARCH-001 sources.
