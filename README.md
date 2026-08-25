# Meeting-to-Action Workflow

An n8n-based automation workflow that converts meeting transcripts into structured, actionable tasks using Gemini, then delivers the resulting action items through Gmail.

## Overview

Meetings often end with decisions and responsibilities scattered across a transcript, making it easy to miss tasks, priorities, or dependencies.

This workflow automates that process by taking a meeting transcript, analyzing its context with Gemini, extracting actionable items, and turning them into structured tasks that can be delivered directly to the relevant workflow output.

## How It Works

```text
Meeting Transcript
        ↓
Webhook
        ↓
Transcript Validation & Normalization
        ↓
Gemini Analysis
        ↓
Structured Action Items
        ↓
Gmail Delivery
```

### Key Features

- Receives meeting transcripts through a webhook
- Validates and normalizes incoming transcript data
- Uses Gemini to understand meeting context
- Extracts actionable tasks from unstructured conversation
- Identifies task priority and relevant dependencies
- Converts meeting discussions into structured JSON
- Sends the resulting action items through Gmail
- Fully automated using n8n

## Example Output

A meeting discussion can be transformed into structured information such as:

```json
{
  "task": "Integrate the payment gateway",
  "priority": "high",
  "dependency": "Obtain finance credentials",
  "deadline": "2026-08-30"
}
```

The workflow is designed to preserve the context of the discussion rather than simply transcribing the meeting.

## Technology Stack

- **n8n** — Workflow automation and orchestration
- **Google Gemini** — Contextual analysis and task extraction
- **Gmail** — Delivery of generated action items
- **JavaScript** — Transcript validation and workflow logic
- **JSON** — Structured task representation

## Workflow Components

### 1. Transcript Input

The workflow accepts a transcript through a webhook endpoint.

### 2. Data Validation

The incoming transcript is checked to ensure that valid meeting content has been received before further processing.

### 3. AI Processing

Gemini analyzes the transcript and identifies actionable information from the meeting, including tasks, priorities, deadlines, and dependencies where available.

### 4. Structured Output

The extracted information is converted into a consistent JSON structure that can be used by downstream automation.

### 5. Email Delivery

The generated action items are delivered through Gmail, making the results immediately accessible after the meeting.

## Use Cases

- Converting meeting discussions into task lists
- Automatically identifying responsibilities after meetings
- Extracting deadlines and priorities from discussions
- Tracking dependencies between tasks
- Reducing manual meeting follow-up work
- Creating structured action items for teams

## Setup

1. Install and run n8n.
2. Import the workflow from `workflow/meeting-to-action.json`.
3. Configure your own Gemini API credentials.
4. Configure your own Gmail credentials.
5. Activate the webhook and workflow.
6. Send a meeting transcript to the webhook endpoint.

The workflow export included in this repository contains placeholders instead of personal credentials.

## Security

Credentials and personal information are intentionally excluded from the public workflow export.

The original private workflow export is kept locally as `workflow-PRIVATE.json` and is excluded through `.gitignore`. The version committed to this repository contains only sanitized placeholders.

**Never commit API keys, OAuth credentials, passwords, or other private information to Git.**

## Project Purpose

This project demonstrates how generative AI can be combined with workflow automation to turn unstructured meeting information into practical, structured actions with minimal manual effort.
