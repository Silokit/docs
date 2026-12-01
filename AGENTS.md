# Instructions for agents

- These docs explain the architecture. They are not its source of truth: v12.1.1 → v12 → recorded BDFL
  decisions → `silokit/contracts` are (see README "Authority").
- Read [README.md](README.md), then [architecture/core-model.md](architecture/core-model.md) and
  [decisions.md](decisions.md), before changing anything.
- When a source changes, update the affected page **and** keep [decisions.md](decisions.md) and
  [open-items.md](open-items.md) consistent. Link decisions as `[D#](decisions.md#d#)`.
- Never present a decision as ratified unless the register says so. Never mark a v12.1.2 proposal
  approved unless the decisions record does.
- Never describe a capability as implemented or tested because it is documented. Today only
  `silokit/contracts` 0.2.0 (draft) exists.
- Never reorder the build order or document scaffolding of repositories ahead of their gate.
- Mark legal blockers with **(B)**.
- Use synthetic examples only (e.g. `SILO-MY-FAKA-ZA`, `my-faka.co.za`). No secrets or personal data.
