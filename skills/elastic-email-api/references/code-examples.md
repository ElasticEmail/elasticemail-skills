# Elastic Email API — Code Examples

Complete, copy-paste-ready examples for the most common email operations using both direct HTTP requests (cURL) and official SDK libraries.

---

## 1. Send a Transactional Email

### cURL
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
      "ReplyTo": "reply@yourdomain.com",
      "Subject": "Order Confirmation #12345",
      "Body": [
        {
          "ContentType": "Html",
          "Content": "<h1>Thank you for your order!</h1><p>Order #12345 has been confirmed.</p>",
          "Charset": "utf-8"
        },
        {
          "ContentType": "PlainText",
          "Content": "Thank you for your order! Order #12345 has been confirmed.",
          "Charset": "utf-8"
        }
      ]
    },
    "Options": {
      "ChannelName": "OrderConfirmations"
    }
  }'
```

### Send with Attachments (cURL)
Files go as multipart parts of the same request: a `message` part with the JSON, then one `attachments` part per file (raw bytes, not base64).
```bash
curl -X POST "https://api.elasticemail.com/v5/emails/transactional/with-attachments" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -F 'message={
    "Recipients": { "To": ["recipient@example.com"] },
    "Content": {
      "From": "sender@yourdomain.com",
      "Subject": "Your invoice",
      "Body": [{ "ContentType": "Html", "Content": "<p>Your invoice is attached.</p>" }]
    }
  };type=application/json' \
  -F 'attachments=@invoice.pdf;type=application/pdf'
```

### Python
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
            reply_to="reply@yourdomain.com",
            subject="Order Confirmation #12345",
            body=[
                EmailBodyPart(
                    content_type=EmailBodyType.HTML,
                    content="<h1>Thank you!</h1><p>Order #12345 confirmed.</p>",
                    charset="utf-8",
                ),
                EmailBodyPart(
                    content_type=EmailBodyType.PLAINTEXT,
                    content="Thank you! Order #12345 confirmed.",
                    charset="utf-8",
                ),
            ],
        ),
    )

    try:
        response = api_instance.emails_transactional_post(email_data)
        print(f"TransactionId: {response.data.transaction_id}")
        print(f"MessageId: {response.data.message_id}")
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")
```

### C#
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
        ReplyTo = "reply@yourdomain.com",
        Subject = "Order Confirmation #12345",
        Body = new List<EmailBodyPart>
        {
            new EmailBodyPart(EmailBodyType.Html,
                "<h1>Thank you!</h1><p>Order #12345 confirmed.</p>", "utf-8"),
            new EmailBodyPart(EmailBodyType.PlainText,
                "Thank you! Order #12345 confirmed.", "utf-8")
        }
    }
);

try
{
    var response = emailsApi.EmailsTransactionalPost(emailData).Data;
    Console.WriteLine($"TransactionId: {response.TransactionId}");
    Console.WriteLine($"MessageId: {response.MessageId}");
}
catch (ApiException e)
{
    Console.WriteLine($"Error {e.ErrorCode}: {e.Message}");
}
```

### PHP
```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$config = ElasticEmail\Configuration::getDefaultConfiguration()
    ->setApiKey('X-Auth-Token', getenv('ELASTICEMAIL_API_KEY'));

$apiInstance = new ElasticEmail\Api\EmailsApi(new GuzzleHttp\Client(), $config);

$emailData = new \ElasticEmail\Model\TransactionalEmail([
    'recipients' => new \ElasticEmail\Model\TransactionalEmailRecipients([
        'to' => ['recipient@example.com']
    ]),
    'content' => new \ElasticEmail\Model\EmailContent([
        'from' => 'sender@yourdomain.com',
        'subject' => 'Order Confirmation #12345',
        'body' => [
            new \ElasticEmail\Model\EmailBodyPart([
                'content_type' => \ElasticEmail\Model\EmailBodyType::HTML,
                'content' => '<h1>Thank you!</h1><p>Order #12345 confirmed.</p>',
                'charset' => 'utf-8'
            ])
        ]
    ])
]);

try {
    $result = $apiInstance->emailsTransactionalPost($emailData)->getData();
    echo "TransactionId: " . $result->getTransactionId();
} catch (\ElasticEmail\ApiException $e) {
    echo "Error " . $e->getCode() . ": " . $e->getResponseBody();
}
```

---

## 2. Send Bulk Emails

### cURL
```bash
curl -X POST "https://api.elasticemail.com/v5/emails" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Recipients": [
      { "Email": "user1@example.com", "Fields": [{ "Name": "firstname", "Value": "Alice" }] },
      { "Email": "user2@example.com", "Fields": [{ "Name": "firstname", "Value": "Bob" }] },
      { "Email": "user3@example.com", "Fields": [{ "Name": "firstname", "Value": "Carol" }] }
    ],
    "Content": {
      "From": "newsletter@yourdomain.com",
      "Subject": "Weekly Newsletter - {date}",
      "Merge": [{ "Name": "date", "Value": "June 2" }],
      "Body": [
        {
          "ContentType": "Html",
          "Content": "<h1>Hello {firstname}!</h1><p>Here is your weekly update.</p>",
          "Charset": "utf-8"
        }
      ]
    },
    "Options": {
      "ChannelName": "WeeklyNewsletter"
    }
  }'
