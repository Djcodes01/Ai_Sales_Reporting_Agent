# AI-Powered Sales Reporting Agent

A chat-based AI agent built in n8n. It answers sales KPI questions using data in Google Sheets and sends the results to Telegram.

## Tools Used
- **n8n** for the workflow
- **Google Gemini** as the chat model
- **Google Sheets** for data and KPI formulas
- **Telegram** for delivering results
- **Simple Memory** for conversation context

## How It Works
1. You ask a question in the n8n chat.
2. The agent reads the metrics from a Summary tab.
3. It replies in the chat and sends the result to Telegram when asked.

Totals are calculated with spreadsheet formulas, so only a small summary is passed to the AI model.

## Example Questions
- What are the total sales?
- How many units were sold?
- Send the North region sales to my Telegram.

## Setup
1. Import `workflow.json` into n8n.
2. Add your Gemini, Google Sheets and Telegram credentials.
3. Create a `Summary` tab with the columns `Metric` and `Value`.
4. Select that tab in the Google Sheets node.
5. Enter your Telegram Chat ID.

![Workflow](workflow.png.png)
