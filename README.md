# n8n-outbound-cold-domain-provisioning-warmup-readiness-gate

A deterministic pre-flight readiness gate orchestrator in n8n that audits cold outbound sending domains—verifying **registrar domain age**, **MX**, **SPF**, **DKIM**, and **DMARC** DNS records, **custom tracking domain CNAME** alignment, and **minimum 21-day warmup age and volume**—before unlocking **Smartlead** or **Instantly** campaign assignment and recording audit state in **HubSpot**.

```text
+-----------------------+     +----------------------------+     +---------------------------------+
| Daily Cron / Manual   | --> | Config & Threshold         | --> | HubSpot Candidate Sending       |
| Gate Audit Trigger    |     | Guardrail Validation       |     | Domains Search                  |
+-----------------------+     +----------------------------+     +---------------------------------+
                                                                                    |
                                                                                    v
+-----------------------+     +----------------------------+     +---------------------------------+
| Rate-Limit Cool-Down  | <-- | Safety Gate: Live & Diff?  | <-- | Batch Iterator + DNS Checks     |
+-----------------------+     +----------------------------+     | (MX, SPF, DKIM, DMARC, CNAME)   |
        |                       |                        |       +---------------------------------+
        |                       v (True)                 v (False)
        |             +-------------------+    +-------------------+
        |             | HubSpot PATCH +   |    | Dry-Run / Hash    |
        |             | Sequencer Unlock  |    | Skip Audit Log    |
        |             +-------------------+    +-------------------+
        +-----------------------+------------------------+
                                |
                                v
                  +---------------------------+
                  | Readiness Audit Summary   |
                  +---------------------------+
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Launching cold outbound campaigns on newly registered domains or under-warmed mailboxes is one of the fastest ways to trigger spam traps, damage domain reputation, and burn entire outbound domain pools.

| Engineering Concern | Naive Implementation Risk | How This Architecture Solves It |
| :--- | :--- | :--- |
| **Premature Campaign Launch** | Account managers or automated scripts attach freshly bought domains to active campaigns before DNS propagation or warmup matures. | Enforces a composite pre-flight gate requiring domain age, `MX`, `SPF`, `DKIM`, `DMARC`, tracking `CNAME`, and warmup day/volume thresholds before unlocking campaign assignment. |
| **Safe Staging & Mutation Control** | Running a readiness orchestrator for the first time can flip campaign-unlock flags or send Slack alerts on unverified test records. | Defaults to `DOMAIN_GATE_DRY_RUN=true` and supports `DOMAIN_GATE_TEST_PREFIX=zzz_TEST_` for isolated sandbox runs. |
| **Idempotent CRM Audit Writes** | Updating HubSpot every day with identical pass/fail statuses pollutes property history unnecessarily. | Computes a 16-character SHA-256 fingerprint (`sending_gate_last_hash`) of the domain readiness state and skips HubSpot `PATCH` calls unless state changed. |
| **Explainable Gate Diagnostics** | A simple boolean (`ready: false`) leaves deliverability engineers guessing whether DKIM, DMARC, CNAME, or warmup volume failed. | Persists a structured JSON checklist (`sending_readiness_checklist_json`) and lists `failed_checks` for every evaluated domain. |
| **DNS & API Rate-Limit Safety** | Auditing dozens of domains concurrently with 5 DNS lookups each can burst against resolvers or sequencer APIs. | Processes domains through **Rate-Limit Batch Iterator** (`DOMAIN_GATE_BATCH_SIZE`) with **Rate-Limit Cool-Down Delay** (`DOMAIN_GATE_BATCH_DELAY_MS`) and HTTP retry backoff. |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Execution Flow

```text
[Daily Readiness Gate Schedule] ---+
                                   +--> [Load & Normalize Gate Config]
