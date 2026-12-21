# Elastic Email API Authentication Guide

## API Key Authentication

All Elastic Email API v5 calls require an API key for authentication. The API key must be included in the HTTP request header.

### Header Format

```
X-Auth-Token: YOUR_API_KEY
```

API v4 and the SDKs before 5.0.0 used the `X-ElasticEmail-ApiKey` header instead. A missing, unknown or expired key fails with `401` and the code `unauthenticated`.

### Generating an API Key

1. Log in to your Elastic Email account at https://app.elasticemail.com
2. Navigate to **Settings** > **Manage API Keys**
3. Click **Create** (or use direct link: https://app.elasticemail.com/marketing/settings/new/create-api for Marketing plans or https://app.elasticemail.com/api/settings/new/create-api for API plans)
4. Configure the access level permissions for the key
5. Optionally set IP restrictions for security
6. Save and securely store the generated key

### API Key Limits

- Up to **15 API keys**
- Each sub-account can have its own API keys. To act on a sub-account with the parent account's key, send the sub-account's email in the `X-ElasticEmail-ImpersonateAs` header
- Each key can have different access level permissions
- Keys can have expiration date and restricted to specific IP addresses or IP ranges

---

## Access Levels

API keys can be configured with granular access levels. Each API endpoint requires a specific access level; a key without it fails with `403` and the code `forbidden`, which names the missing level. View levels don't include Modify levels and Modify levels don't include reading. Example access levels:

| Access Level | Description |
|---|---|
| `ViewContacts` | Read contact, list and segment data |
| `ModifyContacts` | Create, update, delete contacts, lists and segments |
| `ViewCampaigns` | Read campaign data |
| `ModifyCampaigns` | Create, update, delete campaigns |
| `ModifyAutomations` | Trigger an automation for a contact |
| `SendHttp` | Send emails via API (transactional and bulk) |
| `ViewSettings` | Read domains and inbound routes |
| `ModifySettings` | Change domains and inbound routes |
| `ViewTemplates` | Read email templates |
| `ModifyTemplates` | Create, update, delete templates |
| `ViewReports` | Read account statistics, events, send status and sent emails |
| `ViewChannels` | Read campaign and channel statistics |
| `Export` | Export contacts and events to files |
| `ViewSuppressions` | Read suppressions (together with `ViewContacts`) |
| `ModifySuppressions` | Add and remove suppressions (together with `ModifyContacts`) |
| `ViewWebNotifications` | Read webhooks |
| `ModifyWebNotifications` | Create, update, delete webhooks |
| `ViewAccessTokens` | Read API keys and SMTP credentials |
| `ModifyAccessTokens` | Manage API keys and SMTP credentials |
| `ViewSubAccounts` | Read sub-account information |
| `ModifySubAccounts` | Create and delete sub-accounts |
| `ViewFiles` | Read uploaded files |
| `ModifyFiles` | Upload and delete files |
| `VerifyEmails` | Submit emails for verification |
| `ViewVerifyEmails` | Read verification results |

Instead of listing levels, `POST /security/apikeys` also takes a `Preset`: `Full`, `Agent` (what an AI agent needs to send and manage content), `Plugin` or `ViewOnly`.

### Security Best Practices

1. **Principle of least privilege** — Only grant the access levels each key actually needs
2. **IP restrictions** — Restrict API keys to known IP addresses when possible
3. **Separate keys** — Use different keys for different applications or environments
4. **Rotate keys** — Periodically rotate API keys, especially after team changes
5. **Never expose keys** — Do not commit API keys to version control or expose in client-side code
6. **Use environment variables** — Store API keys in environment variables, not in source code

---

## SMTP Authentication

In addition to the REST API, Elastic Email supports SMTP for sending emails.

### SMTP Settings

| Setting | Value |
|---|---|
| **Host** | `smtp.elasticemail.com` |
| **Port** | `2525` (recommended), `25`, `587`, or `465` (SSL) |
| **Username** | The username of your SMTP credential (by default, the email address you log in with) |
| **Password** | The password generated with the SMTP credential, shown once (not the API key) |
| **Encryption** | TLS/SSL recommended |

### Creating SMTP Credentials

SMTP credentials can be managed via the API:

```
POST   /security/smtp         — Create new SMTP credential
GET    /security/smtp         — List all SMTP credentials
PATCH  /security/smtp/{name}  — Update credential
DELETE /security/smtp/{name}  — Delete credential
```

---

## SDK Authentication Examples

### Python
```python
import os
import ElasticEmail

configuration = ElasticEmail.Configuration()
configuration.api_key["apikey"] = os.environ["ELASTICEMAIL_API_KEY"]

with ElasticEmail.ApiClient(configuration) as api_client:
    # Use api_client for all API operations
    pass
```

### C#
```csharp
using System;
using ElasticEmail.Client;

var config = new Configuration();
config.ApiKey.Add("X-Auth-Token", Environment.GetEnvironmentVariable("ELASTICEMAIL_API_KEY"));
```

### Java
```java
import com.elasticemail.client.ApiClient;
import com.elasticemail.client.Configuration;
import com.elasticemail.client.auth.ApiKeyAuth;

ApiClient apiClient = Configuration.getDefaultApiClient();
ApiKeyAuth apiKey = (ApiKeyAuth) apiClient.getAuthentication("apikey");
apiKey.setApiKey(System.getenv("ELASTICEMAIL_API_KEY"));
```

### PHP
```php
$config = ElasticEmail\Configuration::getDefaultConfiguration()
    ->setApiKey('X-Auth-Token', getenv('ELASTICEMAIL_API_KEY'));
```

### Perl
```perl
my $emails = ElasticEmail::EmailsApi->new(
    api_key => { 'X-Auth-Token' => $ENV{ELASTICEMAIL_API_KEY} },
);
```

### Bash (elasticemail-bash)
```bash
./ElasticEmail --host "https://api.elasticemail.com" contactsGet limit=10 \
  "X-Auth-Token:$ELASTICEMAIL_API_KEY"
```

### JavaScript
```javascript
const ElasticEmail = require('@elasticemail/elasticemail-client');
const client = ElasticEmail.ApiClient.instance;
client.authentications['apikey'].apiKey = process.env.ELASTICEMAIL_API_KEY;
```

### TypeScript (Axios)
```typescript
import { Configuration, EmailsApi } from '@elasticemail/elasticemail-client-ts-axios';
const emailsApi = new EmailsApi(new Configuration({ apiKey: process.env.ELASTICEMAIL_API_KEY }));
```

### TypeScript (Angular)
```typescript
import { Configuration } from '@elasticemail/elasticemail-client-ts-angular';
// In the server-side (SSR) providers; never ship the key in a browser bundle
{ provide: Configuration, useFactory: () => new Configuration({ credentials: { apikey: () => process.env['ELASTICEMAIL_API_KEY'] } }) }
```

### Go
```go
client := ElasticEmail.NewAPIClient(ElasticEmail.NewConfiguration())
ctx := context.WithValue(context.Background(), ElasticEmail.ContextAPIKeys,
    map[string]ElasticEmail.APIKey{
        "apikey": {Key: os.Getenv("ELASTICEMAIL_API_KEY")},
    })
// pass ctx to every call, e.g. client.EmailsAPI.EmailsTransactionalPost(ctx)
```

### Ruby
```ruby
ElasticEmail.configure do |config|
  config.api_key['X-Auth-Token'] = ENV.fetch('ELASTICEMAIL_API_KEY')
end
```

### cURL
```bash
curl -H "X-Auth-Token: YOUR_API_KEY" \
     https://api.elasticemail.com/v5/contacts
```

---

## MCP Authentication

The Elastic Email MCP server authenticates via the `X-Auth-Token` header, which carries your API key. The key is passed in the MCP client configuration and the server uses it for all API calls. In clients that support it, you can instead sign in with your Elastic Email account (OAuth) and skip the key.

### Hosted MCP Server (recommended)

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

### Self-hosted .NET MCP Server

When running the .NET MCP server locally (https://github.com/ElasticEmail/elasticemail-mcp-server):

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

The agent can do anything the key allows, including sending email and deleting contacts. Create a dedicated key for the MCP server with only the access levels it needs (the `Agent` preset is meant for AI agents) and review sends before an agent emails real recipients.

---

## Rate Limits and Constraints

| Constraint | Value |
|---|---|
| **Concurrent connections** | 20 maximum |
| **Request timeout** | 50 seconds (gateway `504` after that) |
| **Max email size** | 10 MB (message + attachments) on every plan; support can raise it |
| **Max recipients per transactional send** | 50 (`To`, `CC` and `BCC` together) |
| **Max contacts per POST** | 1,000 (use import for more) |
| **Max recipients per campaign** | Depends on pricing plan (no hard limit) |

### Rate Limit Handling

Responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers. Past the limit, calls fail with `429` and the code `rate_limited`. Retryable problems (`rate_limited`, `api_unavailable`, `idempotency_key_in_progress`, `idempotency_key_unconfirmed`) carry `poll.after_seconds`: wait that long and retry. A gateway `5xx` without a problem body can be retried with exponential backoff and jitter. Other 4xx codes describe the request and won't succeed on retry. Retry a send only with the same `Idempotency-Key`, so it can't be delivered twice:

```python
import json
import random
import time
import ElasticEmail

RETRYABLE = {"rate_limited", "api_unavailable", "idempotency_key_in_progress", "idempotency_key_unconfirmed"}

def api_call_with_retry(func, max_retries=5):
    for attempt in range(max_retries):
        try:
            return func()
        except ElasticEmail.ApiException as e:
            try:
                problem = json.loads(e.body)  # the application/problem+json body
            except (TypeError, ValueError):
                problem = {}  # e.g. a gateway error page
            code = problem.get("code")
            if code in RETRYABLE:
                time.sleep((problem.get("poll") or {}).get("after_seconds", 2 ** attempt))
            elif code is None and e.status >= 500:
                time.sleep(2 ** attempt + random.random())  # 1, 2, 4, 8, 16 seconds plus jitter
            else:
                raise
    raise Exception("Max retries exceeded")
```
