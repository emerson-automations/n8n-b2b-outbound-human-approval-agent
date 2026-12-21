# B2B Outbound Research & Human Approval Agent (n8n)

Automated B2B outbound workflow built with **n8n**, **Claude Sonnet 4.6**, **Slack** (`sendAndWait`), **Gmail**, and **Google Sheets**.

## Overview
![Workflow Overview](assets/01-workflow-overview.png)

## How It Works
1. **Lead Intake & Filter:** Reads leads from Google Sheets (`target_companies`) and filters rows where `Status = Pending`.
2. **AI Research & Formatting:** Uses Claude Sonnet 4.6 with an HTTP Request tool to inspect target domains, generates a diagnosis, subject line, and HTML outreach draft, and sanitizes the output in JavaScript.
3. **Human Approval & Routing:**
   - Sends a review card to `#outbound-approvals` in Slack with **Approve** and **Reject** actions.
   - **Approved:** Sends the HTML email via Gmail and marks the lead as `Sent` in Google Sheets.
   - **Rejected:** Skips sending and logs the lead as `Rejected` in Google Sheets.

## Gallery
- **Slack Approval Card:** `assets/02-slack-human-approval-card.png`
- **Approved Gmail Outreach:** `assets/03-gmail-approved-html-email.png`
- **Sheets Status — Sent:** `assets/04-sheets-status-sent.png`
- **Sheets Status — Rejected:** `assets/05-sheets-status-rejected.png`

## Workflow File
- `workflow/b2b-outbound-research-human-approval-agent.json`
