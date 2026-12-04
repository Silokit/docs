# Still open

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](README.md).  Marker: **(B)** blocked on legal review.

| Item | Waiting for |
| --- | --- |
| Contract follow-up | escrow-leg machine has no `submitted → cancelled` for a leg whose non-submission is confirmed when a dispute opens (the conformance reference cancels it; `module-ecommerce` follows the reference); F6 shape change (owner approval in place of BDFL in `real-money-enablement`) after legal review; F1/F4 designs; endpoints listed in `contracts/docs/api-mapping.md` at their gates |
| Legal **(B)** | CLA, AGPLv3, App Exception, Commercial licence; F6 consistency check [[D13](decisions.md#d13), [D23](decisions.md#d23)]. Drafts for the review are in [legal/](legal/README.md) (4 Dec 2026, not in force) |
| Gate 3 (open) | BDFL, 3 Dec 2026: `module-gigs` deferred and Gate 3's acceptance test unchanged, so Gate 3 stays open until gigs are built |
| API gap | No SiloKit API yet for registering people (PERSON/PERSONA) or installing Policy documents; the example's operator setup seeds them directly. Scheduled as adoption track T1.2 ([D38](decisions.md#d38)) |
| Adoption track ([D38](decisions.md#d38)) | T1 and T2.1 contracts drafted (contract-author design, for BDFL review): framework integration, Hub API, Policy installation, provider adapter port, Paystack. service escrow and provider fees decided ([D41](decisions.md#d41)) and their contracts written. Next: PHP interfaces in `module-core-contracts`, then Core, `module-ecommerce` (which must move its contracts pin to take escrow 1.0.0-rc.2) and the Symfony bundle; the MySQL design proposal ([D39](decisions.md#d39)) |
| Build (Gate 3–4 dependencies) | `module-deploy`'s `Deployments` (domain connections run only with a test stand-in until then). Core's `ApprovedChanges` is built (`Change\SensitiveChanges`, Hub migration 0007) |
| BDFL approval | **SK-ARCH-13**: its 19 modules are approved and scaffolded ([D37](decisions.md#d37)); the rest of the document stays proposed, and its sources v12.2 and SK-COM-ARCH-001 are missing; **F4 durability and live-money failure scenarios**, proposed in [`contracts/docs/amendments/v12.1.4-f4-control-journal-PROPOSED.md`](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.4-f4-control-journal-PROPOSED.md) (includes a Policy-after-Silo-restore gap in today's code); **operation-level freezes**, proposed in [`v12.1.5-operation-freezes-PROPOSED.md`](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.5-operation-freezes-PROPOSED.md) |
| Review (Gates 3–4) | Touchpoint contracts [`gates-3-4-touchpoints.md`](https://github.com/Silokit/contracts/blob/main/docs/gates-3-4-touchpoints.md): readiness decided ([D35](decisions.md#d35)); domain connection and gigs are contract-author design for review |
| Missing source | The v12.1 text |
