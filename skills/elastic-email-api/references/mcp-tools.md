# Elastic Email MCP Server — Complete Tool Reference

The Elastic Email MCP (Model Context Protocol) server enables AI tools to manage email operations directly. It is hosted by Elastic Email, connects to the Elastic Email API and exposes 54 tools for email sending, sent-email lookups, contact, list and segment management, campaign orchestration, template retrieval, domains, inbound routes, files, sub-accounts, suppressions and analytics. Tool names, parameters and behavior below are taken from the server's published tool description (https://mcp.elasticemail.com/documentation/v1/mcp.json), which the MCP Reference documents.

**Hosted URL:** `https://mcp.elasticemail.com` (Streamable HTTP; only for MCP clients, not the REST API host)
**Documentation:** https://docs.elasticemail.com/docs/mcp-server
**Tool reference:** https://docs.elasticemail.com/docs/mcp-reference
**Self-hosted .NET server:** https://github.com/ElasticEmail/elasticemail-mcp-server

---

## Setup

### Option 1: Hosted MCP Server (recommended)

The official Elastic Email MCP server is available as a hosted service — no local installation required. Send your API key in the `X-Auth-Token` header, or, in clients that support it, sign in with your Elastic Email account (OAuth) instead. Add the following to your MCP client configuration (VS Code `.vscode/mcp.json` shown; Cursor uses `mcpServers` in `~/.cursor/mcp.json`):

```json
{
  "servers": {
    "elasticemail": {
      "type": "http",
      "url": "https://mcp.elasticemail.com",
      "headers": {
        "X-Auth-Token": "YOUR_API_KEY"
      }
    }
  }
}
```

Claude Code:

```bash
claude mcp add --transport http elasticemail https://mcp.elasticemail.com \
  --header "X-Auth-Token: $ELASTICEMAIL_API_KEY"
```

In Claude, add it under **Settings > Connectors > Add custom connector** with the URL `https://mcp.elasticemail.com` and sign in with your Elastic Email account.

### Option 2: Self-hosted .NET Server

Elastic Email also provides an open-source .NET MCP server that you can run locally. Source code: https://github.com/ElasticEmail/elasticemail-mcp-server. Its tools and their names are set by its own code and can differ from the hosted server's tools listed below; check its README.

**Requirements:** .NET SDK 10 or higher, open port 5001 for HTTP.

After building and running the server locally, add the following to your MCP client configuration:

```json
{
  "servers": {
    "elasticemail.mcp": {
      "url": "http://localhost:5001/",
      "headers": {
        "X-Auth-Token": "YOUR_API_KEY"
      }
    }
  }
}
```

### Prerequisites
- A valid Elastic Email API key, or an Elastic Email account to sign in with (OAuth). The agent can do anything the credentials allow, including sending email and deleting contacts: create a dedicated key with only the access levels it needs (the `Agent` preset is meant for AI agents)
- MCP-compatible AI client (Claude, Claude Code, VS Code with GitHub Copilot in Agent mode, Cursor, ChatGPT, Gemini, etc.)
- For the contacts, lists, segments and campaigns tools: an Email Marketing plan (on an Email API plan those calls fail)
- For the self-hosted option: .NET SDK 10+

---

## Tool Reference

