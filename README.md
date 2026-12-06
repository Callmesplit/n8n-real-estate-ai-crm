# Real Estate AI Lead Capture & CRM Automation

An n8n Cloud portfolio project for property enquiries. Captures a lead, validates input, assigns a budget-based priority, records the enquiry in Google Sheets, generates a structured AI follow-up, and creates a Gmail draft for human review.

## Architecture

```mermaid
flowchart TD
 A[Property enquiry form] --> B[Normalize and validate]
 B --> C{Valid?}
 C -->|No| D[Record rejection in execution]
 C -->|Yes| E[Upsert lead into Sheets]
 E --> F[OpenAI and structured parser]
 F --> G[Validate structured output]
 G --> H{Budget at least NGN 5m?}
 H -->|Yes| I[Update Hot leads]
 H -->|No| J[Update Regular leads]
 I --> K[Create Gmail draft]
 J --> K
```

An independent error workflow uses Error Trigger and Gmail to alert the administrator when a production execution fails.

## Files

- `real-estate-ai-crm.json` — main workflow.
- `global-error-handler.json` — optional linked error workflow.

These are inactive, sanitized templates. No account credentials, live spreadsheet IDs, or real customer records are included.

## Setup in n8n Cloud

1. Import both JSON files as **new workflows**. Keep the original workflow unchanged.
2. Create a new private Google spreadsheet. Add tabs named exactly **Hot leads** and **Regular leads**. Paste the following tab-separated header line into cell A1 of both tabs:

```tsv
full_name	email	phone	budget	location	created_at	status	lead_id	lead_score	customer_intent	recommended_action	email_subject	email_body
```

3. In all three Google Sheets nodes (Capture Lead Before AI, Update Hot Leads, Update Regular Leads), connect your Sheets credential and select the new spreadsheet. Use Append or Update Row and match on `lead_id`. Check all mappings against the header row. Preserve RAW cell entry (verify phone numbers retain leading zeroes). In Capture Lead Before AI, choose the tab by name using the existing expression:

```js
{{ $json.budget >= 5000000 ? 'Hot leads' : 'Regular leads' }}
```

The Capture node maps only the base fields; the two Update nodes map the complete record. Ensure the Capture node outputs an item after an insert or update.

4. In OpenAI Chat Model, reconnect your OpenAI credential and choose an available model (the template uses gpt-4.1). API usage may incur charges.
5. Connect your Gmail credential to Create Gmail Draft. Confirm the recipient, subject and body expressions are mapped. This creates a draft, not a sent email; review it before sending.
6. In the error handler, connect Gmail and replace `admin@example.invalid` with your own address. Save. In the main workflow's Settings, choose the imported workflow as the Error Workflow and save.
7. Use the form Test URL and synthetic data only. Check each node's input and output and verify the correct spreadsheet tab and Gmail draft. Keep the workflow private and inactive/unpublished until testing is complete. For a deployed form, restrict access as appropriate, add abuse controls, and define a data retention policy.
8. Error Trigger is for production execution failures, not ordinary manual tests. To test the error workflow, use a separate temporary workflow with a production trigger and a deliberately failing Stop And Error node, assign the error workflow, then disable the temporary workflow.

## Qualification

Budget is expressed in Nigerian naira (NGN); the score is a deterministic demo rule and does not predict buying intent.

| Budget | Score | List |
| --- | ---: | --- |
| Positive and below 1,000,000 | 20 | Regular |
| 1,000,000–4,999,999 | 40 | Regular |
| 5,000,000–19,999,999 | 70 | Hot |
| 20,000,000 and above | 90 | Hot |

## Suggested acceptance tests

| Test | Expected |
| --- | --- |
| Fictional valid lead, NGN 2,000,000 | Regular leads row, score 40, one draft |
| Valid lead, exactly NGN 5,000,000 | Hot leads row, score 70 |
| Valid local phone beginning with 0 | Original leading zero preserved |
| Invalid phone, blank location or nonpositive budget | Rejected; no Sheets row or Gmail draft |
| Re-submit identical normalized email, phone, budget and location | Same lead ID; existing row updated (another draft may be created) |
| Force the AI node to fail in a test copy | Base row remains; production failure alerts administrator once configured |
| Missing required AI output | Validation throws an error rather than drafting incomplete text |

## Skills demonstrated

- Form triggers and expressions
- Data normalization, validation, branching and deterministic lead scoring
- Google Sheets upsert and record identifiers
- OpenAI prompts and structured output parsing
- Failure handling and retries
- Human-in-the-loop email drafting
- Sanitized workflow sharing and deployment documentation

## Limitations and next improvements

The exports were statically checked, and the two Code nodes were tested locally with mock input. Live n8n Cloud execution, credential setup, and real Google Sheets/Gmail integration have not been verified.

Identical normalized enquiries use a SHA-256 identifier, but this is not transactional deduplication: concurrent submissions can still race, changed budget/location creates a new ID, and repeated submissions may create duplicate drafts and update the timestamp. Email and phone checks test basic syntax, not actual ownership or reachability. Rejected leads are recorded only in the execution output. Review execution-data retention; real leads contain personal data. AI outputs require human review; do not publish customer data, real sheet IDs, execution screenshots containing personal data, access tokens, or live webhook URLs in a public repository.

## GitHub portfolio

This repository is a portfolio demonstration, not a production deployment. Live integration testing is pending. Planned evidence: a redacted workflow screenshot and a short demonstration using fictional submissions.

## Documentation

- https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/
- https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/
- https://docs.n8n.io/flow-logic/error-handling/
