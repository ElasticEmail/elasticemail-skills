# Elastic Email SDK Libraries — Complete Reference

Elastic Email provides official client libraries for 12 languages/frameworks. All libraries are auto-generated from the OpenAPI specification and follow the same architectural pattern.

The SDKs from 5.0.0 on call the REST API v5 (`https://api.elasticemail.com/v5`) and send the API key in the `X-Auth-Token` header. Every call returns the v5 envelope: the result is in its `data` field (`result.data.transaction_id`, `data.data.TransactionId`, `GetData()`, ...). A failed call raises the language's API exception with the `application/problem+json` body, whose `code` (such as `validation_failed`) says why. Code written for the 4.x SDKs (`EmailTransactionalMessageData`, `BodyPart`, `TransactionID`) doesn't compile against 5.x.

GitHub organization: https://github.com/ElasticEmail

---

## Python

**Repository:** https://github.com/ElasticEmail/elasticemail-python
**Requirements:** Python 3.11+
**Install:**
```bash
pip install ElasticEmail
```

### Configuration
```python
import os
import ElasticEmail

configuration = ElasticEmail.Configuration()
configuration.api_key["apikey"] = os.environ["ELASTICEMAIL_API_KEY"]
```

### Send Transactional Email
```python
from ElasticEmail.models import (
    EmailBodyPart,
    EmailBodyType,
    EmailContent,
    TransactionalEmail,
    TransactionalEmailRecipients,
)

with ElasticEmail.ApiClient(configuration) as api_client:
    api_instance = ElasticEmail.EmailsApi(api_client)

    email_data = TransactionalEmail(
        recipients=TransactionalEmailRecipients(to=["recipient@example.com"]),
        content=EmailContent(
            var_from="sender@yourdomain.com",
            subject="Test Email",
            body=[EmailBodyPart(
                content_type=EmailBodyType.HTML,
                content="<h1>Hello!</h1>",
                charset="utf-8",
            )],
        ),
    )

    try:
        response = api_instance.emails_transactional_post(email_data)
        print(response.data.transaction_id)
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")
```

### Add Contacts
```python
from ElasticEmail.models import ContactStatus, ContactsToAdd, ContactToAdd

with ElasticEmail.ApiClient(configuration) as api_client:
    api_instance = ElasticEmail.ContactsApi(api_client)

    contacts = ContactsToAdd(
        contacts=[
            ContactToAdd(
                email="john@example.com",
                status=ContactStatus.ACTIVE,
                first_name="John",
                last_name="Smith",
            ),
        ],
        list_names=["My List"],
    )

    try:
        response = api_instance.contacts_post(contacts)
        print(response.data)
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")
```

### Manage Lists
```python
from ElasticEmail.models import ListToAdd

with ElasticEmail.ApiClient(configuration) as api_client:
    api_instance = ElasticEmail.ListsApi(api_client)

    # Create list
    list_payload = ListToAdd(
        name="My List",
        allow_unsubscribe=True,
        emails=["john@example.com"],
    )

    try:
        response = api_instance.lists_post(list_payload)
        print(response.data)
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")

    # Load list
    try:
        response = api_instance.lists_by_listname_get("My List")
        print(response.data)
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")

    # Delete list
    try:
        api_instance.lists_by_listname_delete("My List")
        print("List deleted.")
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")
```

### Create Template
```python
from ElasticEmail.models import TemplateBodyPart, TemplateBodyType, TemplateScope, TemplateToSave

with ElasticEmail.ApiClient(configuration) as api_client:
    api_instance = ElasticEmail.TemplatesApi(api_client)

    template = TemplateToSave(
        name="Welcome Email",
        subject="Welcome {firstname}!",
        body=[TemplateBodyPart(
            content_type=TemplateBodyType.HTML,
            content="<h1>Welcome {firstname}!</h1>",
            charset="utf-8",
        )],
        template_scope=TemplateScope.PERSONAL,
    )

    try:
        response = api_instance.templates_post(template)
        print(response.data)
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")
```

