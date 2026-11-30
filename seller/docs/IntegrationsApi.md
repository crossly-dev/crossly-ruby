# Crossly::IntegrationsApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_crm_integration**](IntegrationsApi.md#create_crm_integration) | **POST** /v1/crm/integrations | Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard. |
| [**create_crm_integration_test**](IntegrationsApi.md#create_crm_integration_test) | **POST** /v1/crm/integrations/{id}/test | Send a sample buyer to the CRM and report whether it arrived, in one sanitized line. |
| [**create_design_tool_import**](IntegrationsApi.md#create_design_tool_import) | **POST** /v1/design-tools/import | Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks. |
| [**create_email_provider**](IntegrationsApi.md#create_email_provider) | **POST** /v1/email-providers | Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once. |
| [**create_email_provider_test**](IntegrationsApi.md#create_email_provider_test) | **POST** /v1/email-providers/{id}/test | Send a real test email through the sender; the result is one sanitized line. |
| [**create_email_provider_webhook_url**](IntegrationsApi.md#create_email_provider_webhook_url) | **POST** /v1/email-providers/{id}/webhook-url | Make a new event webhook URL for the sender (the old one stops working). It is returned once. |
| [**create_integration_linear_issue**](IntegrationsApi.md#create_integration_linear_issue) | **POST** /v1/integrations/linear/issues | Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection&#39;s team (or &#x60;teamId&#x60;). The body links back to the record in Crossly. |
| [**create_integration_notion_connect_url**](IntegrationsApi.md#create_integration_notion_connect_url) | **POST** /v1/integrations/notion/connect-url | The Notion consent URL to open in a browser. Share one page in Notion&#39;s picker; Crossly makes its databases there. |
| [**create_integration_notion_sync**](IntegrationsApi.md#create_integration_notion_sync) | **POST** /v1/integrations/notion/sync | Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash). |
| [**create_integration_slack_test**](IntegrationsApi.md#create_integration_slack_test) | **POST** /v1/integrations/slack/{id}/test | Post a test message to the chosen channel. |
| [**create_integration_supabase_connect_url**](IntegrationsApi.md#create_integration_supabase_connect_url) | **POST** /v1/integrations/supabase/connect-url | The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project. |
| [**create_integration_supabase_sync**](IntegrationsApi.md#create_integration_supabase_sync) | **POST** /v1/integrations/supabase/sync | Sync now: queue a full sync (every row upserted, rows gone from Crossly removed). |
| [**create_notification_integration**](IntegrationsApi.md#create_notification_integration) | **POST** /v1/notification-integrations | Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind. |
| [**create_notification_integration_test**](IntegrationsApi.md#create_notification_integration_test) | **POST** /v1/notification-integrations/{id}/test | Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test. |
| [**create_notify_action**](IntegrationsApi.md#create_notify_action) | **POST** /v1/notify/actions | Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409). |
| [**create_print_mail_credential**](IntegrationsApi.md#create_print_mail_credential) | **POST** /v1/print-mail/credentials | Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices. |
| [**create_print_mail_credential_test**](IntegrationsApi.md#create_print_mail_credential_test) | **POST** /v1/print-mail/credentials/test | Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing. |
| [**create_print_mail_credential_test_by_id**](IntegrationsApi.md#create_print_mail_credential_test_by_id) | **POST** /v1/print-mail/credentials/{id}/test | Re-check a saved Lob or PostGrid key; the result is one sanitized line. |
| [**delete_crm_integration**](IntegrationsApi.md#delete_crm_integration) | **DELETE** /v1/crm/integrations/{id} | Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it. |
| [**delete_design_tool**](IntegrationsApi.md#delete_design_tool) | **DELETE** /v1/design-tools/{tool} | Disconnect Figma or Canva for the store. |
| [**delete_email_provider**](IntegrationsApi.md#delete_email_provider) | **DELETE** /v1/email-providers/{id} | Disconnect an email sender. The next newest becomes the default. |
| [**delete_integration_linear**](IntegrationsApi.md#delete_integration_linear) | **DELETE** /v1/integrations/linear | Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly. |
| [**delete_integration_notion**](IntegrationsApi.md#delete_integration_notion) | **DELETE** /v1/integrations/notion | Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion. |
| [**delete_integration_sentry**](IntegrationsApi.md#delete_integration_sentry) | **DELETE** /v1/integrations/sentry | Disconnect the store&#39;s Sentry integration (its tokens are deleted). |
| [**delete_integration_sentry_link**](IntegrationsApi.md#delete_integration_sentry_link) | **DELETE** /v1/integrations/sentry/links/{id} | Unlink one Sentry issue from its Crossly record. |
| [**delete_integration_slack**](IntegrationsApi.md#delete_integration_slack) | **DELETE** /v1/integrations/slack/{id} | Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it. |
| [**delete_integration_supabase**](IntegrationsApi.md#delete_integration_supabase) | **DELETE** /v1/integrations/supabase | Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project. |
| [**delete_notification_integration**](IntegrationsApi.md#delete_notification_integration) | **DELETE** /v1/notification-integrations/{id} | Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}. |
| [**delete_print_mail_credential**](IntegrationsApi.md#delete_print_mail_credential) | **DELETE** /v1/print-mail/credentials/{id} | Remove a print and mail account. |
| [**get_design_tool**](IntegrationsApi.md#get_design_tool) | **GET** /v1/design-tools/{tool} | Whether Figma or Canva is connected for the store, and as whom. Never the token. |
| [**get_integration**](IntegrationsApi.md#get_integration) | **GET** /v1/integrations | Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows. |
| [**get_integration_linear**](IntegrationsApi.md#get_integration_linear) | **GET** /v1/integrations/linear | The store&#39;s Linear connection: workspace, team, project, labels, event toggles and status (never a token). &#x60;configured&#x60; is false when this deployment has no Linear app. |
| [**get_integration_notion**](IntegrationsApi.md#get_integration_notion) | **GET** /v1/integrations/notion | The store&#39;s Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error. |
| [**get_integration_sentry**](IntegrationsApi.md#get_integration_sentry) | **GET** /v1/integrations/sentry | The store&#39;s Sentry integration: configured, install link, linked org and status. |
| [**get_integration_slack**](IntegrationsApi.md#get_integration_slack) | **GET** /v1/integrations/slack | The store&#39;s Slack workspaces: channel, event toggles and status (never a token). &#x60;configured&#x60; is false when this deployment has no Slack app. |
| [**get_integration_slack_channel**](IntegrationsApi.md#get_integration_slack_channel) | **GET** /v1/integrations/slack/{id}/channels | Channels the Crossly bot can see in that workspace (public, and private ones it was invited to). |
| [**get_integration_supabase**](IntegrationsApi.md#get_integration_supabase) | **GET** /v1/integrations/supabase | Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error. |
| [**get_print_mail_estimate**](IntegrationsApi.md#get_print_mail_estimate) | **GET** /v1/print-mail/estimate | Estimate a printed lookbook send: pieces × the seller&#39;s own per-piece price, per format the account&#39;s provider prints. |
| [**list_crm_integration_logs**](IntegrationsApi.md#list_crm_integration_logs) | **GET** /v1/crm/integrations/{id}/logs | A CRM connection&#39;s delivery log, newest first, paged; filter by status. |
| [**list_crm_integrations**](IntegrationsApi.md#list_crm_integrations) | **GET** /v1/crm/integrations | The store&#39;s CRM connections: provider, name, sync settings, health. Secrets are redacted. |
| [**list_integration_linear_issues**](IntegrationsApi.md#list_integration_linear_issues) | **GET** /v1/integrations/linear/issues | Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by &#x60;recordType&#x60; + &#x60;recordId&#x60;, or &#x60;state&#x60;. |
| [**list_integration_linear_team_labels**](IntegrationsApi.md#list_integration_linear_team_labels) | **GET** /v1/integrations/linear/teams/{teamId}/labels | A Linear team&#39;s labels and the workspace&#39;s labels, for &#x60;labelIds&#x60;. |
| [**list_integration_linear_team_projects**](IntegrationsApi.md#list_integration_linear_team_projects) | **GET** /v1/integrations/linear/teams/{teamId}/projects | A Linear team&#39;s projects, for &#x60;projectId&#x60;. |
| [**list_integration_linear_teams**](IntegrationsApi.md#list_integration_linear_teams) | **GET** /v1/integrations/linear/teams | Teams in the connected Linear workspace, for &#x60;teamId&#x60;. |
| [**list_integration_notion_pages**](IntegrationsApi.md#list_integration_notion_pages) | **GET** /v1/integrations/notion/pages | The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under. |
| [**list_integration_sentry_actions**](IntegrationsApi.md#list_integration_sentry_actions) | **GET** /v1/integrations/sentry/actions | The Sentry Alert Action log: each alert event Crossly acted on and what it did. |
| [**list_integration_sentry_links**](IntegrationsApi.md#list_integration_sentry_links) | **GET** /v1/integrations/sentry/links | Sentry issues linked to the store&#39;s listings, orders and workflow runs. |
| [**list_integration_supabase_projects**](IntegrationsApi.md#list_integration_supabase_projects) | **GET** /v1/integrations/supabase/projects | The connected Supabase account&#39;s projects (ref, name, region, status), to pick one. |
| [**list_notification_integrations**](IntegrationsApi.md#list_notification_integrations) | **GET** /v1/notification-integrations | Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks. |
| [**list_print_mail_credentials**](IntegrationsApi.md#list_print_mail_credentials) | **GET** /v1/print-mail/credentials | The store&#39;s Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices. |
| [**update_crm_integration**](IntegrationsApi.md#update_crm_integration) | **PATCH** /v1/crm/integrations/{id} | Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones. |
| [**update_design_tool**](IntegrationsApi.md#update_design_tool) | **PUT** /v1/design-tools/{tool} | Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard). |
| [**update_email_provider**](IntegrationsApi.md#update_email_provider) | **PATCH** /v1/email-providers/{id} | Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones. |
| [**update_integration_linear**](IntegrationsApi.md#update_integration_linear) | **PATCH** /v1/integrations/linear | Set the team issues are filed in (&#x60;teamId&#x60;, null stops automatic issues), the project and labels, and which store events file an issue (&#x60;events&#x60;). |
| [**update_integration_notion_page**](IntegrationsApi.md#update_integration_notion_page) | **PUT** /v1/integrations/notion/page | Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync. |
| [**update_integration_notion_setting**](IntegrationsApi.md#update_integration_notion_setting) | **PATCH** /v1/integrations/notion/settings | Turn the optional Crossly Listings database on or off. |
| [**update_integration_slack**](IntegrationsApi.md#update_integration_slack) | **PATCH** /v1/integrations/slack/{id} | Set the channel Crossly posts to (&#x60;channelId&#x60;, null to stop) and which events it posts (&#x60;notify&#x60;). |
| [**update_integration_supabase_project**](IntegrationsApi.md#update_integration_supabase_project) | **PUT** /v1/integrations/supabase/project | Sync into this Supabase project: creates the crossly schema there now and queues the first full sync. |
| [**update_notification_integration**](IntegrationsApi.md#update_notification_integration) | **PATCH** /v1/notification-integrations/{id} | Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}. |
| [**update_print_mail_credential**](IntegrationsApi.md#update_print_mail_credential) | **PATCH** /v1/print-mail/credentials/{id} | Change a print and mail account: label, return address, per-piece prices (cents per format). |


## create_crm_integration

> <CreateCrmIntegrationResponse> create_crm_integration(opts)

Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  create_crm_integration_request: Crossly::CreateCrmIntegrationRequest.new({provider: 'custom', name: 'name_example'}) # CreateCrmIntegrationRequest | 
}

begin
  # Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.
  result = api_instance.create_crm_integration(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_crm_integration: #{e}"
end
```

#### Using the create_crm_integration_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateCrmIntegrationResponse>, Integer, Hash)> create_crm_integration_with_http_info(opts)

```ruby
begin
  # Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.
  data, status_code, headers = api_instance.create_crm_integration_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateCrmIntegrationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_crm_integration_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_crm_integration_request** | **CreateCrmIntegrationRequest** |  | [optional] |

### Return type

**CreateCrmIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_crm_integration_test

> <CreateCrmIntegrationTestResponse> create_crm_integration_test(id)

Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 

begin
  # Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.
  result = api_instance.create_crm_integration_test(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_crm_integration_test: #{e}"
end
```

#### Using the create_crm_integration_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateCrmIntegrationTestResponse>, Integer, Hash)> create_crm_integration_test_with_http_info(id)

```ruby
begin
  # Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.
  data, status_code, headers = api_instance.create_crm_integration_test_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateCrmIntegrationTestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_crm_integration_test_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateCrmIntegrationTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_design_tool_import

> <CreateDesignToolImportResponse> create_design_tool_import(opts)

Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  create_design_tool_import_request: Crossly::CreateDesignToolImportRequest.new({tool: 'tool_example', use: 'ads'}) # CreateDesignToolImportRequest | 
}

begin
  # Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.
  result = api_instance.create_design_tool_import(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_design_tool_import: #{e}"
end
```

#### Using the create_design_tool_import_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateDesignToolImportResponse>, Integer, Hash)> create_design_tool_import_with_http_info(opts)

```ruby
begin
  # Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.
  data, status_code, headers = api_instance.create_design_tool_import_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateDesignToolImportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_design_tool_import_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_design_tool_import_request** | **CreateDesignToolImportRequest** |  | [optional] |

### Return type

**CreateDesignToolImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_email_provider

> <CreateEmailProviderResponse> create_email_provider(opts)

Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  create_email_provider_request: Crossly::CreateEmailProviderRequest.new({provider: 'provider_example', from_email: 'from_email_example'}) # CreateEmailProviderRequest | 
}

begin
  # Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.
  result = api_instance.create_email_provider(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_email_provider: #{e}"
end
```

#### Using the create_email_provider_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateEmailProviderResponse>, Integer, Hash)> create_email_provider_with_http_info(opts)

```ruby
begin
  # Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.
  data, status_code, headers = api_instance.create_email_provider_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateEmailProviderResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_email_provider_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_email_provider_request** | **CreateEmailProviderRequest** |  | [optional] |

### Return type

**CreateEmailProviderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_email_provider_test

> <CreateEmailProviderTestResponse> create_email_provider_test(id, opts)

Send a real test email through the sender; the result is one sanitized line.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 
opts = {
  create_email_provider_test_request: Crossly::CreateEmailProviderTestRequest.new({to: 'to_example'}) # CreateEmailProviderTestRequest | 
}

begin
  # Send a real test email through the sender; the result is one sanitized line.
  result = api_instance.create_email_provider_test(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_email_provider_test: #{e}"
end
```

#### Using the create_email_provider_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateEmailProviderTestResponse>, Integer, Hash)> create_email_provider_test_with_http_info(id, opts)

```ruby
begin
  # Send a real test email through the sender; the result is one sanitized line.
  data, status_code, headers = api_instance.create_email_provider_test_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateEmailProviderTestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_email_provider_test_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_email_provider_test_request** | **CreateEmailProviderTestRequest** |  | [optional] |

### Return type

**CreateEmailProviderTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_email_provider_webhook_url

> <CreateEmailProviderWebhookUrlResponse> create_email_provider_webhook_url(id)

Make a new event webhook URL for the sender (the old one stops working). It is returned once.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 

begin
  # Make a new event webhook URL for the sender (the old one stops working). It is returned once.
  result = api_instance.create_email_provider_webhook_url(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_email_provider_webhook_url: #{e}"
end
```

#### Using the create_email_provider_webhook_url_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateEmailProviderWebhookUrlResponse>, Integer, Hash)> create_email_provider_webhook_url_with_http_info(id)

```ruby
begin
  # Make a new event webhook URL for the sender (the old one stops working). It is returned once.
  data, status_code, headers = api_instance.create_email_provider_webhook_url_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateEmailProviderWebhookUrlResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_email_provider_webhook_url_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateEmailProviderWebhookUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_integration_linear_issue

> <CreateIntegrationLinearIssueResponse> create_integration_linear_issue(opts)

Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection's team (or `teamId`). The body links back to the record in Crossly.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  create_integration_linear_issue_request: Crossly::CreateIntegrationLinearIssueRequest.new({record_type: 'connection', record_id: 'record_id_example'}) # CreateIntegrationLinearIssueRequest | 
}

begin
  # Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection's team (or `teamId`). The body links back to the record in Crossly.
  result = api_instance.create_integration_linear_issue(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_linear_issue: #{e}"
end
```

#### Using the create_integration_linear_issue_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateIntegrationLinearIssueResponse>, Integer, Hash)> create_integration_linear_issue_with_http_info(opts)

```ruby
begin
  # Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection's team (or `teamId`). The body links back to the record in Crossly.
  data, status_code, headers = api_instance.create_integration_linear_issue_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateIntegrationLinearIssueResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_linear_issue_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_integration_linear_issue_request** | **CreateIntegrationLinearIssueRequest** |  | [optional] |

### Return type

**CreateIntegrationLinearIssueResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_integration_notion_connect_url

> <CreateIntegrationNotionConnectUrlResponse> create_integration_notion_connect_url

The Notion consent URL to open in a browser. Share one page in Notion's picker; Crossly makes its databases there.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The Notion consent URL to open in a browser. Share one page in Notion's picker; Crossly makes its databases there.
  result = api_instance.create_integration_notion_connect_url
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_notion_connect_url: #{e}"
end
```

#### Using the create_integration_notion_connect_url_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateIntegrationNotionConnectUrlResponse>, Integer, Hash)> create_integration_notion_connect_url_with_http_info

```ruby
begin
  # The Notion consent URL to open in a browser. Share one page in Notion's picker; Crossly makes its databases there.
  data, status_code, headers = api_instance.create_integration_notion_connect_url_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateIntegrationNotionConnectUrlResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_notion_connect_url_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateIntegrationNotionConnectUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_integration_notion_sync

> <CreateIntegrationNotionSyncResponse> create_integration_notion_sync

Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).
  result = api_instance.create_integration_notion_sync
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_notion_sync: #{e}"
end
```

#### Using the create_integration_notion_sync_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateIntegrationNotionSyncResponse>, Integer, Hash)> create_integration_notion_sync_with_http_info

```ruby
begin
  # Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).
  data, status_code, headers = api_instance.create_integration_notion_sync_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateIntegrationNotionSyncResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_notion_sync_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateIntegrationNotionSyncResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_integration_slack_test

> <CreateIntegrationSlackTestResponse> create_integration_slack_test(id)

Post a test message to the chosen channel.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 

begin
  # Post a test message to the chosen channel.
  result = api_instance.create_integration_slack_test(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_slack_test: #{e}"
end
```

#### Using the create_integration_slack_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateIntegrationSlackTestResponse>, Integer, Hash)> create_integration_slack_test_with_http_info(id)

```ruby
begin
  # Post a test message to the chosen channel.
  data, status_code, headers = api_instance.create_integration_slack_test_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateIntegrationSlackTestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_slack_test_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateIntegrationSlackTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_integration_supabase_connect_url

> <CreateIntegrationNotionConnectUrlResponse> create_integration_supabase_connect_url

The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.
  result = api_instance.create_integration_supabase_connect_url
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_supabase_connect_url: #{e}"
end
```

#### Using the create_integration_supabase_connect_url_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateIntegrationNotionConnectUrlResponse>, Integer, Hash)> create_integration_supabase_connect_url_with_http_info

```ruby
begin
  # The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.
  data, status_code, headers = api_instance.create_integration_supabase_connect_url_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateIntegrationNotionConnectUrlResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_supabase_connect_url_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateIntegrationNotionConnectUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_integration_supabase_sync

> <CreateIntegrationNotionSyncResponse> create_integration_supabase_sync

Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).
  result = api_instance.create_integration_supabase_sync
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_supabase_sync: #{e}"
end
```

#### Using the create_integration_supabase_sync_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateIntegrationNotionSyncResponse>, Integer, Hash)> create_integration_supabase_sync_with_http_info

```ruby
begin
  # Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).
  data, status_code, headers = api_instance.create_integration_supabase_sync_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateIntegrationNotionSyncResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_integration_supabase_sync_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateIntegrationNotionSyncResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_notification_integration

> <CreateNotificationIntegrationResponse> create_notification_integration(create_notification_integration_request)

Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
create_notification_integration_request = Crossly::CreateNotificationIntegrationRequest.new({provider: 'discord', name: 'name_example'}) # CreateNotificationIntegrationRequest | 

begin
  # Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.
  result = api_instance.create_notification_integration(create_notification_integration_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_notification_integration: #{e}"
end
```

#### Using the create_notification_integration_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateNotificationIntegrationResponse>, Integer, Hash)> create_notification_integration_with_http_info(create_notification_integration_request)

```ruby
begin
  # Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.
  data, status_code, headers = api_instance.create_notification_integration_with_http_info(create_notification_integration_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateNotificationIntegrationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_notification_integration_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_notification_integration_request** | **CreateNotificationIntegrationRequest** |  |  |

### Return type

**CreateNotificationIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_notification_integration_test

> <CreateNotificationIntegrationTestResponse> create_notification_integration_test(id)

Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.
  result = api_instance.create_notification_integration_test(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_notification_integration_test: #{e}"
end
```

#### Using the create_notification_integration_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateNotificationIntegrationTestResponse>, Integer, Hash)> create_notification_integration_test_with_http_info(id)

```ruby
begin
  # Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.
  data, status_code, headers = api_instance.create_notification_integration_test_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateNotificationIntegrationTestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_notification_integration_test_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateNotificationIntegrationTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_notify_action

> <CreateNotifyActionResponse> create_notify_action(token_object)

Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
token_object = Crossly::TokenObject.new({token: 'token_example'}) # TokenObject | 

begin
  # Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).
  result = api_instance.create_notify_action(token_object)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_notify_action: #{e}"
end
```

#### Using the create_notify_action_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateNotifyActionResponse>, Integer, Hash)> create_notify_action_with_http_info(token_object)

```ruby
begin
  # Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).
  data, status_code, headers = api_instance.create_notify_action_with_http_info(token_object)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateNotifyActionResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_notify_action_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **token_object** | **TokenObject** |  |  |

### Return type

**CreateNotifyActionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_print_mail_credential

> <CreatePrintMailCredentialResponse> create_print_mail_credential(opts)

Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  create_print_mail_credential_request: Crossly::CreatePrintMailCredentialRequest.new({provider: 'lob', api_key: 'api_key_example'}) # CreatePrintMailCredentialRequest | 
}

begin
  # Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.
  result = api_instance.create_print_mail_credential(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_print_mail_credential: #{e}"
end
```

#### Using the create_print_mail_credential_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreatePrintMailCredentialResponse>, Integer, Hash)> create_print_mail_credential_with_http_info(opts)

```ruby
begin
  # Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.
  data, status_code, headers = api_instance.create_print_mail_credential_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreatePrintMailCredentialResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_print_mail_credential_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_print_mail_credential_request** | **CreatePrintMailCredentialRequest** |  | [optional] |

### Return type

**CreatePrintMailCredentialResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_print_mail_credential_test

> <CreatePrintMailCredentialTestResponse> create_print_mail_credential_test(opts)

Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  create_print_mail_credential_test_request: Crossly::CreatePrintMailCredentialTestRequest.new({provider: 'lob', api_key: 'api_key_example'}) # CreatePrintMailCredentialTestRequest | 
}

begin
  # Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.
  result = api_instance.create_print_mail_credential_test(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_print_mail_credential_test: #{e}"
end
```

#### Using the create_print_mail_credential_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreatePrintMailCredentialTestResponse>, Integer, Hash)> create_print_mail_credential_test_with_http_info(opts)

```ruby
begin
  # Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.
  data, status_code, headers = api_instance.create_print_mail_credential_test_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreatePrintMailCredentialTestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_print_mail_credential_test_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_print_mail_credential_test_request** | **CreatePrintMailCredentialTestRequest** |  | [optional] |

### Return type

**CreatePrintMailCredentialTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_print_mail_credential_test_by_id

> <CreatePrintMailCredentialTestByIdResponse> create_print_mail_credential_test_by_id(id)

Re-check a saved Lob or PostGrid key; the result is one sanitized line.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 

begin
  # Re-check a saved Lob or PostGrid key; the result is one sanitized line.
  result = api_instance.create_print_mail_credential_test_by_id(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_print_mail_credential_test_by_id: #{e}"
end
```

#### Using the create_print_mail_credential_test_by_id_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreatePrintMailCredentialTestByIdResponse>, Integer, Hash)> create_print_mail_credential_test_by_id_with_http_info(id)

```ruby
begin
  # Re-check a saved Lob or PostGrid key; the result is one sanitized line.
  data, status_code, headers = api_instance.create_print_mail_credential_test_by_id_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreatePrintMailCredentialTestByIdResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->create_print_mail_credential_test_by_id_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreatePrintMailCredentialTestByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_crm_integration

> <DeleteLiveClipResponse> delete_crm_integration(id)

Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 

begin
  # Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.
  result = api_instance.delete_crm_integration(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_crm_integration: #{e}"
end
```

#### Using the delete_crm_integration_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_crm_integration_with_http_info(id)

```ruby
begin
  # Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.
  data, status_code, headers = api_instance.delete_crm_integration_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_crm_integration_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_design_tool

> <DeleteLiveClipResponse> delete_design_tool(tool)

Disconnect Figma or Canva for the store.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
tool = 'tool_example' # String | 

begin
  # Disconnect Figma or Canva for the store.
  result = api_instance.delete_design_tool(tool)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_design_tool: #{e}"
end
```

#### Using the delete_design_tool_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_design_tool_with_http_info(tool)

```ruby
begin
  # Disconnect Figma or Canva for the store.
  data, status_code, headers = api_instance.delete_design_tool_with_http_info(tool)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_design_tool_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tool** | **String** |  |  |

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_email_provider

> <DeleteLiveClipResponse> delete_email_provider(id)

Disconnect an email sender. The next newest becomes the default.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 

begin
  # Disconnect an email sender. The next newest becomes the default.
  result = api_instance.delete_email_provider(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_email_provider: #{e}"
end
```

#### Using the delete_email_provider_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_email_provider_with_http_info(id)

```ruby
begin
  # Disconnect an email sender. The next newest becomes the default.
  data, status_code, headers = api_instance.delete_email_provider_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_email_provider_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_integration_linear

> <DeleteIntegrationLinearResponse> delete_integration_linear

Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.
  result = api_instance.delete_integration_linear
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_linear: #{e}"
end
```

#### Using the delete_integration_linear_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteIntegrationLinearResponse>, Integer, Hash)> delete_integration_linear_with_http_info

```ruby
begin
  # Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.
  data, status_code, headers = api_instance.delete_integration_linear_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteIntegrationLinearResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_linear_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**DeleteIntegrationLinearResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_integration_notion

> <DeleteIntegrationNotionResponse> delete_integration_notion

Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.
  result = api_instance.delete_integration_notion
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_notion: #{e}"
end
```

#### Using the delete_integration_notion_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteIntegrationNotionResponse>, Integer, Hash)> delete_integration_notion_with_http_info

```ruby
begin
  # Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.
  data, status_code, headers = api_instance.delete_integration_notion_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteIntegrationNotionResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_notion_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**DeleteIntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_integration_sentry

> <DeleteIntegrationSentryResponse> delete_integration_sentry

Disconnect the store's Sentry integration (its tokens are deleted).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # Disconnect the store's Sentry integration (its tokens are deleted).
  result = api_instance.delete_integration_sentry
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_sentry: #{e}"
end
```

#### Using the delete_integration_sentry_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteIntegrationSentryResponse>, Integer, Hash)> delete_integration_sentry_with_http_info

```ruby
begin
  # Disconnect the store's Sentry integration (its tokens are deleted).
  data, status_code, headers = api_instance.delete_integration_sentry_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteIntegrationSentryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_sentry_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**DeleteIntegrationSentryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_integration_sentry_link

> <SuccessResponse> delete_integration_sentry_link(id)

Unlink one Sentry issue from its Crossly record.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 

begin
  # Unlink one Sentry issue from its Crossly record.
  result = api_instance.delete_integration_sentry_link(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_sentry_link: #{e}"
end
```

#### Using the delete_integration_sentry_link_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SuccessResponse>, Integer, Hash)> delete_integration_sentry_link_with_http_info(id)

```ruby
begin
  # Unlink one Sentry issue from its Crossly record.
  data, status_code, headers = api_instance.delete_integration_sentry_link_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SuccessResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_sentry_link_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**SuccessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_integration_slack

> <OkResponse> delete_integration_slack(id)

Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 

begin
  # Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.
  result = api_instance.delete_integration_slack(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_slack: #{e}"
end
```

#### Using the delete_integration_slack_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OkResponse>, Integer, Hash)> delete_integration_slack_with_http_info(id)

```ruby
begin
  # Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.
  data, status_code, headers = api_instance.delete_integration_slack_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_slack_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_integration_supabase

> <DeleteIntegrationNotionResponse> delete_integration_supabase

Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.
  result = api_instance.delete_integration_supabase
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_supabase: #{e}"
end
```

#### Using the delete_integration_supabase_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteIntegrationNotionResponse>, Integer, Hash)> delete_integration_supabase_with_http_info

```ruby
begin
  # Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.
  data, status_code, headers = api_instance.delete_integration_supabase_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteIntegrationNotionResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_integration_supabase_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**DeleteIntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_notification_integration

> <OkResponse> delete_notification_integration(id)

Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.
  result = api_instance.delete_notification_integration(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_notification_integration: #{e}"
end
```

#### Using the delete_notification_integration_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OkResponse>, Integer, Hash)> delete_notification_integration_with_http_info(id)

```ruby
begin
  # Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.
  data, status_code, headers = api_instance.delete_notification_integration_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_notification_integration_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_print_mail_credential

> <DeleteLiveClipResponse> delete_print_mail_credential(id)

Remove a print and mail account.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 

begin
  # Remove a print and mail account.
  result = api_instance.delete_print_mail_credential(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_print_mail_credential: #{e}"
end
```

#### Using the delete_print_mail_credential_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_print_mail_credential_with_http_info(id)

```ruby
begin
  # Remove a print and mail account.
  data, status_code, headers = api_instance.delete_print_mail_credential_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->delete_print_mail_credential_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_design_tool

> <GetDesignToolResponse> get_design_tool(tool)

Whether Figma or Canva is connected for the store, and as whom. Never the token.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
tool = 'tool_example' # String | 

begin
  # Whether Figma or Canva is connected for the store, and as whom. Never the token.
  result = api_instance.get_design_tool(tool)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_design_tool: #{e}"
end
```

#### Using the get_design_tool_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetDesignToolResponse>, Integer, Hash)> get_design_tool_with_http_info(tool)

```ruby
begin
  # Whether Figma or Canva is connected for the store, and as whom. Never the token.
  data, status_code, headers = api_instance.get_design_tool_with_http_info(tool)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetDesignToolResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_design_tool_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tool** | **String** |  |  |

### Return type

**GetDesignToolResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_integration

> <GetIntegrationResponse> get_integration

Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.
  result = api_instance.get_integration
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration: #{e}"
end
```

#### Using the get_integration_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetIntegrationResponse>, Integer, Hash)> get_integration_with_http_info

```ruby
begin
  # Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.
  data, status_code, headers = api_instance.get_integration_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetIntegrationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_integration_linear

> <GetIntegrationLinearResponse> get_integration_linear

The store's Linear connection: workspace, team, project, labels, event toggles and status (never a token). `configured` is false when this deployment has no Linear app.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The store's Linear connection: workspace, team, project, labels, event toggles and status (never a token). `configured` is false when this deployment has no Linear app.
  result = api_instance.get_integration_linear
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_linear: #{e}"
end
```

#### Using the get_integration_linear_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetIntegrationLinearResponse>, Integer, Hash)> get_integration_linear_with_http_info

```ruby
begin
  # The store's Linear connection: workspace, team, project, labels, event toggles and status (never a token). `configured` is false when this deployment has no Linear app.
  data, status_code, headers = api_instance.get_integration_linear_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetIntegrationLinearResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_linear_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetIntegrationLinearResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_integration_notion

> <IntegrationNotionResponse> get_integration_notion

The store's Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The store's Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.
  result = api_instance.get_integration_notion
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_notion: #{e}"
end
```

#### Using the get_integration_notion_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<IntegrationNotionResponse>, Integer, Hash)> get_integration_notion_with_http_info

```ruby
begin
  # The store's Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.
  data, status_code, headers = api_instance.get_integration_notion_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <IntegrationNotionResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_notion_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**IntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_integration_sentry

> <GetIntegrationSentryResponse> get_integration_sentry

The store's Sentry integration: configured, install link, linked org and status.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The store's Sentry integration: configured, install link, linked org and status.
  result = api_instance.get_integration_sentry
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_sentry: #{e}"
end
```

#### Using the get_integration_sentry_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetIntegrationSentryResponse>, Integer, Hash)> get_integration_sentry_with_http_info

```ruby
begin
  # The store's Sentry integration: configured, install link, linked org and status.
  data, status_code, headers = api_instance.get_integration_sentry_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetIntegrationSentryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_sentry_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetIntegrationSentryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_integration_slack

> <GetIntegrationSlackResponse> get_integration_slack

The store's Slack workspaces: channel, event toggles and status (never a token). `configured` is false when this deployment has no Slack app.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The store's Slack workspaces: channel, event toggles and status (never a token). `configured` is false when this deployment has no Slack app.
  result = api_instance.get_integration_slack
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_slack: #{e}"
end
```

#### Using the get_integration_slack_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetIntegrationSlackResponse>, Integer, Hash)> get_integration_slack_with_http_info

```ruby
begin
  # The store's Slack workspaces: channel, event toggles and status (never a token). `configured` is false when this deployment has no Slack app.
  data, status_code, headers = api_instance.get_integration_slack_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetIntegrationSlackResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_slack_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetIntegrationSlackResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_integration_slack_channel

> <GetIntegrationSlackChannelResponse> get_integration_slack_channel(id)

Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 

begin
  # Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).
  result = api_instance.get_integration_slack_channel(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_slack_channel: #{e}"
end
```

#### Using the get_integration_slack_channel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetIntegrationSlackChannelResponse>, Integer, Hash)> get_integration_slack_channel_with_http_info(id)

```ruby
begin
  # Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).
  data, status_code, headers = api_instance.get_integration_slack_channel_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetIntegrationSlackChannelResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_slack_channel_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetIntegrationSlackChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_integration_supabase

> <GetIntegrationSupabaseResponse> get_integration_supabase

Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.
  result = api_instance.get_integration_supabase
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_supabase: #{e}"
end
```

#### Using the get_integration_supabase_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetIntegrationSupabaseResponse>, Integer, Hash)> get_integration_supabase_with_http_info

```ruby
begin
  # Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.
  data, status_code, headers = api_instance.get_integration_supabase_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetIntegrationSupabaseResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_integration_supabase_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetIntegrationSupabaseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_print_mail_estimate

> <GetPrintMailEstimateResponse> get_print_mail_estimate(lookbook_id, count, opts)

Estimate a printed lookbook send: pieces × the seller's own per-piece price, per format the account's provider prints.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
lookbook_id = 'lookbook_id_example' # String | 
count = 8.14 # Float | 
opts = {
  credential_id: 'credential_id_example', # String | 
  format: 'postcard_4x6' # String | 
}

begin
  # Estimate a printed lookbook send: pieces × the seller's own per-piece price, per format the account's provider prints.
  result = api_instance.get_print_mail_estimate(lookbook_id, count, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_print_mail_estimate: #{e}"
end
```

#### Using the get_print_mail_estimate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetPrintMailEstimateResponse>, Integer, Hash)> get_print_mail_estimate_with_http_info(lookbook_id, count, opts)

```ruby
begin
  # Estimate a printed lookbook send: pieces × the seller's own per-piece price, per format the account's provider prints.
  data, status_code, headers = api_instance.get_print_mail_estimate_with_http_info(lookbook_id, count, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetPrintMailEstimateResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->get_print_mail_estimate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **lookbook_id** | **String** |  |  |
| **count** | **Float** |  |  |
| **credential_id** | **String** |  | [optional] |
| **format** | **String** |  | [optional] |

### Return type

**GetPrintMailEstimateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_crm_integration_logs

> <ListCrmIntegrationLogsResponse> list_crm_integration_logs(id, opts)

A CRM connection's delivery log, newest first, paged; filter by status.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 
opts = {
  page: 8.14, # Float | 
  page_size: 8.14, # Float | 
  status: 'pending' # String | 
}

begin
  # A CRM connection's delivery log, newest first, paged; filter by status.
  result = api_instance.list_crm_integration_logs(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_crm_integration_logs: #{e}"
end
```

#### Using the list_crm_integration_logs_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListCrmIntegrationLogsResponse>, Integer, Hash)> list_crm_integration_logs_with_http_info(id, opts)

```ruby
begin
  # A CRM connection's delivery log, newest first, paged; filter by status.
  data, status_code, headers = api_instance.list_crm_integration_logs_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListCrmIntegrationLogsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_crm_integration_logs_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **page** | **Float** |  | [optional] |
| **page_size** | **Float** |  | [optional] |
| **status** | **String** |  | [optional] |

### Return type

**ListCrmIntegrationLogsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_crm_integrations

> <ListCrmIntegrationsResponse> list_crm_integrations

The store's CRM connections: provider, name, sync settings, health. Secrets are redacted.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The store's CRM connections: provider, name, sync settings, health. Secrets are redacted.
  result = api_instance.list_crm_integrations
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_crm_integrations: #{e}"
end
```

#### Using the list_crm_integrations_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListCrmIntegrationsResponse>, Integer, Hash)> list_crm_integrations_with_http_info

```ruby
begin
  # The store's CRM connections: provider, name, sync settings, health. Secrets are redacted.
  data, status_code, headers = api_instance.list_crm_integrations_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListCrmIntegrationsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_crm_integrations_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListCrmIntegrationsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_integration_linear_issues

> <ListIntegrationLinearIssuesResponse> list_integration_linear_issues(opts)

Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by `recordType` + `recordId`, or `state`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  record_type: 'connection', # String | 
  record_id: 'record_id_example', # String | 
  state: 'open', # String | 
  limit: 8.14 # Float | 
}

begin
  # Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by `recordType` + `recordId`, or `state`.
  result = api_instance.list_integration_linear_issues(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_linear_issues: #{e}"
end
```

#### Using the list_integration_linear_issues_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListIntegrationLinearIssuesResponse>, Integer, Hash)> list_integration_linear_issues_with_http_info(opts)

```ruby
begin
  # Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by `recordType` + `recordId`, or `state`.
  data, status_code, headers = api_instance.list_integration_linear_issues_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListIntegrationLinearIssuesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_linear_issues_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **record_type** | **String** |  | [optional] |
| **record_id** | **String** |  | [optional] |
| **state** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |

### Return type

**ListIntegrationLinearIssuesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_integration_linear_team_labels

> <ListIntegrationLinearTeamLabelsResponse> list_integration_linear_team_labels(team_id)

A Linear team's labels and the workspace's labels, for `labelIds`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
team_id = 'team_id_example' # String | 

begin
  # A Linear team's labels and the workspace's labels, for `labelIds`.
  result = api_instance.list_integration_linear_team_labels(team_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_linear_team_labels: #{e}"
end
```

#### Using the list_integration_linear_team_labels_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListIntegrationLinearTeamLabelsResponse>, Integer, Hash)> list_integration_linear_team_labels_with_http_info(team_id)

```ruby
begin
  # A Linear team's labels and the workspace's labels, for `labelIds`.
  data, status_code, headers = api_instance.list_integration_linear_team_labels_with_http_info(team_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListIntegrationLinearTeamLabelsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_linear_team_labels_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **team_id** | **String** |  |  |

### Return type

**ListIntegrationLinearTeamLabelsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_integration_linear_team_projects

> <ListIntegrationLinearTeamProjectsResponse> list_integration_linear_team_projects(team_id)

A Linear team's projects, for `projectId`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
team_id = 'team_id_example' # String | 

begin
  # A Linear team's projects, for `projectId`.
  result = api_instance.list_integration_linear_team_projects(team_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_linear_team_projects: #{e}"
end
```

#### Using the list_integration_linear_team_projects_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListIntegrationLinearTeamProjectsResponse>, Integer, Hash)> list_integration_linear_team_projects_with_http_info(team_id)

```ruby
begin
  # A Linear team's projects, for `projectId`.
  data, status_code, headers = api_instance.list_integration_linear_team_projects_with_http_info(team_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListIntegrationLinearTeamProjectsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_linear_team_projects_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **team_id** | **String** |  |  |

### Return type

**ListIntegrationLinearTeamProjectsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_integration_linear_teams

> <ListIntegrationLinearTeamsResponse> list_integration_linear_teams

Teams in the connected Linear workspace, for `teamId`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # Teams in the connected Linear workspace, for `teamId`.
  result = api_instance.list_integration_linear_teams
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_linear_teams: #{e}"
end
```

#### Using the list_integration_linear_teams_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListIntegrationLinearTeamsResponse>, Integer, Hash)> list_integration_linear_teams_with_http_info

```ruby
begin
  # Teams in the connected Linear workspace, for `teamId`.
  data, status_code, headers = api_instance.list_integration_linear_teams_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListIntegrationLinearTeamsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_linear_teams_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListIntegrationLinearTeamsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_integration_notion_pages

> <ListIntegrationNotionPagesResponse> list_integration_notion_pages

The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.
  result = api_instance.list_integration_notion_pages
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_notion_pages: #{e}"
end
```

#### Using the list_integration_notion_pages_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListIntegrationNotionPagesResponse>, Integer, Hash)> list_integration_notion_pages_with_http_info

```ruby
begin
  # The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.
  data, status_code, headers = api_instance.list_integration_notion_pages_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListIntegrationNotionPagesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_notion_pages_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListIntegrationNotionPagesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_integration_sentry_actions

> <ListIntegrationSentryActionsResponse> list_integration_sentry_actions

The Sentry Alert Action log: each alert event Crossly acted on and what it did.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The Sentry Alert Action log: each alert event Crossly acted on and what it did.
  result = api_instance.list_integration_sentry_actions
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_sentry_actions: #{e}"
end
```

#### Using the list_integration_sentry_actions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListIntegrationSentryActionsResponse>, Integer, Hash)> list_integration_sentry_actions_with_http_info

```ruby
begin
  # The Sentry Alert Action log: each alert event Crossly acted on and what it did.
  data, status_code, headers = api_instance.list_integration_sentry_actions_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListIntegrationSentryActionsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_sentry_actions_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListIntegrationSentryActionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_integration_sentry_links

> <ListIntegrationSentryLinksResponse> list_integration_sentry_links(opts)

Sentry issues linked to the store's listings, orders and workflow runs.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  record_type: 'listing', # String | 
  record_id: 'record_id_example', # String | 
  limit: 8.14 # Float | 
}

begin
  # Sentry issues linked to the store's listings, orders and workflow runs.
  result = api_instance.list_integration_sentry_links(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_sentry_links: #{e}"
end
```

#### Using the list_integration_sentry_links_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListIntegrationSentryLinksResponse>, Integer, Hash)> list_integration_sentry_links_with_http_info(opts)

```ruby
begin
  # Sentry issues linked to the store's listings, orders and workflow runs.
  data, status_code, headers = api_instance.list_integration_sentry_links_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListIntegrationSentryLinksResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_sentry_links_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **record_type** | **String** |  | [optional] |
| **record_id** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |

### Return type

**ListIntegrationSentryLinksResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_integration_supabase_projects

> <ListIntegrationSupabaseProjectsResponse> list_integration_supabase_projects

The connected Supabase account's projects (ref, name, region, status), to pick one.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The connected Supabase account's projects (ref, name, region, status), to pick one.
  result = api_instance.list_integration_supabase_projects
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_supabase_projects: #{e}"
end
```

#### Using the list_integration_supabase_projects_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListIntegrationSupabaseProjectsResponse>, Integer, Hash)> list_integration_supabase_projects_with_http_info

```ruby
begin
  # The connected Supabase account's projects (ref, name, region, status), to pick one.
  data, status_code, headers = api_instance.list_integration_supabase_projects_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListIntegrationSupabaseProjectsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_integration_supabase_projects_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListIntegrationSupabaseProjectsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_notification_integrations

> <ListNotificationIntegrationsResponse> list_notification_integrations

Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.
  result = api_instance.list_notification_integrations
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_notification_integrations: #{e}"
end
```

#### Using the list_notification_integrations_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListNotificationIntegrationsResponse>, Integer, Hash)> list_notification_integrations_with_http_info

```ruby
begin
  # Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.
  data, status_code, headers = api_instance.list_notification_integrations_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListNotificationIntegrationsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_notification_integrations_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListNotificationIntegrationsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_print_mail_credentials

> <ListPrintMailCredentialsResponse> list_print_mail_credentials

The store's Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new

begin
  # The store's Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.
  result = api_instance.list_print_mail_credentials
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_print_mail_credentials: #{e}"
end
```

#### Using the list_print_mail_credentials_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListPrintMailCredentialsResponse>, Integer, Hash)> list_print_mail_credentials_with_http_info

```ruby
begin
  # The store's Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.
  data, status_code, headers = api_instance.list_print_mail_credentials_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListPrintMailCredentialsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->list_print_mail_credentials_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListPrintMailCredentialsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_crm_integration

> <CreateCrmIntegrationResponse> update_crm_integration(id, opts)

Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 
opts = {
  update_crm_integration_request: Crossly::UpdateCrmIntegrationRequest.new # UpdateCrmIntegrationRequest | 
}

begin
  # Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.
  result = api_instance.update_crm_integration(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_crm_integration: #{e}"
end
```

#### Using the update_crm_integration_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateCrmIntegrationResponse>, Integer, Hash)> update_crm_integration_with_http_info(id, opts)

```ruby
begin
  # Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.
  data, status_code, headers = api_instance.update_crm_integration_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateCrmIntegrationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_crm_integration_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_crm_integration_request** | **UpdateCrmIntegrationRequest** |  | [optional] |

### Return type

**CreateCrmIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_design_tool

> <UpdateDesignToolResponse> update_design_tool(tool, opts)

Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
tool = 'tool_example' # String | 
opts = {
  token_object: Crossly::TokenObject.new({token: 'token_example'}) # TokenObject | 
}

begin
  # Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).
  result = api_instance.update_design_tool(tool, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_design_tool: #{e}"
end
```

#### Using the update_design_tool_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateDesignToolResponse>, Integer, Hash)> update_design_tool_with_http_info(tool, opts)

```ruby
begin
  # Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).
  data, status_code, headers = api_instance.update_design_tool_with_http_info(tool, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateDesignToolResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_design_tool_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tool** | **String** |  |  |
| **token_object** | **TokenObject** |  | [optional] |

### Return type

**UpdateDesignToolResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_email_provider

> <UpdateEmailProviderResponse> update_email_provider(id, opts)

Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 
opts = {
  update_email_provider_request: Crossly::UpdateEmailProviderRequest.new # UpdateEmailProviderRequest | 
}

begin
  # Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.
  result = api_instance.update_email_provider(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_email_provider: #{e}"
end
```

#### Using the update_email_provider_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateEmailProviderResponse>, Integer, Hash)> update_email_provider_with_http_info(id, opts)

```ruby
begin
  # Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.
  data, status_code, headers = api_instance.update_email_provider_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateEmailProviderResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_email_provider_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_email_provider_request** | **UpdateEmailProviderRequest** |  | [optional] |

### Return type

**UpdateEmailProviderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_integration_linear

> <UpdateIntegrationLinearResponse> update_integration_linear(opts)

Set the team issues are filed in (`teamId`, null stops automatic issues), the project and labels, and which store events file an issue (`events`).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  update_integration_linear_request: Crossly::UpdateIntegrationLinearRequest.new # UpdateIntegrationLinearRequest | 
}

begin
  # Set the team issues are filed in (`teamId`, null stops automatic issues), the project and labels, and which store events file an issue (`events`).
  result = api_instance.update_integration_linear(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_integration_linear: #{e}"
end
```

#### Using the update_integration_linear_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateIntegrationLinearResponse>, Integer, Hash)> update_integration_linear_with_http_info(opts)

```ruby
begin
  # Set the team issues are filed in (`teamId`, null stops automatic issues), the project and labels, and which store events file an issue (`events`).
  data, status_code, headers = api_instance.update_integration_linear_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateIntegrationLinearResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_integration_linear_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_integration_linear_request** | **UpdateIntegrationLinearRequest** |  | [optional] |

### Return type

**UpdateIntegrationLinearResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_integration_notion_page

> <IntegrationNotionResponse> update_integration_notion_page(opts)

Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  update_integration_notion_page_request: Crossly::UpdateIntegrationNotionPageRequest.new({page_id: 'page_id_example'}) # UpdateIntegrationNotionPageRequest | 
}

begin
  # Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.
  result = api_instance.update_integration_notion_page(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_integration_notion_page: #{e}"
end
```

#### Using the update_integration_notion_page_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<IntegrationNotionResponse>, Integer, Hash)> update_integration_notion_page_with_http_info(opts)

```ruby
begin
  # Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.
  data, status_code, headers = api_instance.update_integration_notion_page_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <IntegrationNotionResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_integration_notion_page_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_integration_notion_page_request** | **UpdateIntegrationNotionPageRequest** |  | [optional] |

### Return type

**IntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_integration_notion_setting

> <IntegrationNotionResponse> update_integration_notion_setting(opts)

Turn the optional Crossly Listings database on or off.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  update_integration_notion_setting_request: Crossly::UpdateIntegrationNotionSettingRequest.new({listings: false}) # UpdateIntegrationNotionSettingRequest | 
}

begin
  # Turn the optional Crossly Listings database on or off.
  result = api_instance.update_integration_notion_setting(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_integration_notion_setting: #{e}"
end
```

#### Using the update_integration_notion_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<IntegrationNotionResponse>, Integer, Hash)> update_integration_notion_setting_with_http_info(opts)

```ruby
begin
  # Turn the optional Crossly Listings database on or off.
  data, status_code, headers = api_instance.update_integration_notion_setting_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <IntegrationNotionResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_integration_notion_setting_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_integration_notion_setting_request** | **UpdateIntegrationNotionSettingRequest** |  | [optional] |

### Return type

**IntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_integration_slack

> <UpdateIntegrationSlackResponse> update_integration_slack(id, opts)

Set the channel Crossly posts to (`channelId`, null to stop) and which events it posts (`notify`).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 
opts = {
  update_integration_slack_request: Crossly::UpdateIntegrationSlackRequest.new # UpdateIntegrationSlackRequest | 
}

begin
  # Set the channel Crossly posts to (`channelId`, null to stop) and which events it posts (`notify`).
  result = api_instance.update_integration_slack(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_integration_slack: #{e}"
end
```

#### Using the update_integration_slack_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateIntegrationSlackResponse>, Integer, Hash)> update_integration_slack_with_http_info(id, opts)

```ruby
begin
  # Set the channel Crossly posts to (`channelId`, null to stop) and which events it posts (`notify`).
  data, status_code, headers = api_instance.update_integration_slack_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateIntegrationSlackResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_integration_slack_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_integration_slack_request** | **UpdateIntegrationSlackRequest** |  | [optional] |

### Return type

**UpdateIntegrationSlackResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_integration_supabase_project

> <GetIntegrationSupabaseResponse> update_integration_supabase_project(opts)

Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
opts = {
  update_integration_supabase_project_request: Crossly::UpdateIntegrationSupabaseProjectRequest.new({ref: 'ref_example'}) # UpdateIntegrationSupabaseProjectRequest | 
}

begin
  # Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.
  result = api_instance.update_integration_supabase_project(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_integration_supabase_project: #{e}"
end
```

#### Using the update_integration_supabase_project_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetIntegrationSupabaseResponse>, Integer, Hash)> update_integration_supabase_project_with_http_info(opts)

```ruby
begin
  # Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.
  data, status_code, headers = api_instance.update_integration_supabase_project_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetIntegrationSupabaseResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_integration_supabase_project_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_integration_supabase_project_request** | **UpdateIntegrationSupabaseProjectRequest** |  | [optional] |

### Return type

**GetIntegrationSupabaseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_notification_integration

> <OkResponse> update_notification_integration(id, update_notification_integration_request)

Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
update_notification_integration_request = Crossly::UpdateNotificationIntegrationRequest.new # UpdateNotificationIntegrationRequest | 

begin
  # Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.
  result = api_instance.update_notification_integration(id, update_notification_integration_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_notification_integration: #{e}"
end
```

#### Using the update_notification_integration_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OkResponse>, Integer, Hash)> update_notification_integration_with_http_info(id, update_notification_integration_request)

```ruby
begin
  # Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.
  data, status_code, headers = api_instance.update_notification_integration_with_http_info(id, update_notification_integration_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_notification_integration_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_notification_integration_request** | **UpdateNotificationIntegrationRequest** |  |  |

### Return type

**OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_print_mail_credential

> <CreatePrintMailCredentialResponse> update_print_mail_credential(id, opts)

Change a print and mail account: label, return address, per-piece prices (cents per format).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::IntegrationsApi.new
id = 'id_example' # String | 
opts = {
  update_print_mail_credential_request: Crossly::UpdatePrintMailCredentialRequest.new # UpdatePrintMailCredentialRequest | 
}

begin
  # Change a print and mail account: label, return address, per-piece prices (cents per format).
  result = api_instance.update_print_mail_credential(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_print_mail_credential: #{e}"
end
```

#### Using the update_print_mail_credential_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreatePrintMailCredentialResponse>, Integer, Hash)> update_print_mail_credential_with_http_info(id, opts)

```ruby
begin
  # Change a print and mail account: label, return address, per-piece prices (cents per format).
  data, status_code, headers = api_instance.update_print_mail_credential_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreatePrintMailCredentialResponse>
rescue Crossly::ApiError => e
  puts "Error when calling IntegrationsApi->update_print_mail_credential_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_print_mail_credential_request** | **UpdatePrintMailCredentialRequest** |  | [optional] |

### Return type

**CreatePrintMailCredentialResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

