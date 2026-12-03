# Still open

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](README.md).  Marker: **(B)** blocked on legal review.

| Item | Waiting for |
| --- | --- |
| Contract follow-up | escrow-leg machine has no `submitted → cancelled` for a leg whose non-submission is confirmed when a dispute opens (the conformance reference cancels it; `module-ecommerce` follows the reference); F6 shape change (owner approval in place of BDFL in `real-money-enablement`) after legal review; F1/F4 designs; endpoints listed in `contracts/docs/api-mapping.md` at their gates |
| Legal **(B)** | CLA, AGPLv3, App Exception, Commercial licence; F6 consistency check [[D13](decisions.md#d13), [D23](decisions.md#d23)] |
| Design | F2 fee collection; F3 shortfall bearer |
| BDFL approval | **SK-ARCH-13** new modules: verification and gate assignment for each (conflicts resolved, [D31](decisions.md#d31)); its sources v12.2 and SK-COM-ARCH-001 are missing; **F4 durability and live-money failure scenarios**, proposed in [`contracts/docs/amendments/v12.1.4-f4-control-journal-PROPOSED.md`](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.4-f4-control-journal-PROPOSED.md) (includes a Policy-after-Silo-restore gap in today's code); **operation-level freezes**, proposed in [`v12.1.5-operation-freezes-PROPOSED.md`](https://github.com/Silokit/contracts/blob/main/docs/amendments/v12.1.5-operation-freezes-PROPOSED.md) |
| Design (Gates 3–4) | Touchpoint draft [`gates-3-4-touchpoints.md`](https://github.com/Silokit/contracts/blob/main/docs/gates-3-4-touchpoints.md) §3: who runs readiness checks (Core's Live Agent or `module-launch`), report lifetime, readiness outside production, which v12 32 items block |
| Contract follow-up (Gate 2) | `module-ecommerce` still pins contracts `143525a`; moving to `bd5799c` means emitting `escrow.gig_id` (null for orders) and implementing `Escrow\ConditionalEscrows` for `module-gigs` |
| Missing source | The v12.1 text |
