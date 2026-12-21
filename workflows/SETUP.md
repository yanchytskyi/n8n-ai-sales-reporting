# Set up the ScaleLab sales workflows

Import the three JSON files into a test workspace in n8n. The exports start inactive. The chat trigger starts private. Use test leads and a private Telegram chat for the first run.

## 1. Qualify an inbound lead

[Qualification workflow](01-lead-qualification.json) · OpenAI, PostgreSQL and Zoho CRM

Connect the model, Postgres Chat Memory and Zoho CRM nodes. In Zoho Leads, check the API names for `AI_Context` and `AI_Lead_Score`. Map context first and score second in the tool. The chat session ID is stored in `Skype_ID`. If you choose a dedicated field, update both the CRM write and the daily lookup.

Open the n8n test chat. Provide a company, a budget, your role, a marketing problem, a target date and a test phone number. Verify that Zoho creates a New lead with a numeric score, the right contact information, a summary and a session ID.

## 2. Review conversations daily

[Daily analysis workflow](02-daily-analysis.json) · Zoho CRM, PostgreSQL, OpenAI and Google Sheets

Connect the same CRM and chat history database. Select the destination spreadsheet and tab in the Sheets tool. Create the following header row in the test sheet.

~~~csv
id,client,phone,mistakes,client_problem,successful_pattern,AI_Lead_Score,AI_Context,created_at
~~~

Run the workflow manually with two recent leads. Check that each row matches its own conversation. Leads without a chat session skip the analysis step. The schedule runs at 09:00 and looks back 24 hours.

## 3. Deliver the weekly report

[Weekly reporting workflow](03-weekly-report.json) · Zoho CRM, Google Sheets, OpenAI and Telegram

Connect the same CRM and sheet, select a Telegram bot credential and replace `YOUR_TELEGRAM_CHAT_ID` with the test destination. Start a conversation with the bot before testing. Run with records from the last seven days. Compare the stage and owner counts in Telegram against Zoho and the qualitative findings against Sheets.

The weekly trigger runs on Friday at 17:00. Check the n8n time zone and confirm the test results before enabling schedules. [See the original test screenshots](../docs/demo.md).
