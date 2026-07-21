# eng-support-automation

Automating the support → engineering ticket pipeline with Zendesk, n8n, an LLM classifier, Google Sheets, and Slack.

## Problem

The support team's manual workflow had three pain points:

- Manually tagging every inbound ticket
- Copying key details into a tracking spreadsheet
- Emailing engineering a daily digest of open bugs

## Approach

**Roadmap:** An inbound ticket enters → an LLM classifies it → it lands in one shared Google Sheet that serves as both support's tracker and engineering's working view → engineering gets a daily summary.

**Tools:** Zendesk, n8n, Google Sheets, Slack

The solution is split into an **event-driven** path and a **time-driven** path, so the output is easy to control and failure risk is reduced.

![Workflow diagram](file/automation-workflow.jpg)

### Path 1 — Event driven (per ticket)

Triggered by every Zendesk ticket:

1. n8n catches the Zendesk webhook.
2. An LLM classifies the ticket and returns `{category, severity, product_area, confidence}`.
3. The ticket is tagged back in Zendesk and the row is appended to the Google Sheet.

That single sequence solves two manual steps immediately (tagging inbound tickets and updating the tracking spreadsheet). Urgent bugs (P0/P1) ping engineers on Slack immediately rather than waiting overnight.

### Path 2 — Time driven (daily digest)

Runs on a scheduled clock (e.g. 9 AM):

1. Reads the same Google Sheet.
2. Filters to rows where `eng_status` is not closed.
3. Groups by severity and posts the digest to Slack `#eng-bugs`.
4. Writes a copy of the digest back to the Google Sheet as a backup log.

This replaces emailing engineering a daily digest of open bugs. Path 2 carries no LLM and never calls Path 1; the two paths communicate only through shared state in the Google Sheet.

## One risk I deliberately designed for

**LLM misclassification of a high-severity ticket** — the AI reads a real emergency but labels it low-priority, leaving it to sit ignored.

In Path 1, an extra guard layer handles this: a **force-escalate layer** that catches emergency keywords (e.g. *outage*, *breach*), alerts engineers via Slack, and writes a backlog entry to document the incident. It catches the mistake before the ticket is classified into the wrong section.

## What I'd watch for

- Classification prompts need updating as ticket language evolves.
- LLM cost at volume.

## What I'd tackle next

- Work out the considerations for building a confidence gate and setting up the scoring system.
- Continue developing the needs-review nodes workflow.
- Move the tracker from a Google Sheet to another platform once volume outgrows a spreadsheet.
- Possibly add a weekly classification-accuracy test (sample tagged tickets to measure LLM precision).
- Develop a backup system in case the n8n workflow fails.
