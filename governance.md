# Contributors and governance

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](README.md).  Marker: **(B)** blocked on legal review.

- **Levels:** Community Member → Contributor (1 merged PR) → Regular Contributor (5 PRs or 1 major
  feature) → Maintainer of one module (3+ months, proven ability) → Core Maintainer → **BDFL** (final
  veto on money code, releases and governance).
- **Reviews [[D22](decisions.md#d22)]:** nobody approves their own work. Money and security changes need two
  independent reviewers. Founder bootstrap PRs are labelled `pending-independent-review`, and that
  label never counts as independent approval.
- **CLA [[D23](decisions.md#d23)] (B):**
  - Irrevocable licence; the contributor keeps copyright and keeps a fork right.
  - Signed with OTP and audit.
  - No external contribution merges until legal review is done.
- **Points [[D20](decisions.md#d20), [D21](decisions.md#d21)]:**
  - Scores: typo/docs 5, small fix 20, medium 50, small feature 50, money bug 100, critical security
    fix or major feature 200, PR review 10, maintaining a module for a quarter 50.
  - Rules live in each module's `points.yaml`. Points are never guessed without a label, and gaming
    is flagged.
  - Recorded **manually** until the Points Bot ships at Gate 5.
- **Pool:**
  - Entitlement lasts 12 months from merge.
  - Quarterly decay: 100 / 75 / 50 / 25 / 0%. Maintaining a module restarts the clock.
  - Share = your decayed points ÷ total points × pool revenue (Commercial + Cloud).
- **Payments:** pool and bounties (R100–R5000) are paid from the platform-owned Silo, with BDFL
  approval, **only after the real-money gate**. Points accrue until then.
- **Benefits:** money, free Commercial and Cloud by tier, reputation, learning, governance votes,
  bounties and ownership.
- **Releases:** SemVer, changelog, tests, readiness and Sniffer Dog checks. No breaking change without
  a major version and an upgrade guide.
- **Security reports** follow `SECURITY.md`, with no public disclosure before a fix.

---
