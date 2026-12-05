# Glossary

| Term | Meaning |
| --- | --- |
| **Admin** | The web dashboard where an app owner manages modules, domain, deploys, changes, orders, security and more. |
| **App Exception** | Licence term: the creator's app code (`src/MyApp/`) is not AGPL, even though it uses the SDK. |
| **Attack Dog** | Sniffer Dog emergency mode: granular freezes up to platform-wide, under strict authority rules. |
| **BDFL** | Benevolent Dictator For Life: the founder, with final say on money code, releases and governance. |
| **Change** | A recorded sensitive-change request (deploy, DNS, migration, payment config, Policy, secrets) that must be authorized before the Deployment Controller executes it. |
| **Coding Agent** | An external AI (Claude, Lovable, Cursor …) that builds app code in `src/MyApp/` and nothing else. |
| **Contracts** | `silokit/contracts`: the source of truth for API, schemas, events and state machines. SDKs follow it. |
| **Day Test** | Idea at 08:00 → full platform by evening. *Simulated* in CI from Foundation v1; *live* only after the real-money gate. |
| **Deployment Controller** | Executes approved sensitive changes. Never acts without a recorded approval. |
| **Developer Foundation v1** | First milestone: Gates 1 + 2, contributor-ready, simulated money only. |
| **Escrow** | Funds held under a verified state machine until delivery, dispute resolution or refund. |
| **Extension** | An optional module reached through `$kit->extension('name')` (alias `$kit->name`). |
| **Gate** | Implementation stage (1–5) following the locked build order. |
| **Guard Dog** | Sniffer Dog production mode: blocks, freezes and alerts. |
| **Hub** | Global identity and control plane. Never holds money. |
| **Installation owner** | Whoever runs a self-hosted SiloKit installation. Holds platform-wide freeze authority and real-money approval there. |
| **Ledger** | The authoritative double-entry financial journal: append-only, balanced per currency. |
| **Live Agent** | The SDK's built-in assistant: readiness checks, diagnostics, fixes. Sensitive fixes become Changes. |
| **Module Registry** | Core component that discovers, installs, versions and resolves modules. |
| **Never Raw** | Rule: nothing bypasses Core for Silo, Policy, Audit, auth, money, secrets or security. |
| **One-Stop Workshop** | Product rule: nobody should have to leave SiloKit to launch. |
| **PERSON** | A real human identity. |
| **PERSONA** | A PERSON acting in one Silo with a role and attributes. The unit of authorization. |
| **Platform-owned Silo** | The Silo holding the platform's own financial records: fees, gig fees, bounty and pool payments. |
| **Points** | Non-financial contribution credit (`points.yaml`) that decays quarterly over 12 months. |
| **Policy** | Deny-by-default authorization evaluating PERSONA, Silo, resource, action, context and state. |
| **Puppy** | Sniffer Dog dev/staging mode: warns only. |
| **Real-money gate** | Technical block on live funds until reviews, legal, custody, DR and approval (BDFL, or the installation owner when self-hosted) are complete. |
| **Service principal** | Scoped non-human identity for jobs, webhooks and agents. |
| **Silo** | An isolated tenant environment with its own business and financial data. A shared country Silo may hold several tenants ([D45](decisions.md#d45)). |
| **Skeleton** | What the SDK gives a new project: everything except the app's own features, UI and logic. |
| **Sniffer Dog** | The mandatory security capability in `module-security`. |
| **Wallet** | A balance projected from the Ledger. Never a source of truth. |
