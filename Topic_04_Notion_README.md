# Topic 4 — Notion Integration
**Knowledge Base & Database Automation**  
**Demonstration date:** 17 December 2026

## Overview
This implementation uses three standalone n8n workflows to create a task in a Notion database, append a structured checklist to that task, and query the database through compound property filters. The Notion API operations follow the implementation plan using API version `2022-06-28` and an internal connection named `WorkspaceConnector`.

## Workflow architecture

| Workflow | Sequence | Observed result |
|---|---|---|
| WF-01 – Create Notion Database Page | Manual Trigger → Prepare Page Payload → Create Notion Page → Verify Created Page | Verification returned `passed: true` |
| WF-02 – Append Notion Checklist | Manual Trigger → Prepare Checklist Payload → Append Checklist Blocks → Verify Appended Blocks | All four nodes executed successfully |
| WF-03 – Query Notion Compound Filters | Manual Trigger → Prepare Compound Filter → Query Notion Database → Verify Filter Results | Verification returned `passed: true`; two matching records |

## Setup
1. Create an authorized test workspace and an internal Notion connection called WorkspaceConnector.
2. Create a table database named Project Board, with the properties below. Grant the connection access only to the intended database.
3. In n8n, create a generic Header Auth credential: name `Authorization`, value `Bearer <your private integration token>`. Keep the token in the credential store, not the workflow code or exported JSON. Rotate any token previously disclosed.
4. Set `Notion-Version` to `2022-06-28` and `Content-Type` to `application/json` on the HTTP nodes.
5. Import the three workflow JSON files separately, select the credential in each HTTP Request node, and configure the actual database ID and page ID in the Code nodes.

| Property | Notion type | Sample value |
|---|---|---|
| Task Name | Title | Configure Webhook Router |
| Priority | Select | High |
| Tags | Multi-select | API, n8n |
| Due Date | Date | 2026-07-20T08:30:00Z |
| Notes | Text | This page was programmatically generated using the internal integration API token. |

The demonstration uses the assessment's prescribed date exactly.

## Execution and validation

### WF-01 — Create a database page
- Method: `POST`
- Endpoint: `https://api.notion.com/v1/pages`
- Supply the database ID as the parent and the five typed properties as the request body.
- Execute once and copy the returned `pageId` from Verify Created Page.
- Observed result: the page was created and the final verification returned `passed: true`, with the expected name, priority, tags, due date and notes.

### WF-02 — Append checklist blocks
- Method: `PATCH`
- Endpoint: `https://api.notion.com/v1/blocks/{pageId}/children`
- Paste the page ID from WF-01 into Prepare Checklist Payload.
- Execute to append the heading and two unchecked to-do blocks:

#### API Verification Checklist
- [ ] Validate signature header check on incoming callbacks
- [ ] Confirm webhook response returns under 3000ms

- Observed result: all four workflow nodes, including Verify Appended Blocks, executed successfully. The evidence includes the execution canvas; separate detailed output and Notion page screenshots were not provided. The checklist labels are tasks, not claims that signature verification or latency tests were performed.

### WF-03 — Query the database
- Method: `POST`
- Endpoint: `https://api.notion.com/v1/databases/{databaseId}/query`
- Supply the same database ID and expected page ID. If Prepare Compound Filter returns `queryUrl`, set the HTTP node URL to the expression `{{ $json.queryUrl }}`.
- Use an AND filter: Priority equals High and Tags contains API.
- Observed verification: `passed: true`, `returnedCount: 2`, `allReturnedMatch: true`, `expectedPageFound: true`, `expectedTaskFound: true`, `hasMore: false`.

## Operational notes
- All three workflows were run through n8n rather than a separate Postman session.
- Creation and append are write operations; avoid repeated execution unless intentional. The query returned two matching records, consistent with repeated page creation. Review both pages before removing any redundant test record; retain the page containing the checklist.
- Keep all credentials private. Export workflows without embedded token values.
- Before final submission, capture the Notion database and checklist view if the assessment requires direct UI evidence.

## Evidence
The companion PDF contains five genuine n8n screenshots: the three successful execution canvases, WF-01 detailed verification, and WF-03 detailed verification. No secret token is included.
