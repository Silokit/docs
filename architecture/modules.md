# Modules

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).  Marker: **(B)** blocked on legal review.

| Class | Members |
| --- | --- |
| Mandatory | Core: Silo context, Policy, Audit, idempotency; security (Sniffer Dog) |
| Mandatory when money is on | Ecommerce + financial integrity enforcement |
| Optional (extensions) | Domain, Launch, Gigs, Platform, Frontend, Deploy |
| Domain templates | Market, Stokvel, Clinic, Taxi, Church, Tutor, Bus, custom |

**Proposed, not approved:** [SK-ARCH-13](sk-arch-13-review.md) would add about 19 modules
(application platform: channels, conversation, memory, context, agent, workflow, evidence,
configuration, communications; infrastructure platform: infrastructure, gateway, database, storage,
backup, disaster recovery, observability, networking, cache, content delivery) and deepen commerce.
None is in the build order yet. Conflicts resolved by [D31](../decisions.md#d31); every module, built or
proposed, is in the [module catalogue](module-catalogue.md).

- **Production boot fails** without security enforcement. **Financial operations fail** without
  financial enforcement.
- **Install** (Admin or CLI): compatibility check → Sniffer Dog scan → Policy → Audit → install →
  tests → readiness.
- **Production trust:** modules must be signed, from approved sources, pinned, scanned, and run with
  least-privilege credentials and documented provenance. Untrusted code runs in a separate isolated
  process or isn't installed. Signing is never treated as a sandbox.
- **One module = one owner:** one folder, maintainer, test suite, release, bounty and SKILL.md.
  Pull requests that touch more than one module are rejected.
- **The bar:** WordPress-level ease, without Magento's mistakes. No core rewrites, raw access, Silo
  leaks, vendor edits, untested modules, or breaking changes without a major version.

## Domain (step 5)
- **Admin flow:** Domain → search → buy (price + R50 fee) → in the background: registrar (Cloudflare
  nameservers, auto-renew, WHOIS privacy, lock) → Cloudflare zone and DNS → SSL Full (Strict), HSTS,
  WAF, per-Silo rate limit, cache rules → hosting vhost and origin certificate → Silo↔domain mapping,
  CORS, CSP.
- **Domain choices:** buy new, already owned (auto-configure through Cloudflare), or a free
  `<app>.silokit.cloud` subdomain. Staging uses `*.staging.silokit.cloud` with no real purchase.
- **DNS, transfers and registrar changes are sensitive changes** (§7). Domain changes need Admin MFA
  and OTP. DNS changes trigger "was it you?". Transfers lock for 24 h. SSL and expiry alerts at
  30/7/1 days. Rolling back code never rolls back the domain.
- Hosting-agnostic. Cloudflare by default, direct DNS optional. Registrar and Cloudflare tokens live
  in the per-Silo vault.
- API: `POST /domains`, `GET /domains/{id}`, plus DNS changes via `/changes` [[D18](../decisions.md#d18)].

## Launch (step 6)
| Module | Provides |
| --- | --- |
| Legal | Terms, Privacy, Refund, POPIA in Zulu + English. A starter, not a substitute for a lawyer. |
| KYC + Payouts | KYC wizard, payout setup, VAT, fraud checks, test payout |
| App Store | Listing, screenshots, data safety, submission checklist |
| Support + Dispute | Dashboard, FAQ bot, auto-replies, dispute intake, hire support through Gigs |
| Growth | SEO, WhatsApp broadcast, referrals, analytics, landing page |
| Trust | Verified badge, reviews, escrow explained in local languages |
| Accounting | GMV, fees, payouts, VAT, export, bank reconciliation, all from the ledger |

Also: Catalog AI, Translation, Beta, Onboarding, Offline / lightweight mode.

## Community Gigs (step 7)
- **Types:** Tester, Support, Promoter, Translator, Designer, Content, Beta User.
- **Flow:** Post → Apply → Hire (escrow funded) → Submit proof → Approve (escrow release: 90% worker,
  10% fee to the platform-owned Silo) or Reject (→ dispute) → Reputation.
- **Worker checks:** verified phone, device fingerprint, rate limits, anti-fake-work checks.
- API: `/gigs`, `/gigs/{id}/submissions`, `/gigs/{id}/approval`.

## Platform (step 8), built on SiloKit itself
- **Community:** forum, jobs, courses, office hours.
- **Marketplace:** templates, modules, frontends (10–20% fee; the author keeps 80–90%).
- **Experts:** Core, Module, Frontend, Launch, Security and Domain experts, hired through escrow.
- **Help Desk / Platform Link:** an opt-in link from a deployed SDK.
  - Scopes are limited to logs, metrics, errors and config. **No secrets.** No money data unless
    explicitly approved.
  - Links expire after 1 h, 1 day or 7 days, can be revoked in one click, and are fully audited.
  - Platform admins get no access to customer Silos.
- **Dashboard:** every deployed SDK, with metrics per Silo.

## Frontend (step 9)
- **Clients:** Web (Blade/React storefront + admin), Flutter (iOS/Android, offline queue), WhatsApp
  bot, SMS bot (Zulu + English, verified webhooks), AI agents (via MCP).
- **One backend, one Silo, one Policy, one audit.** Clients register through
  `/frontend/clients`.
- **Never in a frontend:** money logic, secrets, manual JWT or a manual `X-Silo-Id`.
- **Text:** comes from lang files (en, zu, af, xh, st, ts, ve, nso).
- **UX:** big buttons, one thumb, YEBO/CHA. If an order takes longer than 60 seconds, the frontend
  has failed.

## Deploy (step 10)
- **Targets:** own hosting (Hetzner, AWS, DigitalOcean, Contabo, custom, local) or **SiloKit Cloud**
  (Starter R99 / Growth R499 / Scale R1999 per month).
- **Rollout:** frontends, modules and domain deploy together with Blue/Green, 10% canary, health
  checks and rollback. Code rolls back; data and domain stay.
- **No lock-in:** export a Silo and redeploy elsewhere without losing data, domain or secrets.
- Executed by the **Deployment Controller** (§7).

---
