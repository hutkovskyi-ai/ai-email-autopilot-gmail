# ✉️ AI Email Autopilot for Gmail

An n8n workflow that reads every incoming customer email, has an LLM classify it by priority (P1–P4), and handles it accordingly: an urgent Telegram alert, a ready-made draft reply, an automatic answer, or simply marking it as read. Every email is logged to Google Sheets.

Built for **HouseBox**, an online home-goods store used as the business case.

## Problem

A small online store gets dozens of emails a day: order questions, complaints, partnership offers and spam. The owner reads them all by hand, urgent complaints wait in the queue with everything else, and simple questions take time that could go to sales.

## Solution

```mermaid
flowchart LR
    G[Gmail Trigger] --> N[Normalize email]
    N --> F{System / no-reply?}
    F -- no --> AI[LLM classifier<br/>JSON output]
    AI --> L[Google Sheets log]
    AI --> LB[Gmail labels:<br/>category + priority]
    LB --> S{Priority}
    S -- P1 --> T1[🔴 Telegram alert<br/>to manager]
    S -- P2 --> D[Gmail draft reply<br/>+ Telegram notice]
    S -- P3 --> A[Auto-reply]
    S -- P4 --> R[Mark as read]
    S -- unknown --> U[Telegram: needs review]
```

| Priority | Typical case | Action |
|---|---|---|
| **P1** | Complaint, damaged order, angry client | Instant Telegram alert to the manager |
| **P2** | Question that needs a personal answer | A Gmail draft reply is prepared, the manager reviews and sends it |
| **P3** | Typical question (delivery, returns, opening hours) | Automatic reply |
| **P4** | Newsletters, notifications, low value | Mark as read |

## Technical highlights

- **Pre-filter for system emails** before calling the LLM, so no money is spent on notifications
- **Structured JSON output** (category, priority and more), parsed with a schema
- **Gmail labels** for category and priority, so the inbox stays organised even for emails handled by people
- **Drafts, not auto-send, for P2**: the human stays in control of non-trivial answers
- **Fallback branch** for unrecognised results, so nothing is silently lost
- A "processed" label prevents the same email from being handled twice

## Tech stack

n8n · Gmail API · OpenAI (gpt-5-mini) · Google Sheets · Telegram Bot

## How to use

1. Import `workflow.json` into n8n
2. Create credentials: Gmail OAuth2, OpenAI, Google Sheets, Telegram
3. Create the Gmail labels for categories, priorities and "processed"
4. Set the Google Sheet ID for the log and the Telegram chat ID
5. Adapt the classifier prompt and the auto-reply text to your business

> All API keys, IDs and personal data in this export have been replaced with placeholders (`YOUR_VALUE`, `YOUR_ID`).

---

Built by [Hryhorii Hutkovskyi](https://github.com/hutkovskyi-ai) · AI Automation Specialist
