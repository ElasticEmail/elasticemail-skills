---
name: elastic-email-api
description: >
  Use this skill when integrating with Elastic Email for sending emails,
  managing contacts, lists, campaigns, templates, domains, suppressions,
  segments, webhooks, or verifications via the Elastic Email REST API v5. Covers direct
  HTTP requests to all API endpoints, official SDK libraries for Python, C#,
  Java, PHP, JavaScript, TypeScript (Angular/Axios), Go, Ruby, Rust, Perl,
  and Bash, as well as the Elastic Email MCP server for AI-powered email
  workflows. Use when user says "send email with Elastic Email", "Elastic Email", "Elastic
  Email API", "email API integration", "manage contacts Elastic Email",
  "email campaign API", "transactional email", "bulk email API", "Elastic
  Email SDK", "Elastic Email MCP", or mentions any Elastic Email endpoint.
license: MIT
metadata:
  author: ElasticEmail
  version: 2.0.0
  api-version: v5
---

# Elastic Email API Development Skill

## Overview

The Elastic Email REST API v5 enables programmatic email sending, contact management, campaign orchestration, template management, domain configuration, and delivery analytics. Key capabilities include:

- **Transactional emails** — Send one-to-one emails triggered by user actions
- **Bulk emails** — Send mass emails to lists of recipients with merge fields
- **Campaign management** — Create, update, pause, and delete email campaigns
- **Contact management** — Add, update, delete, import, and export contacts
- **List management** — Create and manage contact lists and segments
- **Template management** — Create, load, and delete email templates
- **Domain management** — Add, verify, and configure sending domains
- **Suppression management** — Manage bounces, complaints, and unsubscribes
- **Email verification** — Verify email addresses before sending
- **Statistics & events** — Track delivery, opens, clicks, and bounces
- **File management** — Upload and manage attachments
- **Webhooks** — Get notified of delivery events, with signed requests
- **Inbound routing** — Configure inbound email processing
- **Security** — Manage API keys and SMTP credentials

## API Base URL

```
https://api.elasticemail.com/v5
```

## Authentication

All API calls require an API key sent in the request header:

```
X-Auth-Token: YOUR_API_KEY
```

Generate your API key at: https://app.elasticemail.com/marketing/settings/new/manage-api

> **Important:** The API has a limit of 20 concurrent connections, and requests that get no response for 50 seconds fail with a gateway error (504). Maximum email size (message + attachments) is 10MB.

## Responses and Errors

Every successful response is an envelope, and the result is in its `data` field:

```json
{
  "state": "Complete",
  "data": { "TransactionId": "8f2d3c1a-6b0e-4d7a-9a51-2c4e8b7f3d10", "MessageId": "Xq7Zr2mRTcWn5kBv0aJp1g2" },
  "blockers": [],
  "next_steps": [],
  "agent_notes": [],
  "locale": "en",
  "meta": { "request_id": "0HNQAT5CIDAOV:00000001" }
}
```

`202 Accepted` responses also carry `poll` (the operation to call to follow the work, and after how many seconds), and list endpoints carry `page` (`limit`, `offset`, `has_more`). Errors are `application/problem+json` (RFC 9457) with a stable `code`: branch on `code`, not on the status or the text.

## OpenAPI Specification

The full OpenAPI 3.0.3 specification is available for download and can be used with Postman, Insomnia, or any OpenAPI-compatible tool:

```
https://api.elasticemail.com/public/v5/swagger
```

## Official SDK Libraries

Elastic Email provides official client libraries for rapid integration. All libraries are available on GitHub at https://github.com/ElasticEmail

