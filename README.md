AI Daily News Automation

An AI-powered automation workflow built with n8n that automatically searches for the latest AI news, removes duplicate stories, stores new updates in Google Sheets, and delivers a formatted daily news summary via Gmail.

Overview

This workflow runs automatically on a schedule and eliminates the need to manually search multiple websites for AI updates. It uses Perplexity for real-time web search, an AI Agent for intelligent processing, Google Sheets for maintaining a historical news log, and Gmail for email delivery.

Features
Automatically runs on a scheduled time.
Searches for AI news published within the last 24 hours.
Retrieves news from multiple trusted sources with citations.
Detects and removes duplicate stories.
Stores new AI news in Google Sheets.
Sends a clean, formatted news digest to Gmail.
Maintains a historical news database for future comparisons.
Workflow
Schedule Trigger
│
▼
HTTP Request (Perplexity API)
│
▼
AI Agent
│
├── Google Sheets Tool (Checks previous news)
│
▼
Gmail (Sends daily summary)
│
▼
Google Sheets (Stores new news)
Technologies Used
n8n
Perplexity API
HTTP Request
AI Agent
Google Sheets
Gmail API
Node Breakdown
Schedule Trigger

Starts the workflow automatically at a specified time each day.

HTTP Request

Makes a POST request to the Perplexity API to retrieve the latest AI news and citations from trusted online sources.

AI Agent

Processes the search results by:

Reviewing the news returned by Perplexity.
Comparing it against previously stored news.
Removing duplicate stories, even when different sources describe the same event differently.
Formatting the final output into a readable report.
Google Sheets Tool

Provides the AI Agent with access to the existing news log so it can identify previously reported stories before generating the final summary.

Gmail

Sends the final AI news report directly to the configured email address.

Google Sheets

Stores every new AI news item after processing, creating a historical database used for future duplicate detection.

How It Works
The Schedule Trigger starts the workflow.
The HTTP Request node queries the Perplexity API for AI news from the last 24 hours.
Perplexity returns news articles together with their source citations.
The AI Agent compares the results against the historical news log stored in Google Sheets.
Duplicate stories are removed.
Remaining stories are rewritten into concise summaries.
The formatted report is emailed using Gmail.
Newly processed news is appended to Google Sheets for future reference.
Requirements
n8n (Self-hosted or Cloud)
Perplexity API Key
Google Cloud Project
Gmail OAuth 2.0 Credentials
Google Sheets OAuth 2.0 Credentials
