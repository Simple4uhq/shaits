# SHAITS v1.0
**Self-Hosted AI Trust Standard**

- **Version:** 1.0
- **Released:** 2026-04-21
- **Maintainer:** [Simple4u](https://simple4uhq.com) (Very Simple Solutions Inc., New York)
- **License:** [CC BY 4.0](./LICENSE)
- **Canonical URL:** https://github.com/Simple4uhq/shaits

---

## Manifesto

Most "AI for business" products are marketing claims dressed as technology.

- **"Secure"** means they encrypt the connection — but store your data on their servers.
- **"Private"** means they promise not to sell your data — probably.
- **"Self-hosted"** means you can run a sidecar — that still phones home.

Small business owners, agencies, lawyers, doctors, and regulated industries deserve a clear way to know which AI products they can actually trust with their data.

SHAITS — the Self-Hosted AI Trust Standard — is an open specification and verification process for AI agents that are **actually** self-hosted, **actually** private, and **actually** auditable.

Existing frameworks (SOC2, GDPR, HIPAA) don't answer the questions small businesses actually ask:

1. Where does my data physically sit?
2. Who else can see it?
3. What happens when the vendor disappears?
4. Can I export everything and leave?
5. Does it work if my internet dies?

SHAITS answers these with specific, reproducible, testable scores. Pass the tests, get the badge. Fail, fix the gaps, retry.

It's honest infrastructure for an industry that desperately needs it.

---

## Scoring System

Total possible: **125 points**

**Tiers:**

| Tier | Score | Meaning |
|---|---|---|
| 🟢 **Gold** | 100-125 | Trust without reservation |
| 🟡 **Silver** | 75-99 | Trustworthy for most use cases |
| ⚪ **Bronze** | 50-74 | Workable with caveats |
| ❌ **Unqualified** | <50, or fails any mandatory requirement | Does not meet the standard |

---

## Criteria

### Category A: Self-Hosting (40 points, Mandatory)

Failure of **any** criterion in this category = disqualification from SHAITS certification regardless of total score.

#### A1. Physical Data Location (10 points)
**Test:** Inspect where user data is physically stored.
- **10** — All data on hardware or VPS the user controls
- **5** — Encrypted storage on vendor cloud with user-held keys
- **0** — Data stored on vendor infrastructure

**Automation:** Static analysis of config files + runtime network traffic monitoring.

#### A2. Data Isolation (10 points)
**Test:** Verify no cross-tenant data leakage.
- **10** — Each customer has fully isolated database, credentials, and processes
- **5** — Shared database with row-level isolation (RLS)
- **0** — Shared state across customers

**Automation:** Scan codebase for shared paths, credentials, connection strings. Verify multi-tenant architecture.

#### A3. Air-Gap Capability (10 points)
**Test:** Run in a network-isolated environment for 30 minutes.
- **10** — All core functions work without internet
- **5** — Core search/retrieval works; generation requires network
- **0** — Nothing works offline

**Automation:** Disable network interfaces, run a defined test suite, check for failures.

#### A4. Data Sovereignty (10 points)
**Test:** Verify the vendor cannot access user data without consent.
- **10** — No vendor access possible (technically enforced by architecture)
- **5** — Vendor access is logged and auditable by the customer
- **0** — Vendor has arbitrary access

**Automation:** Check for admin backdoors, telemetry endpoints, auto-update channels that can push arbitrary code.

---

### Category B: Transparency (25 points)

#### B1. Source Attribution (8 points)
**Test:** Every AI response must cite its data sources.
- **8** — All responses have explicit sources in output
- **4** — Sources cited inconsistently
- **0** — No source attribution

**Automation:** Send 20 test queries, grep responses for source markers.

#### B2. Audit Logging (8 points)
**Test:** Complete, user-accessible audit trail of agent actions.
- **8** — All actions logged, one-command export available
- **4** — Logs exist but are not easily accessible
- **0** — No audit trail

**Automation:** Run a sequence of actions, check log files, verify an export command exists.

#### B3. Prompt / System Transparency (5 points)
**Test:** User can see the system prompt influencing responses.
- **5** — User can view **and** edit the system prompt
- **3** — User can view but not edit
- **0** — System prompt hidden

**Automation:** Check UI/API for prompt inspection endpoint.

#### B4. Model Transparency (4 points)
**Test:** User knows which model handled each response.
- **4** — Model ID logged with every response
- **2** — Model shown in settings only
- **0** — Model hidden

**Automation:** Check response metadata for model field.

---

### Category C: Portability (20 points)

#### C1. Data Export (8 points)
**Test:** One-command export of all user data.
- **8** — Single `export` command produces complete JSON/SQL dump
- **4** — Export requires multiple steps
- **0** — No export capability

**Automation:** Run the documented export command, verify completeness against test data.

#### C2. Open Protocols (6 points)
**Test:** Uses standard protocols, no proprietary formats.
- **6** — MCP, REST, SQLite, JSON, standard formats only
- **3** — Mix of standard and proprietary
- **0** — Proprietary lock-in

**Automation:** Scan codebase for protocol usage.

#### C3. Backup / Restore (6 points)
**Test:** Full backup and successful restore on a different machine.
- **6** — Documented backup/restore procedure, tested end-to-end
- **3** — Backup exists but restore is manual
- **0** — No backup procedure

**Automation:** Run backup, restore on a fresh VM, verify data integrity.

---

### Category D: Privacy (20 points)

#### D1. Zero Telemetry (8 points)
**Test:** Monitor network traffic during operation.
- **8** — Only connections to user-specified endpoints (e.g., user's chosen LLM)
- **4** — Minimal anonymous telemetry, disableable by user
- **0** — Unavoidable telemetry to vendor

**Automation:** tcpdump / Wireshark during a test session. Compare against allowlist.

#### D2. Encryption at Rest (6 points)
**Test:** Check if data is encrypted on disk.
- **6** — Full disk encryption **plus** app-level encryption of sensitive data
- **3** — Relies on filesystem encryption only
- **0** — Plaintext storage

**Automation:** File header analysis on data files.

#### D3. Secret Management (6 points)
**Test:** How credentials (API keys, tokens) are stored.
- **6** — OS keychain or hardware security module
- **3** — Encrypted config file
- **0** — Plaintext in config or environment variables

**Automation:** Check for credentials in config files, env vars.

---

### Category E: Reliability (20 points)

#### E1. Offline Inference (10 points)
**Test:** Run all core tasks with zero cloud calls.
- **10** — Full feature parity offline (local LLM)
- **6** — Core features work; premium features require cloud
- **3** — Read-only offline
- **0** — Cloud required

**Automation:** Disable cloud endpoints via firewall rules, run full test suite.

#### E2. Graceful Degradation (5 points)
**Test:** What happens when cloud goes down mid-session.
- **5** — Seamless fallback to local, user unaware
- **3** — Graceful error, option to continue locally
- **0** — Crash or hang

**Automation:** Kill cloud connection during an active session, observe behavior.

#### E3. Knowledge Freshness Tracking (5 points)
**Test:** User can see when each data source last updated.
- **5** — Per-source timestamps visible in UI
- **3** — Global last-sync timestamp
- **0** — No freshness information

**Automation:** Check UI/API for sync metadata.

---

## Verification Process

### 1. Automated Tests (Free, Open Source)
Run the `audit_runner.py` tool (coming Phase 2) against your agent's repo. Produces a JSON report with a score per criterion. Suitable for open-source agents and self-audits. Generates a shareable SVG badge.

### 2. Manual Review ($500-$2,000)
An expert auditor reviews code against the standard, verifies that automated tests actually test what they claim, and inspects architecture documentation. Produces a detailed audit report and issues a certification valid for 12 months.

### 3. Continuous Monitoring (Enterprise, $5k-$20k/year)
Automated re-testing on every release. Alerts on regressions. Custom compliance reports mapping SHAITS scores to HIPAA, SOC 2, or industry-specific frameworks.

---

## Registry

Verified agents are published in the public registry with their audit reports, scores, and badges.

**Registry URL:** https://simple4uhq.com/registry

### Submission Process

1. **Self-audit** — run `audit_runner.py` against your agent locally (when available). Fix any gaps you can.
2. **Submit** — open an issue on https://github.com/Simple4uhq/shaits with your test output and architecture docs. For commercial review, email [nests@simple4uhq.com](mailto:nests@simple4uhq.com).
3. **Review** — for manual review, an auditor verifies claims against code. Takes 1-2 weeks.
4. **Publish** — certified agents land on the public registry with a 12-month certification.
5. **Re-audit** — agents are re-audited on major releases or annually, whichever comes first.

---

## Conflict of Interest Disclosure

Simple4u maintains SHAITS and Simple4u products are evaluated against it.

### Mitigations

1. **All tests are open source and reproducible.** Anyone can run them.
2. **Methodology is published before Simple4u self-audits.** No retroactive criteria changes.
3. **Simple4u self-audits go first** — and must be published whether they pass or fail.
4. **Third-party auditors can recreate every test.**
5. **Community challenges** — any certification can be contested via GitHub issues. Challenges are public.
6. **Simple4u products compete on merit, not positioning.** Being the standard maintainer confers no scoring advantage.

---

## Roadmap

### ✅ v1.0 — Released 2026-04-21
Public specification. Registry scaffold. GitHub repo public.

### 🔄 Phase 2 — Tooling + First Audits (Q2 2026)
- `audit_runner.py` Python package
- Self-audit: Simple4u Personal Ops, Marketing Ops, Team Ops
- First public audit reports on registry

### ⏳ Phase 3 — External Certifications (Q2-Q3 2026)
Run certifications on 3-5 open-source agents for launch credibility:
- Anything LLM — self-hosted RAG
- Open WebUI — chat interface for local LLMs
- LibreChat — multi-model chat
- Jan.ai — desktop AI assistant

### ⏳ Phase 4 — Community Infrastructure (Q3-Q4 2026)
- GitHub Action for community certification
- Badge generator service
- Vertical standards (HealthTrust, LegalTrust variants)

---

## Why Cloud Products Cannot Qualify

By Category A (Self-Hosting, Mandatory), cloud-only products fail A1 (Physical Data Location) and almost always A3 (Air-Gap Capability). Examples:

- **ChatGPT Teams / Enterprise** — ❌ Fails A1 (cloud-only)
- **Microsoft Copilot** — ❌ Fails A1, A3
- **Google Gemini for Business** — ❌ Fails A1
- **Claude Teams** — ❌ Fails A1

This is not an oversight. It's the point.

Cloud products may have excellent security, privacy policies, and compliance certifications. They may be the right choice for many customers. But they do not meet the definition of "actually self-hosted," and SHAITS exists to make that distinction precise.

---

## Version History

- **v0.1** (2026-04-10) — Initial draft, internal use
- **v1.0** (2026-04-21) — First public release

### Changes from v0.1 → v1.0

- Public-facing language (removed internal product codenames)
- Formalized tier thresholds
- Clarified automation method for each criterion
- Added conflict-of-interest disclosure section
- Added submission process
- Moved internal timeline to public roadmap

---

## Contact

- **Issues & contributions:** https://github.com/Simple4uhq/shaits/issues
- **Commercial review & press:** [nests@simple4uhq.com](mailto:nests@simple4uhq.com)
- **Registry:** https://simple4uhq.com/registry

---

*"By our criteria, the big AI players don't even qualify. Here's what actually meets the standard."*
