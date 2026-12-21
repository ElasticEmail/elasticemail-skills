## Elastic Email Agent Skills 2.0.0

The `elastic-email-api` skill now teaches the Elastic Email REST API v5 and the 5.0.0 SDKs. Code the skill generates calls `https://api.elasticemail.com/v5` with the `X-Auth-Token` header. Code generated with 1.x targets API v4 and the 4.x SDKs and keeps working there, but it doesn't compile against the 5.x SDKs.

```bash
npx skills add ElasticEmail/elasticemail-skills --skill elastic-email-api --global
```

### What's changed

- **REST API v5**: all 16 endpoint groups, now including Webhooks, regenerated from the v5 OpenAPI specification with parameters, request bodies, responses and access levels (`references/rest-api-endpoints.md`).
  - Success responses are an envelope with the result in `data`; errors are `application/problem+json` with a stable `code`.
  - Sends return `TransactionId` and `MessageId`. Body `ContentType` is `Html`, `PlainText` or `Amp`.
  - Merge fields, headers and bulk recipient fields are `{Name, Value}` arrays; `DelayMinutes` replaces `TimeOffset`.
  - Attachments are multipart uploads to `/emails/transactional/with-attachments` and `/emails/with-attachments`, or uploaded files named in `AttachFiles`; base64 attachments are gone.
  - `POST /contacts` takes `{Contacts, ListNames}`; updates use `PATCH`; inbound routes moved to `/inbound-routes`.
  - Rate limits return `429` `rate_limited` with `poll.after_seconds`; the gateway times out after 50 seconds (`504`). `Idempotency-Key` makes send retries safe.
- **SDKs 5.0.0**: every snippet uses the 5.0.0 models (`TransactionalEmail`, `EmailContent`, `EmailBodyPart`, `BulkEmail`, ...). Java moved from JitPack to Maven Central (`com.elasticemail:elasticemail`), the Go module path ends in `/v5`, and the Python SDK needs Python 3.11+.
- **MCP server**: the tool reference covers the hosted server's 54 tools by their names (`send_transactional_email`, `fetch_contacts`, ...), the OAuth sign-in and the Claude Code setup command.
- **Authentication**: the v5 access levels (including `ViewChannels`, suppressions, webhooks, verifications), API key presets, and SMTP credentials as their own username and password.
- **Limits**: maximum email size corrected to 10 MB, as the pricing plans page states.

### Compatibility

- Claude Code, Claude.ai, Claude Desktop and other clients that support `SKILL.md` Agent Skills
- Elastic Email REST API v5 and SDKs 5.0.0 or later

**Full changelog:** https://github.com/ElasticEmail/elasticemail-skills/compare/v1.0.0...v2.0.0
