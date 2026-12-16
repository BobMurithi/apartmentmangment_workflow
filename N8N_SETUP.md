# n8n tenant CSV CRUD workflow

Import `n8n-tenant-crud-workflow.json` into n8n. The workflow reads and updates `Tenants & Leases.csv` on the `main` branch of this repository. This separate CSV is seeded from the attached tenant export; the existing `Untitled spreadsheet.csv` is actually an Excel workbook containing multiple tabs, so it is left unchanged.

## Credentials before activation

1. On **Tenant CRUD Webhook**, choose a Header Auth credential and use an `X-API-Key` header with a strong secret.
2. On **Write GitHub CSV**, choose a Header Auth credential with an `Authorization` header whose value is `Bearer <fine-grained-token>`. Grant the token **Contents: read and write** access to this repository.
3. Save and activate the workflow. Do not expose the webhook publicly without its API-key authentication.

The GitHub CSV read endpoint is public; write requests are authenticated with the GitHub credential. GitHub's file SHA check prevents stale edits from silently overwriting a newer commit. A conflicting request fails and should be retried after fetching the latest data.

## Endpoint

Send a JSON `POST` to the production URL shown by the **Tenant CRUD Webhook** node. Include the `X-API-Key` header and one of these JSON bodies:

```json
{"action":"get"}
{"action":"get","unitId":"A101"}
{"action":"add","row":{"Unit ID":"E501","Unit Type":"Studio","Monthly Rent (KES)":"KSh 20,000"}}
{"action":"edit","unitId":"A101","fields":{"Notes":"Renewal confirmed"}}
{"action":"delete","unitId":"A101"}
```

`add` accepts CSV column names and fills unspecified columns with empty values. `edit` changes only supplied columns; `Unit ID` cannot be changed. `delete` removes the matching row. Unit IDs must be unique. Amounts are stored as text, so include currency formatting if desired.