### Send Bulk Emails
```python
from ElasticEmail.models import (
    BulkEmail,
    BulkEmailRecipient,
    EmailBodyPart,
    EmailBodyType,
    EmailContent,
    EmailMergeField,
)

with ElasticEmail.ApiClient(configuration) as api_client:
    api_instance = ElasticEmail.EmailsApi(api_client)

    email_data = BulkEmail(
        recipients=[
            BulkEmailRecipient(email="user1@example.com", fields=[EmailMergeField(name="firstname", value="Alice")]),
            BulkEmailRecipient(email="user2@example.com", fields=[EmailMergeField(name="firstname", value="Bob")]),
        ],
        content=EmailContent(
            var_from="sender@yourdomain.com",
            subject="Bulk Message",
            body=[EmailBodyPart(
                content_type=EmailBodyType.HTML,
                content="<p>Hello {firstname}!</p>",
                charset="utf-8",
            )],
        ),
    )

    try:
        response = api_instance.emails_post(email_data)
        print(response.data.transaction_id)
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")
```

### Load Statistics
```python
from datetime import datetime, timezone

with ElasticEmail.ApiClient(configuration) as api_client:
    api_instance = ElasticEmail.StatisticsApi(api_client)

    try:
        response = api_instance.statistics_get(
            var_from=datetime(2025, 1, 1, tzinfo=timezone.utc),
            to=datetime(2025, 12, 31, tzinfo=timezone.utc),
        )
        print(response.data)
    except ElasticEmail.ApiException as e:
        print(f"Error: {e}")
```

---

## C# (.NET)

**Repository:** https://github.com/ElasticEmail/elasticemail-csharp
**Requirements:** .NET Standard 2.0+
**Install:**
```bash
dotnet add package ElasticEmail
# or via NuGet Package Manager:
Install-Package ElasticEmail
```

### Configuration
```csharp
using System;
using System.Collections.Generic;
using ElasticEmail.Api;
using ElasticEmail.Client;
using ElasticEmail.Model;

var config = new Configuration();
config.ApiKey.Add("X-Auth-Token", Environment.GetEnvironmentVariable("ELASTICEMAIL_API_KEY"));
```

### Send Transactional Email
```csharp
var emailsApi = new EmailsApi(config);

var emailData = new TransactionalEmail(
    recipients: new TransactionalEmailRecipients(
        to: new List<string> { "recipient@example.com" }
    ),
    content: new EmailContent
    {
        From = "sender@yourdomain.com",
        Subject = "Test Email",
        Body = new List<EmailBodyPart>
        {
            new EmailBodyPart(EmailBodyType.Html, "<h1>Hello!</h1>", "utf-8")
        }
    }
);

try
{
    var response = emailsApi.EmailsTransactionalPost(emailData);
    Console.WriteLine(response.Data.TransactionId);
}
catch (ApiException e)
{
    Console.WriteLine($"Error: {e.Message}");
}
```

### Add Contacts
```csharp
var contactsApi = new ContactsApi(config);

var contacts = new ContactsToAdd(
    contacts: new List<ContactToAdd>
    {
        new ContactToAdd(
            email: "john@example.com",
            status: ContactStatus.Active,
            firstName: "John",
            lastName: "Smith"
        )
    },
    listNames: new List<string> { "My List" }
);

try
{
    var response = contactsApi.ContactsPost(contacts);
    Console.WriteLine(response.Data);
}
catch (ApiException e)
{
    Console.WriteLine($"Error: {e.Message}");
}
```

---

## Java

