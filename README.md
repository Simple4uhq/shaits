# SHAITS — Self-Hosted AI Trust Standard

> An open specification and verification process for AI agents that are **actually** self-hosted, **actually** private, and **actually** auditable.

[![Version](https://img.shields.io/badge/version-1.0-3B3EDB)](./SHAITS.md)
[![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](./LICENSE)
[![Status](https://img.shields.io/badge/status-draft-orange)](./SHAITS.md)

## What is SHAITS?

Most "AI for business" products are marketing claims dressed as technology:

- **"Secure"** means they encrypt the connection — but store your data on their servers.
- **"Private"** means they promise not to sell your data — probably.
- **"Self-hosted"** means you can run a sidecar — that still phones home.

Small business owners, agencies, lawyers, doctors, and regulated industries deserve a clear way to know which AI products they can actually trust with their data.

SHAITS is that standard.

## The 5-minute version

- **125-point scoring** across 5 categories
- **Category A (Self-Hosting, 40 pts)** is **mandatory** — fail here, disqualified
- Four tiers: 🟢 **Gold** (100-125) · 🟡 **Silver** (75-99) · ⚪ **Bronze** (50-74) · ❌ **Unqualified**
- Every test is **reproducible** — same agent, same score, any auditor
- Cloud products can't qualify. That's the point.

Read the full standard: [**SHAITS.md**](./SHAITS.md)

## Categories

| Category | Points | Mandatory? | Covers |
|---|---:|:---:|---|
| **A. Self-Hosting** | 40 | ✅ Yes | Physical data location, isolation, air-gap, sovereignty |
| **B. Transparency** | 25 | No | Source attribution, audit logs, model/prompt visibility |
| **C. Portability** | 20 | No | Data export, open protocols, backup/restore |
| **D. Privacy** | 20 | No | Telemetry, encryption, secret management |
| **E. Reliability** | 20 | No | Offline inference, graceful degradation, freshness |

## Verification

### 1. Automated tests (free, open source)
Run `audit_runner.py` against your agent. Get a JSON report per criterion. Generate a shareable badge.

> Status: `audit_runner.py` in development. Tracking in Phase 2 of this repo.

### 2. Manual review ($500-2000)
Expert audits code against standard. Verifies automated tests actually test what they claim. Issues a 12-month certification.

### 3. Continuous monitoring (enterprise $5k+/year)
Automated re-testing on every release. Alerts on regressions. Custom compliance reports.

## Public Registry

Verified agents land on the public registry at **[simple4u.io/registry](https://simple4u.io/registry)** with their audit reports, scores, and badges.

First certifications: Q2 2026. Simple4u self-audits go first — for honesty.

## Why it exists

SOC2, GDPR, and HIPAA tell you who's *compliant*. They don't tell you:

1. **Where does my data physically sit?**
2. **Who else can see it?**
3. **What happens when the vendor disappears?**
4. **Can I export everything and leave?**
5. **Does it work if my internet dies?**

SHAITS answers these with specific, reproducible, testable scores. Pass the tests, get the badge. Fail, fix the gaps, retry.

Honest infrastructure for an industry that desperately needs it.

## Maintained by

SHAITS is maintained by [**Simple4u**](https://simple4u.io), a New York engineering firm that puts AI offices into hospitality and wellness businesses.

Simple4u products are evaluated against SHAITS like any other agent. Self-audits published first. Community can challenge any certification.

## Contributing

Open issues welcome:
- Propose new criteria
- Challenge scoring thresholds
- Submit an agent for review
- Report bugs in `audit_runner.py` (when released)

## License

The SHAITS specification is licensed under [**Creative Commons Attribution 4.0**](./LICENSE) — free to use, adapt, and extend, with attribution to Simple4u and a link to this repository.

The `audit_runner.py` tooling (when released) will be MIT licensed.

## Roadmap

- ✅ **v0.1** (2026-04-10) — Initial draft
- 🔄 **v1.0** (2026-04-21) — Public spec release, registry scaffold
- ⏳ **Phase 2** — `audit_runner.py` package + first self-audits
- ⏳ **Phase 3** — External open-source certifications (Anything LLM, Open WebUI, Jan.ai)
- ⏳ **Phase 4** — GitHub Action for community certification

## Contact

Questions, press, partnerships: [nests@simple4uhq.com](mailto:nests@simple4uhq.com)

---

*"By our criteria, the big AI players don't even qualify. Here's what actually meets the standard."*
