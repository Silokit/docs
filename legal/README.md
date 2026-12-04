# Licence drafts

> **Nothing here is in force.** Until legal review is done and the final texts are put in each
> repository's `LICENSE` file, no licence is granted ([D23](../decisions.md#d23), **(B)**).

The intended model (v12, v12.1.1): **AGPLv3 + App Exception + Commercial Licence**, with a **CLA** for
contributors.

| File | What it is | State |
| --- | --- | --- |
| [AGPL-3.0.txt](AGPL-3.0.txt) | The GNU Affero General Public License, version 3: the standard text, unchanged (from the SPDX licence list, `AGPL-3.0-only`) | Standard text; not yet applied to any repository |
| [APP-EXCEPTION.md](APP-EXCEPTION.md) | An additional permission under AGPL section 7: an app built on SiloKit through its public interfaces stays its creator's, under any licence | Draft 0.1, for legal review |
| [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) | For closed changes to SiloKit, SaaS without AGPL section 13, white label, and module resale | Draft 0.1, for legal review |
| [CLA.md](CLA.md) | Contributors keep copyright and give an irrevocable licence; SiloKit promises contributions stay under the AGPL; fork right | Draft 0.1, for legal review |

Each draft ends with its questions for the legal review. The question that affects all of them: is the
licensor the founder personally, or a company?

**When the review is done:** each repository's `LICENSE` becomes the AGPL text plus the App Exception,
`COMMERCIAL-LICENSE.md` and `CLA.md` move to their final place, D23 is closed, and the org profile's
"Get involved" section changes.