**Repository:** https://github.com/ElasticEmail/elasticemail-java
**Requirements:** Java 8+
**Install:** The SDK is published on [Maven Central](https://central.sonatype.com/artifact/com.elasticemail/elasticemail) as `com.elasticemail:elasticemail`.

**Install (Maven):**
```xml
<dependency>
    <groupId>com.elasticemail</groupId>
    <artifactId>elasticemail</artifactId>
    <version>5.0.0</version>
</dependency>
```

**Install (Gradle):**
```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.elasticemail:elasticemail:5.0.0'
}
```

### Send Transactional Email
```java
import com.elasticemail.api.EmailsApi;
import com.elasticemail.client.ApiClient;
import com.elasticemail.client.ApiException;
import com.elasticemail.client.Configuration;
import com.elasticemail.client.auth.ApiKeyAuth;
import com.elasticemail.model.*;

ApiClient apiClient = Configuration.getDefaultApiClient();
ApiKeyAuth apiKey = (ApiKeyAuth) apiClient.getAuthentication("apikey");
apiKey.setApiKey(System.getenv("ELASTICEMAIL_API_KEY"));

EmailsApi emailsApi = new EmailsApi(apiClient);

TransactionalEmail emailData = new TransactionalEmail()
    .recipients(new TransactionalEmailRecipients().addToItem("recipient@example.com"))
    .content(new EmailContent()
        .from("sender@yourdomain.com")
        .subject("Test Email")
        .addBodyItem(new EmailBodyPart()
            .contentType(EmailBodyType.HTML)
            .content("<h1>Hello!</h1>")
            .charset("utf-8")));

try {
    // The other two arguments are the optional Idempotency-Key and the sub-account to send as.
    EmailSendResult response = emailsApi.emailsTransactionalPost(emailData, null, null).getData();
    System.out.println("TransactionId: " + response.getTransactionId());
} catch (ApiException e) {
    System.err.println("Error " + e.getCode() + ": " + e.getResponseBody());
}
```

---

## PHP

**Repository:** https://github.com/ElasticEmail/elasticemail-php
**Requirements:** PHP 7.4+
**Install:**
```bash
composer require elasticemail/elasticemail-php:^5.0
```

### Send Transactional Email
```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$config = ElasticEmail\Configuration::getDefaultConfiguration()
    ->setApiKey('X-Auth-Token', getenv('ELASTICEMAIL_API_KEY'));

$apiInstance = new ElasticEmail\Api\EmailsApi(
    new GuzzleHttp\Client(),
    $config
);

$emailData = new \ElasticEmail\Model\TransactionalEmail([
    'recipients' => new \ElasticEmail\Model\TransactionalEmailRecipients([
        'to' => ['recipient@example.com']
    ]),
    'content' => new \ElasticEmail\Model\EmailContent([
        'from' => 'sender@yourdomain.com',
        'subject' => 'Test Email',
        'body' => [
            new \ElasticEmail\Model\EmailBodyPart([
                'content_type' => \ElasticEmail\Model\EmailBodyType::HTML,
                'content' => '<h1>Hello!</h1>',
                'charset' => 'utf-8'
            ])
        ]
    ])
]);

try {
    $result = $apiInstance->emailsTransactionalPost($emailData)->getData();
    echo 'TransactionId: ' . $result->getTransactionId();
} catch (\ElasticEmail\ApiException $e) {
    echo 'Error ' . $e->getCode() . ': ' . $e->getResponseBody();
}
```

---

## JavaScript

**Repository:** https://github.com/ElasticEmail/elasticemail-js
**Requirements:** Node.js (current LTS recommended); browsers via a bundler
**Install:**
```bash
npm install @elasticemail/elasticemail-client
```

### Send Transactional Email
```javascript
const ElasticEmail = require('@elasticemail/elasticemail-client');

const client = ElasticEmail.ApiClient.instance;
client.authentications['apikey'].apiKey = process.env.ELASTICEMAIL_API_KEY;

const emailsApi = new ElasticEmail.EmailsApi();

const emailData = {
    Recipients: { To: ['recipient@example.com'] },
    Content: {
        From: 'sender@yourdomain.com',
        Subject: 'Test Email',
        Body: [{
            ContentType: 'Html',
            Content: '<h1>Hello!</h1>',
            Charset: 'utf-8'
        }]
    }
};

// Every method takes an optional opts object before the callback: pass {} when you have none.
emailsApi.emailsTransactionalPost(emailData, {}, (error, data) => {
    if (error) {
        console.error('Error:', error);
    } else {
        console.log('Success:', data.data.TransactionId);
    }
});
```

---

## TypeScript (Angular)

**Repository:** https://github.com/ElasticEmail/elasticemail-ts-angular
**Requirements:** Angular 19, RxJS ^7.4, TypeScript >=5.5 <5.7
**Install:**
```bash
npm install @elasticemail/elasticemail-client-ts-angular
```

### Configure (server-side providers, e.g. `app.config.server.ts` with Angular SSR)
Never ship the API key in a browser bundle. Also add `provideHttpClient()` to your app providers.
```typescript
import { Configuration } from '@elasticemail/elasticemail-client-ts-angular';

// inside ApplicationConfig.providers
{
    provide: Configuration,
    useFactory: () => new Configuration({
        credentials: { apikey: () => process.env['ELASTICEMAIL_API_KEY'] },
    }),
}
```

### Service Example
```typescript
import { Injectable, inject } from '@angular/core';
import { firstValueFrom } from 'rxjs';
import { EmailBodyType, EmailsService } from '@elasticemail/elasticemail-client-ts-angular';

@Injectable({ providedIn: 'root' })
export class EmailService {
    private readonly emailsApi = inject(EmailsService);

    async sendTransactionalEmail(to: string, subject: string, htmlBody: string) {
        const result = await firstValueFrom(this.emailsApi.emailsTransactionalPost({
            Recipients: { To: [to] },
            Content: {
                From: 'sender@yourdomain.com',
                Subject: subject,
                Body: [{ ContentType: EmailBodyType.Html, Content: htmlBody, Charset: 'utf-8' }]
            }
        }));
        return result.data;
    }
}
```

---

## TypeScript (Axios)

**Repository:** https://github.com/ElasticEmail/elasticemail-ts-axios
**Requirements:** Node.js (current LTS recommended); uses axios 1.x
**Install:**
```bash
npm install @elasticemail/elasticemail-client-ts-axios
```

### Send Transactional Email
```typescript
import { Configuration, EmailsApi, TransactionalEmail } from '@elasticemail/elasticemail-client-ts-axios';

const config = new Configuration({ apiKey: process.env.ELASTICEMAIL_API_KEY });
const emailsApi = new EmailsApi(config);

const emailData: TransactionalEmail = {
    Recipients: { To: ['recipient@example.com'] },
    Content: {
        From: 'sender@yourdomain.com',
        Subject: 'Test Email',
        Body: [{ ContentType: 'Html', Content: '<h1>Hello!</h1>', Charset: 'utf-8' }]
    }
};

try {
    const response = await emailsApi.emailsTransactionalPost(emailData);
    console.log(response.data.data.TransactionId);
} catch (error) {
    console.error('Error:', error);
}
```

---

## Go

**Repository:** https://github.com/ElasticEmail/elasticemail-go
**Requirements:** Go 1.18+
**Install:**
```bash
go get github.com/elasticemail/elasticemail-go/v5@latest
```

The module path ends in `/v5` and the package name is `ElasticEmail`.

### Send Transactional Email
```go
package main

import (
    "context"
    "fmt"
    "os"

    ElasticEmail "github.com/elasticemail/elasticemail-go/v5"
)

func main() {
    client := ElasticEmail.NewAPIClient(ElasticEmail.NewConfiguration())
    ctx := context.WithValue(context.Background(), ElasticEmail.ContextAPIKeys,
        map[string]ElasticEmail.APIKey{
            "apikey": {Key: os.Getenv("ELASTICEMAIL_API_KEY")},
        })

    html := ElasticEmail.NewEmailBodyPart(ElasticEmail.EMAILBODYTYPE_HTML)
    html.SetContent("<h1>Hello!</h1>")
    html.SetCharset("utf-8")

    content := ElasticEmail.NewEmailContent()
    content.SetFrom("sender@yourdomain.com")
    content.SetSubject("Test Email")
    content.SetBody([]ElasticEmail.EmailBodyPart{*html})

    recipients := ElasticEmail.NewTransactionalEmailRecipients([]string{"recipient@example.com"})
    emailData := ElasticEmail.NewTransactionalEmail(*recipients, *content)

    resp, _, err := client.EmailsAPI.EmailsTransactionalPost(ctx).
        TransactionalEmail(*emailData).
        Execute()
    if err != nil {
        fmt.Printf("Error: %v\n", err)
        return
    }
    data := resp.GetData()
    fmt.Println(data.GetTransactionId())
}
```

---

## Ruby

**Repository:** https://github.com/ElasticEmail/elasticemail-ruby
**Requirements:** Ruby 2.7+
**Install:**
```bash
gem install ElasticEmail
```

### Send Transactional Email
```ruby
require 'ElasticEmail'

ElasticEmail.configure do |config|
  config.api_key['X-Auth-Token'] = ENV.fetch('ELASTICEMAIL_API_KEY')
end

api_instance = ElasticEmail::EmailsApi.new

email_data = ElasticEmail::TransactionalEmail.new(
  recipients: ElasticEmail::TransactionalEmailRecipients.new(to: ['recipient@example.com']),
  content: ElasticEmail::EmailContent.new(
    from: 'sender@yourdomain.com',
    subject: 'Test Email',
    body: [ElasticEmail::EmailBodyPart.new(
      content_type: ElasticEmail::EmailBodyType::HTML,
      content: '<h1>Hello!</h1>',
      charset: 'utf-8'
    )]
  )
)

begin
  result = api_instance.emails_transactional_post(email_data)
  puts result.data.transaction_id
rescue ElasticEmail::ApiError => e
  puts "Error: #{e}"
end
```

---

## Rust

**Repository:** https://github.com/ElasticEmail/elasticemail-rust
**Requirements:** Rust 1.75+
**Install:** Add to `Cargo.toml` (the crate is published on crates.io as `ElasticEmail`):
```toml
[dependencies]
ElasticEmail = "5.0"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

### Send Transactional Email
```rust
use ElasticEmail::apis::configuration::{ApiKey, Configuration};
use ElasticEmail::apis::emails_api;
use ElasticEmail::models::{
    EmailBodyPart, EmailBodyType, EmailContent, TransactionalEmail, TransactionalEmailRecipients,
};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = Configuration {
        api_key: Some(ApiKey {
            prefix: None,
            key: std::env::var("ELASTICEMAIL_API_KEY")?,
        }),
        ..Default::default()
    };

    let content = EmailContent {
        from: Some("sender@yourdomain.com".to_string()),
        subject: Some("Test Email".to_string()),
        body: Some(vec![EmailBodyPart {
            content: Some("<h1>Hello!</h1>".to_string()),
            charset: Some("utf-8".to_string()),
            ..EmailBodyPart::new(EmailBodyType::Html)
        }]),
        ..EmailContent::new()
    };

    let email_data = TransactionalEmail::new(
        TransactionalEmailRecipients::new(vec!["recipient@example.com".to_string()]),
        content,
    );

    match emails_api::emails_transactional_post(&config, email_data).await {
        Ok(result) => println!("{}", result.data.transaction_id),
        Err(e) => eprintln!("Error: {e}"),
    }
    Ok(())
}
```

---

## Perl

**Repository:** https://github.com/ElasticEmail/elasticemail-perl
**Requirements:** Perl 5.10+
**Install:** Not on CPAN (the `ElasticEmail` CPAN distribution is an unrelated legacy client). Clone and install dependencies:
```bash
git clone https://github.com/ElasticEmail/elasticemail-perl.git
cd elasticemail-perl && cpanm --installdeps .
export PERL5LIB=$PWD/lib:$PERL5LIB
```

### Send Transactional Email
Model constructors take the API field names (`To`, `From`, `ContentType`); results use snake_case accessors.
```perl
use strict;
use warnings;
use ElasticEmail::EmailsApi;
use ElasticEmail::Object::TransactionalEmail;
use ElasticEmail::Object::TransactionalEmailRecipients;
use ElasticEmail::Object::EmailContent;
use ElasticEmail::Object::EmailBodyPart;