```

### Python
```python
import ElasticEmail
from ElasticEmail.models import (
    BulkEmail,
    BulkEmailRecipient,
    EmailBodyPart,
    EmailBodyType,
    EmailContent,
    EmailMergeField,
)

# `configuration` as in the transactional example above

with ElasticEmail.ApiClient(configuration) as api_client:
    api_instance = ElasticEmail.EmailsApi(api_client)

    email_data = BulkEmail(
        recipients=[
            BulkEmailRecipient(email="user1@example.com", fields=[EmailMergeField(name="firstname", value="Alice")]),
            BulkEmailRecipient(email="user2@example.com", fields=[EmailMergeField(name="firstname", value="Bob")]),
        ],
        content=EmailContent(
            var_from="newsletter@yourdomain.com",
            subject="Weekly Newsletter",
            body=[EmailBodyPart(
                content_type=EmailBodyType.HTML,
                content="<h1>Hello {firstname}!</h1><p>Your weekly update.</p>",
                charset="utf-8",
            )],
        ),
    )

    try:
        response = api_instance.emails_post(email_data)
        print(f"TransactionId: {response.data.transaction_id}")
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")
```

---

## 3. Manage Contacts

### Add Contacts (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/contacts" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Contacts": [
      {
        "Email": "john@example.com",
        "Status": "Active",
        "FirstName": "John",
        "LastName": "Smith"
      },
      {
        "Email": "jane@example.com",
        "Status": "Active",
        "FirstName": "Jane",
        "LastName": "Doe"
      }
    ],
    "ListNames": ["Newsletter"]
  }'
```

### Get Contact (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/contacts/john@example.com" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Update Contact (cURL)
```bash
curl -X PATCH "https://api.elasticemail.com/v5/contacts/john@example.com" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "FirstName": "Jonathan",
    "CustomFields": [
      { "Name": "company", "Value": "Acme Inc" }
    ]
  }'
```

### Delete Contact (cURL)
```bash
curl -X DELETE "https://api.elasticemail.com/v5/contacts/john@example.com" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Bulk Delete Contacts (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/contacts/delete" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Emails": ["user1@example.com", "user2@example.com"]
  }'
```

### Import Contacts from CSV (cURL)
The file is the raw request body (not multipart), with its name in `Content-Disposition`. The list must already exist.
```bash
curl -X POST "https://api.elasticemail.com/v5/contacts/import?listName=Imported&encodingName=utf-8" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: text/csv" \
  -H 'Content-Disposition: attachment; filename="contacts.csv"' \
  --data-binary @contacts.csv
```

CSV format:
```csv
Email,FirstName,LastName,Status
john@example.com,John,Smith,Active
jane@example.com,Jane,Doe,Active
```

### Export Contacts (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/contacts/export/all?fileFormat=Csv&compressionFormat=None&fileName=export.csv" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

The response is `202 Accepted`; poll `GET /contacts/export/{id}/status` (the response's `poll`) until the export is `Ready`.

---

## 4. Manage Lists

### Create List (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/lists" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "VIP Customers",
    "AllowUnsubscribe": true,
    "Emails": ["vip1@example.com", "vip2@example.com"]
  }'
```

### Get All Lists (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/lists" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Add Contacts to List (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/lists/VIP%20Customers/contacts" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Emails": ["newvip@example.com"]
  }'
```

### Delete List (cURL)
```bash
curl -X DELETE "https://api.elasticemail.com/v5/lists/VIP%20Customers" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

---

## 5. Manage Templates

### Create Template (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/templates" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Welcome Email",
    "Subject": "Welcome to {company}!",
    "Body": [
      {
        "ContentType": "HTML",
        "Content": "<h1>Welcome, {firstname}!</h1><p>Thanks for joining {company}.</p>",
        "Charset": "utf-8"
      }
    ],
    "TemplateScope": "Personal"
  }'
```

### Load Template (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/templates/Welcome%20Email" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Send Email with Template (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/emails/transactional" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Recipients": {
      "To": ["newuser@example.com"]
    },
    "Content": {
      "From": "welcome@yourdomain.com",
      "TemplateName": "Welcome Email",
      "Merge": [
        { "Name": "firstname", "Value": "Alice" },
        { "Name": "company", "Value": "Acme Inc" }
      ]
    }
  }'
