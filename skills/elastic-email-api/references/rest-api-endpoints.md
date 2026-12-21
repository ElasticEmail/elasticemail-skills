# Elastic Email REST API v5 — Complete Endpoint Reference

Base URL: `https://api.elasticemail.com/v5`

Authentication: Send API key in header `X-Auth-Token: YOUR_API_KEY` (header names are case-insensitive)

Request and response bodies are JSON with **PascalCase** field names (`Recipients`, `Content`, `ListNames`, ...).

Every successful response is an envelope with the result in `data`: `{ "state", "data", "blockers", "next_steps", "agent_notes", "poll", "page", "locale", "meta" }`. `poll` comes with `202 Accepted` responses (the work continues: call `poll.operation` after `poll.after_seconds`), and `page` (`limit`, `offset`, `has_more`, `total`) with list endpoints. The **Response** lines below name the type in `data`.

Errors return a 4xx/5xx status with an `application/problem+json` body (RFC 9457) like `{"type": "...", "title": "...", "status": 401, "detail": "...", "code": "unauthenticated", ...}`. Branch on `code`, not on the status or the text: a missing or invalid API key is **401** `unauthenticated`, a missing access level is **403** `forbidden`. Retryable codes (`rate_limited`, `api_unavailable`, ...) carry `poll.after_seconds`. Every code: https://docs.elasticemail.com/docs/api-reference/v5/errors

Every endpoint also takes an optional `X-ElasticEmail-ImpersonateAs` header with the email of a sub-account, to act on that sub-account with the parent account's key. The send endpoints take an optional `Idempotency-Key` header: a retry with the same key and the same body within 24 hours gets the first response back instead of sending again.

List endpoints take `limit` (default 50, max 1000) and `offset`; keep requesting pages while `page.has_more` is `true`.

---

## Campaigns

### List Campaigns
```
GET /campaigns
```
Returns campaigns matching an optional name fragment. Follow page.next until has_more is false. Required Access Level: **ViewCampaigns**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `search` | string | No | Optional text fragment matched against campaign names. |
| `limit` | integer | No | How many campaigns to return. (default: 50, max 1000) |
| `offset` | integer | No | How many campaigns to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of CampaignDetails, plus `page`

### Add Campaign
```
POST /campaigns
```
Creates a campaign. An Active campaign can begin delivery immediately; create it as Draft or Paused when it needs review first. Required Access Level: **ModifyCampaigns**

**Request Body:** CampaignToSave (JSON)

| Field | Type | Required | Description |
|---|---|---|---|
| `Name` | string | Yes (on create) | Campaign name |
| `Status` | string | Yes | `Draft`, `Active` or `Paused` (`Processing`, `Sending`, `Completed`, `Cancelled`, `Deleted` are read-only states) |
| `Recipients` | object | Yes | `{ "ListNames": [...], "SegmentNames": [...] }`. The built-in segment `All Contacts` selects every contact |
| `Content` | array | Yes | At least one `{ From, ReplyTo, Subject, TemplateName, PoolName, AttachFiles, Utm }` (`From` required). Multiple items = A/X split campaign. Campaign content references a stored template via `TemplateName` (no inline body). `Utm` is `{ Source, Medium, Campaign, Content }` |
| `ExcludedRecipients` | object | No | Same shape as `Recipients` |
| `Options` | object | No | `DeliveryOptimization` (`None`, `ToEngagedFirst`, `ByOpenTime`), `TrackOpens`, `TrackClicks`, `ScheduleFor` (UTC date-time), `TriggerFrequency`, `TriggerCount`, `SplitOptions` (`{ OptimizeFor: "Opens" \| "Clicks", OptimizePeriodMinutes }`), `SendAtLocalTime` |

```json
{
  "Name": "spring-sale",
  "Status": "Draft",
  "Recipients": { "ListNames": ["Newsletter"] },
  "Content": [
    { "From": "sender@yourdomain.com", "Subject": "Spring sale", "TemplateName": "spring-sale-template" }
  ]
}
```

**Response:** `201 Created` — `data`: CampaignDetails

### Load Campaign
```
GET /campaigns/{campaignName}
```
Returns a campaign definition by name. Required Access Level: **ViewCampaigns**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `campaignName` | string | Yes (path) | Name of the campaign to return. |

**Response:** `200 OK` — `data`: CampaignDetails

### Update Campaign
```
PUT /campaigns/{campaignName}
```
Replaces a Draft, Active or Paused campaign's definition. The name in the path identifies it and cannot be changed. Required Access Level: **ModifyCampaigns**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `campaignName` | string | Yes (path) | Name of the campaign to replace. |

