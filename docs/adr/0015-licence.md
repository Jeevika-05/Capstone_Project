# ADR-0015: Project licence

* **Status:** **Awaiting decision by the team / user**. The brief says the licence must not be chosen without approval.
* **Date:** 2026-11-27

## Context

BlindConsent should look and behave like a production-grade open-source project. It contains:

* original cryptographic protocol code;
* documentation;
* research artefacts (code, notebooks, possibly annotated data).

All dependencies we plan to use are under permissive licences: noble/scure (MIT), Fastify (MIT), Drizzle (Apache-2.0), React (MIT), Expo (MIT), `canonicalize` (Apache-2.0). Any of the options below is therefore compatible. Some universities also have IP policies for student work, which the team should check.

## Options

| Option | Summary | Fit |
|--------|---------|-----|
| **Apache-2.0** *(recommended)* | Permissive, **explicit patent grant** and patent-retaliation clause; NOTICE file | Best for a crypto/protocol project that industry may reuse; common in security tooling |
| MIT | Shortest, permissive, no patent grant | Simple; the de-facto JS ecosystem default |
| AGPL-3.0 | Strong copyleft, including network use | Keeps derivatives open, but discourages industry adoption of the SDK |
| Dual: Apache-2.0 (code) + CC BY 4.0 (docs, research data) | Fits documentation and datasets better | Slightly more bookkeeping |

## Decision

*Pending.* Recommendation: **Apache-2.0 for code, CC BY 4.0 for docs and original research data.** M0 adds the `LICENSE` file(s) once the user decides.