```

---

## 6. Campaign Operations

### Create Campaign (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/campaigns" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Spring Sale 2025",
    "Recipients": {
      "ListNames": ["VIP Customers"],
      "SegmentNames": []
    },
    "Content": [{
      "From": "marketing@yourdomain.com",
      "ReplyTo": "support@yourdomain.com",
      "Subject": "Exclusive Spring Sale!",
      "TemplateName": "Spring Sale Template"
    }],
    "Status": "Active"
  }'
```

### List Campaigns (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/campaigns?limit=50&offset=0" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Pause Campaign (cURL)
```bash
curl -X PUT "https://api.elasticemail.com/v5/campaigns/Spring%20Sale%202025/pause" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Delete Campaign (cURL)
```bash
curl -X DELETE "https://api.elasticemail.com/v5/campaigns/Spring%20Sale%202025" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

---

## 7. Domain Management

### Add Domain (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/domains" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "yourdomain.com"
  }'
```

### Verify Domain (cURL)
```bash
curl -X PUT "https://api.elasticemail.com/v5/domains/yourdomain.com/verification?trackingType=Http" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Set Default Domain (cURL)
```bash
curl -X PATCH "https://api.elasticemail.com/v5/domains/sender@yourdomain.com/default" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### List Domains (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/domains" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

---

## 8. Statistics and Tracking

### Get Overall Statistics (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/statistics?from=2025-01-01T00:00:00Z" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Get Campaign Statistics (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/statistics/campaigns/Spring%20Sale%202025" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Check Email Transaction Status (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/emails/TRANSACTION_ID/status?includeRecipients=true" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Get Delivery Events (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/events?from=2025-01-01T00:00:00Z&limit=100" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

---

## 9. Suppressions

### Get All Suppressions (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/suppressions?limit=100" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Add Bounce Suppression (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/suppressions/bounces" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "Emails": ["bounced@example.com"] }'
```

### Remove from Suppression (cURL)
Set `humanApproved=true` only after a person has checked the suppression and approved removing it.
```bash
curl -X DELETE "https://api.elasticemail.com/v5/suppressions/bounced@example.com?humanApproved=true" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

---

## 10. Email Verification

### Verify Single Email (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/verifications/test@example.com" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Bulk Verify from File (cURL)
Upload the CSV as the raw request body, then start the verification with the `id` the upload returns:
```bash
curl -X POST "https://api.elasticemail.com/v5/verifications/files" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: text/csv" \
  -H 'Content-Disposition: attachment; filename="emails_to_verify.csv"' \
  --data-binary @emails_to_verify.csv

curl -X POST "https://api.elasticemail.com/v5/verifications/files/FILE_ID/start" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Get Verification Result (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/verifications/test@example.com" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

---

## 11. File Management

### Upload File (cURL)
The file is the raw request body, with its name in `Content-Disposition`. Attach it to emails by name with `Content.AttachFiles`.
```bash
curl -X POST "https://api.elasticemail.com/v5/files?expiresAfterDays=30" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/pdf" \
  -H 'Content-Disposition: attachment; filename="attachment.pdf"' \
  --data-binary @attachment.pdf
```

### List Files (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/files" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Delete File (cURL)
```bash
curl -X DELETE "https://api.elasticemail.com/v5/files/attachment.pdf" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

---

## 12. Security — API Key Management

### Create API Key (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/security/apikeys" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Production Key",
    "AccessLevels": ["SendHttp", "ViewReports"]
  }'
```

### List API Keys (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/security/apikeys" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

### Delete API Key (cURL)
```bash
curl -X DELETE "https://api.elasticemail.com/v5/security/apikeys/Production%20Key" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

---

## 13. Segments

### Create Segment (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/segments" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Engaged Users",
    "Rule": "Status = Engaged"
  }'
```

### List Segments (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/segments" \
  -H "X-Auth-Token: YOUR_API_KEY"
```

---

## 14. Inbound Routing

### Create Inbound Route (cURL)
```bash
curl -X POST "https://api.elasticemail.com/v5/inbound-routes" \
  -H "X-Auth-Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Filter": "support@yourdomain.com",
    "Name": "Support Inbox",
    "FilterType": "EmailAddress",
    "Action": "ForwardToEmail",
    "Destination": "support-team@yourdomain.com"
  }'
```

### List Inbound Routes (cURL)
```bash
curl -X GET "https://api.elasticemail.com/v5/inbound-routes" \
  -H "X-Auth-Token: YOUR_API_KEY"
```