**Request Body:** CampaignToSave (JSON), as for Add Campaign: the full definition. `Name` must be left out or equal the path name (campaigns can't be renamed).

**Response:** `200 OK` — `data`: CampaignDetails

### Delete Campaign
```
DELETE /campaigns/{campaignName}
```
Deletes a campaign. It does not cancel email already in progress. Required Access Level: **ModifyCampaigns**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `campaignName` | string | Yes (path) | Name of the campaign to delete. |

**Response:** `200 OK`

### Pause Campaign
```
PUT /campaigns/{campaignName}/pause
```
Stops an Active, Processing or Sending campaign. When cancellation changes the campaign, it and its pending content become Cancelled. Required Access Level: **ModifyCampaigns**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `campaignName` | string | Yes (path) | Name of the campaign to pause. |

**Response:** `200 OK` — `data`: CampaignDetails

### Trigger Automation for Contact
```
POST /campaigns/automation/{automationName}/trigger
```
Manually starts an automation for one contact. Required Access Level: **ModifyAutomations**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `automationName` | string | Yes (path) | Name of the automation to start. |
| `contactEmail` | string | Yes | Email address of the contact to enter into the automation. |

**Response:** `200 OK`

---

## Contacts

### List Contacts
```
GET /contacts
```
Returns the account's contacts, newest first. Each contact says why its status stops marketing or transactional email, if it does. Required Access Level: **ViewContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | How many contacts to return. (default: 50, max 1000) |
| `offset` | integer | No | How many contacts to skip. offset + limit can be at most 100,000. (default: 0) |

**Response:** `200 OK` — `data`: array of ContactDetails, plus `page`

### Add Contacts
```
POST /contacts
```
Adds up to 1,000 contacts, or updates the account's contacts that already have these addresses, and returns once they are saved. The response gives each contact as stored, and says whether it was created, updated, or kept the status it had: an existing contact's status changes only from Active, Engaged or Transactional to a status that stops some email, and a deleted contact comes back under the same rule. Required Access Level: **ModifyContacts**

**Request Body:** ContactsToAdd (JSON) — `Contacts` (required, up to 1,000), `ListNames` (exact names of existing lists to add every contact to)

Each contact: `Email` (required), `Status`, `FirstName`, `LastName`, `CustomFields` (array of `{ "Name", "Value" }`; only existing custom fields), `Consent` (`{ ConsentDate, ConsentIP, ConsentTracking }`)

`Status` values: `Transactional`, `Engaged`, `Active`, `Bounced`, `Unsubscribed`, `Abuse`, `Inactive`, `Stale`, `NotConfirmed` (`Engaged`, `Bounced` and `NotConfirmed` are refused here)

```json
{
  "Contacts": [{ "Email": "john@example.com", "FirstName": "John", "LastName": "Doe", "Status": "Active" }],
  "ListNames": ["Newsletter"]
}
```

**Response:** `200 OK` — `data`: ContactAdditions

### Get Contact
```
GET /contacts/{email}
```
Returns one contact, with the reasons its status stops marketing or transactional email, if it does. Required Access Level: **ViewContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | The contact's email address. |

**Response:** `200 OK` — `data`: ContactDetails

### Update Contact
```
PATCH /contacts/{email}
```
Changes a contact's first name, last name or custom field values. Only the fields given change: a field left out keeps its value, and an empty value clears it. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | The contact's email address. |

**Request Body:** ContactChanges (JSON) — `FirstName`, `LastName`, `CustomFields` (array of `{ "Name", "Value" }`). Status and consent don't change here.

**Response:** `200 OK` — `data`: ContactDetails

### Delete Contact
```
DELETE /contacts/{email}
```
Deletes a contact and returns it as it was. The contact leaves its automations, and email still waiting to be sent to it is cancelled. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | The contact's email address. |

**Response:** `200 OK` — `data`: ContactDetails

### Load Contact History
```
GET /contacts/{email}/history
```
Returns a contact's history, newest first: opens, clicks, bounces, unsubscribes, status changes and the like. The account keeps it only while its contact history option is on. Required Access Level: **ViewContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | The contact's email address. |
| `limit` | integer | No | How many events to return. (default: 50, max 1000) |
| `offset` | integer | No | How many events to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of ContactHistoryEvent, plus `page`

### Delete Contacts
```
POST /contacts/delete
```
Deletes contacts by address, up to 1,000. The response says, for each address, whether its contact was deleted or does not exist. Required Access Level: **ModifyContacts**

**Request Body:** ContactSelectionByEmails (JSON) — `Emails` (required)

**Response:** `200 OK` — `data`: ContactDeletions

### Delete Contacts by Rule
```
POST /contacts/delete/by-rule
```
Deletes the contacts that match a rule, and returns how many it deleted. The rule needs at least one complete condition; no operation deletes every contact. Required Access Level: **ModifyContacts**

**Request Body:** ContactSelectionByRule (JSON) — `Rule` (required)

**Response:** `200 OK` — `data`: ContactsDeleted

### Export Contacts
```
POST /contacts/export
```
Starts an export of contacts given by address, up to 1,000, to a file. Poll the export's status until it is Ready, then download the file. Required Access Level: **Export**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `fileFormat` | string | No | The file's format. Values: `Csv`, `Xml`, `Json` (default: Csv) |
| `compressionFormat` | string | No | The file's compression. Values: `None`, `Zip` (default: None) |
| `fileName` | string | No | The file's name; the format's extension is added when missing. contacts.csv, for example, when left out. |

**Request Body:** ContactSelectionByEmails (JSON) — `Emails` (required)

**Response:** `202 Accepted` — `data`: ContactExport

### Get Contact Export Status
```
GET /contacts/export/{id}/status
```
Returns where a contact export is. Its file can be downloaded once it is Ready. Required Access Level: **Export**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string (UUID) | Yes (path) | The export's id, as the export operation returned it. |

**Response:** `200 OK` — `data`: ContactExportStatus

### Export All Contacts
```
POST /contacts/export/all
```
Starts an export of every contact on the account to a file. Poll the export's status until it is Ready, then download the file. Required Access Level: **Export**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `fileFormat` | string | No | The file's format. Values: `Csv`, `Xml`, `Json` (default: Csv) |
| `compressionFormat` | string | No | The file's compression. Values: `None`, `Zip` (default: None) |
| `fileName` | string | No | The file's name; the format's extension is added when missing. contacts.csv, for example, when left out. |

**Response:** `202 Accepted` — `data`: ContactExport

### Export Contacts by Rule
```
POST /contacts/export/by-rule
```
Starts an export of the contacts that match a rule to a file. The rule needs at least one complete condition; to export every contact, use the operation for all contacts. Required Access Level: **Export**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `fileFormat` | string | No | The file's format. Values: `Csv`, `Xml`, `Json` (default: Csv) |
| `compressionFormat` | string | No | The file's compression. Values: `None`, `Zip` (default: None) |
| `fileName` | string | No | The file's name; the format's extension is added when missing. contacts.csv, for example, when left out. |

**Request Body:** ContactSelectionByRule (JSON) — `Rule` (required)

**Response:** `202 Accepted` — `data`: ContactExport

### Import Contacts
```
POST /contacts/import
```
Imports contacts from a CSV file, or from a ZIP archive holding one, sent as the raw request body with its name in Content-Disposition, such as attachment; filename="contacts.csv". The file needs an Email column; its other columns that match contact fields are saved too. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | No | The exact name of an existing list to add the contacts to. Leave out to add them to no list. |
| `encodingName` | string | No | The file's text encoding, such as utf-8 or iso-8859-1; utf-8 when left out. |

**Request Body:** the file's raw bytes as the whole body (not JSON or multipart), with the file's own `Content-Type` and a `Content-Disposition: attachment; filename="name.ext"` header

**Response:** `202 Accepted` — `data`: ContactImport

### Import Contacts from URL
```
POST /contacts/import/from-url
```
Imports contacts from a CSV file, or from a ZIP archive holding one, that the service downloads from a public http or https URL, in the background. The file needs an Email column; its other columns that match contact fields are saved too. Required Access Level: **ModifyContacts**

**Request Body:** ContactImportFromUrl (JSON) — `FileUrl` (required), `ListName`, `EncodingName`

**Response:** `202 Accepted` — `data`: ContactImport

---

## Domains

### List Domains
```
GET /domains
```
Returns every domain configured for the account, each with the state of its DNS records. Required Access Level: **ViewSettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | How many domains to return. (default: 50, max 1000) |
| `offset` | integer | No | How many domains to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of DomainDetails, plus `page`

### Add Domain
```
POST /domains
```
Adds a sending domain to the account. The domain cannot send until its DNS records are published and verified, which the response's blockers and next steps describe. Required Access Level: **ModifySettings**

**Request Body:** DomainToAdd (JSON) — `{ "Name": "yourdomain.com", "SetAsDefault": false }` (`Name` required; `SetAsDefault` applies once the SPF record verifies). The DNS records to publish are in the response's `next_steps[].dns_record`.

**Response:** `201 Created` — `data`: DomainDetails

### Load Domain
```
GET /domains/{domain}
```
Returns a domain configured for the account, including which DNS records still need fixing. Required Access Level: **ViewSettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `domain` | string | Yes (path) | Domain name, e.g. example.com |

**Response:** `200 OK` — `data`: DomainDetails

### Update Domain
```
PUT /domains/{domain}
```
Updates the domain's bounce handling and tracking certificate. Required Access Level: **ModifySettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `domain` | string | Yes (path) | Domain name, e.g. example.com |

**Request Body:** DomainToUpdate (JSON) — `UsesVerp`, `CustomBouncesDomain`, `IsCustomBouncesDomainDefault`, `CertificateStatus` (`NotSet`, `InProgress`, `Valid`, `NotValid`, `Failed`)

**Response:** `200 OK` — `data`: DomainDetails

### Delete Domain
```
DELETE /domains/{domain}
```
Removes the domain from the account, along with any tracking certificate it holds. Required Access Level: **ModifySettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `domain` | string | Yes (path) | Domain name, e.g. example.com |

**Response:** `200 OK` — `data`: DomainDetails

### Generate DKIM Keys
```
POST /domains/{domain}/dkim
```
Generates a DKIM key pair for the domain and returns the record to publish. A domain added without one needs this before it can be DKIM signed. Required Access Level: **ModifySettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `domain` | string | Yes (path) | Domain name, e.g. example.com |
| `selector` | string | No | DKIM selector the record is published under. (default: api) |

**Response:** `201 Created` — `data`: DomainDkimRecord

### Check Domain Restriction
```
GET /domains/{domain}/restricted
```
Says whether a domain may be used as a sending domain at all, before trying to add it. Free providers such as gmail.com are restricted. Required Access Level: **ViewSettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `domain` | string | Yes (path) | Domain name, e.g. example.com |

**Response:** `200 OK` — `data`: DomainRestriction

### Verify Domain
```
PUT /domains/{domain}/verification
```
Re-checks the domain's DNS records and returns what is still missing. Call it after publishing the records; verification is not automatic. Required Access Level: **ModifySettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `domain` | string | Yes (path) | Domain name, e.g. example.com |
| `trackingType` | string | No | Tracking set-up to verify against. Values: `None`, `Http`, `ExternalHttps`, `ManagedCertificateHttps`, `LetsEncryptHttps` (default: Http) |

**Response:** `200 OK` — `data`: DomainDetails

### Set Default Sender
```
PATCH /domains/{email}/default
```
Makes this address the account's default sender. Its domain must already be verified on the account. Required Access Level: **ModifySettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | Address to send from by default, e.g. mail@example.com |

**Response:** `200 OK` — `data`: DomainDetails

---

## Emails

### Send Bulk Email
```
POST /emails
```
Sends the email separately to each recipient, each copy merged with that recipient's fields. The response says the send was accepted; follow its poll to learn whether it was delivered. Required Access Level: **SendHttp**

**Request Body:** BulkEmail (JSON) — `Recipients`, `Content`, `Options`

| Field | Type | Required | Description |
|---|---|---|---|
| `Recipients` | array | Yes | Flat array of `{ "Email": "...", "Fields": [{ "Name": "firstname", "Value": "Ann" }] }` — one personalized copy per recipient (up to 1000 per call) |
| `Content` | object | Yes | EmailContent. Values: `From` (required unless the template has a sender), `Subject`, `Body` (array of `{ ContentType, Content, Charset }`, at most one part of each type), `TemplateName`, `Merge` (array of `{ Name, Value }` shared by every recipient), `AttachFiles` (names of files already uploaded with `POST /files`), `Headers` (array of `{ Name, Value }`), `ReplyTo`, `EnvelopeFrom`, `Postback`, `Utm` (`{ Source, Medium, Campaign, Content }`) |
| `Options` | object | No | `DelayMinutes` (hold the email this many minutes, max 50400 = 35 days), `PoolName`, `ChannelName`, `Encoding`, `TrackOpens`, `TrackClicks` |

`Body[].ContentType` values: `Html`, `PlainText`, `Amp`. Merge placeholders use single braces: `{firstname}`; a recipient's `Fields` win over `Content.Merge`. There is no base64 `Attachments` field: send files with `POST /emails/with-attachments`, or upload them first and name them in `AttachFiles`.

Takes an optional `Idempotency-Key` header.

**Response:** `202 Accepted` — `data`: EmailSendResult (`TransactionId`; `MessageId` too when the send has exactly one recipient)

### View Email
```
GET /emails/{messageId}/view
```
Returns one sent email: its content, the files it carried and what happened to it. The content of older emails is no longer kept. Required Access Level: **ViewReports**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `messageId` | string | Yes (path) | The email's message id, as a single-recipient send or the status operation returns it. |

**Response:** `200 OK` — `data`: EmailMessage

### Get Send Status
```
GET /emails/{transactionId}/status
```
Says what has happened to a send: how far it has got, how many emails were delivered, and which recipients were not delivered and why. While the send is still going, the response's poll says when to ask again. Required Access Level: **ViewReports**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `transactionId` | string | Yes (path) | The TransactionId the send returned. |
| `includeRecipients` | boolean | No | Whether to list the addresses behind each count. |
| `includeMessageIds` | boolean | No | Whether to list the message id of every email in the send. |

**Response:** `200 OK` — `data`: EmailTransactionStatus

### Send Email To A CSV File
```
POST /emails/merge-file
```
Sends the email separately to each recipient listed in a CSV file sent with the request, each copy merged with the fields of the recipient's row. The CSV is the 'files' part whose file name the message gives as MergeFileName; any other files are attached. Required Access Level: **SendHttp**

**Request Body:** `multipart/form-data` — a `message` part with the JSON MergeFileEmail (`MergeFileName` (required), `Content` (required, EmailContent as for bulk), `Options`), then one `files` part per file with its raw bytes. The file named in `MergeFileName` is the CSV of recipients: a header row, the email address in the first column, one column per merge field (`{column}` in the content). Any other files are attached.

Takes an optional `Idempotency-Key` header.

**Response:** `202 Accepted` — `data`: EmailSendResult (`TransactionId`; `MessageId` too when the send has exactly one recipient)

### Send Transactional Email
```
POST /emails/transactional
```
Sends one email to a few recipients who all see one another. The response says the send was accepted; follow its poll to learn whether it was delivered. Required Access Level: **SendHttp**

**Request Body:** TransactionalEmail (JSON) — `Recipients` (required, `{ "To": [...], "CC": [...], "BCC": [...] }`, `To` required, up to 50 recipients in all), `Content` (required, EmailContent — same as bulk), `Options` (same as bulk)

Takes an optional `Idempotency-Key` header.

**Response:** `202 Accepted` — `data`: EmailSendResult (`TransactionId`; `MessageId` too when the send has exactly one recipient)

### Send Transactional Email With Attachments
```
POST /emails/transactional/with-attachments
```
Sends one email to a few recipients who all see one another, with files attached. The response says the send was accepted; follow its poll to learn whether it was delivered. Required Access Level: **SendHttp**

**Request Body:** `multipart/form-data` — a `message` part with the TransactionalEmail JSON (as for `POST /emails/transactional`), then one `attachments` part per file with the file's raw bytes (not base64) and its file name

Takes an optional `Idempotency-Key` header.

**Response:** `202 Accepted` — `data`: EmailSendResult (`TransactionId`; `MessageId` too when the send has exactly one recipient)

### Send Bulk Email With Attachments
```
POST /emails/with-attachments
```
Sends the email separately to each recipient, each copy merged with that recipient's fields, with files attached. The response says the send was accepted; follow its poll to learn whether it was delivered. Required Access Level: **SendHttp**

**Request Body:** `multipart/form-data` — a `message` part with the BulkEmail JSON (as for `POST /emails`), then one `attachments` part per file with the file's raw bytes (not base64) and its file name

Takes an optional `Idempotency-Key` header.

**Response:** `202 Accepted` — `data`: EmailSendResult (`TransactionId`; `MessageId` too when the send has exactly one recipient)

---

## Events

### List Events
```
GET /events
```
Returns a page of delivery and engagement events for the account. Follow the page.next operation when page.has_more is true. Required Access Level: **ViewReports**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `eventTypes` | array | No | Event types to include. Omit to include every public event type. Values: `Submission`, `FailedAttempt`, `Error`, `Sent`, `Open`, `Click`, `Unsubscribe`, `Complaint`, `Bounce`, `TransactionalUnsubscribe`, `Suppress` |
| `from` | datetime | No | Inclusive RFC 3339 UTC timestamp ending in Z at which to start the range. |
| `to` | datetime | No | Inclusive RFC 3339 UTC timestamp ending in Z at which to end the range. |
| `orderBy` | string | No | Ordering for event timestamps. Values: `DateDescending`, `DateAscending` (default: DateDescending) |
| `limit` | integer | No | How many events to return. (default: 50, max 1000) |
| `offset` | integer | No | How many matching events to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of EventDetails, plus `page`

### List Transaction Events
```
GET /events/{transactionId}
```
Returns a page of delivery and engagement events for one transaction. Follow the page.next operation when page.has_more is true. Required Access Level: **ViewReports**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `transactionId` | string | Yes (path) | Transaction identifier returned when the email was sent. |
| `from` | datetime | No | Inclusive RFC 3339 UTC timestamp ending in Z at which to start the range. |
| `to` | datetime | No | Inclusive RFC 3339 UTC timestamp ending in Z at which to end the range. |
| `orderBy` | string | No | Ordering for event timestamps. Values: `DateDescending`, `DateAscending` (default: DateDescending) |
| `limit` | integer | No | How many events to return. (default: 50, max 1000) |
| `offset` | integer | No | How many matching events to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of EventDetails, plus `page`

### List Channel Events
```
GET /events/channels/{name}
```
Returns a page of delivery and engagement events for one channel. Follow the page.next operation when page.has_more is true. Required Access Level: **ViewReports**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | Name of the channel whose events are returned. |
| `eventTypes` | array | No | Event types to include. Omit to include every public event type. Values: `Submission`, `FailedAttempt`, `Error`, `Sent`, `Open`, `Click`, `Unsubscribe`, `Complaint`, `Bounce`, `TransactionalUnsubscribe`, `Suppress` |
| `from` | datetime | No | Inclusive RFC 3339 UTC timestamp ending in Z at which to start the range. |
| `to` | datetime | No | Inclusive RFC 3339 UTC timestamp ending in Z at which to end the range. |
| `orderBy` | string | No | Ordering for event timestamps. Values: `DateDescending`, `DateAscending` (default: DateDescending) |
| `limit` | integer | No | How many events to return. (default: 50, max 1000) |
| `offset` | integer | No | How many matching events to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of EventDetails, plus `page`

### Export Channel Events
```
POST /events/channels/{name}/export
```
Starts an asynchronous export of delivery and engagement events for one channel. Poll the returned status operation until the export is Ready. Required Access Level: **Export**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | Name of the channel whose events are exported. |
| `eventTypes` | array | No | Event types to include. Omit to include every public event type. Values: `Submission`, `FailedAttempt`, `Error`, `Sent`, `Open`, `Click`, `Unsubscribe`, `Complaint`, `Bounce`, `TransactionalUnsubscribe`, `Suppress` |
| `from` | datetime | No | Inclusive RFC 3339 UTC timestamp ending in Z at which to start the range. |
| `to` | datetime | No | Inclusive RFC 3339 UTC timestamp ending in Z at which to end the range. |
| `fileFormat` | string | No | Format of the generated export file. Values: `Csv`, `Xml`, `Json` (default: Csv) |
| `compressionFormat` | string | No | Compression applied to the generated export file. Values: `None`, `Zip` (default: None) |
| `fileName` | string | No | Optional name for the generated export file. |

**Response:** `202 Accepted` — `data`: EventExport

### Get Channel Event Export Status
```
GET /events/channels/export/{id}/status
```
Returns the current status of a channel event export. Required Access Level: **Export**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string (UUID) | Yes (path) | Export identifier returned when the export was started. |

**Response:** `200 OK` — `data`: EventExportStatus

### Export Events
```
POST /events/export
```
Starts an asynchronous export of account delivery and engagement events. Poll the returned status operation until the export is Ready. Required Access Level: **Export**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `eventTypes` | array | No | Event types to include. Omit to include every public event type. Values: `Submission`, `FailedAttempt`, `Error`, `Sent`, `Open`, `Click`, `Unsubscribe`, `Complaint`, `Bounce`, `TransactionalUnsubscribe`, `Suppress` |
| `from` | datetime | No | Inclusive RFC 3339 UTC timestamp ending in Z at which to start the range. |
| `to` | datetime | No | Inclusive RFC 3339 UTC timestamp ending in Z at which to end the range. |
| `fileFormat` | string | No | Format of the generated export file. Values: `Csv`, `Xml`, `Json` (default: Csv) |
| `compressionFormat` | string | No | Compression applied to the generated export file. Values: `None`, `Zip` (default: None) |
| `fileName` | string | No | Optional name for the generated export file. |

**Response:** `202 Accepted` — `data`: EventExport

### Get Event Export Status
```
GET /events/export/{id}/status
```
Returns the current status of an account event export. Required Access Level: **Export**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string (UUID) | Yes (path) | Export identifier returned when the export was started. |

**Response:** `200 OK` — `data`: EventExportStatus

### Load Message Event History
```
GET /events/messages/{msgid}
```
Returns the complete retained event history for one message ID. When the retained partition exists but no event has arrived yet, the response is Pending and its poll tells the caller how to wait. Required Access Level: **ViewReports**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `msgid` | string | Yes (path) | Message identifier returned when the email was sent. |

**Response:** `200 OK` — `data`: MessageEventHistory

---

## Files

### List Files
```
GET /files
```
Returns a page of files owned by the account, ordered by creation ID ascending. Required Access Level: **ViewFiles**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | Maximum number of files to return. (default: 50, max 1000) |
| `offset` | integer | No | Number of files to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of StoredFile, plus `page`

### Upload File
```
POST /files
```
Uploads one file sent as the raw request body, with its name in Content-Disposition. Required Access Level: **ModifyFiles**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `expiresAfterDays` | integer | No | Days to retain the file. A value of zero or less means no expiry. (default: 35) |

**Request Body:** the file's raw bytes as the whole body (not JSON or multipart), with the file's own `Content-Type` and a `Content-Disposition: attachment; filename="name.ext"` header

Uploaded files can be attached to emails by name via `Content.AttachFiles`.

**Response:** `201 Created` — `data`: StoredFile

### Download File
```
GET /files/{name}
```
Downloads the file bytes. Errors are returned as problem responses instead of file content. Required Access Level: **ViewFiles**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | Name of the file to download. |

**Response:** `200 OK` — file content (`application/*`)

### Delete File
```
DELETE /files/{name}
```
Permanently deletes all of the account's files with the given name, including any historical duplicates. Required Access Level: **ModifyFiles**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | Name of the files to delete. Every file with this name on the account is removed. |

**Response:** `200 OK`

### Load File Details
```
GET /files/{name}/info
```
Returns metadata for a file owned by the account. Required Access Level: **ViewFiles**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | Name of the file. |

**Response:** `200 OK` — `data`: StoredFile

---

## Inbound Routes

### List Inbound Routes
```
GET /inbound-routes
```
Returns the account's inbound routes in the order they run. For each email, every route whose filter matches runs, first to last, until a matching Stop route ends the run; so a Stop route placed first keeps the routes after it from ever seeing what it matches. Required Access Level: **ViewSettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | How many routes to return. (default: 50, max 1000) |
| `offset` | integer | No | How many routes to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of InboundRouteDetails, plus `page`

### Add Inbound Route
```
POST /inbound-routes
```
Adds an inbound route, which runs after the account's existing routes. An EmailAddress route's domain must be one of the account's domains, and starts receiving mail once its MX record leads to Elastic Email; the response says when it does not yet, with the record to publish, and how to send a test email through the route. Required Access Level: **ModifySettings**

**Request Body:** InboundRouteToAdd (JSON)

| Field | Type | Required | Description |
|---|---|---|---|
| `Name` | string | Yes | Route name, unique on the account |
| `FilterType` | string | Yes | `EmailAddress` or `Subject` |
| `Filter` | string | Yes | Value to match: an address at one of the account's domains (or `*@yourdomain.com`), or a subject |
| `Action` | string | Yes | `ForwardToEmail`, `NotifyViaHttp` (post the parsed email as a form), `NotifyViaHttpRaw` (post the raw MIME message) or `Stop` |
| `Destination` | string | No | Forward target address (for `ForwardToEmail`) or public URL to post to (for `NotifyViaHttp`, `NotifyViaHttpRaw`) |

An account has at most 25 routes.

**Response:** `201 Created` — `data`: InboundRouteDetails

### Load Inbound Route
```
GET /inbound-routes/{routeId}
```
Returns an inbound route, and whether anything stops it from receiving mail: its domain's MX record not leading to Elastic Email, no domain receiving mail for a subject route, or an earlier Stop route matching everything it does. The MX record is looked up on every call, so load the route again to see whether a published record took effect. Required Access Level: **ViewSettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `routeId` | string | Yes (path) | Identifier of the route (a UUID), as returned when it was added. |

**Response:** `200 OK` — `data`: InboundRouteDetails

### Update Inbound Route
```
PATCH /inbound-routes/{routeId}
```
Changes an inbound route. Only the fields in the body change: a field left out, or sent as null, keeps its current value. Required Access Level: **ModifySettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `routeId` | string | Yes (path) | Identifier of the route (a UUID), as returned when it was added. |

**Request Body:** InboundRouteChanges (JSON) — `Name`, `FilterType`, `Filter`, `Action`, `Destination`

**Response:** `200 OK` — `data`: InboundRouteDetails

### Delete Inbound Route
```
DELETE /inbound-routes/{routeId}
```
Deletes an inbound route. When it was the last EmailAddress route for its domain, Elastic Email stops receiving that domain's mail for the account; the domain's MX record is not changed. Required Access Level: **ModifySettings**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `routeId` | string | Yes (path) | Identifier of the route (a UUID), as returned when it was added. |

**Response:** `200 OK`

### Change Inbound Route Order
```
PUT /inbound-routes/order
```
Sets the order the account's inbound routes run in, and returns them in that order. Send the ids of all the routes, each once, first to run first. Required Access Level: **ModifySettings**

**Request Body:** InboundRouteOrder (JSON) — `{ "RouteIds": ["<route id>", ...] }`: every route id once, first to run first

**Response:** `200 OK` — `data`: array of InboundRouteDetails, plus `page`

---

## Lists

### List Lists
```
GET /lists
```
Returns the account's lists, oldest first. An account without marketing features lists none. Required Access Level: **ViewContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | How many lists to return. (default: 50, max 1000) |
| `offset` | integer | No | How many lists to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of ListDetails, plus `page`

### Add List
```
POST /lists
```
Creates a list, empty or with existing contacts given by address. The response says, for each address given, whether its contact was added or the account has no contact with it. Required Access Level: **ModifyContacts**

**Request Body:** ListToAdd (JSON) — `Name` required, optionally `AllowUnsubscribe` and `Emails` (existing contacts, at most 1,000)

**Response:** `201 Created` — `data`: ListContactChanges

### Get List
```
GET /lists/{listName}
```
Returns one list. Required Access Level: **ViewContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | Yes (path) | Exact list name. |

**Response:** `200 OK` — `data`: ListDetails

### Update List
```
PATCH /lists/{listName}
```
Renames a list or changes whether its recipients can leave only this list. Only the fields in the body change: a field left out, or sent as null, keeps its current value. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | Yes (path) | Exact current list name. |

**Request Body:** ListChanges (JSON) — `Name` (new name), `AllowUnsubscribe`

**Response:** `200 OK` — `data`: ListDetails

### Delete List
```
DELETE /lists/{listName}
```
Permanently deletes a list. Its contacts are not deleted. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | Yes (path) | Exact list name. |

**Response:** `200 OK`

### List Contacts in List
```
GET /lists/{listName}/contacts
```
Returns the list's contacts, newest first. Pages reach 100,000 contacts deep (offset + limit); export the contacts to read further. Required Access Level: **ViewContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | Yes (path) | Exact list name. |
| `limit` | integer | No | How many contacts to return. (default: 50, max 1000) |
| `offset` | integer | No | How many contacts to skip. offset + limit can be at most 100,000. (default: 0) |

**Response:** `200 OK` — `data`: array of ContactDetails, plus `page`

### Add Contacts to List
```
POST /lists/{listName}/contacts
```
Adds existing contacts to the list by address, up to 1,000, and returns once they are on it. The response says, for each address, whether its contact was added, was already on the list, or does not exist. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | Yes (path) | Exact list name. |

**Request Body:** ListContactEmails (JSON) — `Emails` (required)

**Response:** `200 OK` — `data`: ListContactChanges

### Add All Contacts to List
```
POST /lists/{listName}/contacts/all
```
Adds every contact on the account to the list, in the background. Contacts that join start the list's on-add campaigns and automations. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | Yes (path) | Exact list name. |

**Response:** `202 Accepted` — `data`: ListDetails

### Add Contacts to List by Rule
```
POST /lists/{listName}/contacts/by-rule
```
Adds the contacts that match a rule to the list, in the background. The rule needs at least one complete condition; to add every contact, use the operation for all contacts. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | Yes (path) | Exact list name. |

**Request Body:** ListContactRule (JSON) — `Rule` (required)

**Response:** `202 Accepted` — `data`: ListDetails

### Remove Contacts from List
```
POST /lists/{listName}/contacts/remove
```
Removes contacts from the list by address, up to 1,000, and returns once they are off it. The contacts are not deleted. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | Yes (path) | Exact list name. |

**Request Body:** ListContactEmails (JSON) — `Emails` (required)

**Response:** `200 OK` — `data`: ListContactChanges

### Remove All Contacts from List
```
POST /lists/{listName}/contacts/remove/all
```
Removes every contact from the list, in the background, and keeps the list. The contacts are not deleted. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | Yes (path) | Exact list name. |

**Response:** `202 Accepted` — `data`: ListDetails

### Remove Contacts from List by Rule
```
POST /lists/{listName}/contacts/remove/by-rule
```
Removes the list's contacts that match a rule, in the background. The contacts are not deleted. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `listName` | string | Yes (path) | Exact list name. |

**Request Body:** ListContactRule (JSON) — `Rule` (required)

**Response:** `202 Accepted` — `data`: ListDetails

---

## Security

### List API Keys
```
GET /security/apikeys
```
Returns every API key of the account. Tokens are never included. Required Access Level: **ViewAccessTokens**

**Response:** `200 OK` — `data`: array of ApiKeyDetails, plus `page`

### Add API Key
```
POST /security/apikeys
```
Creates an API key and returns its token. The token is returned in this response only and can never be read again, by any operation: store it before doing anything else. Required Access Level: **ModifyAccessTokens**

**Request Body:** ApiKeyToAdd (JSON) — `Name` (required), `AccessLevels` (array such as `["SendHttp", "ViewReports"]`) or `Preset` (`Full`, `Agent`, `Plugin`, `ViewOnly`), `ExpiresAt`, `AllowedIpRanges`. The token is in the response only, never again.

**Response:** `201 Created` — `data`: NewApiKey

### Load API Key
```
GET /security/apikeys/{name}
```
Returns an API key, including whether it has expired. Its token is never included. Required Access Level: **ViewAccessTokens**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | Name of the API key. |

**Response:** `200 OK` — `data`: ApiKeyDetails

### Update API Key
```
PATCH /security/apikeys/{name}
```
Changes an API key. Only the fields in the body change: a field left out, or sent as null, keeps its current value. Required Access Level: **ModifyAccessTokens**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | Name of the API key. |

**Request Body:** ApiKeyChanges (JSON) — `Name`, `AccessLevels`, `Preset`, `ExpiresAt`, `RemoveExpiry`, `AllowedIpRanges`

**Response:** `200 OK` — `data`: ApiKeyDetails

### Delete API Key
```
DELETE /security/apikeys/{name}
```
Deletes an API key. Calls made with it are refused from then on, including calls already on their way. Required Access Level: **ModifyAccessTokens**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | Name of the API key. |

**Response:** `200 OK`

### List SMTP Credentials
```
GET /security/smtp
```
Returns every SMTP credential of the account. Passwords are never included. Required Access Level: **ViewAccessTokens**

**Response:** `200 OK` — `data`: array of SmtpCredentialDetails, plus `page`

### Add SMTP Credential
```
POST /security/smtp
```
Creates an SMTP credential and returns its password. The password is returned in this response only and can never be read again, by any operation: store it before doing anything else. Required Access Level: **ModifyAccessTokens**

**Request Body:** SmtpCredentialToAdd (JSON) — `Name` (required, must be a valid email address; used as the SMTP username), `ExpiresAt`, `AllowedIpRanges`. The password is in the response only, never again.

**Response:** `201 Created` — `data`: NewSmtpCredential

### Load SMTP Credential
```
GET /security/smtp/{name}
```
Returns an SMTP credential, including whether it has expired. Its password is never included. Required Access Level: **ViewAccessTokens**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | The SMTP username of the credential. |

**Response:** `200 OK` — `data`: SmtpCredentialDetails

### Update SMTP Credential
```
PATCH /security/smtp/{name}
```
Changes an SMTP credential. Only the fields in the body change: a field left out, or sent as null, keeps its current value. Required Access Level: **ModifyAccessTokens**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | The SMTP username of the credential. |

**Request Body:** SmtpCredentialChanges (JSON) — `Name`, `ExpiresAt`, `RemoveExpiry`, `AllowedIpRanges`

**Response:** `200 OK` — `data`: SmtpCredentialDetails

### Delete SMTP Credential
```
DELETE /security/smtp/{name}
```
Deletes an SMTP credential. SMTP logins with it are refused from then on. Required Access Level: **ModifyAccessTokens**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | The SMTP username of the credential. |

**Response:** `200 OK`

---

## Segments

### List Segments
```
GET /segments
```
Returns the account's segments, oldest first. The built-in segment 'All Contacts' is not listed; read it by name. Required Access Level: **ViewContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | How many segments to return. (default: 50, max 1000) |
| `offset` | integer | No | How many segments to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of SegmentDetails, plus `page`

### Add Segment
```
POST /segments
```
Creates a segment from a rule with at least one complete condition. A rule with none, such as All, would select every contact and is refused: campaigns reach every contact through the built-in segment 'All Contacts'. Required Access Level: **ModifyContacts**

**Request Body:** SegmentToAdd (JSON) — `{ "Name": "Engaged", "Rule": "Status = Engaged" }` (both required)

Segment rule help: https://docs.elasticemail.com/knowledge-base/contacts/segment-rules

**Response:** `201 Created` — `data`: SegmentDetails

### Get Segment
```
GET /segments/{segmentName}
```
Returns one segment. The name 'All Contacts' returns the built-in segment of every contact, which every account has. Required Access Level: **ViewContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `segmentName` | string | Yes (path) | Exact segment name. |

**Response:** `200 OK` — `data`: SegmentDetails

### Update Segment
```
PATCH /segments/{segmentName}
```
Renames a segment or changes its rule. Only the fields in the body change: a field left out, or sent as null, keeps its current value. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `segmentName` | string | Yes (path) | Exact current segment name. |

**Request Body:** SegmentChanges (JSON) — `Name`, `Rule`

**Response:** `200 OK` — `data`: SegmentDetails

### Delete Segment
```
DELETE /segments/{segmentName}
```
Permanently deletes a segment. Its contacts are not changed. Required Access Level: **ModifyContacts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `segmentName` | string | Yes (path) | Exact segment name. |

**Response:** `200 OK`

---

## Statistics

### Load Account Statistics
```
GET /statistics
```
Returns aggregate account statistics for whole UTC calendar days from from through to, inclusive. When to is omitted, the range ends on the current UTC day. Required Access Level: **ViewReports**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `from` | datetime | Yes | UTC date and time. Its UTC calendar day is included as the first day in the range. |
| `to` | datetime | No | Optional UTC date and time. Its UTC calendar day is included as the last day in the range; it must be later than from. |

**Response:** `200 OK` — `data`: StatisticsSummary

### List Campaign Statistics
```
GET /statistics/campaigns
```
Returns statistics for the account's campaigns. Follow the page.next operation when page.has_more is true. Required Access Level: **ViewChannels**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | How many campaign statistics to return. (default: 50, max 1000) |
| `offset` | integer | No | How many campaign statistics to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of ChannelStatisticsSummary, plus `page`

### Load Campaign Statistics
```
GET /statistics/campaigns/{name}
```
Returns delivery and engagement totals for one campaign. Required Access Level: **ViewChannels**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | Name of the campaign to retrieve. |

**Response:** `200 OK` — `data`: ChannelStatisticsSummary

### List Channel Statistics
```
GET /statistics/channels
```
Returns statistics for the account's active non-campaign channels. Follow the page.next operation when page.has_more is true. Required Access Level: **ViewChannels**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | How many channel statistics to return. (default: 50, max 1000) |
| `offset` | integer | No | How many channel statistics to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of ChannelStatisticsSummary, plus `page`

### Load Channel Statistics
```
GET /statistics/channels/{name}
```
Returns delivery and engagement totals for one named channel. Required Access Level: **ViewChannels**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes (path) | Name of the channel to retrieve. |

**Response:** `200 OK` — `data`: ChannelStatisticsSummary

---

## SubAccounts

### List Subaccounts
```
GET /subaccounts
```
Returns a page of the caller's subaccounts without API keys. Required Access Level: **ViewSubAccounts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | The maximum number of subaccounts to return. (default: 50, max 1000) |
| `offset` | integer | No | The number of subaccounts to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of SubaccountDetails, plus `page`

### Add Subaccount
```
POST /subaccounts
```
Creates a subaccount and returns its newly created default API key. The key normally expires after 48 hours; the parent account's settings can change that expiry. Required Access Level: **ModifySubAccounts**

**Request Body:** SubaccountToAdd (JSON) — `Email` (required), `Password` (required), `SendActivation`, `EmailSettings`

**Response:** `201 Created` — `data`: SubaccountCreated

### Load Subaccount
```
GET /subaccounts/{email}
```
Returns a subaccount belonging to the caller. API keys are not included. Required Access Level: **ViewSubAccounts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | The subaccount's email address. |

**Response:** `200 OK` — `data`: SubaccountDetails

### Request Subaccount Deletion
```
DELETE /subaccounts/{email}
```
Sends a deletion confirmation email for a subaccount belonging to the caller. The subaccount is not deleted by this request; deletion requires confirmation through the email. Required Access Level: **ModifySubAccounts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | The subaccount's email address. |

**Response:** `200 OK`

### Change Subaccount Credits
```
PATCH /subaccounts/{email}/credits
```
Adds or subtracts email credits. When idempotency is enabled, an Idempotency-Key replays the response to a completed matching request. Required Access Level: **ModifySubAccounts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | The subaccount's email address. |

**Request Body:** CreditChange (JSON) — `Credits` (required), `Notes`

Takes an optional `Idempotency-Key` header.

**Response:** `200 OK`

### Update Subaccount Email Settings
```
PATCH /subaccounts/{email}/settings/email
```
Changes selected email settings. Omitted or null fields keep their current values. Required Access Level: **ModifySubAccounts**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | The subaccount's email address. |

**Request Body:** EmailSettingsChanges (JSON) — `RequiresEmailCredits`, `MonthlyRefillCredits`, `DailySendLimit`, `EmailSizeLimit`, `MaxContacts`, `EnablePrivateIPPurchase`, `PoolName`, `ValidSenderDomainOnly`

**Response:** `200 OK` — `data`: SubaccountDetails

---

## Suppressions

### List Suppressions
```
GET /suppressions
```
Returns suppressed recipients on the account, regardless of their suppression reason. Required Access Level: **ViewContacts** and **ViewSuppressions**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | How many suppressions to return. (default: 50, max 1000) |
| `offset` | integer | No | How many suppressions to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of Suppression, plus `page`

### Add Suppressions
```
POST /suppressions
```
Suppresses up to 1,000 recipients for one specified reason. Required Access Level: **ModifyContacts** and **ModifySuppressions**

**Request Body:** SuppressionsToAdd (JSON) — `{ "Emails": ["a@example.com"], "Type": "Bounced" }` (`Type`: `Bounced`, `Unsubscribed` or `Complained`; up to 1,000 emails)

**Response:** `201 Created` — `data`: SuppressionsAdded

### Get Suppression
```
GET /suppressions/{email}
```
Returns why one recipient is suppressed and whether a person may decide to remove it. Required Access Level: **ViewContacts** and **ViewSuppressions**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | Suppressed email address. |

**Response:** `200 OK` — `data`: Suppression

### Delete Suppression
```
DELETE /suppressions/{email}
```
Removes one suppressed recipient after the caller confirms a person has approved removal for its particular reason. Required Access Level: **ModifyContacts** and **ModifySuppressions**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | Suppressed email address to remove. |
| `humanApproved` | boolean | No | Set to true only after a person has approved removal after inspecting the suppression. This confirmation is not independently verifiable by the API. |

**Response:** `200 OK` — `data`: Suppression

### List Bounced Suppressions
```
GET /suppressions/bounces
```
Returns recipients whose delivery permanently bounced. Required Access Level: **ViewContacts** and **ViewSuppressions**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `search` | string | No | Optional text in the recipient address. |
| `limit` | integer | No | How many suppressions to return. (default: 50, max 1000) |
| `offset` | integer | No | How many suppressions to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of Suppression, plus `page`

### Add Bounced Suppressions
```
POST /suppressions/bounces
```
Suppresses up to 1,000 recipients whose delivery permanently bounced. Required Access Level: **ModifyContacts** and **ModifySuppressions**

**Request Body:** EmailsToSuppress (JSON) — `{ "Emails": ["a@example.com"] }` (up to 1,000)

**Response:** `201 Created` — `data`: SuppressionsAdded

### Import Bounced Suppressions
```
POST /suppressions/bounces/import
```
Imports a file of recipients whose delivery permanently bounced. Required Access Level: **ModifyContacts** and **ModifySuppressions**

**Request Body:** the file's raw bytes as the whole body (not JSON or multipart), with the file's own `Content-Type` and a `Content-Disposition: attachment; filename="name.ext"` header

**Response:** `202 Accepted` — `data`: SuppressionImport

### List Complaint Suppressions
```
GET /suppressions/complaints
```
Returns recipients who reported email as spam or abuse. Required Access Level: **ViewContacts** and **ViewSuppressions**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `search` | string | No | Optional text in the recipient address. |
| `limit` | integer | No | How many suppressions to return. (default: 50, max 1000) |
| `offset` | integer | No | How many suppressions to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of Suppression, plus `page`

### Add Complaint Suppressions
```
POST /suppressions/complaints
```
Suppresses up to 1,000 recipients who reported email as spam or abuse. Required Access Level: **ModifyContacts** and **ModifySuppressions**

**Request Body:** EmailsToSuppress (JSON) — `{ "Emails": ["a@example.com"] }` (up to 1,000)

**Response:** `201 Created` — `data`: SuppressionsAdded

### Import Complaint Suppressions
```
POST /suppressions/complaints/import
```
Imports a file of recipients who reported email as spam or abuse. Required Access Level: **ModifyContacts** and **ModifySuppressions**

**Request Body:** the file's raw bytes as the whole body (not JSON or multipart), with the file's own `Content-Type` and a `Content-Disposition: attachment; filename="name.ext"` header

**Response:** `202 Accepted` — `data`: SuppressionImport

### List Unsubscribed Suppressions
```
GET /suppressions/unsubscribes
```
Returns recipients who opted out of email. Required Access Level: **ViewContacts** and **ViewSuppressions**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `search` | string | No | Optional text in the recipient address. |
| `limit` | integer | No | How many suppressions to return. (default: 50, max 1000) |
| `offset` | integer | No | How many suppressions to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of Suppression, plus `page`

### Add Unsubscribed Suppressions
```
POST /suppressions/unsubscribes
```
Suppresses up to 1,000 recipients who opted out of email. Required Access Level: **ModifyContacts** and **ModifySuppressions**

**Request Body:** EmailsToSuppress (JSON) — `{ "Emails": ["a@example.com"] }` (up to 1,000)

**Response:** `201 Created` — `data`: SuppressionsAdded

### Import Unsubscribed Suppressions
```
POST /suppressions/unsubscribes/import
```
Imports a file of recipients who opted out of email. Required Access Level: **ModifyContacts** and **ModifySuppressions**

**Request Body:** the file's raw bytes as the whole body (not JSON or multipart), with the file's own `Content-Type` and a `Content-Disposition: attachment; filename="name.ext"` header

**Response:** `202 Accepted` — `data`: SuppressionImport

---

## Templates

### List Templates
```
GET /templates
```
Returns templates in the requested scopes and optional editor types. Without scopes, returns both Personal and Global templates. Required Access Level: **ViewTemplates**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `scopeType` | array | No | Scopes to include. Omit to include both Personal and Global. Values: `Personal`, `Global` |
| `templateTypes` | array | No | Editor types to include. Omit to include RawHTML, DragDropEditor and TemplateEditor. Values: `RawHTML`, `DragDropEditor`, `TemplateEditor` |
| `limit` | integer | No | How many templates to return. (default: 50, max 1000) |
| `offset` | integer | No | How many templates to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of TemplateDetails, plus `page`

### Add Template
```
POST /templates
```
Creates a new email template and returns its complete definition. Required Access Level: **ModifyTemplates**

**Request Body:** TemplateToSave (JSON) — `Name` (required), `Subject`, `Body` (array of `{ ContentType, Content, Charset }`, `ContentType` one of `HTML`, `PlainText`, `AMP`, `CSS`), `TemplateScope` (required, `Personal` or `Global`)

**Response:** `201 Created` — `data`: TemplateDetails

### Get Template
```
GET /templates/{templateName}
```
Returns the complete definition of one template on this account. Required Access Level: **ViewTemplates**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `templateName` | string | Yes (path) | Exact template name. |

**Response:** `200 OK` — `data`: TemplateDetails

### Update Template
```
PUT /templates/{templateName}
```
Replaces an existing template. This is a full, destructive replacement: fields left out of the request are cleared. Required Access Level: **ModifyTemplates**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `templateName` | string | Yes (path) | Exact current template name. |

**Request Body:** TemplateToSave (JSON), as for Add Template. Fields left out are cleared, so send every value that must remain; a different `Name` renames the template.

**Response:** `200 OK` — `data`: TemplateDetails

### Delete Template
```
DELETE /templates/{templateName}
```
Permanently deletes one template that is not used by a campaign that is sending or scheduled, or by an automation that has not been deleted. Required Access Level: **ModifyTemplates**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `templateName` | string | Yes (path) | Exact template name. |

**Response:** `200 OK`

### List Templates by Category
```
GET /templates/categories/list
```
Lists account templates, gallery templates and campaign drafts by category. Results are ordered by creation date descending, then account and template identifiers for ties. Required Access Level: **ViewTemplates**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | array | Yes | One or more categories to include. Values: `Personal`, `Global`, `PreviouslySent` |
| `templateTypes` | array | No | Editor types to include. Omit for all supported email template types. Values: `RawHTML`, `DragDropEditor`, `TemplateEditor` |
| `limit` | integer | No | How many templates to return. (default: 50, max 1000) |
| `offset` | integer | No | How many templates to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of TemplateCategoryItem, plus `page`

---

## Verifications

### List Email Verifications
```
GET /verifications
```
Returns a page of the account's recorded single-email verification results. Required Access Level: **ViewVerifyEmails**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | Maximum number of results to return. (default: 50, max 1000) |
| `offset` | integer | No | Number of results to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of EmailVerification, plus `page`

### Get Email Verification
```
GET /verifications/{email}
```
Returns the recorded result for one email address. Required Access Level: **ViewVerifyEmails**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | Email address whose result to return. |

**Response:** `200 OK` — `data`: EmailVerification

### Verify Email
```
POST /verifications/{email}
```
Verifies one email address immediately and records its result for later retrieval. Required Access Level: **VerifyEmails**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | Email address to verify. |

**Response:** `200 OK` — `data`: EmailVerification

### Delete Email Verification
```
DELETE /verifications/{email}
```
Permanently deletes the recorded result for one email address. Required Access Level: **VerifyEmails**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | Yes (path) | Email address whose result to delete. |

**Response:** `200 OK` — `data`: EmailVerification

### List Verification Files
```
GET /verifications/files
```
Returns a page of uploaded verification files. Follow the page.next operation when page.has_more is true. Required Access Level: **ViewVerifyEmails**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | Maximum number of files to return. (default: 50, max 1000) |
| `offset` | integer | No | Number of files to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of VerificationFile, plus `page`

### Upload Verification File
```
POST /verifications/files
```
Uploads a CSV file with an email or e-mail column, then follow the start step (`POST /verifications/files/{id}/start`). Required Access Level: **VerifyEmails**

**Request Body:** the file's raw bytes as the whole body (not JSON or multipart), with the file's own `Content-Type` and a `Content-Disposition: attachment; filename="name.ext"` header

**Response:** `201 Created` — `data`: VerificationFile

### Get Verification File
```
GET /verifications/files/{id}
```
Returns a verification file's state. While it is processing, follow poll; when complete, follow the results or download step. Required Access Level: **ViewVerifyEmails**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes (path) | Verification file identifier. |

**Response:** `200 OK` — `data`: VerificationFile

### Delete Verification File
```
DELETE /verifications/files/{id}
```
Permanently deletes an uploaded verification file and its results. Required Access Level: **VerifyEmails**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes (path) | Verification file identifier. |

**Response:** `200 OK` — `data`: VerificationFile

### Get Verification File Download
```
GET /verifications/files/{id}/download
```
Returns the direct ZIP download URL for a completed verification file. This preserves the v5 JSON envelope while the result itself stays binary. Required Access Level: **ViewVerifyEmails**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes (path) | Completed verification file identifier. |

**Response:** `200 OK` — `data`: VerificationFileDownload

### List Verification File Results
```
GET /verifications/files/{id}/results
```
Returns a page of verified addresses from a completed verification file. When the file is still processing, follow poll on the empty page. Required Access Level: **ViewVerifyEmails**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes (path) | Verification file identifier. |
| `limit` | integer | No | Maximum number of result rows to return. (default: 50, max 1000) |
| `offset` | integer | No | Number of result rows to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of EmailVerification, plus `page`

### Start Verification File
```
POST /verifications/files/{id}/start
```
Starts asynchronous verification of an uploaded file. This consumes verification credits; follow poll until the file completes. Required Access Level: **VerifyEmails**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes (path) | Verification file identifier. |

**Response:** `202 Accepted` — `data`: VerificationFileStart

---

## Webhooks

### List Webhooks
```
GET /webhooks
```
Returns the account's webhooks. Signing secrets are never included. Required Access Level: **ViewWebNotifications**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `limit` | integer | No | How many webhooks to return. (default: 50, max 1000) |
| `offset` | integer | No | How many webhooks to skip. (default: 0) |

**Response:** `200 OK` — `data`: array of WebhookDetails, plus `page`

### Add Webhook
```
POST /webhooks
```
Adds a webhook. Elastic Email first sends the URL a test notification with sample data, the way the webhook will send, and adds the webhook only if the endpoint answers with a 2xx status; for a signed webhook 401 and 403 are accepted too, because the endpoint cannot know the secret yet. Required Access Level: **ModifyWebNotifications**

**Request Body:** WebhookToAdd (JSON) — `Name` (required), `Url` (required, public URL that must answer the test notification with a 2xx), `Events` (`{ Sent, Opened, Clicked, Unsubscribed, AbuseReport, Error }` booleans), `NotifyOncePerEmail`, `SigningEnabled`, `DeliveryMethod` (`Get` or `PostJson`). Signing and the delivery method can't be changed later; a signed webhook's `SigningSecret` is in this response only.

```json
{
  "Name": "my-webhook",
  "Url": "https://your-app.example.com/webhook",
  "Events": { "Sent": true, "Opened": true, "Clicked": true },
  "SigningEnabled": true,
  "DeliveryMethod": "PostJson"
}
```

**Response:** `201 Created` — `data`: WebhookDetails

### Load Webhook
```
GET /webhooks/{webhookId}
```
Returns a webhook, including whether anything stops it from being notified. Its signing secret is never included. Required Access Level: **ViewWebNotifications**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `webhookId` | string | Yes (path) | Identifier of the webhook (a UUID), as returned when it was added. |

**Response:** `200 OK` — `data`: WebhookDetails

### Update Webhook
```
PATCH /webhooks/{webhookId}
```
Changes a webhook. Only the fields in the body change: a field left out, or sent as null, keeps its current value, while false is a value and turns the setting off, so send only what should change. Required Access Level: **ModifyWebNotifications**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `webhookId` | string | Yes (path) | Identifier of the webhook (a UUID), as returned when it was added. |

**Request Body:** WebhookChanges (JSON) — `Name`, `Url`, `IsEnabled`, `Events`, `NotifyOncePerEmail`

**Response:** `200 OK` — `data`: WebhookDetails

### Delete Webhook
```
DELETE /webhooks/{webhookId}
```
Deletes a webhook. Notifications already queued for it may still be delivered. Required Access Level: **ModifyWebNotifications**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `webhookId` | string | Yes (path) | Identifier of the webhook (a UUID), as returned when it was added. |

**Response:** `200 OK`

### Rotate Webhook Signing Secret
```
POST /webhooks/{webhookId}/secret/rotate
```
Replaces the signing secret of a webhook added with signing, and returns the new secret in this response only. The previous secret is not kept, so update the endpoint promptly: a notification it rejects meanwhile is retried and signed with the new secret. Required Access Level: **ModifyWebNotifications**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `webhookId` | string | Yes (path) | Identifier of the webhook (a UUID), as returned when it was added. |

**Response:** `200 OK` — `data`: WebhookDetails
