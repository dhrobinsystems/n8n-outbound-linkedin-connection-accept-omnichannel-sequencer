# n8n-outbound-linkedin-connection-accept-omnichannel-sequencer

An event-driven omnichannel outbound workflow in n8n that bridges LinkedIn automation tools (**HeyReach** or **Expandi**) with **Smartlead** and **HubSpot**—automatically pausing cold email sequence steps the moment a prospect accepts a LinkedIn connection invite or replies via DM, logging conversation context to the HubSpot contact timeline, and alerting reps in **Slack**.

```
+---------------------------+     +------------------------------+     +-----------------------------+
| HeyReach / Expandi        | --> | Config & Event Normalizer    | --> | Filter: Accept or DM Reply? |
| Webhook / Manual Test     |     | + Pause Policy Evaluator     |     +-----------------------------+
+---------------------------+     +------------------------------+            |             |
                                                                           Yes  |             | No
                                                                                v             v
+---------------------------+     +------------------------------+     +-----------------------------+
| Slack Rep Notification    | <-- | HubSpot Contact Upsert +     | <-- | Safety Gate: Live Mode?     |
+---------------------------+     | Timeline Note Creation       |     +-----------------------------+
                                  +------------------------------+            | Dry-Run
                                        ^                                     v
                                        |                            +-----------------------------+
                                  +-----+------------------------+     | Audit Log Dry-Run / Event   |
                                  | Smartlead Sequence Pause     |     +-----------------------------+
                                  +------------------------------+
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

Running cold email and LinkedIn outreach in silos creates awkward prospect experiences: reps send a cold follow-up email hours after a prospect accepted a connection request or replied in LinkedIn DMs, while conversation context remains trapped inside LinkedIn tooling instead of HubSpot.

| Engineering Concern | Naive Implementation Risk | How This Architecture Solves It |
| :--- | :--- | :--- |
| **Omnichannel Collision Prevention** | Prospects who engage on LinkedIn still receive automated cold email nudges, hurting brand perception. | Evaluates `PAUSE_ON_ACCEPT` and `PAUSE_ON_DM_REPLY` on every connection accept or DM reply and pauses the prospect's Smartlead campaign lead immediately in live mode. |
| **Safe Staging & Rollout** | Connecting live LinkedIn webhooks immediately mutates active Smartlead campaigns and HubSpot contacts. | Defaults to `OMNI_DRY_RUN=true` and supports `OMNI_TEST_PREFIX=zzz_TEST_` so payloads and pause decisions can be verified before enabling live writes. |
| **Provider Normalization** | HeyReach and Expandi emit varying event names and nested lead fields. | Normalizes event types (`connection_accepted`, `dm_reply`) and lead attributes into a single canonical schema before branching. |
| **CRM Timeline Observability** | Reps lack visibility into LinkedIn replies and connection milestones inside HubSpot contact records. | Updates omnichannel status properties on the HubSpot contact and creates a structured timeline note containing profile URL, event type, and DM text. |
| **Event Fingerprinting & Retries** | Webhook retries or brief API hiccups can drop updates or lack audit traceability. | Generates a 16-character SHA-256 `event_hash` and configures HTTP retry backoff (`maxTries: 3`) across Smartlead, HubSpot, and Slack requests. |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Execution Flow

```text
[Webhook - HeyReach / Expandi Event] ---+
                                        +--> [Normalize LinkedIn Event & Pause Policy]
[Manual On-Demand Omnichannel Test] ----+                 |
                                                          v
                                       [Filter - Connection Accept or DM Reply?]
                                         /                                  \
                                     (True)                               (False)
                                       /                                      \
                                      v                                        v
                     [Safety Gate - Live Mode Enabled?]         [Audit Log - Dry-Run / Non-Actionable Event]
                        /                          \
                    (True)                        (False)
                      /                               \
                     v                                 +---> [Audit Log - Dry-Run / Non-Actionable Event]
    +----------------+----------------+
    |                                 |
    v                                 v
