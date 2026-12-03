# Still open

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](README.md).  Marker: **(B)** blocked on legal review.

| Item | Waiting for |
| --- | --- |
| Contract follow-up | escrow-leg machine has no `submitted → cancelled` for a leg whose non-submission is confirmed when a dispute opens (the conformance reference cancels it; `module-ecommerce` follows the reference); F6 shape change (owner approval in place of BDFL in `real-money-enablement`) after legal review; F1/F4 designs; endpoints listed in `contracts/docs/api-mapping.md` at their gates |
| Legal **(B)** | CLA, AGPLv3, App Exception, Commercial licence; F6 consistency check [[D13](decisions.md#d13), [D23](decisions.md#d23)] |
| BDFL decision | 3 Dec 2026: don't build the marketplace example; skip `module-gigs`. Open: does Developer Foundation v1 still require "a working marketplace example" (repositories.md, D27)? Gate 3's acceptance test ("hires a tester, approves work, processes a simulated payment") needs gigs: amend it, or keep gigs deferred and Gate 3 open? |
| Build (Gate 3–4 dependencies) | Core's `ApprovedChanges` (sensitive-change approval workflow, v12.1.1 §11.4) and `module-deploy`'s `Deployments`: `module-domain` runs only with test stand-ins until they exist |
| BDFL approval | **SK-ARCH-13** new modules: one-page verification for each (conflicts resolved, [D31](decisions.md#d31); gates assigned, [D33](decisions.md#d33)); its sources v12.2 and SK-COM-ARCH-001 are missing; **F4 durability and live-money failure scenarios**, proposed in [`contracts/docs/amendments/v12.1.4-f4-control-journal-PROPOSED.md`](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.4-f4-control-journal-PROPOSED.md) (includes a Policy-after-Silo-restore gap in today's code); **operation-level freezes**, proposed in [`v12.1.5-operation-freezes-PROPOSED.md`](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.5-operation-freezes-PROPOSED.md) |
| Review (Gates 3–4) | Touchpoint contracts [`gates-3-4-touchpoints.md`](https://github.com/Silokit/contracts/blob/main/docs/gates-3-4-touchpoints.md): readiness decided ([D35](decisions.md#d35)); domain connection and gigs are contract-author design for review |
| Missing source | The v12.1 text |
