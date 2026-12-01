# Agents and change control

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).  Marker: **(B)** blocked on legal review.

| | **Coding Agent** | **Live Agent** | **Deployment Controller** |
| --- | --- | --- | --- |
| Is | Claude, Lovable, Cursor … (external) | Part of the SDK: `module-core/src/Core/Agent/` | Part of `module-deploy` (Core primitives earlier) |
| Does | Builds the app in `src/MyApp/` from contracts, SKILL.md, AGENTS.md and silokit.yaml | Config wizard, 32-item readiness check, diagnostics, Admin chat, CLI + MCP, fixes [[D10](../decisions.md#d10)] | Executes **approved** sensitive changes |
| Never | Configures the platform, deploys, edits Core or vendor | Reveals secrets, bypasses Policy, executes sensitive changes, deploys when NOT READY / Sniffer Dog red / ledger mismatch | Acts without a recorded approval |

**How Live Agent fixes are handled [[D10](../decisions.md#d10)]:**
- **Non-sensitive fix** (for example app code, translations, catalogue settings, non-secret config):
  shown → user confirms → backup → applied → audited.
- **Sensitive change** (production deploy, DNS/domain, migrations, payment config, Policy/security
  rules, secrets):
  **DETECT → EXPLAIN → PROPOSE → AUTHORIZE (by someone with authority, using MFA) → EXECUTE
  (Deployment Controller) → VERIFY → AUDIT.**
  Each change records before-state, proposed after-state, validation, approval, result and rollback
  plan. API: `POST /changes`, `POST /changes/{id}/approval`.

Live Agent and Sniffer Dog talk only through the facade and audit, with no direct imports. *Live Agent
gets you live safely; Sniffer Dog keeps you safe while you're live.*

---