[Filter - Pause Smartlead?]   [HubSpot - Update Prospect Omnichannel State]
    | (True)                          |
    v                                 v
[Smartlead - Pause Cold Email] [HubSpot - Log Conversation Note to Timeline]
                                      |
                                      v
                               [Slack - Notify Rep on LinkedIn Engagement]
```

### Mermaid Execution Flow

```mermaid
flowchart TD
    T1["Webhook - HeyReach / Expandi Event"] --> NORM["Normalize LinkedIn Event & Pause Policy"]
    T2["Manual On-Demand Omnichannel Test"] --> NORM
    NORM --> ACT{"Filter - Connection Accept or DM Reply?"}
    ACT -- "No" --> AUD["Audit Log - Dry-Run / Non-Actionable Event"]
    ACT -- "Yes" --> GATE{"Safety Gate - Live Mode Enabled?"}
    GATE -- "False" --> AUD
    GATE -- "True" --> PAUSEQ{"Filter - Pause Smartlead Sequence?"}
    GATE -- "True" --> HSUPD["HubSpot - Update Prospect Omnichannel State"]
    PAUSEQ -- "True" --> SLPAU["Smartlead - Pause Cold Email Sequence"]
    HSUPD --> HSNOTE["HubSpot - Log Conversation Note to Timeline"]
    HSNOTE --> SLK["Slack - Notify Rep on LinkedIn Engagement"]
```

### Stage-by-Stage Node Reference

1. **Triggers (`Webhook - HeyReach / Expandi Event`, `Manual On-Demand Omnichannel Test`)**
   - Listens on `POST https://your-n8n-instance.example/webhook/linkedin-omnichannel-event` for incoming LinkedIn outreach events and supports manual execution.
2. **Configuration & Normalization (`Normalize LinkedIn Event & Pause Policy`)**
   - Reads environment settings safely, validates `LINKEDIN_SOURCE` (`heyreach` or `expandi`), normalizes raw event names into `connection_accepted` or `dm_reply`, extracts prospect email/name/LinkedIn URL/message body, and computes `should_pause_email` plus `event_hash`.
3. **Actionability & Safety Gates (`Filter - Connection Accept or DM Reply?`, `Safety Gate - Live Mode Enabled?`, `Filter - Pause Smartlead Sequence?`)**
   - Routes non-actionable events or dry-run runs to **Audit Log - Dry-Run / Non-Actionable Event** with zero external side effects.
   - In live mode, pauses the prospect's Smartlead campaign sequence when `should_pause_email === true`.
4. **HubSpot State & Timeline Sync (`HubSpot - Update Prospect Omnichannel State`, `HubSpot - Log Conversation Note to Timeline`)**
   - Upserts `omni_*` properties on the HubSpot contact by `email` and creates a HubSpot Note object documenting the LinkedIn event and DM text.
5. **Rep Alerting (`Slack - Notify Rep on LinkedIn Engagement`)**
   - Posts a concise Slack Block Kit summary to `YOUR_SLACK_CHANNEL_NAME`.

---

## Prerequisites & Required Scopes / Credentials

### Software & Runtime Requirements
- **n8n Version:** `v1.65.0` or newer.
- **Node.js `crypto` Access:** Ensure `NODE_FUNCTION_ALLOW_BUILTIN=crypto` (or `*`) is enabled if self-hosted n8n restricts built-in modules.
- **Webhook Endpoint:** Public HTTPS n8n webhook URL registered in HeyReach or Expandi.

### Required Credentials
- **HubSpot Private App (`YOUR_HUBSPOT_CREDENTIAL`):**
  - `crm.objects.contacts.read`
  - `crm.objects.contacts.write`
  - `crm.objects.notes.write` (for timeline note creation)
