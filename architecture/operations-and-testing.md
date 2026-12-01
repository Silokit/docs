# Scale, infrastructure and recovery

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).  Marker: **(B)** blocked on legal review.

- **App tier:** stateless. Queues (Redis/SQS) with retries and idempotency for orders, payments,
  ledger, comms, domains, deploys and gigs.
- **Cache:** Redis, scoped per Silo, **never for money**.
- **Databases:** one per Silo plus a replica; the Hub DB has a replica too.
- **Edge:** Nginx, Cloudflare (WAF, rate limits, DDoS) and a load balancer.
- **Secrets:** Vault, per Silo, with rotation. Never in Git, logs, audit, the API or the platform.
- **Observability:** logs, metrics, errors and alerts carrying Silo and request IDs.
- **Load targets:** 100 orders/min, 1,000 users and 10 Silos, with zero ledger mismatch, audit loss or
  Silo leak.
- **Recovery:** RTO ≤ 1 h, RPO ≤ 5 min, proven by real tests. After a restore, deletion orders are
  re-enforced, and money movement stays disabled until post-recovery checks pass.

---

## Testing

- **Contracts:** JSON Schema, golden fixtures and conformance vectors for every domain. 26 proof tests
  are `implementation_required`.
- **Suites:**
  - Unit (per module), Integration, Frontend connection
  - End-to-end order flow
  - Security (all 12 smells and every mode)
  - Silo isolation, Policy, money and audit
  - Scaling, Domain, Gigs
  - **Simulated Day Test** in CI
- **Foundation proof (v12.1.1 §14.3):** create an app → PERSON / PERSONA / SILO → catalogue → Policy
  → order → fee → test payment → escrow funding → balanced ledger → delivery → release → wallet
  projection → audit → events → cross-Silo isolation.

---