| Language | Package / Repository | Install Command |
|---|---|---|
| **Python** | `ElasticEmail` | `pip install ElasticEmail` |
| **C#** | `ElasticEmail` (NuGet) | `dotnet add package ElasticEmail` |
| **Java** | `com.elasticemail:elasticemail` (Maven Central) | Add the Maven/Gradle dependency `com.elasticemail:elasticemail:5.0.0` |
| **PHP** | `elasticemail/elasticemail-php` | `composer require elasticemail/elasticemail-php:^5.0` |
| **JavaScript** | `@elasticemail/elasticemail-client` | `npm install @elasticemail/elasticemail-client` |
| **TypeScript Angular** | `@elasticemail/elasticemail-client-ts-angular` | `npm install @elasticemail/elasticemail-client-ts-angular` |
| **TypeScript Axios** | `@elasticemail/elasticemail-client-ts-axios` | `npm install @elasticemail/elasticemail-client-ts-axios` |
| **Go** | `github.com/elasticemail/elasticemail-go/v5` (package `ElasticEmail`) | `go get github.com/elasticemail/elasticemail-go/v5@latest` |
| **Ruby** | `ElasticEmail` (RubyGems) | `gem install ElasticEmail` |
| **Rust** | `ElasticEmail` (crates.io) | `cargo add ElasticEmail` |
| **Perl** | `elasticemail-perl` (modules `ElasticEmail::*`, not on CPAN) | `git clone https://github.com/ElasticEmail/elasticemail-perl.git && cpanm --installdeps .` |
| **Bash** | `elasticemail-bash` (single `ElasticEmail` CLI script) | `curl -fsSLO https://raw.githubusercontent.com/ElasticEmail/elasticemail-bash/master/ElasticEmail && chmod u+x ElasticEmail` |

> **Note:** The SDKs from 5.0.0 on call API v5; 4.x versions call API v4 and use different model names. Always check the respective GitHub repository for the latest version and installation instructions.

## Quick Start — Direct HTTP Requests

### Send a Transactional Email (cURL)

```bash
curl -X POST "https://api.elasticemail.com/v5/emails/transactional" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Recipients": {
      "To": ["recipient@example.com"]
    },
    "Content": {
      "From": "sender@yourdomain.com",
      "Subject": "Hello from Elastic Email",
      "Body": [
        {
          "ContentType": "Html",
          "Content": "<h1>Hello!</h1><p>This is a test email.</p>",
          "Charset": "utf-8"
        }
      ]
    }
  }'
```

The response is `202 Accepted` with `data.TransactionId` (and `data.MessageId` for a single recipient). To make a retry safe, add an `Idempotency-Key: <uuid>` header and reuse it only for retries of the same send.

### Send Bulk Emails (cURL)

```bash
curl -X POST "https://api.elasticemail.com/v5/emails" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Recipients": [
      { "Email": "user1@example.com", "Fields": [{ "Name": "firstname", "Value": "Alice" }] },
      { "Email": "user2@example.com", "Fields": [{ "Name": "firstname", "Value": "Bob" }] }
    ],
    "Content": {
      "From": "sender@yourdomain.com",
      "Subject": "Bulk Message",
      "Body": [
        {
          "ContentType": "Html",
          "Content": "<p>Hello {firstname}, this is a bulk email.</p>",
          "Charset": "utf-8"
        }
      ]
    }
  }'
```

## Quick Start — Python SDK

```python
import os
import ElasticEmail
from ElasticEmail.models import (
    EmailBodyPart,
    EmailBodyType,
    EmailContent,
    TransactionalEmail,
    TransactionalEmailRecipients,
)

configuration = ElasticEmail.Configuration()
configuration.api_key["apikey"] = os.environ["ELASTICEMAIL_API_KEY"]

with ElasticEmail.ApiClient(configuration) as api_client:
    api_instance = ElasticEmail.EmailsApi(api_client)

    email_data = TransactionalEmail(
        recipients=TransactionalEmailRecipients(
            to=["recipient@example.com"],
        ),
        content=EmailContent(
            var_from="sender@yourdomain.com",
            subject="Hello from Elastic Email",
            body=[
                EmailBodyPart(
                    content_type=EmailBodyType.HTML,
                    content="<h1>Hello!</h1><p>This is a test email.</p>",
                    charset="utf-8",
                ),
            ],
        ),
    )

    try:
        response = api_instance.emails_transactional_post(email_data)
        print(response.data.transaction_id)
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")
```

## Quick Start — C# SDK

```csharp
using System;
using System.Collections.Generic;
using ElasticEmail.Api;
using ElasticEmail.Client;
using ElasticEmail.Model;

var config = new Configuration();
config.ApiKey.Add("X-Auth-Token", Environment.GetEnvironmentVariable("ELASTICEMAIL_API_KEY"));

var emailsApi = new EmailsApi(config);

var emailData = new TransactionalEmail(
    recipients: new TransactionalEmailRecipients(
        to: new List<string> { "recipient@example.com" }
    ),
    content: new EmailContent
    {
        From = "sender@yourdomain.com",
        Subject = "Hello from Elastic Email",
        Body = new List<EmailBodyPart>
        {
            new EmailBodyPart(
                contentType: EmailBodyType.Html,
                content: "<h1>Hello!</h1><p>This is a test email.</p>",
                charset: "utf-8"
            )
        }
    }
);

EmailSendResult response = emailsApi.EmailsTransactionalPost(emailData).Data;
Console.WriteLine($"TransactionId: {response.TransactionId}, MessageId: {response.MessageId}");
```

