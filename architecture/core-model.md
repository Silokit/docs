# Core model

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).  Marker: **(B)** blocked on legal review.

## Invariants (never break)

| Concept | Rule |
| --- | --- |
| **PERSON** | A real human. Has many PERSONAs. Not automatically authorized for any Silo. |
| **PERSONA** | PERSON + SILO + ROLE + attributes (Buyer, Seller, Admin, Support, Expert, Tester, Promoter …). Authorization checks the active PERSONA. |
| **Service principal** | Scoped identity for non-human work: jobs, webhooks, agents, Points Bot [[D5](../decisions.md#d5)]. |
| **SILO** | Isolated tenant and unit of sharding. Supports provision, suspend, reactivate, back up, restore, migrate, delete and reconcile, all audited. A leak is a critical incident. A shared country Silo may hold several tenants, kept apart by `tenant_id`, Policy and forced row-level security ([D45](../decisions.md#d45); not built). |
| **HUB** | Identity and control plane. **Never holds money.** |
| **POLICY** | Deny by default. Evaluates subject, PERSONA or service principal, Silo, role and attributes, resource, action, context and business state. Role alone is never enough. Every sensitive decision and denial is audited. |
| **AUDIT** | Append-only and tamper-evident. Separate Hub and Silo streams. Records actor, PERSONA, Silo, request and correlation IDs, IP, before/after, reason and decision. Absent fields are explicitly marked. Never contains secrets. |
| **LEDGER** | The authoritative financial journal. Double-entry, append-only, balanced per currency, reconciled. Corrections use compensating entries. |
| **WALLET** | Per PERSONA per Silo. A projection of the Ledger. Never written on its own. |
| **ESCROW** | Verified state machine. Release needs a valid transition, authorized actor, Policy, evidence, idempotency and audit. Never released on a fake webhook or confirmation. |
| **FEE** | `basis_points_plus_fixed` (integer bp, `half_up`, optional min/max, buyer or seller pays) = Amount × % + Fixed. Configured, versioned, never hidden [[D16](../decisions.md#d16)]. |
| **NEVER RAW** | Nothing bypasses Core for Silo resolution, Policy, Audit, auth, Ledger, Wallet, Escrow, secrets or security. Raw DB and HTTP access only through approved adapters. CI, static analysis and Sniffer Dog block violations. |

## Request path

1. Authenticate.
2. Resolve the PERSONA or service principal in the Hub.
3. Check Hub membership and Silo status. Money and admin actions require a live check [[D4](../decisions.md#d4)].
4. Resolve the Silo's database connection.
5. Establish an **immutable Silo context**.
6. Evaluate Silo Policy.
7. Run isolated queries and transactions.

Headers: `Authorization: Bearer`, `X-Silo-Id` (a request, not a trust), `Idempotency-Key`,
`X-Request-Id`. Webhooks: trusted Hub→Silo routing reference → vault secret → signature → replay check
→ intent match → amount and currency → idempotency → record.

## Data placement [[D1](../decisions.md#d1), [D2](../decisions.md#d2), [D3](../decisions.md#d3)]

| Store | Holds |
| --- | --- |
| **Hub DB** | Persons, personas, Silo registry and memberships, module, domain, contributor and service-principal registries, webhook routing, platform config, **non-financial** points, Hub audit |
| **Silo DB** (one per Silo + replica; dedicated, shared cluster or shard) | Catalogue, orders, payment intents and transactions, wallets, ledger, escrow, fees, disputes, refunds, payouts, policies, domains, gigs, threats, freezes, idempotency, outbox, Silo audit. Every business table has `silo_id`. |
| **Platform-owned Silo** | Platform fees, gig fees, bounty and pool **payments**. No inter-Silo transfers in Foundation v1. |

Database: **PostgreSQL only** for Foundation v1 [[D2](../decisions.md#d2)]; MySQL 8.4 is to be added as a second database, proven by the same tests [[D39](../decisions.md#d39)]. Migrations only add; destructive
changes go through module-core migration primitives.

---