[Manual On-Demand Gate Audit] -----+                 |
                                                     v
                                 [Guardrail - Validate Gate Thresholds]
                                                     |
                                                     v
                               [HubSpot - Fetch Candidate Sending Domains]
                                                     |
                                                     v
                                   [Split Candidate Sending Domains]
                                                     |
                                                     v
                                     [Rate-Limit Batch Iterator]
                                      /                         \
                                (Each Batch)                  (Done)
                                    /                             \
                                   v                               v
             [DNS: MX, SPF, DKIM, DMARC, CNAME]     [Generate Readiness Audit Summary]
                                   |
                                   v
            [Evaluate Domain DNS, Age & Warmup Checklist]
                                   |
                                   v
                    [Safety Gate - Live Mode & State Changed?]
                       /                                 \
                   (True)                               (False)
                     /                                     \
                    v                                       v
[HubSpot - Write Domain Readiness Gate State]   [Audit Log - Dry-Run / Unchanged Domain]
                    |                                       |
                    v                                       |
[Filter - Ready to Unlock Campaign Assignment?]              |
        /                       \                           |
    (True)                   (False)                        |
      /                           \                         |
     v                             \                        |
[Outbound Sequencer - Unlock]       +-----------------------+
     |                                                      |
     v                                                      v
[Slack - Notify Ops on Domain Unlock] ----------> [Rate-Limit Cool-Down Delay]
                                                            |
                                                            +--> [Rate-Limit Batch Iterator]
```

### Mermaid Execution Flow

```mermaid
flowchart TD
    T1["Daily Readiness Gate Schedule"] --> CFG["Load & Normalize Gate Config"]
    T2["Manual On-Demand Gate Audit"] --> CFG
    CFG --> VAL["Guardrail - Validate Gate Thresholds"]
    VAL --> HSREAD["HubSpot - Fetch Candidate Sending Domains"]
    HSREAD --> SPLIT["Split Candidate Sending Domains"]
    SPLIT --> BATCH["Rate-Limit Batch Iterator"]
    BATCH -- "Done" --> SUM["Generate Readiness Audit Summary"]
    BATCH -- "Each Batch" --> MX["DNS - Query MX Records"]
    BATCH -- "Each Batch" --> SPF["DNS - Query Root TXT (SPF)"]
    BATCH -- "Each Batch" --> DKIM["DNS - Query DKIM Selector TXT"]
    BATCH -- "Each Batch" --> DMARC["DNS - Query DMARC TXT"]
    BATCH -- "Each Batch" --> CNAME["DNS - Query Custom Tracking CNAME"]
    MX --> EVAL["Evaluate Domain DNS, Age & Warmup Checklist"]
    SPF --> EVAL
    DKIM --> EVAL
    DMARC --> EVAL
    CNAME --> EVAL
    EVAL --> GATE{"Safety Gate - Live Mode & State Changed?"}
    GATE -- "True" --> HSWRITE["HubSpot - Write Domain Readiness Gate State"]
    GATE -- "False" --> SKIP["Audit Log - Dry-Run / Unchanged Domain"]
    HSWRITE --> READY{"Filter - Ready to Unlock Campaign Assignment?"}
    READY -- "True" --> UNLOCK["Outbound Sequencer - Unlock Campaign Assignment"]
    READY -- "False" --> WAIT["Rate-Limit Cool-Down Delay"]
    UNLOCK --> SLACK["Slack - Notify Ops on Domain Unlock"]
    SLACK --> WAIT
    SKIP --> WAIT
    WAIT --> BATCH
