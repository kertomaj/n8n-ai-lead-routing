# AI lead routing

[n8n portfolio](https://github.com/kertomaj) · Technical case study · 19 nodes

A sales rep needs to know which form submissions deserve a call today. This workflow reads the prospect’s comment and routes the lead by buying intent.

## Workflow overview

```mermaid
flowchart TD
  N0["Website form"]
  N0 --> N1["n8n webhook"]
  N1 --> N2["Extract contact fields"]
  N2 --> N3["Classify intent"]
  N3 --> N4["Validate hot, warm or cold"]
  N4 --> N5["Choose Klaviyo list"]
  style N2 fill:#373080,color:#fff,stroke:#a5b4fc
```

Zoho CRM stores the lead. Google Sheets records the submission and Telegram alerts the team. Klaviyo receives the profile and list assignment.

## Test environment

Connect a test form, Zoho sandbox, a private Telegram chat and a test spreadsheet. Map contact fields by position and select three separate Klaviyo lists.

## Example test

> We approved the quote. Can we sign today?

Expect a hot lead. Check that the CRM record and Klaviyo profile refer to the same address. Repeat with a blank comment and expect cold.

## Before deployment

Protect the webhook and deduplicate submissions before creating records. Check marketing consent separately from purchase intent.

---

This repository documents the design. The example describes expected behavior and uses synthetic data.
