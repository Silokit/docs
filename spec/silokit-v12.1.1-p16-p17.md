> **Filed source, not authoritative.** An export of v12.1.1 (28 Nov 2026) that adds proposals **P16**
> (multi-country applications) and **P17** (Education Kit). Filed 5 Dec 2026.
> Its status lines predate approval: v12.1.1 P1–P15 are **APPROVED** and the approved text is
> [silokit-v12.1.1.txt](silokit-v12.1.1.txt). Where this export differs from that text or from later
> decisions (for example one repository per PHP package by D27, MySQL as a second database by D39), those win.
> P16 and P17 were **approved with changes** on 5 Dec 2026 ([D45](../decisions.md#d45)); the binding text
> is amendment [v12.1.14](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.14-d45-multi-country-and-education.md),
> not sections 3.7 and 3.8 below (for example the Silo field is `tenancy`, not `placement`).

# Silo Kit Architecture & SDK Engineering Specification v12.1.1

Nov 28, 2026

## Status and changes

**Version 12.1.1 is a proposed amendment awaiting BDFL approval.** The v12 product vision stays locked. v12.1 remains the locked engineering reference until this version is approved.

- **Parent:** Silo Kit v12.1, which extends Silo Kit v12
- **Identity:** Silo Kit. *Vibe it. Silo keeps it safe.*
- **BDFL:** Founder
- **License model:** AGPLv3 + Commercial License + App Exception

Tags such as \[P3\] mark proposed decisions listed below. They bind only once approved. This draft was prepared against v12.1; compatibility with the full v12 text is still to be checked.

### Decisions awaiting approval

| ID | Proposed decision | Sections |
| --- | --- | --- |
| P1 | Regroup gates to follow the locked build order; automated Points Bot moves to Gate 5 | 18 |
| P2 | One PHP monorepo, including a handwritten contracts package | 4, 5, 20 |
| P3 | Two-stage routing: Hub membership check, then Silo Policy | 3 |
| P4 | Scoped service principals and trusted webhook-to-Silo mapping | 3 |
| P5 | Platform-owned Silo for platform money; no inter-Silo transfers in Foundation v1 | 3 |
| P6 | Separate Hub audit stream and Silo deletion rules | 9 |
| P7 | Temporary bootstrap review rule; real money stays blocked | 13 |
| P8 | Expanded Escrow lifecycle, partial settlement and chargebacks | 6 |
| P9 | Explicit evidence for funding, release and withdrawal | 2, 6 |
| P10 | Money, concurrency and idempotency rules, with 90-day minimum API key retention | 4, 6 |
| P11 | Point-in-time recovery, RPO of 5 minutes or less | 12 |
| P12 | Optional modules use extensions; classify ecommerce; add module trust controls | 5 |
| P13 | PostgreSQL only for Foundation v1; MySQL later | 12 |
| P14 | Freeze authority, reversal and false-positive handling | 10 |
| P15 | Replace readiness percentages with checklists | 14 |
| P16 | Multi-country applications: a shared Silo per country, dedicated Silos for large tenants, inherited configuration and an application admin hierarchy | 3, 8 |
| P17 | Education Kit: a school edition with education mode locked on, built on the P16 hierarchy, with project export to a normal account | 3, 10 |

### Open items

- [ ] Check this amendment against v12, especially P1, P12 and P13.
- [ ] Obtain legal review of the App Exception and the CLA grant needed for commercial licensing.
- [ ] Obtain legal advice on retention and privacy duties for each operating country.
- [ ] Name the independent financial and security reviewers.

## 1. Purpose

This specification extends the locked Silo Kit v12 product specification. It does not replace the product vision, change the fundamental architecture or silently remove requirements.

It establishes:

1. Technical boundaries between Hub and Silo.
2. A framework-neutral contracts architecture.
3. A scalable PHP SDK module architecture.
4. Stronger financial correctness guarantees.
5. A domain event and asynchronous processing architecture.
6. Stronger authorization, audit and security guarantees.
7. Separation between Coding Agent, Live Agent and Deployment Controller.
8. A contributor-ready development process.
9. Minimum SDK groundwork before inviting contributors and maintainers.
10. Acceptance criteria for the first public developer foundation release.

**Core principle:** build the foundation, prove the architecture, establish the standards, then invite contributors to extend it. Contributors inherit a functioning, documented and testable architecture; every feature need not be complete first.

## 2. Locked architectural invariants

All v12 invariants remain mandatory.

### 2.1 PERSON

A PERSON is a real human identity and may have multiple PERSONAs.

### 2.2 PERSONA

A PERSONA is a PERSON operating within a particular SILO and ROLE. Authorization of human actors evaluates the active PERSONA, not merely the PERSON. Non-human work follows section 3.4.

### 2.3 SILO

A SILO is an isolated tenant environment. Every business operation executes within an authenticated, verified Silo context. Isolation is a critical security requirement.

A Silo must support provisioning, isolation, backup, restore, migration, sharding, deletion and audited administrative operations.

### 2.4 HUB

The Hub is the global control plane. It manages PERSON, PERSONA, the SILO registry, identity and authentication references, module and contributor registries, domains, platform configuration, points and bounties, and community and marketplace references.

The Hub is never the authoritative financial database. Orders, Wallets, Ledger entries and Escrow records belong to the relevant Silo.

### 2.5 Policy

Policy is deny-by-default. Every sensitive operation evaluates PERSON, PERSONA, SILO, ROLE, resource, action and relevant context. Service principals are evaluated in place of PERSON and PERSONA \[P4\]. All denials and sensitive decisions are auditable.

### 2.6 Audit

Audit is append-only and tamper-evident. It records actor, PERSONA, SILO, timestamp, action, resource, request ID, before and after state where appropriate, reason, result and security context. Fields that do not exist for an event are explicitly marked absent.

Secrets, passwords, tokens and payment credentials are never recorded.

### 2.7 Ledger

The Ledger is the authoritative financial journal. It is double-entry, append-only, balanced, transactionally consistent, reconciled and auditable. Debits equal credits for every committed journal, per currency.

### 2.8 Wallet

Wallet is a projection derived from the Ledger. Balances never become an independent source of financial truth. Cached projections are permitted only when reconcilable to the Ledger.

### 2.9 Escrow

Escrow enforces a verified state machine. Funds are not released without a valid transition, verified evidence as defined in section 6.7 \[P9\], Policy authorization, idempotency protection, an Audit record, and any required dispute or delivery conditions.

### 2.10 Never raw

Application code does not bypass Core abstractions for tenant resolution, Policy, Audit, Ledger, Wallet, Escrow, authentication, secret access or security controls. Raw database and HTTP access is governed by approved infrastructure adapters and module boundaries.

## 3. Hub and Silo architecture

### 3.1 Hub database

The Hub holds Persons, Personas, the Silo registry, membership references, module and domain registries, contributor information, platform configuration, points and bounties, global service references, webhook routing references \[P4\] and the Hub audit stream \[P6\]. It stores no authoritative financial records.

Points are non-financial records. Any bounty or pool payment is a financial record held under section 3.5.

### 3.2 Silo database

Each Silo owns its business and financial data. It may use a dedicated database, a database in a shared cluster, or one in a managed shard. The architecture never assumes one database server.

Silo data includes catalogues, orders, payments, wallets, ledger, escrow, fees, audit records, policies, disputes and business-specific records. Where appropriate, tables include `silo_id` for ownership and integrity.

### 3.3 Silo routing \[P3\]

All Silo database access passes through a trusted server-side resolver:

1. Authenticate the request.
2. Resolve the active PERSONA from the Hub.
3. Check Silo membership and status in the Hub, deny by default.
4. Resolve the assigned database connection.
5. Establish an immutable Silo context for the request.
6. Evaluate Silo Policy before every business operation.
7. Ensure queries cannot escape the context.

Before step 6 succeeds, the connection is used only to load Policy, evaluate it and record the decision. `X-Silo-Id`, and any Silo ID supplied by a caller, is a routing hint and never proof of authorization.

### 3.4 Non-human work \[P4\]

Workers, webhooks, migrations and recovery jobs run as named service principals. Each has an explicit purpose, allowed actions and Silo scope, uses short-lived or rotatable credentials, is deny-by-default and is audited. A job for several Silos opens a separate context for each.

Provider webhooks arrive on an opaque endpoint reference that the Hub maps to one Silo and provider account. The reference only routes the request. Before any financial effect, the system:

1. Verifies the webhook using that account's secret.
2. Matches a payment intent in that Silo.
3. Checks provider account, amount and currency.
4. Verifies payment status as required by section 6.

Unmatched events are quarantined for review.

### 3.5 Platform money and inter-Silo payments \[P5\]

A platform-owned Silo holds financial records for bounties, Cloud subscriptions and any platform-collected Gig fees. It follows the same isolation and financial rules as other Silos. Platform administrators gain no access to customer Silos through it.

Gig funds stay in the Silo that owns the transaction. Foundation v1 does not support inter-Silo transfers. A later design requires linked, balanced journals in each Silo, clearing accounts, idempotent events, failure compensation and reconciliation. It must not assume a cross-database transaction.

### 3.6 Silo migration

A Silo must be movable between database servers or clusters. Migration supports consistent snapshots, transaction or change-data capture where required, integrity verification, controlled cutover, rollback, audit and post-migration reconciliation. Cutover prevents two writable primaries. Rollback after new writes must preserve and reconcile those writes.

### 3.7 Multi-country applications \[P16\]

An application can operate in several countries. Each country is its own Silo, and configuration flows down from an application default. The Hub records which Silos belong to which application and country.

**Silo layout**

| Silo | Who uses it | Example ID |
| --- | --- | --- |
| Country Silo (shared) | All small tenants in that country | `SILO-<APP>-ZA` |
| Dedicated Silo | One large tenant in that country | `SILO-<APP>-<TENANT>-ZA` |

A dedicated Silo only gives a large tenant its own processing and database capacity. It keeps the country's admins and Policy, and the country's configuration except for any overrides an admin sets for it.

In a shared country Silo, tenants are separated inside one database. Every tenant-owned record carries `tenant_id`. Policy checks it on every operation, and PostgreSQL row-level security enforces it as a second barrier. Each tenant keeps its own Ledger accounts, Wallets and Escrow records.

**Configuration inheritance**

1. The application default, held in the Hub, sets every key and marks which keys a country may override.
2. The country layer overrides only those keys, for example currency, timezone, tax, fees and payment providers.
3. A dedicated Silo may override keys the country layer allows. Only a country admin or super admin can set these overrides; the tenant cannot.

Security mode, real-money enablement and the contracts version cannot be overridden below the application default. Real money still needs the signed enablement record in section 6. Every configuration change is a Hub operation subject to Policy and Hub Audit.

**Application admin roles**

| Role | Scope | Can |
| --- | --- | --- |
| Super admin | Every country and Silo of the application | Read all data, change the application default, appoint country admins, approve upgrades |
| Country admin | One country: its shared Silo and its dedicated Silos | Manage the country layer, tenants and country function admins |
| Country function admin | One function (finance or support) in one country | Only the actions Policy grants that function |

These are roles over one application's own Silos. They differ from Silo Kit platform administrators, who still gain no access to customer Silos (sections 3.5 and 8). Super admin reads are audited, and that activity is visible only inside the application. Silo Kit platform administrators cannot see it. Reads across Silos open a separate Silo context for each Silo, as in section 3.4. Financial actions still follow sections 6 and 8, so a super admin or finance admin cannot bypass Escrow, Ledger or refund rules.

On Silo Kit Cloud, super admins and platform administrators are always different people. On a self-hosted install, one person usually holds both roles. They remain two separate role assignments, each checked by Policy and recorded in its own audit stream, so platform actions never borrow super admin access or the reverse.

**Moving a tenant between shared and dedicated Silos**

A super admin approves the upgrade in the Hub. The tenant's records move from the shared country Silo to a new dedicated Silo using the migration process in section 3.6. Ledger balances, open Escrows and idempotency records move with it and are reconciled before cutover. The Hub then routes the tenant to the new Silo, and the tenant's records in the shared Silo become read-only until deletion under section 9.2.

A downgrade runs the same process in reverse. The tenant's records move from its dedicated Silo back into the shared country Silo, any dedicated-Silo overrides are dropped, and the dedicated Silo becomes read-only until deletion.

**Required proof tests**

- A tenant in a shared country Silo cannot read or change another tenant's records.
- A country admin cannot reach another country's Silos.
- A function admin cannot act outside its function or country.
- A configuration override of a key the parent layer has locked is rejected.
- A tenant upgrade or downgrade preserves every Ledger balance and open Escrow, and rollback is safe.
- Super admin reads across Silos are audited.
- A tenant cannot set overrides on its own dedicated Silo.
- Silo Kit platform administrators cannot read super admin activity.

**New contracts**

`application/application`, `application/country`, `application/config-layer`, `application/admin-role-assignment`, `silo/tenant` and `silo/tenant-placement-workflow`. The Silo record gains a `placement` field: `shared_country` or `dedicated`.

### 3.8 Education Kit \[P17\]

The Education Kit is a Silo Kit edition for any school or college that teaches IT. It is a multi-country application under section 3.7 whose application default turns education mode on and locks it, so no school, teacher or student can switch it off.

**What education mode locks**

- **No real money.** Real money cannot be enabled, even with a signed enablement record. Only test payment providers work.
- **No real personal data.** Student apps run on synthetic fixtures only. Student accounts hold the minimum needed to sign in, and children's data follows POPIA.
- **Teaching security.** Sniffer Dog still blocks unsafe code and also explains each finding in plain language. Its reports double as marking feedback.
- **Approved publishing.** A teacher approves an app before it is deployed publicly or connected to a domain.

**Roles**

| Education Kit | Section 3.7 role | Scope |
| --- | --- | --- |
| Education department or school group | Super admin | All its schools |
| School | Country admin | The school's shared Silo |
| Teacher | Function admin | Their own classes |
| Student or team | Tenant | Their own projects |

**Low-code building**

Students start from domain templates such as Market, Stokvel and Clinic. The Coding Agent builds with them inside approved directories, and Policy, Audit and isolation come from Core rather than student code.

**Export after school**

A student can export a project into a normal Silo Kit account. Export copies code and configuration, not school records or other students' data. The new account starts with real money off, and enabling it follows section 6 like any other application.

**Required proof tests**

- Real money cannot be enabled in education mode by any role.
- A student cannot see another student's project unless they share a team.
- An app cannot be deployed publicly without teacher approval.
- An exported project carries no school records or other students' data.

## 4. Contracts-first architecture

The repository `silokit/contracts` is the authoritative source of truth for all SDKs, modules and integrations. No SDK independently invents business contracts.

### 4.1 PHP contracts package \[P2\]

`module-core-contracts` is a framework-neutral Composer package in the `silokit/php-sdk` monorepo. Its PHP code is handwritten and must pass conformance tests against a pinned version of `silokit/contracts`. Where they differ, `silokit/contracts` wins.

It contains interfaces, DTOs, value objects, domain events, exceptions, service contracts, extension interfaces, shared enumerations and contract definitions. It contains no database operations, Policy engine, Audit storage or Silo infrastructure.

### 4.2 Contract domains

The repository defines 19 initial domains: Identity, PERSONA, SILO, Module, Policy, Audit, Idempotency, Event, Payment, Fee, Ledger, Wallet, Escrow, Order, Domain, Deployment, Gigs, Security and Frontend connection.

Foundation v1 requires versioned contracts for all of these except Domain, Deployment, Gigs and Frontend connection. Those four must be versioned before their implementing gate. Identity includes PERSON.

### 4.3 Standards

Every contract follows common standards for versioning, error codes, currency, monetary precision, timestamps, timezones, pagination, request IDs, correlation IDs, idempotency, validation, compatibility and deprecation. Money and idempotency follow sections 6.8 and 6.10 \[P10\].

### 4.4 Repository structure

```text
silokit/contracts/
├── openapi/v1/
├── schemas/
│   ├── common/
│   ├── identity/
│   ├── persona/
│   ├── silo/
│   ├── module/
│   ├── policy/
│   ├── audit/
│   ├── idempotency/
│   ├── event/
│   ├── payment/
│   ├── fee/
│   ├── ledger/
│   ├── wallet/
│   ├── escrow/
│   ├── order/
│   ├── domain/
│   ├── deployment/
│   ├── gigs/
│   ├── security/
│   └── frontend-connection/
├── events/
├── state-machines/
├── conformance/
├── fixtures/
├── compatibility/
├── security/
└── README.md
```

`schemas/event/` defines the shared event envelope. `events/` defines individual domain events.

### 4.5 Cross-SDK compatibility

PHP, Flutter, React, Java, Python, Node and Go SDKs consume the same contracts and golden fixtures. They must not develop conflicting interpretations of a business operation.

## 5. PHP SDK module architecture

The repository is `silokit/php-sdk`. Paths such as `php-sdk/module-core` are directories in this monorepo, with separately versioned packages \[P2\].

### 5.1 One-import principle

```php
use SiloKit\Core\SiloKit;

$kit = new SiloKit(siloId: 'SILO-MY-FAKA-ZA');

$kit->catalog;
$kit->orders;
$kit->security;
$kit->extension('domain');
$kit->extension('gigs');
```

Applications need not import every internal module. Core exposes approved capabilities through its facade and Module Registry. The constructor's `siloId` is only a requested Silo. It must pass the resolver in section 3.3, using server-established authentication, before any operation.

### 5.2 Module Registry

The registry handles discovery, registration, version compatibility, dependency resolution, lifecycle, capability registration, service discovery, installation validation, and permitted enablement and disablement.

Installing a module never requires editing vendor Core code. Optional modules register capabilities through extension contracts \[P12\].

```php
$kit->modules()->install('stokvel');
$stokvel = $kit->extension('stokvel');
$stokvel->members()->list();
```

Installation is a privileged operation subject to Policy and Audit. Mandatory capabilities may keep direct facade access.

### 5.3 Dependencies

Arrows mean “depends on at build time”.

```text
module-core        ──▶ module-core-contracts
every other module ──▶ module-core-contracts
```

Core orchestrates modules at runtime through the registry. Modules do not import the whole Core implementation. Module-to-module dependencies are explicit, version-constrained, tested, documented and checked for cycles.

### 5.4 Module classes

| Class | Members |
| --- | --- |
| Mandatory foundations | Core, security enforcement, Policy, Audit, Silo context, idempotency |
| Mandatory when money is enabled \[P12\] | Ecommerce and financial integrity enforcement |
| Optional | Domain, Launch, Gigs, Platform, Frontend, Deploy |
| Domain templates | Market, Stokvel, Clinic, Taxi, Church, Tutor, Bus, custom |

Core holds the enforcement hooks. `module-security` supplies Sniffer Dog. `module-ecommerce` supplies financial services and invariants. Production boot fails without required security. Financial operations fail without required financial enforcement. Catalogue and orders have direct facade access when ecommerce is installed. The final installation policy is encoded in the Module Registry.

### 5.5 Module trust \[P12\]

In-process PHP modules generally share the application's privileges, so interfaces alone cannot enforce Never Raw.

- Production installs only reviewed, signed modules from approved sources, with pinned versions.
- CI checks for forbidden access to databases, networks, secrets and Core internals.
- Database and service credentials use least privilege.
- Untrusted code runs only in a separately isolated process with restricted credentials and network access, or not at all.
- Signing and static checks are not treated as a sandbox.

## 6. Financial engine

The financial engine is a critical subsystem. It is developed and tested before real-money operations are enabled.

### 6.1 Payment orchestration

Responsibilities are separated into payment intent, provider adapter, payment verification, webhook verification, status, settlement, reconciliation, refund and idempotency. Providers may include PayFast, EcoCash, M-Pesa and other approved providers.

A valid webhook signature is not proof of final settlement. The system handles duplicate, delayed and out-of-order webhooks, failed attempts, provider timeouts, settlement discrepancies and manual reconciliation. A timeout means outcome unknown; verify it before retrying any money movement.

### 6.2 Ledger

The Ledger supports accounts, journal entries, debit and credit lines, transaction references, currency, posting status, reconciliation and reversals. Posted entries are never edited or deleted. Corrections use compensating entries.

### 6.3 Atomic posting

A partial debit or credit is never committed as a completed operation. One Silo database transaction coordinates journal entries, financial state, required Audit events and Outbox events.

### 6.4 Wallet

Projections may include available, pending, reserved, frozen and withdrawable. The Ledger remains authoritative, and projections are reconciled automatically.

### 6.5 Escrow state machine \[P8\]

| From | To | Condition |
| --- | --- | --- |
| CREATED | FUNDING\_PENDING | Funding initiated |
| CREATED, FUNDING\_PENDING, FUNDING\_FAILED | CANCELLED or EXPIRED | No collected funds; unknown outcomes resolved first |
| FUNDING\_PENDING | FUNDING\_FAILED | Provider failure confirmed |
| FUNDING\_FAILED | FUNDING\_PENDING | New attempt linked to the same Escrow |
| FUNDING\_PENDING | FUNDED | Funding evidence verified |
| FUNDED | HELD | Ledger hold posted |
| HELD | RELEASE\_PENDING | Release conditions met |
| HELD | REFUND\_PENDING | Refund authorized |
| HELD, RELEASE\_PENDING | DISPUTED | From pending release, only if cancellation or non-submission is confirmed |
| REFUND\_PENDING | DISPUTED | Only if refund cancellation or non-submission is confirmed |
| DISPUTED | RESOLUTION\_PENDING | Resolution under way |
| RESOLUTION\_PENDING | RELEASE\_PENDING or REFUND\_PENDING | Approved decision, which may allocate part to each |
| RELEASE\_PENDING | RELEASED, HELD or SETTLED\_SPLIT | Result by balances below; HELD after partial success or confirmed failure |
| REFUND\_PENDING | REFUNDED, HELD or SETTLED\_SPLIT | Result by balances below; HELD after partial success or confirmed failure |

- Amounts are tracked so that funded = held + released + refunded, including amounts still awaiting provider confirmation within held.
- RELEASED means all funds were released. REFUNDED means all were refunded. SETTLED\_SPLIT means none remain held and both occurred.
- A split decision executes as separate idempotent legs. Remaining approved legs stay recorded while the Escrow returns to HELD between them. A new dispute can suspend unsubmitted legs.
- An unknown provider outcome stays pending until reconciled.
- A dispute after irrevocable submission or release opens a linked post-release case.
- Money arriving after cancellation or expiry does not reopen the Escrow. It is posted as unallocated funds, then refunded or reconciled.
- Chargebacks and provider reversals create linked records and compensating journals. History and terminal states are not rewritten.

Every transition validates current and target state, authorized actor, Policy, required evidence, idempotency, Audit and financial consequences. Invalid transitions and duplicate releases are prevented.

### 6.6 Regulatory boundary

Implementing Escrow software does not by itself grant a right to hold or control customer funds. Each operating country needs an assessment of payment service rules, custody and safeguarding, settlement, licensing, KYC and AML obligations where applicable, consumer protection and tax.

Live operations use legally appropriate provider and custody arrangements. Test adapters work without real customer funds.

### 6.7 Money-movement evidence \[P9\]

| Operation | Required in addition to Policy, idempotency and Audit |
| --- | --- |
| Fund Escrow | Authenticated provider status or settlement record confirming collection into the approved custody arrangement; matching intent, account, amount and currency. A webhook signature or user-uploaded proof alone is insufficient |
| Release | Verified funding, sufficient held amount, delivery or dispute conditions met, no active freeze |
| Withdraw | Settled and reconciled funds, sufficient withdrawable balance, verified destination, no hold or freeze, applicable KYC and AML checks |

Each provider adapter declares which evidence is final for its payment methods and which reversal risks remain. Release is not automatically withdrawal eligibility. Manual evidence requires independent approval.

### 6.8 Money representation \[P10\]

- Amounts are integers in minor units with a currency code. Floating point is prohibited.
- A versioned currency registry defines each currency's scale. APIs serialize amounts as integer strings.
- Contracts define rounding and deterministic remainder allocation for fees and splits.
- Each journal balances separately for each currency. Conversions use clearing accounts and record the rate and its source.

### 6.9 Concurrency \[P10\]

Reservations and spending check balance and post effects in one transaction, using row locks or serializable isolation with bounded retries. A lagging projection never authorizes spending. A balance row used for authorization must be updated in the same transaction as the Ledger and remain reconcilable. External provider calls use a committed reservation and are not held inside an open database transaction.

### 6.10 Idempotency \[P10\]

- API keys are unique per Silo, principal and operation.
- The server stores a hash of the canonical request. Reusing a key with a different payload returns a conflict.
- A uniqueness constraint arbitrates concurrent requests. Later callers receive the stored result or an in-progress response.
- Interrupted operations are recovered or reconciled before re-execution.
- API keys are retained for at least 90 days, and never removed while the outcome is unresolved. Business uniqueness constraints still prevent duplicate financial effects after expiry.
- Provider events are deduplicated by provider, account, event or transaction ID and event type. These references are retained as long as the related financial records.
- Separate business constraints prevent two different events from applying the same money movement.

## 7. Domain events and asynchronous processing

A shared Domain Event architecture includes events such as OrderCreated, PaymentVerified, EscrowFunded, OrderDelivered, OrderConfirmed, EscrowReleased, LedgerPosted, PayoutRequested, PayoutCompleted, RefundIssued and DisputeOpened. Modules communicate through defined contracts and events where appropriate.

### 7.1 Transactional Outbox

1. The business transaction executes.
2. Business changes and the Outbox event commit atomically.
3. A worker publishes the event.
4. A consumer processes it.
5. The consumer records idempotency atomically with its local effect; external effects use provider idempotency or reconciliation.
6. Failed deliveries retry.
7. Poison messages enter a dead-letter queue.

Consumers tolerate duplicate delivery. A message broker is never the sole source of financial truth.

## 8. Policy

Authorization explicitly evaluates:

- **Subject:** PERSON, PERSONA, SILO, ROLE and attributes, or a scoped service principal \[P4\].
- **Resource:** type, ID, Silo and ownership.
- **Action:** for example CREATE, READ, UPDATE, DELETE, APPROVE, RELEASE, REFUND, DEPLOY, INSTALL\_MODULE or ACCESS\_SUPPORT.
- **Context:** request ID, device, IP, time, risk level, authentication assurance and business state.

Every decision returns ALLOW or DENY, a reason, the policy version and relevant context. Sensitive actions require stricter authorization. Support Agents do not automatically gain Escrow release, sellers do not automatically gain refunds, and platform administrators do not automatically gain access to customer Silos.

## 9. Audit and tamper evidence

Append-only Audit is enforced technically, with:

- Restricted update and delete permissions and dedicated writing permissions.
- Hash chaining or equivalent verification, with periodic signed checkpoints.
- Independent backup or immutable storage.
- Retention policies, privacy controls and integrity verification.

Financial durability never depends solely on asynchronous Audit processing. Financial state, journals, required Audit records and Outbox records commit consistently.

### 9.1 Hub and Silo audit \[P6\]

The Hub has its own tamper-evident audit stream for provisioning, identity, membership and registry changes, platform administration, migration, deletion, and authentication or access denials before Silo Policy runs. Silo business decisions go to Silo Audit. Request and correlation IDs link the two.

### 9.2 Silo deletion \[P6\]

Deletion requires authorization, a check for unsettled funds, open disputes and legal holds, and a recorded retention plan. A minimal deletion record stays in Hub Audit. Required financial and audit records move to restricted immutable retention. Other personal data is erased or de-identified as applicable law requires. Backups expire under the retention plan, and restores reapply completed deletions. Retention periods are set after legal review for each country. Audit design should keep unnecessary personal data out of immutable records.

## 10. Sniffer Dog security

Sniffer Dog is a mandatory Core security capability and cannot be disabled in production.

Inspection layers are static analysis, dependency vulnerability analysis, secret scanning, SAST, DAST, Silo isolation tests, financial invariant tests, runtime threat detection and supply-chain verification. Static pattern scanning alone is never presented as proof of security.

### 10.1 Modes

| Mode | Environment | Behaviour |
| --- | --- | --- |
| Puppy | Development and staging | Warnings and reports |
| Guard Dog | Production | Blocking, alerting, freezing and containment |
| Attack Dog | Emergency | May freeze an account, wallet, order, Silo or platform-wide operations |

Emergency response supports granular controls. Platform-wide shutdown is never the only option.

### 10.2 Freeze authority \[P14\]

| Scope | Who may trigger | Reversal |
| --- | --- | --- |
| Account, wallet, order | Approved detection rule or authorized security operator | Authorized human reviewer |
| Silo | Authorized operator; a rule only for predefined critical threats, with immediate escalation | Authorized security lead |
| Platform-wide | BDFL or delegated security lead | BDFL or delegated security lead, after recovery checks |

The subject of a freeze cannot reverse it. Every freeze records scope, evidence, reason and a review deadline. A missed deadline escalates and does not silently unfreeze. Affected parties have a review route. Suspected false positives are reviewed, recorded and used to test and tune rules. Lifting a freeze does not bypass Policy or financial checks.

### 10.3 Emergency access

Break-glass access requires independent recovery credentials, strong MFA, documented authorization, a recorded reason, Audit, alerting and recovery testing. Sniffer Dog must not be a single point of failure that blocks legitimate recovery.

## 11. Agents and deployment

The three components have separate responsibilities.

### 11.1 Coding Agent

Builds application code in approved application directories. It reads contracts, SKILL.md, AGENTS.md, silokit.yaml and relevant module documentation. It does not independently modify Core or vendor code.

### 11.2 Live Agent

Provides configuration assistance, readiness checks, diagnostics, proposed corrections, admin support, and CLI and MCP integration. It never exposes secrets or bypasses Policy. It may modify only approved application and configuration locations under v12 rules.

### 11.3 Deployment Controller

Executes approved deployments. Sensitive changes require authorization, including production deployments, DNS changes, database migrations, payment configuration and security policy changes.

### 11.4 Approval workflow

```text
DETECT → EXPLAIN → PROPOSE → AUTHORIZE → EXECUTE → VERIFY → AUDIT
```

Every sensitive change has a before-state, proposed after-state, validation, approval, execution result, rollback strategy and audit record.

## 12. Infrastructure and observability

The platform must support PostgreSQL, MySQL, Redis, message brokers, object storage, a secrets vault, Nginx, Cloudflare or another WAF, load balancing, database replicas, immutable backups and Infrastructure as Code.

Foundation v1 implements and tests PostgreSQL only. MySQL support follows, with its own conformance and concurrency tests \[P13\].

Observability uses OpenTelemetry, Prometheus, Grafana, centralized structured logs, request IDs, correlation IDs and Silo IDs. Secrets never appear in logs, metrics or traces.

### 12.1 Disaster recovery

The v12 requirements remain: daily backups, restore within one hour, and quarterly disaster recovery testing.

Proposed targets for production \[P11\]:

- **RTO:** 1 hour or less.
- **RPO:** 5 minutes or less, using continuous log archiving and point-in-time recovery alongside daily backups. This still permits some data loss and is not a zero-loss guarantee.
- Payouts and releases stay disabled after recovery until Ledger and provider reconciliation passes. Other safe service may resume first; the recovery report records both times.
- Recovery covers provider events, idempotency records and Outbox state, to prevent repeated money movement.

Recovery also requires backup integrity checks, immutable backup retention, and both Silo-specific and full-platform restoration. Hub and Silo recovery points must be checked for consistency. Replication is not a substitute for backup.

## 13. Contributor and maintainer governance

The v12 contributor model remains, with stricter operational governance.

### 13.1 Contribution independence

Nobody approves their own work. Financial and security-critical changes require two independent reviewers. Maintainer conflicts escalate to an independent reviewer or the BDFL.

**Bootstrap rule \[P7\]:** reviewers may be external before maintainers are appointed. If two are not yet available, founder-authored foundation work may merge after all automated checks pass, with a recorded “pending independent review” label. This is not approval. It never applies to contributors' work. Real-money operations stay technically blocked until two independent reviews cover the code in use. Foundation v1 may ship with pending reviews only if the release states this clearly and real money stays blocked. The exception ends once two qualified reviewers are available; outstanding reviews must still be completed.

### 13.2 Auto Points Bot

The bot calculates points from approved evidence and never invents technical merit. It uses PR labels, linked issues, test results, review decisions, maintainer approval, points.yaml and contribution history. The points ledger is append-only and auditable. Bounty and pool payments remain subject to BDFL approval under v12. Until the bot ships, points are recorded manually under the same rules \[P1\].

### 13.3 Maintainer qualification

A maintainer demonstrates architecture understanding, PERSON/PERSONA/SILO knowledge, testing capability, module knowledge, code review ability, security awareness, versioning and compatibility understanding, and willingness to follow governance and CLA requirements. Appointment is earned through contribution and responsibility, never granted merely to fill vacancies.

## 14. SDK groundwork before open contributions

The first public contribution milestone is a verified PHP SDK foundation, not completion of all SDKs.

### 14.1 Readiness measure \[P15\]

Readiness is decided by the checklists in section 19 with linked evidence, not by estimated completion percentages.

### 14.2 Mandatory work

- **Contracts:** the Foundation v1 domains in section 4.2, Hub and Silo boundaries, API conventions, error codes, golden fixtures and versioning.
- **PHP SDK:** module-core-contracts, module-core, Core facade, Module Registry, Silo resolver, Policy, Audit, idempotency, security and financial foundations, database migrations, event infrastructure, Composer autoloading, service provider, configuration and an example application.

### 14.3 Proof of architecture

A complete marketplace example demonstrates:

1. Application creation.
2. PERSON/PERSONA/SILO resolution.
3. Product catalogue.
4. Policy enforcement.
5. Order creation.
6. Fee calculation.
7. Test payment verification.
8. Escrow funding.
9. Balanced Ledger posting.
10. Delivery confirmation.
11. Escrow release.
12. Wallet projection.
13. Audit.
14. Event processing.
15. Cross-Silo isolation.

### 14.4 Required proof tests

Both unit and database integration tests are required.

- Cross-Silo access is blocked.
- Invalid PERSONA is denied.
- Missing Policy is denied.
- Duplicate Order requests create no duplicates.
- Duplicate webhooks create no duplicate postings.
- Unbalanced Ledger entries are rejected, including per-currency imbalance.
- Invalid Escrow transitions are rejected.
- Unauthorized refunds are denied and audited.
- Audit tampering is prevented or detected.
- Failed event deliveries retry safely.
- Incompatible modules are rejected.
- Secret exposure is detected.
- Forged or mismatched webhook routing has no financial effect \[P4\].
- Service principals cannot act outside their scope \[P4\].
- Concurrent spending cannot overdraw or double-reserve \[P10\].
- Key reuse with a changed payload conflicts, and concurrent duplicates have one effect \[P10\].
- Partial settlement preserves Escrow amount totals; chargebacks preserve history \[P8\].
- Unknown provider outcomes do not trigger a second payout \[P8\].
- Withdrawal without required evidence is denied \[P9\].
- Point-in-time restore and reconciliation succeed before payouts resume \[P11\].

## 15. What contributors can build

The founder establishes the foundation; contributors extend it.

| Component | Founder groundwork | Contributor opportunity |
| --- | --- | --- |
| Contracts | Foundational contracts | New contracts under review |
| Core | Facade, registry, lifecycle | Approved Core improvements |
| Security | Enforcement foundation | Detection rules and integrations |
| Ecommerce | Financial foundations | Payment adapters and extensions |
| Domain | Integration contract | Registrar adapters |
| Launch | Module framework | Country-specific modules |
| Gigs | Lifecycle contracts | Frontends and extensions |
| Platform | Core contracts | Marketplace and community features |
| Flutter, React, Java, Python, Node, Go | Shared contracts | SDK implementations |
| Templates | Blank and marketplace examples | Clinic, Stokvel, Taxi, Church, Bus |
| Documentation | Architecture and contribution guides | Tutorials and examples |
| MCP | Tool and permission contracts | Tool implementations |
| Cloud | Deployment contracts | Hosting integrations |
| Points Bot | Scoring and governance rules | Bot implementation |

Contributor opportunities follow the build order. Contracts listed as founder groundwork for later components are prepared before work on them opens.

## 16. GitHub contributor readiness

Before public invitations, repositories have appropriate README.md, AGENTS.md, SKILL.md, CONTRIBUTING.md, LICENSE, CHANGELOG.md, SECURITY.md, CODE\_OF\_CONDUCT.md, tests, CI workflows, and issue and PR templates. PHP repositories also have composer.json, autoload configuration, static analysis, coding standards and automated test configuration.

The organization configures protected main branches, required status checks, review requirements, signed releases, dependency scanning, security reporting, repository permissions, release versioning and a module compatibility matrix. New contributors do not automatically receive write access.

## 17. Community access levels

| Level | Can | How access works |
| --- | --- | --- |
| 1. Community Member | Join discussions, submit ideas, report issues, suggest features, propose documentation changes | Open participation |
| 2. Contributor | Fork, submit PRs, build approved features, create templates, develop integrations, join technical discussions | Earned through contribution |
| 3. Maintainer | Review, approve within delegated authority, manage releases and roadmaps, enforce quality | Demonstrated capability within repository-specific limits |

Financial, Policy, Audit and Security changes remain subject to stricter review and BDFL governance.

## 18. Implementation gates \[P1\]

Gates group the steps in section 20 and never reorder them. A later gate may have contracts and documentation prepared early, but not implementation that skips the order.

### Gate 1: Foundation (steps 1–2)

- **Repositories and packages:** silokit/contracts, php-sdk/module-core-contracts, php-sdk/module-core.
- **Deliver:** identity contracts, PERSON/PERSONA/SILO, Hub and Silo routing, service principals, module contracts, Module Registry, Policy, Audit, idempotency, event contracts and API conventions.
- **Acceptance:** a basic application resolves isolated Silos and enforces authorization.

### Gate 2: Security and financial engine (steps 3–4)

- **Packages:** module-security, module-ecommerce.
- **Deliver:** Sniffer Dog, Ledger, Wallet, Fee, Escrow, Order, payment abstraction, reconciliation and financial tests.
- **Acceptance:** a complete simulated transaction passes all financial invariants.

### Gate 3: Domain, launch and ecosystem (steps 5–8)

- **Packages:** module-domain, module-launch, module-gigs, module-platform.
- **Deliver:** domain integration, onboarding, readiness checks, Gigs, marketplace, experts, contributor system and platform dashboard.
- **Acceptance:** using a test application, a user installs a reference test module, hires a tester, approves the work and processes a simulated payment.

### Gate 4: Frontend and deployment (steps 9–10)

- **Packages:** module-frontend, module-deploy.
- **Deliver:** hosting adapters, web frontend, Flutter connection contract and reference client, deployment and rollback. The full Flutter SDK remains step 11.
- **Acceptance:** a test application is deployed, connected to a domain and rolled back.

### Gate 5: Multi-SDK, ecosystem tooling and cloud (steps 11–18)

- **Deliver:** Flutter, React, Java, Python, Node and Go SDKs; docs; MCP; module catalogue; Cloud; and automated Points Bot.
- **Cloud:** provisioning, subscription billing, automated scaling, multi-Silo deployment and disaster recovery.
- **Acceptance:** multiple independent clients use the same contracts and financial invariants, and each Gate 5 deliverable passes its own tests.

Basic repository documentation is required at every gate; step 13 delivers the consolidated documentation repository.

## 19. Founder readiness checklist

Before inviting founding contributors:

- [ ] v12 and v12.1 documented as locked references, with v12.1.1 approval status recorded
- [ ] Hub and Silo database and routing model documented
- [ ] Core contracts and schemas versioned
- [ ] Module interfaces and dependency rules defined
- [ ] Event, error and idempotency standards defined
- [ ] Composer installation works
- [ ] Core facade and Module Registry work
- [ ] PERSON/PERSONA/SILO lifecycle implemented
- [ ] Service principals and webhook routing implemented
- [ ] Policy and Audit enforced, including Hub Audit
- [ ] Ledger, Wallet and Escrow foundations work
- [ ] Money, concurrency and idempotency rules tested
- [ ] Example marketplace runs end to end
- [ ] CI runs tests on pull requests
- [ ] All proof tests in section 14.4 pass
- [ ] Static analysis and dependency scanning run
- [ ] Security disclosure process exists
- [ ] CONTRIBUTING and CLA published after legal review
- [ ] AGENTS and SKILL instructions available
- [ ] Issue and PR templates available
- [ ] Branch protection configured
- [ ] Pending independent reviews listed and real money blocked until complete
- [ ] Initial contributor tasks documented

Before appointing founding maintainers, also require:

- [ ] The contributor model tested with real contributions
- [ ] Core ownership boundaries proven; CI, releases and reviews working
- [ ] Demonstrated contribution history
- [ ] Technical review capability
- [ ] Module ownership boundaries
- [ ] Independent review procedures
- [ ] Release responsibilities
- [ ] Conflict-of-interest procedures

## 20. Locked build order

The v12 build order is unchanged:

1. silokit/contracts
2. php-sdk/module-core, including its prerequisite module-core-contracts, built first \[P2\]
3. php-sdk/module-security
4. php-sdk/module-ecommerce
5. php-sdk/module-domain
6. php-sdk/module-launch
7. php-sdk/module-gigs
8. php-sdk/module-platform
9. php-sdk/module-frontend
10. php-sdk/module-deploy
11. silokit/flutter-sdk
12. silokit/react-sdk
13. silokit/docs
14. silokit/mcp
15. silokit/modules
16. Java, Python, Node and Go SDKs
17. silokit/cloud
18. silokit/points-bot

No implementation agent may silently reorder or redesign this sequence. Dependencies may be prepared and documented where necessary.

## 21. First official milestone: Developer Foundation v1

This first independently verifiable, contributor-ready release covers Gates 1 and 2. It includes:

1. Contracts repository.
2. PHP Core.
3. Module Registry.
4. Security foundation.
5. Ecommerce financial foundation.
6. Working marketplace example.
7. Automated CI.
8. Security and isolation tests.
9. Contribution documentation.
10. Licensing and governance documentation.

It is the gateway to founding contributor invitations. It does not claim the full vision is complete, and it does not enable real money by itself. It demonstrates an architecture that is real, testable, extensible and safe enough for external developers to begin contributing.

## 22. Governing principles

1. Silo Kit v12 remains the locked product vision.
2. v12.1 is the locked engineering refinement; v12.1.1 amends it only once approved.
3. Contracts are the source of truth.
4. Core orchestrates and does not contain all business logic.
5. Modules remain independently testable and versioned.
6. PERSON, PERSONA and SILO remain fundamental.
7. Policy remains deny-by-default.
8. Audit remains append-only and tamper-evident.
9. The Ledger remains authoritative.
10. Wallet remains derived from the Ledger.
11. Escrow remains state-machine controlled.
12. Financial operations are idempotent and reconcilable.
13. Events are reliably delivered.
14. Sniffer Dog protects production.
15. The Live Agent does not bypass authorization.
16. Deployment is controlled and auditable.
17. Contributors extend proven contracts.
18. Maintainers earn authority through demonstrated responsibility.
19. Silo Kit remains self-hostable.
20. Silo Kit Cloud creates no platform lock-in.
21. The Day Test remains the long-term product vision.
22. No implementation agent may claim an unimplemented or untested capability is operational.

## Final directive

Begin with `silokit/contracts`. Establish the contracts and validate the architecture, then build `php-sdk/module-core`, with its contracts package first. Continue through the locked build order. Routing, audit and financial contracts are not frozen until the related decisions are approved.

Do not start by generating every repository with empty scaffolding. Do not build the whole ecosystem before proving the foundation. Build, test, document and verify each stage.

**Silo Kit: Vibe it. Silo keeps it safe.**

**Status:** v12 product vision LOCKED. v12.1 engineering architecture LOCKED. v12.1.1 PROPOSED. Developer Foundation v1 is the next implementation milestone.