my $emails = ElasticEmail::EmailsApi->new(
    api_key => { 'X-Auth-Token' => $ENV{ELASTICEMAIL_API_KEY} },
);

my $message = ElasticEmail::Object::TransactionalEmail->new(
    Recipients => ElasticEmail::Object::TransactionalEmailRecipients->new(
        To => ['recipient@example.com'],
    ),
    Content => ElasticEmail::Object::EmailContent->new(
        From    => 'sender@yourdomain.com',
        Subject => 'Test Email',
        Body    => [
            ElasticEmail::Object::EmailBodyPart->new(
                ContentType => 'Html',
                Content     => '<h1>Hello!</h1>',
            ),
        ],
    ),
);

my $result = eval {
    $emails->emails_transactional_post(transactional_email => $message);
};
if ($@) {
    warn "Error: $@";    # e.g. "API Exception(401): Unauthorized ..." and the problem+json body
} else {
    print "TransactionId: ", $result->data->transaction_id, "\n";
}
```

---

## Bash

**Repository:** https://github.com/ElasticEmail/elasticemail-bash
**Requirements:** Bash 4.3+ (macOS's default Bash 3.2 is too old), cURL
**Install:**
```bash
curl -fsSLO https://raw.githubusercontent.com/ElasticEmail/elasticemail-bash/master/ElasticEmail
chmod u+x ElasticEmail
```

### Usage
The Bash client is a single `ElasticEmail` CLI script (not a sourced library). Each API operation is a subcommand named after its operationId (`emailsTransactionalPost`, `contactsGet`, ...). Pass `--host` (without `/v5`) before the operation, and the API key as a `HEADER:VALUE` argument after it. Run `./ElasticEmail <operation> -h` for per-operation help and `--dry-run` to print the cURL command.

```bash
export ELASTICEMAIL_API_KEY="YOUR_API_KEY"