- **Smartlead API (`YOUR_SMARTLEAD_CREDENTIAL`):**
  - API key credential authorized to pause campaign leads.
- **Slack Bot (`YOUR_SLACK_CREDENTIAL`):**
  - `chat:write` scope with access to `YOUR_SLACK_CHANNEL_NAME`.

### Required Custom HubSpot Contact Properties
Create these properties under **Settings -> Data Management -> Properties -> Contact**:

| Internal Name | Label | Field Type | Purpose |
| :--- | :--- | :--- | :--- |
| `omni_linkedin_status` | LinkedIn Omnichannel Status | Single-line text | `LINKEDIN_CONNECTED` or `LINKEDIN_REPLIED`. |
| `omni_last_linkedin_event` | Last LinkedIn Event | Single-line text | `connection_accepted` or `dm_reply`. |
| `omni_last_linkedin_event_at` | Last LinkedIn Event At | Single-line text | Timestamp of the LinkedIn event. |
| `omni_last_event_hash` | Omnichannel Event Hash | Single-line text | 16-char SHA-256 event fingerprint. |
| `omni_cold_email_paused` | Cold Email Sequence Paused | Single-line text | `"true"` or `"false"` reflecting pause action. |

---

## Quick Start & Staged Go-Live Steps

### Stage 1: Import & Configure Environment
1. Copy `.env.example` to `.env` and keep `OMNI_DRY_RUN=true`.
2. Set `LINKEDIN_SOURCE` (`heyreach` or `expandi`), `PAUSE_ON_ACCEPT`, `PAUSE_ON_DM_REPLY`, and `SMARTLEAD_CAMPAIGN_ID`.
3. Import `workflow.json` into n8n and bind credentials.

### Stage 2: Dry-Run Event Verification
1. Trigger a manual or webhook test using a synthetic payload (`zzz_TEST_prospect@example.invalid` with `event_type: "message_reply"`).
2. Inspect **Normalize LinkedIn Event & Pause Policy** and **Audit Log - Dry-Run / Non-Actionable Event** to confirm `normalized_event`, `should_pause_email`, and `event_hash` while `dry_run` remains `true`.

### Stage 3: Controlled Live Cutover
1. Create the 5 custom HubSpot contact properties listed above.
2. Set `OMNI_DRY_RUN=false` and `OMNI_TEST_PREFIX=zzz_TEST_`.
3. Test with a synthetic `zzz_TEST_` prospect and confirm Smartlead lead pause, HubSpot contact/note creation, and Slack notification.
4. Clear `OMNI_TEST_PREFIX=`, activate the workflow, register `https://your-n8n-instance.example/webhook/linkedin-omnichannel-event` in HeyReach/Expandi, and clean up `zzz_TEST_` records.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `OMNI_DRY_RUN` | Boolean | `true` | When `true`, normalizes events and logs audit previews without pausing Smartlead sequences, writing to HubSpot, or posting to Slack. |
| `OMNI_TEST_PREFIX` | String | `""` | Optional staging identifier prefix (`zzz_TEST_`) for isolated test runs. |
| `LINKEDIN_SOURCE` | String | `heyreach` | LinkedIn automation source (`heyreach` or `expandi`). |
| `PAUSE_ON_ACCEPT` | Boolean | `true` | When `true`, pauses cold email steps when a prospect accepts a LinkedIn connection request. |
| `PAUSE_ON_DM_REPLY` | Boolean | `true` | When `true`, pauses cold email steps when a prospect replies via LinkedIn DM. |
| `SMARTLEAD_CAMPAIGN_ID` | String | `YOUR_SMARTLEAD_CAMPAIGN_ID` | Default Smartlead campaign ID when not supplied in the webhook payload. |
| `SLACK_ALERT_CHANNEL` | String | `YOUR_SLACK_CHANNEL_NAME` | Slack channel name or ID for rep notifications. |

---

## Data / Payload / Field / Assertion Reference

