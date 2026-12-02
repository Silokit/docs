# Decisions register

> Every conflict found between the v12 product spec, the v12.1.1 engineering spec, `silokit/contracts`
> 0.1.0 and the founder's chat decisions, and how it was resolved. Other docs link here as `[D#]`.

| Status | Meaning |
| --- | --- |
| **SETTLED** | Decided by an approved spec (v12.1.1 overrides v12 on engineering; v12 holds where not amended). No action. |
| **RATIFIED** | Not decided by a spec; **approved by the BDFL on 1 Dec 2026**. Recorded in [`contracts/docs/amendments/v12.1.2-decisions.md`](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.2-decisions.md). Contract edits applied in contracts 0.2.0. |
| **BLOCKED** | Needs outside input (legal review, or a v12.1.2 decision). |

## Identity, Silo, data

| ID | Conflict | Resolution | Status |
| --- | --- | --- | --- |
| <a id="d1"></a>D1 | v12 says "all tables have silo_id"; v12.1.1 says "where appropriate" | Every business table in a Silo DB carries `silo_id`. That satisfies both specs. Hub tables carry it only on Silo references. | SETTLED (compatible) |
| <a id="d2"></a>D2 | v12 lists PostgreSQL / MySQL | **PostgreSQL only** for Foundation v1. MySQL comes later with its own conformance, isolation and financial tests. | SETTLED (P13) |
| <a id="d3"></a>D3 | v12 puts `points`, `bounties` and `pool` in the Hub | The Hub keeps only **non-financial** points records. Bounty, pool and gig-fee **money** is recorded in the **platform-owned Silo**. No inter-Silo transfers in Foundation v1. | SETTLED (P5) |
| <a id="d4"></a>D4 | v12 trusts the client's `X-Silo-Id` | The header is only a *requested* Silo. It's trusted after Hub membership + Silo Policy checks. Money and admin actions need a live membership check. | SETTLED (P3); 60-second cache is F7, proposed |
| <a id="d5"></a>D5 | Personas as plain roles (Meta "v11") vs PERSON → PERSONA → service principal | v12.1.1 model. Non-humans (jobs, webhooks, agents, Points Bot) are scoped **service principals**. | SETTLED (P4) |

## Facade and modules

