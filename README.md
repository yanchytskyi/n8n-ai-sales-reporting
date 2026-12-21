# AI lead qualification and weekly sales reporting

Three n8n workflows qualify inbound leads for a marketing agency, analyze sales conversations and send a weekly pipeline report to Telegram.

[Watch the video walkthrough on Loom](https://www.loom.com/share/90b3e6b871ae4895b96c28dd37eb0c54)

**Tools** · n8n · OpenAI · Zoho CRM · Telegram

## Workflow overview

```mermaid
flowchart LR
  A[Chat] --> B[BANT scoring] --> C[Zoho CRM]
  A --> D[Daily conversation analysis]
  D --> E[Weekly report]
  C --> E --> F[Telegram]
```

## How it works

1. **Qualify incoming leads.** An AI chatbot assesses budget, authority, need and timeline (BANT). It saves the lead and session ID in Zoho CRM.
2. **Review conversations daily.** The session ID links each CRM record to its chat history so the team can review what the prospect actually asked for.
3. **Summarize the pipeline weekly.** A structured output parser checks the format of the AI response before the executive summary goes to Telegram.

## Results and limitations

The workflows were tested together. At 100 leads per month and 20 minutes of manual qualification per lead, the agency would spend about 33 hours on qualification. That figure is an upper bound on potential monthly savings. Actual time saved and conversion gains were not measured.

---

This repository documents the project through a case study and video. It contains no importable n8n workflow files.