Most tools call the REST API v5 and return its response envelope unchanged: the result in `data`, plus `blockers` and `next_steps` that say what is still missing and which tool or change clears it, and `page` on list tools (pass `limit` and `offset` to page). A refused call carries a stable `code` (see https://docs.elasticemail.com/docs/api-reference/v5/errors). The sending tools (`send_transactional_email`, `send_bulk_emails`) and `view_email` still call API v4 and return its result. Call `is_ready` first when a session starts failing.

### Emails

| Tool | Parameters | Notes |
|---|---|---|
| `send_transactional_email` | `data`: InputEmailData | One email to all recipients. With several recipients, asks whether to split the send when the client supports elicitation |
| `send_bulk_emails` | `emailData`: InputEmailData | One bulk send to a recipient list |
| `get_sent_emails` | `from?`, `to?` (UTC) | Sent-email events in a time range |
| `get_sent_emails_by_transaction_id` | `transactionId`, `from?`, `to?`, `limit?`, `offset?` | Send events of one transaction |
| `get_email_events` | `eventTypes?`: string[], `from?`, `to?`, `orderBy?` (`DateDescending` \| `DateAscending`), `limit?`, `offset?` | Delivery and engagement events, with `TransactionId` and `MessageId` |
| `get_email_event_history` | `msgId` | Retained events of one message; `EventHorizon.HistoryComplete` false means the log partition expired |
| `view_email` | `msgId` | Rendered content of one sent email |
| `fetch_templates` | `scopes`: (`Personal` \| `Global`)[], `templateTypes?`: (`RawHTML` \| `DragDropEditor` \| `TemplateEditor`)[], `limit?`, `offset?` | Template summaries |
| `fetch_template` | `name` | Full definition of one template |

**InputEmailData**

| Field | Type | Notes |
|---|---|---|
| `To` | string[] | Recipient addresses |
| `Cc` | string[] | Optional. Copied addresses |
| `Subject` | string | |
| `Content` | string | Plain text or HTML |
| `From` | string | Optional. If empty, the account's default sender is used |
| `TemplateName` | string | Optional. Name of an existing template; its content is applied to the message |
| `Attachments` | `{ FileName, Data }[]` | `Data` is the file bytes |

Use `send_transactional_email` for one-to-one, event-triggered mail and `send_bulk_emails` for marketing sends to many recipients. `scopes` is required for `fetch_templates`: `Personal` is the account's own templates, `Global` is the Elastic Email gallery. The MCP server cannot create, update or delete templates; use the REST API (`POST /templates`, `PUT /templates/{templateName}`, `DELETE /templates/{templateName}`) for that.

### Campaigns

| Tool | Parameters | Notes |
|---|---|---|
| `create_campaign` | `campaignData`: Campaign | Created campaign in `data` |
| `list_campaigns` | `limit?`, `offset?` | |
| `get_campaign` | `name` | |
| `update_campaign` | `campaignData`: Campaign | Full replacement definition; `Name` selects the campaign and can't rename it |
| `pause_campaign` | `name` | Cancels an Active, Processing or Sending campaign. A future scheduled or recurring campaign stays Active: update its status to `Paused` instead |
| `delete_campaign` | `name` | Permanent |

> **Warning:** `create_campaign` can start delivery immediately when `Status` is `Active`. To review first, create it with `Status: "Draft"` (finish later) or `"Paused"` (delay sending).

**Campaign**

| Field | Required | Notes |
|---|---|---|
| `Name` | yes | Also the campaign's identifier for get/update/pause/delete/statistics |
| `Recipients.ListNames` / `Recipients.SegmentNames` | at least one | Names of lists or segments to send to. The built-in segment `All Contacts` selects every contact |
| `ExcludedRecipients` | no | Same shape as `Recipients` |
| `Status` | no | `Active`, `Paused`, `Draft` (others are read-only states: `Processing`, `Sending`, `Completed`, `Cancelled`, `Deleted`) |
| `Content[]` | yes | One entry per template variant; more than one creates an A/X split test |
| `Content[].From` | yes, per entry | Verified sender |
| `Content[].Subject` | yes, per entry | |
| `Content[].ReplyTo` | no | Defaults to `From` |
| `Content[].TemplateName` | no | Existing template to use as the body |
| `Content[].PoolName`, `AttachFiles`, `Utm` | no | IP pool, names of pre-uploaded files, UTM tags (`Source`, `Medium`, `Campaign`, `Content`) added to every link |
| `Options.ScheduleFor` | no | Send date/time |
| `Options.TrackOpens`, `Options.TrackClicks` | no | |
| `Options.DeliveryOptimization` | no | `None` (default), `ToEngagedFirst` or `ByOpenTime` |
| `Options.SendAtLocalTime` | no | Deliver at each recipient's local time |
| `Options.TriggerFrequency`, `Options.TriggerCount` | no | Repeat every N minutes, N times |
| `Options.SplitOptions` | no | `{ OptimizeFor: "Opens" \| "Clicks", OptimizePeriodMinutes }`; ignored with a single `Content` entry |

### Contacts, lists and segments

| Tool | Parameters | Notes |
|---|---|---|
| `fetch_contacts` | `limit?` (1–1,000, default 20), `offset?` | A page of contacts |
| `add_contact` | `email`, `firstName?`, `lastName?` | Saved contact, created or updated. An existing contact is replaced: a name left out is cleared, as are its custom fields and consent |
| `delete_contacts` | `contacts?`: string[], `rule?`: string | Permanent |
| `upload_contacts` | `fileName`, `base64Content`, `listName?` | Import from a `.csv` or `.zip` file |
| `fetch_lists` | `limit?`, `offset?` | |
| `fetch_list` | `listName` | |
| `fetch_list_contacts` | `listName`, `limit?`, `offset?` | |
| `create_list` | `listName`, `emails`: string[] | Pass `[]` for an empty list |
| `add_contacts_to_list` | `listName`, `emails`: string[] | Existing contacts, at most 1,000 |
| `remove_contacts_from_list` | `listName`, `contacts?`: string[], `rule?`: string | |
| `delete_list` | `listName` | Contacts are kept |
| `create_segment` | `segmentData`: `{ Name, Rule }` (both required) | |
| `get_segments` | `limit?`, `offset?` | The built-in `All Contacts` segment isn't listed |
| `get_segment` | `name` | |
| `delete_segment` | `name` | Contacts are kept |

- `delete_contacts` and `remove_contacts_from_list` take **either** a list of emails (at most 1,000) **or** a SQL-like `rule` with a condition (such as `Status = Bounced`), never both. A rule without a condition, such as `All`, is refused by `delete_contacts`.
- `upload_contacts` accepts a `.csv` file, or a `.zip` holding one, encoded as base64. If `listName` doesn't exist, it is created first (unless a segment already has that name: `list_name_taken`); leave it out to import without a list.
- `remove_contacts_from_list` only removes contacts from the list; it does not delete them from the account. `delete_list` is refused with `list_in_use` when a campaign, segment, sign-up form, landing page or paid product uses the list.

`Rule` uses the Elastic Email segment rule syntax (for example `Status = Engaged`). Syntax reference: https://docs.elasticemail.com/knowledge-base/contacts/segment-rules

### Statistics

| Tool | Parameters | Notes |
|---|---|---|
| `get_campaign_statistics` | `name` | One campaign |
| `get_all_campaign_statistics` | — | All campaigns |
| `fetch_contact_history` | `email`, `limit?`, `offset?` | One contact's history, when the account keeps it |

### Domains

| Tool | Parameters | Notes |
|---|---|---|
| `get_domains` | `limit?`, `offset?` | |
| `get_domain` | `domain` | Required DNS work in `next_steps` |
| `add_domain` | `domainRequest`: `{ Domain, SetAsDefault? }` | DNS records to publish in `next_steps[].dns_record` |
| `verify_domain` | `domain`, `trackingType?` (`Http` \| `ExternalHttps` \| `ManagedCertificateHttps` \| `LetsEncryptHttps`) | Checks DNS after the records are published; `blockers` name records that still fail |
| `set_domain_as_default` | `email` | A full address at a verified domain, e.g. `sender@yourdomain.com` |
| `delete_domain` | `domain` | Permanent |

### Inbound routes

| Tool | Parameters | Notes |
|---|---|---|
| `get_inbound_routes` | `limit?`, `offset?` | Routes in the order they run |
| `get_inbound_route` | `routeId` | `blockers` say what stops the route from receiving mail (MX record, no receiving domain, an earlier Stop route) |
| `add_inbound_route` | `name`, `filterType` (`EmailAddress` \| `Subject`), `filter`, `action` (`ForwardToEmail` \| `NotifyViaHttp` \| `NotifyViaHttpRaw` \| `Stop`), `destination?`, `humanApproved` | Requires a person's approval |
| `update_inbound_route` | `routeId`, `humanApproved`, `name?`, `filterType?`, `filter?`, `action?`, `destination?` | Only the values given change. Requires a person's approval |
| `update_inbound_route_order` | `routeIds`: string[], `humanApproved` | Every route id once. Requires a person's approval |
| `delete_inbound_route` | `routeId`, `humanApproved` | Permanent. Requires a person's approval |

### Files

| Tool | Parameters | Notes |
|---|---|---|
| `list_files` | `limit?`, `offset?` | File metadata |
| `get_file_details` | `name` | |
| `delete_file` | `name` | Deletes every file with that name |

### Sub-accounts

| Tool | Parameters | Notes |
|---|---|---|
| `get_subaccounts` | `limit?`, `offset?` | |
| `get_subaccount` | `email` | |

### Suppressions

| Tool | Parameters | Notes |
|---|---|---|
| `get_suppression_list` | `limit?`, `offset?` | |
| `add_contact_to_suppression_list` | `emails`: string[] (at most 1,000), `type` (`Bounced` \| `Unsubscribed` \| `Complained`) | |
| `delete_suppression` | `email`, `humanApproved` | Only after a person has approved removing it |

### Server

| Tool | Parameters | Returns |
|---|---|---|
| `is_ready` | — | `healthy`, an API connectivity status, or `not healthy` |

Call `is_ready` first when a session starts failing. It tells an unreachable API apart from a problem with the call itself.

---

## What the MCP Server Does Not Cover

The tools above are a subset of API v5. For webhooks, email verification, file uploads, event exports, API keys and SMTP credentials, sub-account creation and settings, contact export and update, and template create/update/delete, use the REST API directly — see `rest-api-endpoints.md`.
