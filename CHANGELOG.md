# Changelog

All notable changes to `n8n-outbound-linkedin-connection-accept-omnichannel-sequencer` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-30

### Added
- **LinkedIn Event Normalizer & Pause Policy:** Added webhook/manual ingestion for HeyReach and Expandi events, normalizing `connection_accepted` and `dm_reply` events and evaluating `PAUSE_ON_ACCEPT` and `PAUSE_ON_DM_REPLY` rules.
- **Smartlead Sequence Pause & HubSpot Timeline Sync:** Added cold email sequence pause execution, HubSpot contact property updates (`omni_*`), and HubSpot timeline note creation containing LinkedIn profile and message context.
- **Safety Gates & Event Fingerprinting:** Added `OMNI_DRY_RUN=true` default gate, `OMNI_TEST_PREFIX` staging support, 16-char SHA-256 `event_hash`, and HTTP retry backoff.
- **Slack Rep Notifications & Documentation:** Added Slack Block Kit rep alerts and full repository documentation (`README.md`, `DISCLAIMER.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).