| ID | Conflict | Resolution | Status |
| --- | --- | --- | --- |
| <a id="d6"></a>D6 | v12 `$kit->domain->buy()` vs v12.1.1 `$kit->extension('domain')` | `extension()` is canonical. For v12 compatibility, the facade also exposes **property aliases** for optional modules: `$kit->domain` ≡ `$kit->extension('domain')`, which throws `ModuleNotInstalled` if the module is absent. Mandatory capabilities stay direct properties: `catalog`, `orders`, `security`. | RATIFIED (closes the v12.1.2 open compatibility check) |
| <a id="d7"></a>D7 | v12: `module-core/composer.json` requires all 8 modules vs v12.1.1: Domain, Launch, Gigs, Platform, Frontend and Deploy are optional, resolved by the registry | `module-core` requires only `module-core-contracts` plus the mandatory set (security; ecommerce when money is on). Templates declare their optional modules in `silokit.yaml`, and `silokit module install` writes `composer.json` for the user. **The vibe coder still types only `composer require silokit/module-core`.** | RATIFIED |
| <a id="d8"></a>D8 | Meta "v11" module list (payments, catalog, ledger …) | Replaced by the v12 / v12.1.1 module set. | SETTLED |
| <a id="d9"></a>D9 | `silokit/cli`, `templates` and `examples` are named in v12 but missing from the build order | **CLI:** `module-core/bin/silokit` from Gate 1; split into `silokit/cli` at Gate 5. **Marketplace example:** `Silokit/examples` from the start (needed for Foundation v1; placement superseded by [D27](#d27)). **Templates:** live with `module-frontend` / `module-launch` (Gates 3–4); split into `silokit/templates` with `silokit/modules` (step 15). The order itself is unchanged. | RATIFIED |

## Agents, deploy, security

| ID | Conflict | Resolution | Status |
| --- | --- | --- | --- |
| <a id="d10"></a>D10 | v12 Live Agent "Fix Agent" applies fixes after a Yes vs v12.1.1 Live Agent only proposes | Two kinds of fix. **Non-sensitive** fixes (app directory, translations, catalogue/config keys that aren't secrets, payments or security) apply after the user confirms, with a backup and audit. **Sensitive** fixes (production deploy, DNS, migrations, payment config, Policy/security changes, secrets) become a Change → AUTHORIZE by someone with authority (MFA) → executed by the **Deployment Controller**. | RATIFIED |
| <a id="d11"></a>D11 | Live Agent location | Lives in `module-core/src/Core/Agent/`, with no direct Sniffer Dog import; it talks to Sniffer Dog through the facade and audit. Both specs agree. | SETTLED |
| <a id="d12"></a>D12 | v12 Attack Dog (Live Agent auto-triggers a global freeze of payouts, refunds and orders) vs v12.1.1 granular freeze authority | Automated rules may freeze **account, wallet, order**, or a **Silo** only for predefined critical threats (ledger mismatch, mass Silo leak, fake-webhook flood), with immediate escalation. **Platform-wide** freezes only by the BDFL or the delegated security lead. The frozen subject can't lift its own freeze; missed reviews escalate. Live Agent may *propose* Attack Dog but can't lift it. | SETTLED (§10.2) |
| <a id="d13"></a>D13 | Who decides on a self-hosted install (F6) | **The installation owner decides.** They hold platform-wide freeze authority and give real-money approval in place of the BDFL. The rest of the real-money checklist still applies. Official releases and the SiloKit-operated platform keep BDFL / delegated security lead. | DECIDED (BDFL, 1 Dec 2026). Legal consistency review BLOCKED |

## Money

| ID | Conflict | Resolution | Status |
| --- | --- | --- | --- |
| <a id="d14"></a>D14 | v12 Day Test ends with a real order vs v12.1.1 real-money block | Two Day Tests. **Simulated Day Test** runs in CI from Foundation v1 with test providers. **Live Day Test** is allowed only after the real-money gate passes. | RATIFIED (consistent with both) |
| <a id="d15"></a>D15 | v12 escrow Hold / Release / Freeze / Refund vs expanded escrow | Expanded escrow machine (CREATED … HELD … RELEASED / REFUNDED / SETTLED_SPLIT / REVERSED). v12's "freeze on dispute" = escrow `DISPUTED`. | SETTLED (P8); `REVERSED` and fee bucket are F2/F3, proposed |
| <a id="d16"></a>D16 | Fee formula | `basis_points_plus_fixed`, integer basis points, `half_up`, optional min/max, payer buyer or seller = v12's `Amount × % + Fixed`. | SETTLED (contracts match v12) |
| <a id="d17"></a>D17 | **Order lifecycle**: v12 has Created, Paid, Shipped, Delivered, Confirmed, Disputed, Refunded, Completed, Cancelled; contracts have created, awaiting_payment, paid, delivered, confirmed, completed, cancelled | Order tracks **fulfilment only**: `created → awaiting_payment → paid → shipped → delivered → confirmed → completed`, plus `cancelled`. **Add `shipped`** (optional step: paid → delivered stays valid). "Disputed" and "Refunded" become **derived display statuses** from the Escrow / Dispute / Refund machines, so there's one source of truth for money state. | RATIFIED. Applied in contracts 0.2.0 |
| <a id="d18"></a>D18 | v12 API paths vs contracts paths | **Contracts paths are canonical.** v12 verbs are SDK method names. Mapping: `/orders/:id/dispute` → `POST /escrows/{id}/disputes`; `/orders/:id/refund` → `POST /refunds`; `/wallets/me/payout` → `POST /payouts`; `/domains/buy` → `POST /domains`; `/modules/install` → `POST /modules/installations`; `/security/block-ip` and `freeze-wallet` → `POST /security/freezes`; deploy → `POST /changes` + `/approval`. **Not yet in contracts:** `comms/*`, `platform/*`, `security/threats`, `scan-module`, `rotate-secret`, `attack-dog-mode`. Added at their gates. | RATIFIED |
| <a id="d19"></a>D19 | v12.1.2 F1–F10 | **F5** (minimal deletion), **F7**, **F8**, **F9** and **F10** are engineering fixes with no open questions: recommend approving. **F1** and **F4** are sound, but F4's durability mechanism is unspecified: approve the principle and design the mechanism. Hold **F2** (how fees are collected), **F3** (who bears a shortfall) and **F6** (legal). | RATIFIED: F5, F7–F10 approved; F1, F4 approved in principle; F2, F3 held; F6 decided (D13) |

## Governance

| ID | Conflict | Resolution | Status |
| --- | --- | --- | --- |
| <a id="d20"></a>D20 | Pool decay: Meta "v11" (12 months, then linear over 3 months) vs v12 (quarterly 100/75/50/25/0) | v12 quarterly decay; maintaining a module restarts the clock. | SETTLED |
| <a id="d21"></a>D21 | Points Bot in every repo now (v12) vs Gate 5 (v12.1.1) | Points are recorded **manually** under `points.yaml` rules until Gate 5; then the bot. Bounty and pool **payments** wait for the platform-owned Silo **and** the real-money gate; points accrue meanwhile. | SETTLED (P1) + RATIFIED for the payment timing |
| <a id="d22"></a>D22 | Reviews: v12 needs 1 maintainer (2 for money) vs v12.1.1 | Nobody approves their own work; money/security changes need 2 **independent** reviewers; founder bootstrap PRs carry `pending-independent-review`. | SETTLED (P7) |
| <a id="d23"></a>D23 | Irrevocable CLA (v12) | The v12 text stands: irrevocable licence, contributor keeps copyright, fork right. **No external contribution merges until legal review of the CLA + AGPLv3 + App Exception.** | BLOCKED (legal) |

## Chat and labels

| ID | Conflict | Resolution | Status |
| --- | --- | --- | --- |
| <a id="d24"></a>D24 | Day flow, three versions on Dec 1 | The final one: AI creates a project, includes the SDK, and the SDK is the skeleton. Matches v12 §6 and §9.2. | SETTLED |
| <a id="d25"></a>D25 | "v10" and "v11" labels | v11.4–v11.6 were real sub-versions, folded into v12. "v10" (Nov 28 chat) is a label only. The current line is v12 → v12.1 → v12.1.1. | SETTLED |
| <a id="d26"></a>D26 | Where Rankini belongs | Rankini is an **app built on SiloKit** (`src/Rankini/`) on the Market template, later using `module-taxi` / Bus. It becomes the **second reference app** after the marketplace example and a candidate for the Live Day Test. The one-night prototype stays a throwaway demo. | RATIFIED |
| <a id="d27"></a>D27 | PHP SDK layout: v12.1.1 P2 says one monorepo with separately versioned packages | **One repository per PHP package** (`Silokit/module-core-contracts`, `Silokit/module-core`, …), each versioned, released, tested and maintained independently. Controls: a contracts pin per repo, shared reusable CI in `Silokit/.github`, a pin-lag warning, Core's tested combination, org rulesets. Build order unchanged. Amendment: [v12.1.3-p2-polyrepo.md](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.3-p2-polyrepo.md) | DECIDED (BDFL, 1 Dec 2026). Amends P2 |
| <a id="d28"></a>D28 | Build order: security (step 3) and ecommerce (step 4) are both Gate 2, depend only on `module-core-contracts`, and couple at a few touchpoints | **Develop steps 3 and 4 in parallel** against shared interfaces in `module-core-contracts` (freeze checks, security signals, webhook verification results). The order of the steps and Gate 2 acceptance are unchanged: Gate 2 passes only when both modules pass the simulated-transaction test together. Ecommerce fails closed when security can't answer. Amendment: [v12.1.6-d28-gate2-parallel.md](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.6-d28-gate2-parallel.md) | DECIDED (BDFL, 1 Dec 2026). Amends §20 timing only |
| <a id="d29"></a>D29 | Build order: Gates 3 (steps 5–8) and 4 (steps 9–10) are separate gates; Gate 4 depends on Gate 3 only for domain connection and readiness checks | **Develop Gates 3 and 4 in parallel once Gate 3 starts**, after Gate 2 passes. Shared touchpoints (domain connection, readiness checks) are defined in the contracts first. Gate 4 passes only after `module-domain` exists; each gate keeps its acceptance test. Amendment: [v12.1.7-d29-gates-3-4-parallel.md](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.7-d29-gates-3-4-parallel.md) | DECIDED (BDFL, 2 Dec 2026). Amends §18, §20 timing only |
| <a id="d30"></a>D30 | Admin UI look: v12 names Admin pages (dashboard per Silo, Live Agent, Deploy, Changes, Modules, Domain, Gigs, Catalogue, Orders, Wallets, Users, Launch, Security) but no UI kit | **The Admin UI uses [Tabler](https://github.com/tabler/tabler)** (`@tabler/core`, MIT). Conditions: an exact version pinned when `module-frontend` starts, chosen from a release at least two weeks old, with its lockfile and integrity hashes; assets served by SiloKit, never from a CDN, so the Admin keeps a strict Content-Security-Policy; covered by Sniffer Dog's dependency and supply-chain scan. Tabler is presentation only: every Admin action still goes through Core's API, Policy and Audit. Lands with `module-frontend` (Gate 4) | DECIDED (BDFL, 2 Dec 2026) |
| <a id="d31"></a>D31 | SK-ARCH-13 (proposed platform expansion) conflicts with ratified decisions C1–C12 ([review](architecture/sk-arch-13-review.md)) | **Resolved as recommended.** **C1:** one [module catalogue](architecture/module-catalogue.md) now; a module's repository is created when it is verified and assigned a build step. **C2:** each verified module gets a gate by amendment. **C3:** the financial engine stays inside `module-ecommerce` for Foundation v1, behind its internal boundary. **C4:** Core keeps restore and the money gate; backup and DR modules plug in through `Restorer`. **C5:** `module-deploy` plans migrations; Core's `Migrator` runs them. **C6:** SiloKit Hub and Silo data stay on PostgreSQL (D2). **C7:** FAKA's RPO 15 min / RTO 4 h apply only before production. **C8:** financial evidence stays with the financial engine. **C9:** `module-agent` is for application agents; Live Agent stays in Core. **C10:** frontend = client UIs, channels = inbound, communications = outbound. **C11:** `silokit.yaml` stays Core's. **C12:** **FAKA iAction is a separate product that adopts SiloKit once SiloKit is ready**; `examples/marketplace` stays the open proof app. SK-ARCH-13's new modules remain PROPOSED until verified | DECIDED (BDFL, 2 Dec 2026) |

## Contracts work these resolutions created (applied in `silokit/contracts` 0.2.0, 1 Dec 2026)

1. D19: remove the F5, F7, F8, F9 and F10 proposal tags; update the manifest statuses.
1. D13: update the freeze-authority wording for self-hosted installs.
1. D17: amend `order.v1.yaml` (add `shipped`; document disputed/refunded as derived).
2. D6: record the alias rule where facade compatibility is documented (v12.1.2 "compatibility check").
3. D18: add v12 endpoints to OpenAPI as each gate arrives; add the verb → path mapping to `docs/`.
4. Add the v12 text to `contracts/docs/spec/` next to v12.1.1 (a copy is in [spec/](spec/)).

Per `AGENTS.md`, each change updates schemas, fixtures, vectors, manifest and changelog together and
needs BDFL approval.
