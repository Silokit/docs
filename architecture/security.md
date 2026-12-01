# Security: Sniffer Dog (`module-security`, mandatory)

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).  Marker: **(B)** blocked on legal review.

Always on and can't be disabled in production. Detection uses static analysis, dependency and
supply-chain checks, secret scanning, SAST/DAST, Silo isolation and financial invariant tests, and
runtime detection. Pattern scanning alone never counts as proof.

**12 smells and their responses:**

| # | Smell | Response |
| --- | --- | --- |
| 1 | Silo leak | 403, audit, alert, short IP block |
| 2 | JWT forgery or theft | Signature, expiry, Silo and device checks; refresh rotation; revoke and re-OTP on reuse |
| 3 | SQLi / XSS / CSRF | Validation, prepared statements, output escaping, WAF |
| 4 | Brute force | 5 OTP attempts per 10 min; 30-min lock; 10 failed logins locks the account with "was it you?" |
| 5 | Fake webhook | Signature verification; escrow is never released on one |
| 6 | Fake admin, support or expert | Deny-by-default Policy; secrets never exposed |
| 7 | Money fraud | Velocity of 10 orders/min freezes; payout > R10k needs admin + MFA; refund > R1k needs support approval |
| 8 | Fake signup, bots, reviews or gigs | Phone verification, device fingerprint; 3 signups per IP per hour |
| 9 | Secret leak | Scanning of Git, logs, audit and API; propose rotation; deploy blocked until rotated |
| 10 | Malicious module | Pre-install scan; install refused |
| 11 | Domain attack | MFA + OTP; DNS-change alert; 24 h transfer lock; SSL watch |
| 12 | DDoS / bots | 100 requests/min per IP; 10 orders/min per PERSONA; Cloudflare, CAPTCHA, scaling |

**Modes:**

| Mode | Where | Behaviour |
| --- | --- | --- |
| Puppy | Dev / staging | Warns and reports only |
| Guard Dog | Production | Blocks, alerts, freezes, contains |
| Attack Dog | Emergency | Granular freezes of account, wallet, order, Silo or platform. Platform-wide shutdown is never the only option. |

**Freeze authority [[D12](../decisions.md#d12)]:**

| Scope | Who may trigger | Who may lift |
| --- | --- | --- |
| Account, wallet, order | Approved detection rule or authorized operator | Authorized human reviewer |
| Silo | Authorized operator, or a rule for predefined critical threats (ledger≠wallet, mass Silo leak, fake-webhook flood) with immediate escalation | Security lead |
| Platform-wide | BDFL or delegated security lead | BDFL or security lead, after recovery checks |

- The frozen subject can never lift its own freeze.
- Each freeze records scope, evidence, reason, initiator and a review deadline. A missed deadline
  escalates; it doesn't unfreeze.
- Affected parties can appeal ("was it you?"), and false positives are used to tune the rules.
- Lifting a freeze never bypasses Policy or reconciliation.
- Break-glass access needs independent credentials, strong MFA, a recorded reason, audit and alerting.
- **Self-hosted installs [[D13](../decisions.md#d13)]:** on a self-hosted installation, **the installation owner decides**:
  they hold platform-wide freeze authority (and lifting). On official releases and the SiloKit-operated
  platform, it belongs to the BDFL or the delegated security lead.

**Interfaces:**
- Admin → Security shows status, threats, blocked IPs, freezes, secret rotation, module scans,
  domain events, logs and thresholds.
- API: `/security/freezes` and `/security/freezes/{id}/lift` today; threats and scans arrive at
  Gate 2 [[D18](../decisions.md#d18)].
- SDK: `$kit->security->{listThreats, freeze, lift, scanModule, proposeSecretRotation}`.

---
