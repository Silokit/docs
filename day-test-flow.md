# SiloKit — Day Test Flow
## Idea in the Morning → Full Platform by Evening

> **Rule:** If any step needs manual SSH, DNS, Cloudflare, Nginx, SSL, JWT, or X-Silo-Id — SiloKit FAILED that step.
> Live Agent + Modules + Deploy must handle it.

> **Read this first.** The Day Test is the long-term product target, not today's capability (see
> [vision](vision.md)). It runs in two forms:
>
> - **Simulated Day Test:** in CI from Developer Foundation v1, with **test providers only** (test
>   registrar, test Cloudflare, PayFast sandbox, WhatsApp/SMS test numbers). No real money.
> - **Live Day Test:** the same flow with real money, only **after the real-money gate**
>   (v12.1.1 §19). Until then, the 17:00 "first real order" step runs with test money.
>
> `my-faka` and `my-faka.co.za` are synthetic examples. **FAKA iAction** is a separate product that
> adopts SiloKit once it is ready ([D31](decisions.md#d31) C12). The open proof app is the thin
> marketplace example in [Silokit/examples](https://github.com/Silokit/examples) ([D36](decisions.md#d36)).

### Flow Diagram

```mermaid
flowchart TD
    A[08:00 IDEA<br/>Vibe coder has idea] --> B[08:15 CREATE<br/>silokit create]
    B --> C[09:00 CUSTOMIZE IDEA<br/>AI builds on SDK skeleton]
    C --> D[11:00 MODULES<br/>Install from Admin]
    D --> E[12:00 LIVE AGENT CHECK<br/>silokit agent check --live]
    E --> F[13:00 DOMAIN<br/>Buy from Admin]
    F --> G[14:00 DEPLOY<br/>1-click, Blue/Green + Canary]
    G --> H[15:00 TEST LIVE<br/>Test payments, real flows]
    H --> I[16:00 GO LIVE<br/>Live URL + APK + WhatsApp]
    I --> J[17:00 FIRST ORDER<br/>Escrow + Ledger + Audit]
    J --> K[Evening: FULL PLATFORM]
```

### Timeline

| Time | Step | What Happens | Who Does It |
| --- | --- | --- | --- |
| 08:00 | Idea | Vibe coder: I want FAKA, marketplace for Soweto, Zulu, ZAR, PayFast, Flutter + Web + WhatsApp | Vibe coder |
| 08:15 | Create | `silokit create my-faka --template market --country ZA --frontend flutter,web,whatsapp,sms,agents` (`--country ZA` brings Zulu + English, ZAR, PayFast and POPIA) — Skeleton works, test data, Catalog, Orders, Wallet, Admin, Flutter, WhatsApp, all prebuilt, all secure | Coding Agent + SDK |
| 09:00 | Customize Idea | Agent builds Idea in `src/MyFaka/`, `flutter/lib/screens/`, `whatsapp/flows/`, `resources/lang/zu/` — Vibe coder edits ONLY Idea, text, colors, Catalog — NEVER connection, JWT, Escrow, Silo | Coding Agent |
| 11:00 | Modules | Add Stokvel Module, add PayFast Module — Admin → Modules → Marketplace → Install → Live Agent checks → Done — Or `silokit module install stokvel` — No manual composer, no setup:upgrade, no SSH | Vibe coder + Live Agent |
| 12:00 | Live Agent Check | `silokit agent check --live` — Live Agent: NOT READY, PayFast Live Key missing, WhatsApp Token expired, Domain missing — Live Agent fixes: PayFast key validated, R1.00 payment + refund tested, WhatsApp token rotated, test message sent. Sensitive fixes (payment config, secrets) need the owner's approval with MFA ([D10](decisions.md#d10)) | Live Agent |
| 13:00 | Domain | Admin → Domain → Buy Domain → `my-faka.co.za` → Pay → approve with MFA + OTP → Domain Module configs Cloudflare, DNS, SSL, Hosting, in background | Domain Module |
| 14:00 | Deploy | Admin → Deploy → Choose Hosting: Own (Hetzner) OR Cloud (SiloKit Cloud) → Choose Env: Production → Click Deploy — Live Agent says READY (a production readiness report lasts 1 hour, [D35](decisions.md#d35)), Deploy runs Blue/Green, Canary 10% → 100%, Rollback if fail, all frontends + all modules together, same version, same Silo — No SSH, no git pull, no migrate, no Nginx, no SSL manual | Live Agent + Deploy |
| 15:00 | Test Live | Flutter app buys, Web shows Order, WhatsApp confirms, SMS confirms, Admin shows Order, Escrow HELD, Ledger +1, Audit +1 — Test refund, dispute, all live, with PayFast sandbox payments and real WhatsApp test messages | Vibe coder |
| 16:00 | Go Live | Live Agent: READY TO GO LIVE — Admin → Go Live → Click → App is live at `https://my-faka.co.za`, Flutter APK ready, WhatsApp live, SMS live — Share link on WhatsApp, TikTok, X, gets first buyer | Vibe coder |
| 17:00 | First Order | Buyer buys on Flutter, money held in Escrow, seller gets net after fee, Platform gets fee, Ledger, Audit — Vibe coder sees GMV in Admin, sees Queue 0, sees Errors 0, sees Live Agent Green. **Real money only in the Live Day Test, after the real-money gate** | Buyer |
| Evening | Full Platform | Catalog, Order, Escrow, Ledger, Wallet, Fee, Policy, Audit, Silo, Web, Flutter, WhatsApp, SMS, Agents, Admin, Live Agent, Modules, Domain, Hosting, Cloudflare, SSL, Deploy, Backup, Monitoring — all working, all live, all secure — Not MVP, not demo, not coming soon | SiloKit |

### What Counts as Full Platform

- *Catalog:* Products, prices, stock, images
- *Order:* Create, pay, refund, dispute
- *Money:* Escrow HELD → RELEASED / REFUNDED, Ledger double-entry, Wallet, Fee split
- *Trust:* Policy Deny by default, Audit append-only, Silo isolation
- *Frontends:* Web + Flutter + WhatsApp + SMS + Agents, same API, same Policy, same Audit
- *Ops:* Domain + Cloudflare + SSL + Hosting + Deploy + Backup + Monitoring

### CI Gate — Day Test Must Pass

- CI creates project via `silokit create`
- CI customizes Idea, installs Modules, runs Live Agent check
- CI buys test domain (test registrar, test Cloudflare)
- CI deploys to Staging, checks live URL, checks Flutter, WhatsApp, SMS
- All in < 8 hours simulated, with 0 manual steps, 0 SSH, 0 manual DNS
- *If Day Test fails, SiloKit release fails.*