# Send transactional email (JSON body read from stdin via "-")
cat <<'JSON' | ./ElasticEmail --host "https://api.elasticemail.com" --content-type json \
  emailsTransactionalPost - "X-Auth-Token:$ELASTICEMAIL_API_KEY"
{
  "Recipients": { "To": ["recipient@example.com"] },
  "Content": {
    "From": "sender@yourdomain.com",
    "Subject": "Test",
    "Body": [{ "ContentType": "Html", "Content": "<h1>Hello!</h1>" }]
  }
}
JSON
```

---

## Common SDK API Classes

The class-based SDKs share the same API classes. Names follow each language's conventions (for example `EmailsAPI` in Go, `ElasticEmail::EmailsApi` in Perl, `EmailsService` in TypeScript Angular). The Bash SDK exposes the same operations as subcommands (for example `emailsTransactionalPost`).

| API Class | Description |
|---|---|
| `CampaignsApi` | Campaign CRUD and pause operations |
| `ContactsApi` | Contact management, import, export |
| `DomainsApi` | Domain configuration and verification |
| `EmailsApi` | Send transactional, bulk, and merge emails |
| `EventsApi` | Delivery event retrieval |
| `FilesApi` | File upload and management |
| `InboundRoutesApi` | Inbound email routing configuration |
| `ListsApi` | Contact list management |
| `SecurityApi` | API key and SMTP credential management |
| `SegmentsApi` | Dynamic segment CRUD |
| `StatisticsApi` | Email analytics and reporting |
| `SubAccountsApi` | Sub-account management |
| `SuppressionsApi` | Bounce, complaint, and unsubscribe management |
| `TemplatesApi` | Email template CRUD |
| `VerificationsApi` | Email address verification |
| `WebhooksApi` | Webhook management for delivery events |
