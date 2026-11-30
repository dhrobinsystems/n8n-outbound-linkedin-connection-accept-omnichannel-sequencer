```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-outbound-linkedin-connection-accept-omnichannel-sequencer`  
**Maintainer:** DH Robin Systems (`dhrobinsystems.com`)

---

## 1. Educational & Architectural Purpose Only

The n8n workflow definitions, event-normalization scripts, sequencing pause logic, configuration templates, and documentation in this repository (`n8n-outbound-linkedin-connection-accept-omnichannel-sequencer`) are provided strictly for **educational, reference, and architectural demonstration purposes**. They do not constitute legal, compliance, LinkedIn platform policy, sales, or guaranteed operational advice.

## 2. No Warranty & Limitation of Liability

To the maximum extent permitted by applicable law, this software and its accompanying documentation are provided **"AS IS"** and **"AS AVAILABLE"**, without warranty of any kind, express or implied, including but not limited to implied warranties of merchantability, fitness for a particular purpose, accuracy, non-infringement, or uninterrupted availability.

In no event shall the author, contributors, or **dhRobin Systems** be liable for any direct, indirect, incidental, special, exemplary, punitive, or consequential damages (including, without limitation, unintended email sequence pauses, missed follow-ups, inaccurate CRM contact updates or timeline notes, account restrictions or rate-limit blocks, lost pipeline, or business interruption) arising out of or in any way connected with the use, misuse, modification, or inability to use this repository, even if advised of the possibility of such damages.

## 3. Omnichannel Sequencing, CRM & LinkedIn Automation Risks

Bridging LinkedIn automation tools with outbound email sequencers and CRM timelines carries inherent operational risks:

- **Unintended Sequence Pauses or CRM Writes:** Disabling dry-run mode (`OMNI_DRY_RUN=false`) or routing unverified campaigns can pause active prospect sequences or modify CRM contact records and notes unexpectedly.
- **Third-Party Automation & Account Terms:** Automated LinkedIn outreach and third-party automation extensions/tools carry platform and rate-limit rules that you must evaluate independently and comply with at your own risk.
- **Webhook Retries & API Throttling:** High event volume or transient network errors can trigger retries or HTTP `429` limits across Smartlead, HubSpot, or Slack.

You must test thoroughly in a non-production sandbox using `OMNI_DRY_RUN=true` and synthetic test records (`zzz_TEST_`) before connecting to live campaigns or production CRM data.

## 4. Regulatory, Privacy & Platform Terms Compliance

You are solely responsible for ensuring that your outbound outreach, cross-channel event syncing, and CRM logging comply with:

- Applicable privacy, data-protection, and electronic-communications laws (including GDPR, UK GDPR, CCPA/CPRA, CAN-SPAM, and CASL).
- The Terms of Service, Acceptable Use Policies, and API Rate-Limit Policies of **HubSpot**, **Smartlead**, **HeyReach**, **Expandi**, **Slack**, **n8n**, and any other platform.

By downloading, importing, or executing any part of this repository, you acknowledge that you have read, understood, and accepted full responsibility for all operational outcomes.