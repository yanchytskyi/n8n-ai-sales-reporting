# From a chat to a weekly sales report

The LumaHome test shows how a conversation becomes a scored lead and a row in the daily review. The Telegram example covers a batch of ten leads. Phone numbers, the CRM record ID and chat session ID are masked.

## BANT conversation

The store owner spends about $3,000 a month on advertising. The assistant asks who makes the decision, what changed and when the owner wants to start. Return on ad spend (ROAS) fell from 3.4 to 1.9 over two months. The owner wants help next month.

| Budget and authority | Need and timeline |
| --- | --- |
| ![Chat about advertising spend and the owner's role](chat-budget.png) | ![Chat about falling ROAS and the desired start date](chat-need.png) |

## Zoho CRM record

The [qualification workflow](../workflows/01-lead-qualification.json) creates a lead in the New stage. The CRM summary explains the score of **90**. Budget, authority and need each earned 25 points. The planned start next month earned 15.

![LumaHome lead in Zoho with a score of 90 and a summary of the conversation](zoho.png)

## Daily conversation review

The [daily workflow](../workflows/02-daily-analysis.json) uses the session ID to retrieve the matching conversation from PostgreSQL. The reviewer identified declining ROAS as the buyer's problem. It found no agent mistakes in this example and recorded the questions that worked well.

![Google Sheets row with the customer's problem, successful qualification pattern and score](analysis.png)

## Weekly Telegram report

The [reporting workflow](../workflows/03-weekly-report.json) combines CRM counts with findings from the daily reviews. In this test, seven of ten leads were still New, two were at Proposal Sent and one was at Commercial Offer. All ten had the same owner. The report recommended faster first contact and redistribution of leads.

![Telegram report with stage counts, workload concentration and recommendations](telegram.png)

## Workflow screenshots

### Qualification and CRM handoff

![n8n chat trigger, AI agent, Postgres memory and Zoho lead creation tool](qualification-flow.png)

### Daily conversation analysis

![n8n loop over recent Zoho leads with session checks, chat history and a Sheets tool](daily-flow.png)

### Weekly sales reporting

![n8n weekly trigger, CRM and Sheets filters, JavaScript metrics, structured output and Telegram](weekly-flow.png)

[Import and test the three workflows](../workflows/SETUP.md)
