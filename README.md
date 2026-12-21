# AI lead qualification and weekly sales reporting

![Project overview — Sales operations](docs/sales-cover.png)

Three n8n workflows qualify inbound leads for a marketing agency, analyze sales conversations and send a weekly pipeline report to Telegram.

[Watch the video walkthrough on Loom](https://www.loom.com/share/90b3e6b871ae4895b96c28dd37eb0c54)

[Explore the screenshots and test results](docs/demo.md) · [Import and configuration guide](workflows/SETUP.md) · [Workflow exports](workflows/)

**Tools** · n8n · OpenAI · Zoho CRM · PostgreSQL · Google Sheets · JavaScript · Telegram

## AI Agent Skill

Use the BANT rubric to score inbound chats, review missed sales questions and draft a weekly Telegram brief. The Agensi edition includes three editable n8n workflows, a local calculator and a worked demo. Try the demo with fictional records before connecting your own services.

[![Get the Skill on Agensi](https://img.shields.io/badge/Get%20the%20Skill%20on%20Agensi-166534?style=for-the-badge)](https://www.agensi.io/skills/bant-lead-scoring-weekly-sales-reports-for-n8n)

## Example lead

| Lead | Monthly ad budget | Start | Score | Zoho stage |
| --- | --- | --- | --- | --- |
| LumaHome | $3,000 | Next month | 90/100 | New |

The owner reported a drop in return on ad spend from 3.4 to 1.9. The sales team can see the buyer’s budget, decision authority, problem and timeline before the first call. [View the CRM record](docs/demo.md#zoho-crm-record).

## Problem and approach

A marketing agency needed a consistent way to qualify inbound requests, review sales conversations and spot leads waiting for follow-up. Three workflows share the same lead and conversation history.

```mermaid
flowchart LR
  A[Chat] --> B[BANT qualification]
  B --> C[Zoho CRM]
  B --> D[PostgreSQL chat history]
  C --> E[Daily review]
  D --> E
  E --> F[Google Sheets]
  C --> G[Weekly sales report]
  F --> G --> H[Telegram]
```

1. **[Qualify the lead](workflows/01-lead-qualification.json).** The chatbot collects budget, authority, need and timeline (BANT). It saves a score, context and chat session ID in Zoho.
2. **[Review conversations](workflows/02-daily-analysis.json).** At 09:00 the workflow checks leads from the last 24 hours, retrieves their chat histories and logs agent mistakes, buyer concerns and successful responses in Sheets.
3. **[Report to management](workflows/03-weekly-report.json).** Every Friday at 17:00, JavaScript calculates pipeline metrics. An AI agent combines them with the conversation findings and sends a structured report to Telegram.

## What testing uncovered

- **Missing CRM values.** Aligning the prompt with the Zoho tool’s custom field order fixed missing scores. The agent now collects the phone number explicitly and omits the invalid email placeholder.
- **Repeated rows.** Early Sheets mappings reused one lead’s details across several rows. Updating the expressions to use the current lead fixed the mismatch.
- **Follow-up priorities.** The weekly report now uses lead scores and pipeline stages to highlight qualified prospects still waiting in the New stage.

## Results and limitations

The [test report](docs/demo.md#weekly-telegram-report) identified seven of ten leads still in the New stage and all ten assigned to one manager.

**Up to 33 hours per month** is a scenario estimate. At 100 leads per month and 20 minutes per manual qualification, the workload totals 33 hours and 20 minutes. Actual time saved depends on the review and follow-up work that remains. The project tests covered workflow behavior. Production time savings and conversion gains were not measured.
