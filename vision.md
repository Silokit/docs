# Product

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](README.md).  Marker: **(B)** blocked on legal review.

**Mission.** Anyone with an idea can build a real business application with AI, including one that
handles money, on top of engineering they don't have to write themselves.

**One-Stop Workshop.** Nobody should have to leave SiloKit to launch: domain, hosting, Cloudflare,
legal, KYC, app store, support, testers, growth, accounting and experts all happen inside it. Any tab
a launch still needs becomes a module or platform feature in the next version. What stays outside:
the idea, the business itself, paying fees, and bespoke legal or tax work.

**Day Test.** Idea at 08:00 → full platform by 17:00. It's a long-term product target, not a promise
for every app. It runs in two modes [[D14](decisions.md#d14)]:

| Mode | When | Money |
| --- | --- | --- |
| **Simulated Day Test** | CI from Developer Foundation v1 | Test providers only |
| **Live Day Test** | After the real-money gate (§9.4) | Real |

| Time | Step |
| --- | --- |
| 08:00 | Idea |
| 08:15 | `silokit create` (skeleton, tests pass) |
| 09:00 | Customise `src/MyApp/` |
| 11:00 | Install modules |
| 12:00 | Live Agent readiness check |
| 13:00 | Domain |
| 14:00 | Deploy |
| 15:00 | Test on every frontend |
| 15:30 | Hire community gigs |
| 16:00 | Go live |
| 17:00 | First order |
| Evening | Full platform, guarded by Sniffer Dog |

**Licence.**
- AGPLv3 covers the SDK, platform, core modules and core templates.
- A Commercial licence covers closed source, SaaS without AGPL, and white label.
- Under the **App Exception**, the app in `src/MyApp/` belongs to its creator and can be sold or kept
  closed. Changes to the SDK itself must be open-sourced.
- **(B)** Legal review of AGPLv3, Commercial, App Exception and CLA is pending [[D23](decisions.md#d23)].

**Brand.** SILO above KIT, sharing one short gold **I** with a padlock.
- Colours: Navy `#0F172A` (SILO), Teal `#0D9488` (KIT), Gold `#F59E0B` (the I), `#D97706` (the lock).
- KIT is set tight; SILO compresses to match its width.
- Variants: black-and-white, inverted.

---

## Reference apps [[D26](decisions.md#d26)]

| App | Role |
| --- | --- |
| `examples/marketplace` ("Faka") | Foundation v1 proof app and the Simulated Day Test subject |
| **Rankini** (`src/Rankini/`, Market template → later `module-taxi` / Bus) | Second reference app: commerce at a taxi rank, with Marshal, Bus-team and Shop personas, WhatsApp/SMS-first, Zulu. Candidate for the Live Day Test. The one-night prototype (Next.js, localStorage, OTP 4821) stays a demo only. |

---