## Quick Start — JavaScript SDK

```javascript
const ElasticEmail = require('@elasticemail/elasticemail-client');

const client = ElasticEmail.ApiClient.instance;
client.authentications['apikey'].apiKey = process.env.ELASTICEMAIL_API_KEY;

const emailsApi = new ElasticEmail.EmailsApi();

const emailData = {
  Recipients: {
    To: ['recipient@example.com']
  },
  Content: {
    From: 'sender@yourdomain.com',
    Subject: 'Hello from Elastic Email',
    Body: [
      {
        ContentType: 'Html',
        Content: '<h1>Hello!</h1><p>This is a test email.</p>',
        Charset: 'utf-8'
      }
    ]
  }
};

// The second argument is the optional opts object; pass {} when you have none.
emailsApi.emailsTransactionalPost(emailData, {}, (error, data) => {
  if (error) {
    console.error(error);
  } else {
    console.log(data.data.TransactionId);
  }
});
```

## API Endpoints Reference

For the complete list of all API endpoints with parameters, request/response schemas, and required access levels, consult `references/rest-api-endpoints.md`.

### Endpoint Categories

| Category | Key Endpoints | Description |
|---|---|---|
| **Emails** | `POST /emails`, `POST /emails/transactional`, `POST /emails/merge-file`, `POST /emails/transactional/with-attachments` | Send bulk, transactional, and merge-file emails |
| **Campaigns** | `GET/POST /campaigns`, `GET/PUT/DELETE /campaigns/{campaignName}` | CRUD operations on campaigns |
| **Contacts** | `GET/POST /contacts`, `GET/PATCH/DELETE /contacts/{email}` | Manage individual contacts |
| **Lists** | `GET/POST /lists`, `GET/PATCH/DELETE /lists/{listName}` | Contact list management |
| **Templates** | `GET/POST /templates`, `GET/PUT/DELETE /templates/{templateName}` | Email template CRUD |
| **Domains** | `GET/POST /domains`, `GET/PUT/DELETE /domains/{domain}` | Domain configuration |
| **Events** | `GET /events`, `GET /events/{transactionId}` | Delivery event tracking |
| **Statistics** | `GET /statistics`, `GET /statistics/campaigns` | Email analytics |
| **Segments** | `GET/POST /segments`, `GET/PATCH/DELETE /segments/{segmentName}` | Dynamic contact segments |
| **Suppressions** | `GET/POST /suppressions`, `GET/DELETE /suppressions/{email}` | Bounces, complaints, unsubscribes |
| **Verifications** | `POST /verifications/{email}`, `GET /verifications/{email}` | Email address verification |
| **Files** | `GET/POST /files`, `GET/DELETE /files/{name}` | File/attachment management |
| **Inbound Routes** | `GET/POST /inbound-routes`, `GET/PATCH/DELETE /inbound-routes/{routeId}` | Inbound email routing |
| **Webhooks** | `GET/POST /webhooks`, `GET/PATCH/DELETE /webhooks/{webhookId}` | Delivery event notifications |
| **Security** | `GET/POST /security/apikeys`, `GET/POST /security/smtp` | API key and SMTP management |
| **SubAccounts** | `GET/POST /subaccounts`, `GET/DELETE /subaccounts/{email}` | Sub-account management |

## SDK Libraries — Detailed Usage

For comprehensive SDK setup, authentication, and code examples in all supported languages, consult `references/sdk-libraries.md`.

### SDK Client Configuration Pattern

All SDK libraries follow the same pattern:

1. **Import** the library
2. **Configure** the API key
3. **Create** an API client instance
4. **Instantiate** the specific API class (EmailsApi, ContactsApi, etc.)
5. **Call** the desired method with required parameters
6. **Handle** the response (the result is in its `data` field) and errors

## Elastic Email MCP Server