### Normalized Omnichannel Event Schema

```json
{
  "source": "heyreach",
  "raw_event_type": "message_reply",
  "normalized_event": "dm_reply",
  "is_actionable": true,
  "should_pause_email": true,
  "prospect_email": "zzz_TEST_jordan.lee@example.invalid",
  "prospect_name": "Jordan Lee",
  "linkedin_url": "https://www.linkedin.com/in/zzz-test-jordan-lee",
  "smartlead_lead_id": "900123",
  "campaign_id": "YOUR_SMARTLEAD_CAMPAIGN_ID",
  "message_body": "Thanks for reaching out—happy to chat next Tuesday at 2 PM.",
  "event_timestamp": "2026-11-30T10:15:00.000Z",
  "event_hash": "5f2a90c14d88e713"
}
```

### Event-to-Pause Matrix

| Normalized Event | `PAUSE_ON_ACCEPT` | `PAUSE_ON_DM_REPLY` | `should_pause_email` | HubSpot `omni_linkedin_status` |
| :--- | :--- | :--- | :--- | :--- |
| `connection_accepted` | `true` | Any | `true` | `LINKEDIN_CONNECTED` |
| `connection_accepted` | `false` | Any | `false` | `LINKEDIN_CONNECTED` |
| `dm_reply` | Any | `true` | `true` | `LINKEDIN_REPLIED` |
| `dm_reply` | Any | `false` | `false` | `LINKEDIN_REPLIED` |
| `other` | Any | Any | `false` | Skipped (`is_actionable: false`) |

---

## Error Handling, Rate Limits & Edge Cases

- **Missing Email and LinkedIn URL:** **Normalize LinkedIn Event & Pause Policy** throws a validation error if both `prospect_email` and `linkedin_url` are absent.
- **Non-Actionable Events (e.g., Profile Views, Sent Invites):** Filtered out cleanly at **Filter - Connection Accept or DM Reply?** and recorded in **Audit Log - Dry-Run / Non-Actionable Event**.
- **HTTP Retry Backoff:** Smartlead pause, HubSpot contact/note API calls, and Slack notifications configure retry backoff (`maxTries: 3`) for transient errors or `429` rate limits.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Event routes to **Audit Log - Dry-Run / Non-Actionable Event** with `normalized_event: "other"` | Webhook `event_type` field uses a custom string not yet mapped. | Inspect `raw_event_type` in **Normalize LinkedIn Event & Pause Policy** and add the event string to the mapping list. |
| Smartlead sequence is not paused on connection accept | `PAUSE_ON_ACCEPT` is `false`, `OMNI_DRY_RUN` is `true`, or `smartlead_lead_id` / `campaign_id` is missing. | Verify environment flags and ensure `smartlead_lead_id` and `campaign_id` are present on the incoming payload or config. |
| HubSpot returns `400 PROPERTY_DOESNT_EXIST` | Custom `omni_*` contact properties are missing in HubSpot. | Create all 5 `omni_*` contact properties listed in [Prerequisites](#required-custom-hubspot-contact-properties). |

---

## Repository Layout

```text
n8n-outbound-linkedin-connection-accept-omnichannel-sequencer/
├── .env.example              # Safe environment variable template for pause flags, source, and dry-run
├── .gitignore                # Excludes .env secrets, local logs, n8n state, and OS/editor files
├── CHANGELOG.md              # Semantic version history following Keep a Changelog
├── DISCLAIMER.md             # Standalone automation risk & liability limitation notice
├── LICENSE                   # MIT License (2026 dhRobin Systems)
├── README.md                 # Complete architectural guide, rules, setup steps, and troubleshooting
├── workflow.json             # Importable n8n workflow JSON definition
└── examples/
    └── sample-output.md      # Sanitized LinkedIn event, HubSpot payloads, and Slack alert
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

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-outbound-linkedin-connection-accept-omnichannel-sequencer`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
