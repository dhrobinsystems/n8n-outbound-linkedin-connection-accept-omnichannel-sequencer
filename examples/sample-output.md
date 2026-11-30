# Sample Execution Output & Payloads

This document illustrates sanitized input, normalized event output, HubSpot contact/note payloads, and Slack rep notification payloads for `n8n-outbound-linkedin-connection-accept-omnichannel-sequencer`.

---

## 1. Sample LinkedIn Webhook Payload (Sanitized)

```json
{
  "event_type": "message_reply",
  "timestamp": "2026-11-30T10:15:00.000Z",
  "smartlead_campaign_id": "YOUR_SMARTLEAD_CAMPAIGN_ID",
  "message": "Thanks for reaching out—happy to chat next Tuesday at 2 PM.",
  "lead": {
    "email": "zzz_TEST_jordan.lee@example.invalid",
    "full_name": "Jordan Lee",
    "linkedin_url": "[https://www.linkedin.com/in/zzz-test-jordan-lee](https://www.linkedin.com/in/zzz-test-jordan-lee)",
    "smartlead_lead_id": "900123"
  }
}