The Elastic Email MCP (Model Context Protocol) server turns AI tools into email agents. It is available as a hosted service at `https://mcp.elasticemail.com` — no local installation required. Alternatively, a self-hosted .NET server is available at https://github.com/ElasticEmail/elasticemail-mcp-server. For every tool's parameters, behavior and gotchas, consult `references/mcp-tools.md`.

**Documentation:** https://docs.elasticemail.com/docs/mcp-server

### MCP Setup (Hosted)

Add to your MCP client configuration (VS Code shown; Cursor uses `mcpServers`). Clients that support OAuth can sign in with your Elastic Email account instead of sending a key:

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

Claude Code: `claude mcp add --transport http elasticemail https://mcp.elasticemail.com --header "X-Auth-Token: $ELASTICEMAIL_API_KEY"`

### MCP Setup (Self-hosted .NET)

Requires .NET SDK 10+. After building and running the server locally (port 5001):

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

### MCP Tool Categories

The hosted server's 54 tools:

| Category | Tools | Description |
|---|---|---|
| **Emails** | `send_transactional_email`, `send_bulk_emails`, `get_sent_emails`, `get_sent_emails_by_transaction_id`, `get_email_events`, `get_email_event_history`, `view_email` | Send emails, look up sends and events |
| **Campaigns** | `create_campaign`, `list_campaigns`, `get_campaign`, `update_campaign`, `pause_campaign`, `delete_campaign` | Campaign lifecycle |
| **Contacts** | `fetch_contacts`, `add_contact`, `delete_contacts`, `upload_contacts`, `fetch_contact_history` | Contact CRUD and history |
| **Lists** | `fetch_lists`, `fetch_list`, `fetch_list_contacts`, `create_list`, `add_contacts_to_list`, `remove_contacts_from_list`, `delete_list` | List management |
| **Segments** | `create_segment`, `get_segments`, `get_segment`, `delete_segment` | Segment operations |
| **Templates** | `fetch_templates`, `fetch_template` | Template retrieval |
| **Statistics** | `get_campaign_statistics`, `get_all_campaign_statistics` | Campaign analytics |
| **Domains** | `get_domains`, `get_domain`, `add_domain`, `verify_domain`, `set_domain_as_default`, `delete_domain` | Sending domain setup |
| **Inbound routes** | `get_inbound_routes`, `get_inbound_route`, `add_inbound_route`, `update_inbound_route`, `update_inbound_route_order`, `delete_inbound_route` | Inbound email routing (changes need a person's approval) |
| **Files** | `list_files`, `get_file_details`, `delete_file` | Uploaded files |
| **Sub-accounts** | `get_subaccounts`, `get_subaccount` | Sub-account lookup |
| **Suppressions** | `get_suppression_list`, `add_contact_to_suppression_list`, `delete_suppression` | Bounces, complaints, unsubscribes |
| **System** | `is_ready` | MCP connectivity check |

## Common Workflows

### Workflow 1: Send a Transactional Email

1. Ensure your domain is verified (`GET /domains/{domain}`)
2. Optionally load a template (`GET /templates/{templateName}`)
3. Send the email (`POST /emails/transactional`)
4. Check the status (`GET /emails/{transactionId}/status`)

### Workflow 2: Create and Send a Campaign

1. Create or select a contact list (`POST /lists` or `GET /lists`)
2. Create an email template (`POST /templates`)
3. Create the campaign with list and template references (`POST /campaigns`)
4. Monitor campaign statistics (`GET /statistics/campaigns/{name}`)

### Workflow 3: Import Contacts and Manage Lists

1. Prepare a CSV file with contact data (Email column required)
2. Create or assign to a list (`POST /lists`)
3. Upload contacts into the list (`POST /contacts/import?listName=...`, the file as the raw request body)
4. Add existing contacts to the list (`POST /lists/{listName}/contacts`)

### Workflow 4: Verify Emails Before Sending

1. Submit emails for verification (`POST /verifications/{email}`, or upload a file to `POST /verifications/files`)
2. Check verification results (`GET /verifications/{email}`)
3. Remove invalid addresses from your list
4. Send to verified addresses only

### Workflow 5: Domain Setup

1. Add your domain (`POST /domains`)
2. Configure DNS records as provided
3. Verify the domain (`PUT /domains/{domain}/verification?trackingType=Http`)
4. Set as default sender (`PATCH /domains/{email}/default`)

## Error Handling

All API responses follow standard HTTP status codes. Errors are `application/problem+json` with a stable `code` (such as `validation_failed`, `domain_not_verified`); see https://docs.elasticemail.com/docs/api-reference/v5/errors for every code.

| Code | Meaning |
|---|---|
| `200` | Success |
| `201` | Created |
| `202` | Accepted (async operation) |
| `400` | Bad request — check parameters |
| `401` | Unauthorized — invalid API key (`unauthenticated`) |
| `403` | Forbidden — insufficient access level (`forbidden`) or an account limit |
| `404` | Not found |
| `409` | Conflict |
| `413` | Too large — the request body or the email with its attachments (`payload_too_large`, `email_too_large`) |
| `422` | `Idempotency-Key` reused for a different request |
| `429` | Rate limited (`rate_limited`) — wait `poll.after_seconds` and retry |
| `500` | Server error |
| `503` | Temporarily unavailable (`api_unavailable`) — retryable |
| `504` | Gateway timeout — no response within 50 seconds |

More than 50 transactional recipients is `400` with the code `too_many_recipients`; more than 1000 contacts or suppressions in one call is refused, so split larger sets into batches or use import.

### Required Access Levels

Different API endpoints require different access levels on your API key:

- **ViewContacts** — Read contact data
- **ModifyContacts** — Create, update, delete contacts
- **ViewCampaigns** — Read campaign data
- **ModifyCampaigns** — Create, update, delete campaigns
- **SendHttp** — Send emails via API
- **ViewSettings** — Read domain/account settings
- **ModifySettings** — Change domain/account settings
- **ViewTemplates** — Read templates
- **ModifyTemplates** — Create, update, delete templates
- **ViewReports** — Read statistics and event logs
- **ViewChannels** — Read campaign and channel statistics
- **Export** — Export contact data
- **ViewSuppressions** / **ModifySuppressions** — Read or change suppressions
- **ViewWebNotifications** / **ModifyWebNotifications** — Read or change webhooks
- **ViewFiles** / **ModifyFiles** — Read or change uploaded files
- **ViewAccessTokens** / **ModifyAccessTokens** — Read or change API keys and SMTP credentials
- **ViewSubAccounts** / **ModifySubAccounts** — Read or change sub-accounts
- **ViewVerifyEmails** / **VerifyEmails** — Read or run email verifications

A missing access level gives `403` with the code `forbidden`.

## Troubleshooting

### Authentication Errors
**Error:** `401 Unauthorized`
**Cause:** Invalid or missing API key
**Solution:** Verify your API key in the `X-Auth-Token` header. Generate a new key at https://app.elasticemail.com/marketing/settings/new/manage-api or https://app.elasticemail.com/api/settings/new/manage-api

### Rate Limiting
**Error:** `429 Too Many Requests` with the code `rate_limited`
**Cause:** Too many requests, or more than 20 concurrent connections
**Solution:** Wait the `poll.after_seconds` the problem gives and retry (with the same `Idempotency-Key` for sends). Queue requests and keep concurrency below 20. Use bulk `POST /emails` instead of many transactional calls.

### Domain Not Verified
**Error:** Emails fail to send or get rejected (`403` `sender_not_verified`)
**Cause:** Sending domain is not verified
**Solution:** Verify your domain via `PUT /domains/{domain}/verification?trackingType=Http` after configuring DNS records.

### Timeout Errors
**Error:** Request timeout
**Cause:** No response within 50 seconds (gateway `504`)
**Solution:** Break large operations (e.g., bulk imports) into smaller batches.

### Email Size Exceeded
**Error:** `413` with the code `email_too_large` on email send
**Cause:** Email + attachments exceed 10MB
**Solution:** Reduce attachment sizes or use file hosting links instead.

## Best Practices

1. **Always verify your sending domain** before sending any emails
2. **Use transactional endpoint** for triggered/individual emails and bulk endpoint for mass sends
3. **Retry after `poll.after_seconds`** on `429` and retryable `503` codes, with an `Idempotency-Key` on sends
4. **Use templates** for consistent email formatting and merge field support
5. **Monitor suppressions** regularly to maintain sender reputation
6. **Use email verification** before sending to reduce bounces
7. **Set appropriate API key access levels** — use the principle of least privilege
8. **Use the MCP server** for AI-assisted email workflows when available
9. **Keep SDK libraries updated** — check GitHub repositories for latest versions
10. **Use pagination** (`offset` and `limit` parameters; `page.has_more` says whether there is more) when fetching large datasets