```

### Stage-by-Stage Node Reference

1. **Triggers (`Daily Readiness Gate Schedule`, `Manual On-Demand Gate Audit`)**
   - Runs daily at `08:00` (`0 8 * * *`) or manually on demand during provisioning and QA.
2. **Configuration & Guardrails (`Load & Normalize Gate Config`, `Guardrail - Validate Gate Thresholds`)**
   - Loads environment variables with safe defaults and validates `OUTBOUND_PLATFORM` (`smartlead` or `instantly`) and positive threshold parameters.
3. **Candidate Extraction (`HubSpot - Fetch Candidate Sending Domains`, `Split Candidate Sending Domains`)**
   - Searches HubSpot company/domain records tagged with `sending_domain_role = cold_outbound_sender` (and optionally filtered by `DOMAIN_GATE_TEST_PREFIX`).
4. **Batched DNS & Warmup Evaluation (`Rate-Limit Batch Iterator`, `DNS - Query MX Records`, `DNS - Query Root TXT (SPF)`, `DNS - Query DKIM Selector TXT`, `DNS - Query DMARC TXT`, `DNS - Query Custom Tracking CNAME`, `Evaluate Domain DNS, Age & Warmup Checklist`)**
   - Resolves `MX`, root `TXT` (`v=spf1`), `<DKIM_SELECTOR>._domainkey.<domain>` `TXT`, `_dmarc.<domain>` `TXT`, and `<TRACKING_SUBDOMAIN>.<domain>` `CNAME`.
   - Evaluates registrar domain age (`sending_domain_age_days`), warmup maturity (`sending_warmup_days`, `sending_warmup_sent_count`), and DNS/CNAME checks against configured minimums.
5. **Safety Gate, HubSpot Write, Sequencer Unlock & Slack Alert (`Safety Gate - Live Mode & State Changed?`, `HubSpot - Write Domain Readiness Gate State`, `Filter - Ready to Unlock Campaign Assignment?`, `Outbound Sequencer - Unlock Campaign Assignment`, `Slack - Notify Ops on Domain Unlock`, `Audit Log - Dry-Run / Unchanged Domain`)**
   - Writes gate status and checklist JSON to HubSpot when `dry_run === false` AND `is_changed === true`.
   - Unlocks campaign assignment on the sequencer and notifies Slack only when `is_ready === true`.
6. **Throttling & Summary (`Rate-Limit Cool-Down Delay`, `Generate Readiness Audit Summary`)**
   - Waits `batch_delay_ms` between batches and emits a run summary with audited, ready, blocked, and updated counts.

---

## Prerequisites & Required Scopes / Credentials

### Software & Runtime Requirements
- **n8n Version:** `v1.65.0` or newer.
- **Node.js `crypto` Access:** Ensure `NODE_FUNCTION_ALLOW_BUILTIN=crypto` (or `*`) is enabled if self-hosted n8n restricts built-in modules.

### HubSpot Private App Scopes (`YOUR_HUBSPOT_CREDENTIAL`)
- `crm.objects.companies.read` — Read candidate sending domain records and warmup/age properties.
- `crm.objects.companies.write` — Update `sending_campaign_unlocked`, `sending_readiness_status`, `sending_readiness_checklist_json`, audit timestamp, and hash properties.

### Required Custom HubSpot Company Properties
Create these properties under **Settings -> Data Management -> Properties -> Company**:

| Internal Name | Label | Field Type | Role |
| :--- | :--- | :--- | :--- |
| `sending_domain_role` | Sending Domain Role | Single-line text | **Input:** Set to `cold_outbound_sender` for audited domains. |
| `sending_domain_age_days` | Sending Domain Age (Days) | Number | **Input:** Registrar age in days (e.g., from RDAP/WHOIS sync). |
| `sending_warmup_days` | Sending Warmup Days | Number | **Input:** Days active in warmup pool. |
| `sending_warmup_sent_count` | Sending Warmup Sent Count | Number | **Input:** Total warmup emails sent to date. |
| `sending_tracker_account_id` | Sequencer Sending Account ID | Single-line text | **Input:** Smartlead/Instantly email account ID to unlock. |
| `sending_campaign_unlocked` | Campaign Assignment Unlocked | Single-line text | **Output:** `"true"` when all pre-flight checks pass, else `"false"`. |
| `sending_readiness_status` | Readiness Gate Status | Single-line text | **Output:** `READY_FOR_CAMPAIGN` or `BLOCKED_PREFLIGHT`. |
| `sending_readiness_checklist_json` | Readiness Checklist (JSON) | Multi-line text | **Output:** Serialized per-check pass/fail diagnostics. |
| `sending_last_audited_at` | Gate Last Audited At | Single-line text / Datetime | **Audit:** ISO-8601 UTC timestamp of last update. |
| `sending_gate_last_hash` | Gate Last Payload Hash | Single-line text | **State:** 16-char SHA-256 fingerprint for idempotency. |

### Outbound Sequencer & Slack Credentials
- **Outbound Sequencer (`YOUR_OUTBOUND_CREDENTIAL`):** API key credential for Smartlead/Instantly account management.
- **Slack Bot (`YOUR_SLACK_CREDENTIAL`):** Bot token with `chat:write` scope for `YOUR_SLACK_CHANNEL_NAME`.

---

## Quick Start & Staged Go-Live Steps

### Stage 1: Import & Configure Environment
1. Copy `.env.example` to `.env` and keep `DOMAIN_GATE_DRY_RUN=true`.
2. Set `DKIM_SELECTOR`, `TRACKING_SUBDOMAIN`, `EXPECTED_TRACKING_CNAME_SUFFIX`, `MIN_DOMAIN_AGE_DAYS`, `MIN_WARMUP_DAYS` (default `21`), and `MIN_WARMUP_SENT` (default `250`).
3. Import `workflow.json` into n8n and bind your credentials.

### Stage 2: Seed Synthetic Test Domain (`zzz_TEST_`)
1. Set `DOMAIN_GATE_TEST_PREFIX=zzz_TEST_`.
2. Create a test company in HubSpot named `zzz_TEST_Outbound_Domain` with `domain = example.invalid`, `sending_domain_role = cold_outbound_sender`, `sending_domain_age_days = 20`, `sending_warmup_days = 24`, and `sending_warmup_sent_count = 320`.

### Stage 3: Dry-Run Audit Verification
1. Run **Manual On-Demand Gate Audit**.
2. Inspect **Audit Log - Dry-Run / Unchanged Domain** to confirm `checklist`, `failed_checks`, `is_ready`, and `gate_hash` evaluate accurately with `dry_run: true`.

### Stage 4: Controlled Live Cutover
1. Set `DOMAIN_GATE_DRY_RUN=false` while keeping `DOMAIN_GATE_TEST_PREFIX=zzz_TEST_`.
2. Run once manually and verify HubSpot properties update cleanly.
3. Run a second time without changes to verify idempotency (`SKIPPED_UNCHANGED_HASH`).
4. Clear `DOMAIN_GATE_TEST_PREFIX=`, remove `zzz_TEST_` records, and activate **Daily Readiness Gate Schedule**.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `DOMAIN_GATE_DRY_RUN` | Boolean | `true` | When `true`, runs DNS and warmup checks and logs results without mutating HubSpot, unlocking campaigns, or posting to Slack. |
| `DOMAIN_GATE_TEST_PREFIX` | String | `""` | Optional company name token filter (`zzz_TEST_`) for staging tests. |
| `OUTBOUND_PLATFORM` | String | `smartlead` | Target outbound platform (`smartlead` or `instantly`). |
| `DOMAIN_GATE_BATCH_SIZE` | Integer | `15` | Number of domains audited per batch iteration. |
| `DOMAIN_GATE_BATCH_DELAY_MS` | Integer | `1500` | Cool-down delay in milliseconds between batches. |
| `MIN_DOMAIN_AGE_DAYS` | Integer | `14` | Minimum registrar age in days required to pass the domain age check. |
| `MIN_WARMUP_DAYS` | Integer | `21` | Minimum warmup days required before campaign assignment unlock. |
| `MIN_WARMUP_SENT` | Integer | `250` | Minimum warmup emails sent required before campaign assignment unlock. |
| `DKIM_SELECTOR` | String | `default` | DNS selector queried at `<DKIM_SELECTOR>._domainkey.<domain>`. |
| `TRACKING_SUBDOMAIN` | String | `track` | Subdomain queried for custom tracking `CNAME` (`<TRACKING_SUBDOMAIN>.<domain>`). |
| `EXPECTED_TRACKING_CNAME_SUFFIX` | String | `example.invalid` | Expected CNAME target suffix (any non-empty CNAME passes if left as `example.invalid`). |
| `SLACK_ALERT_CHANNEL` | String | `YOUR_SLACK_CHANNEL_NAME` | Slack channel name or ID for domain unlock notifications. |

---

## Data / Payload / Field / Assertion Reference

### Readiness Evaluation Rules
- **Registrar Age:** `sending_domain_age_days >= MIN_DOMAIN_AGE_DAYS`
- **MX Record:** At least one `MX` answer returned for `<domain>`
- **SPF Record:** At least one root `TXT` record containing `v=spf1`
- **DKIM Record:** At least one `<DKIM_SELECTOR>._domainkey.<domain>` `TXT` record containing `v=DKIM1`, `k=rsa`, or `p=`
- **DMARC Record:** At least one `_dmarc.<domain>` `TXT` record containing `v=DMARC1`
- **Tracking CNAME:** `<TRACKING_SUBDOMAIN>.<domain>` resolves to a valid `CNAME` target matching `EXPECTED_TRACKING_CNAME_SUFFIX` (or any target when set to `example.invalid`)
- **Warmup Gate:** `sending_warmup_days >= MIN_WARMUP_DAYS` AND `sending_warmup_sent_count >= MIN_WARMUP_SENT`

### Serialized `sending_readiness_checklist_json` Schema

```json
{
  "domain_age_days": { "actual": 22, "required": 14, "passed": true },
  "mx_record": { "passed": true, "count": 2 },
  "spf_record": { "passed": true },
  "dkim_record": { "selector": "s1", "passed": true },
  "dmarc_record": { "passed": true },
  "tracking_cname": { "subdomain": "track.zzz_TEST_sender.example.invalid", "passed": true },
  "warmup_days": { "actual": 24, "required": 21, "passed": true },
  "warmup_volume": { "actual": 340, "required": 250, "passed": true }
}
```

---

## Error Handling, Rate Limits & Edge Cases

- **Missing or Empty `domain` Property:** **Split Candidate Sending Domains** filters out records lacking a non-empty `domain` string so malformed records do not trigger invalid DNS queries.
- **Zero Matching Candidate Domains:** Returns `[]` cleanly and completes the run without error.
- **Transient DNS or API Errors:** DNS resolver and HubSpot/sequencer HTTP nodes use retry backoff (`maxTries: 3`). If a specific domain still fails a DNS or warmup check, it remains `BLOCKED_PREFLIGHT` (`sending_campaign_unlocked = "false"`).
- **Idempotency:** Re-running when DNS, age, warmup counts, and checklist results are unchanged skips HubSpot `PATCH` and sequencer unlock calls via `gate_hash`.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| `dkim_record.passed` is `false` despite DKIM being configured | `DKIM_SELECTOR` does not match the actual selector published in DNS (e.g., `s1`, `google`, `mail`). | Update `DKIM_SELECTOR` in `.env` to match your provider's selector. |
| `tracking_cname.passed` is `false` | Custom tracking subdomain CNAME is missing or points to a different suffix than `EXPECTED_TRACKING_CNAME_SUFFIX`. | Verify DNS CNAME propagation for `<TRACKING_SUBDOMAIN>.<domain>` and check `EXPECTED_TRACKING_CNAME_SUFFIX`. |
| Domain stays `BLOCKED_PREFLIGHT` even with passing DNS | `sending_warmup_days < 21` or `sending_warmup_sent_count < 250` or `sending_domain_age_days < MIN_DOMAIN_AGE_DAYS`. | Inspect `failed_checks` and `checklist` in the node output to see which exact metric is below threshold. |
| HubSpot `PATCH` returns `400 PROPERTY_DOESNT_EXIST` | Custom `sending_*` properties have not been created in HubSpot. | Create all `sending_*` properties listed in [Prerequisites](#required-custom-hubspot-company-properties). |

---

## Repository Layout

```text
n8n-outbound-cold-domain-provisioning-warmup-readiness-gate/
├── .env.example              # Safe environment variable template for DNS selectors, warmup thresholds, and dry-run
├── .gitignore                # Excludes .env secrets, local logs, n8n state, and OS/editor files
├── CHANGELOG.md              # Semantic version history following Keep a Changelog
├── DISCLAIMER.md             # Standalone automation risk & liability limitation notice
├── LICENSE                   # MIT License (2026 dhRobin Systems)
├── README.md                 # Complete architectural guide, checklist rules, setup, and troubleshooting
├── workflow.json             # Importable n8n workflow JSON definition
└── examples/
    └── sample-output.md      # Sanitized readiness evaluation output, HubSpot PATCH, Slack alert, and summary
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-outbound-cold-domain-provisioning-warmup-readiness-gate`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
