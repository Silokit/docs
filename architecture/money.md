# Money

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).  Marker: **(B)** blocked on legal review.

## Engine
- Payment orchestration is separate from the ledger, with atomic posting.
- Money is stored as integer minor units with a currency registry. **No floats.** Concurrency rules
  are explicit.
- Idempotency records are kept for at least 90 days after completion. Provider events are
  deduplicated.

## Lifecycles [[D15](../decisions.md#d15), [D17](../decisions.md#d17)]
- **Order** (fulfilment):
  `created → awaiting_payment → paid → [shipped] → delivered → confirmed → completed`, plus
  `cancelled`. "Disputed" and "Refunded" are **display statuses derived** from the machines below,
  never stored on the order.
- **Escrow:** `CREATED → FUNDING_PENDING → FUNDED → HELD → RELEASE_PENDING / REFUND_PENDING / DISPUTED
  → RESOLUTION_PENDING → RELEASED / REFUNDED / SETTLED_SPLIT`; also `CANCELLED`, `FUNDING_FAILED`,
  `EXPIRED`, `REVERSED` (F3). Supports legs, partial settlement, unknown outcomes, late funding and
  chargebacks.
- **Dispute:** `open → under_resolution → resolved | withdrawn`.
- **Refund:** `requested → authorized → submitted → succeeded | failed | unknown`, or `cancelled`.
- Also: payment intent, payout, provider reversal, webhook event, outbox message.

## Evidence
Funding, release and withdrawal each need defined, verifiable evidence: a verified provider webhook
plus Policy, idempotency and audit.

## Real-money gate
Enforced technically, not just documented. Real money is switched on only after all of these:
- two independent qualified reviews of the code actually in use
- financial invariant tests
- provider readiness
- approved custody and settlement arrangements
- country legal and regulatory assessment, with KYC/AML where required
- verified reconciliation
- tested disaster recovery
- explicit BDFL approval, **or, on a self-hosted installation, the installation owner's approval**
  in its place [[D13](../decisions.md#d13)]. Every other item on the checklist still applies.

## v12.1.2 decisions [[D19](../decisions.md#d19)]
- **Approved:** F5 (minimal deletion in Gate 1), F7 (60-second revocation window; live check for
  money and admin), F8 (`hub` or one-Silo idempotency scope), F9 (withdrawn disputes return to HELD),
  F10 (migration primitives in module-core).
- **Approved in principle:** F1 (refunds during recovery), F4 (restore can't undo decisions; the
  durability mechanism is still to be designed).
- **Held:** F2 (fee collection path), F3 (who bears a chargeback shortfall).
- **Decided:** F6. On a self-hosted installation, the installation owner decides freeze authority and
  real-money enablement [[D13](../decisions.md#d13)]. Legal review against AGPLv3, App Exception and Commercial licence is
  still pending.
- Recorded in `silokit/contracts/docs/amendments/v12.1.2-decisions.md`.

## Revenue
- Free self-hosting under AGPL, or a paid Commercial licence.
- Cloud plans at R99 / R499 / R1999 per month.
- Template, module and frontend marketplaces take 10–20%.
- Domains carry a R50 fee; gigs carry 10%.
- Paid enterprise support.

All of it is recorded in the platform-owned Silo.

---
