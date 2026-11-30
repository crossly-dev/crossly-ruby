# Crossly::MarketingApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_marketing_campaign**](MarketingApi.md#create_marketing_campaign) | **POST** /v1/marketing/campaigns | Create a draft campaign: &#x60;{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }&#x60;. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send. |
| [**create_marketing_campaign_cancel**](MarketingApi.md#create_marketing_campaign_cancel) | **POST** /v1/marketing/campaigns/{id}/cancel | Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent). |
| [**create_marketing_campaign_preview**](MarketingApi.md#create_marketing_campaign_preview) | **POST** /v1/marketing/campaigns/preview | Preview unsaved campaign content (&#x60;{ edits }&#x60;: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved. |
| [**create_marketing_campaign_preview_by_id**](MarketingApi.md#create_marketing_campaign_preview_by_id) | **POST** /v1/marketing/campaigns/{id}/preview | Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). &#x60;{ edits? }&#x60; previews unsaved changes. |
| [**create_marketing_campaign_send**](MarketingApi.md#create_marketing_campaign_send) | **POST** /v1/marketing/campaigns/{id}/send | Send a draft now or schedule it: &#x60;{ scheduledAt? }&#x60; (ISO time, at most 60 days ahead; omitted &#x3D; now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve. |
| [**create_marketing_campaign_test**](MarketingApi.md#create_marketing_campaign_test) | **POST** /v1/marketing/campaigns/{id}/test | Send the campaign to one address (&#x60;{ email }&#x60;), subject marked [Test], from the store’s own sender. |
| [**create_marketing_segment**](MarketingApi.md#create_marketing_segment) | **POST** /v1/marketing/segments | Create a segment: &#x60;{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }&#x60;. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer. |
| [**create_marketing_segment_member**](MarketingApi.md#create_marketing_segment_member) | **POST** /v1/marketing/segments/{id}/members | Add customers to a segment by hand: &#x60;{ handles?: string[], emails?: string[] }&#x60; (≤ 500 each). They are members whatever the conditions say. |
| [**create_marketing_segment_preview**](MarketingApi.md#create_marketing_segment_preview) | **POST** /v1/marketing/segments/preview | Count who a rule set would hold, without saving it: &#x60;{ count, subscribedCount, sample, truncated }&#x60;. |
| [**create_marketing_subscriber**](MarketingApi.md#create_marketing_subscriber) | **POST** /v1/marketing/subscribers | Add one address to the store’s list: &#x60;{ email, name?, tags?, attested: true }&#x60;. &#x60;attested&#x60; confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added. |
| [**create_marketing_subscriber_import**](MarketingApi.md#create_marketing_subscriber_import) | **POST** /v1/marketing/subscribers/import | Import up to 5,000 addresses: &#x60;{ rows: [{ email, name?, tags? }], tags?, attested: true }&#x60;. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed). |
| [**create_marketing_subscriber_unsubscribe**](MarketingApi.md#create_marketing_subscriber_unsubscribe) | **POST** /v1/marketing/subscribers/{id}/unsubscribe | Take a subscriber off the store’s list. Only the person can join again, from the store’s site. |
| [**delete_marketing_campaign**](MarketingApi.md#delete_marketing_campaign) | **DELETE** /v1/marketing/campaigns/{id} | Delete a draft or canceled campaign. A sent campaign keeps its results. |
| [**delete_marketing_segment**](MarketingApi.md#delete_marketing_segment) | **DELETE** /v1/marketing/segments/{id} | Delete a segment. A discount code kept to it stops applying until another segment is picked. |
| [**get_marketing_campaign**](MarketingApi.md#get_marketing_campaign) | **GET** /v1/marketing/campaigns/{id} | One campaign: its content, audience, status and counts. |
| [**get_marketing_segment**](MarketingApi.md#get_marketing_segment) | **GET** /v1/marketing/segments/{id} | One segment. |
| [**list_marketing_campaign_sends**](MarketingApi.md#list_marketing_campaign_sends) | **GET** /v1/marketing/campaigns/{id}/sends | The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. &#x60;?status&amp;page&amp;pageSize&#x60; (≤ 200). |
| [**list_marketing_campaigns**](MarketingApi.md#list_marketing_campaigns) | **GET** /v1/marketing/campaigns | The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: &#x60;q&#x60; (name), &#x60;status&#x60;, &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). |
| [**list_marketing_flows**](MarketingApi.md#list_marketing_flows) | **GET** /v1/marketing/flows | The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro. |
| [**list_marketing_segments**](MarketingApi.md#list_marketing_segments) | **GET** /v1/marketing/segments | The store’s segments, newest first, each with its rules and last member count. |
| [**list_marketing_subscribers**](MarketingApi.md#list_marketing_subscribers) | **GET** /v1/marketing/subscribers | The store’s email list, newest first. Filters: &#x60;q&#x60; (email or name), &#x60;source&#x60;, &#x60;status&#x60; (subscribed | unsubscribed | all; default subscribed), &#x60;tag&#x60;, &#x60;sort&#x60; (newest | oldest | email), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). |
| [**update_marketing_campaign**](MarketingApi.md#update_marketing_campaign) | **PUT** /v1/marketing/campaigns/{id} | Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first. |
| [**update_marketing_flow**](MarketingApi.md#update_marketing_flow) | **PUT** /v1/marketing/flows/{kind} | Change a flow: &#x60;{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }&#x60;. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store. |
| [**update_marketing_segment**](MarketingApi.md#update_marketing_segment) | **PUT** /v1/marketing/segments/{id} | Rename a segment or replace its rules: &#x60;{ name?, rules? }&#x60;. The member count is refreshed. |
| [**update_marketing_subscriber_tag**](MarketingApi.md#update_marketing_subscriber_tag) | **PUT** /v1/marketing/subscribers/{id}/tags | Replace a subscriber’s tags: &#x60;{ tags: string[] }&#x60; (≤ 20). |


## create_marketing_campaign

> <MarketingCampaignResponse> create_marketing_campaign

Create a draft campaign: `{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }`. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new

begin
  # Create a draft campaign: `{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }`. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.
  result = api_instance.create_marketing_campaign
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign: #{e}"
end
```

#### Using the create_marketing_campaign_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingCampaignResponse>, Integer, Hash)> create_marketing_campaign_with_http_info

```ruby
begin
  # Create a draft campaign: `{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }`. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.
  data, status_code, headers = api_instance.create_marketing_campaign_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingCampaignResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_marketing_campaign_cancel

> <MarketingCampaignResponse> create_marketing_campaign_cancel(id)

Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).
  result = api_instance.create_marketing_campaign_cancel(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_cancel: #{e}"
end
```

#### Using the create_marketing_campaign_cancel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingCampaignResponse>, Integer, Hash)> create_marketing_campaign_cancel_with_http_info(id)

```ruby
begin
  # Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).
  data, status_code, headers = api_instance.create_marketing_campaign_cancel_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingCampaignResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_cancel_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_marketing_campaign_preview

> <CreateMarketingCampaignPreviewResponse> create_marketing_campaign_preview(opts)

Preview unsaved campaign content (`{ edits }`: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
opts = {
  create_marketing_campaign_preview_request: Crossly::CreateMarketingCampaignPreviewRequest.new # CreateMarketingCampaignPreviewRequest | 
}

begin
  # Preview unsaved campaign content (`{ edits }`: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.
  result = api_instance.create_marketing_campaign_preview(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_preview: #{e}"
end
```

#### Using the create_marketing_campaign_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateMarketingCampaignPreviewResponse>, Integer, Hash)> create_marketing_campaign_preview_with_http_info(opts)

```ruby
begin
  # Preview unsaved campaign content (`{ edits }`: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.
  data, status_code, headers = api_instance.create_marketing_campaign_preview_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateMarketingCampaignPreviewResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_preview_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_marketing_campaign_preview_request** | **CreateMarketingCampaignPreviewRequest** |  | [optional] |

### Return type

**CreateMarketingCampaignPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_marketing_campaign_preview_by_id

> <CreateMarketingCampaignPreviewResponse> create_marketing_campaign_preview_by_id(id, opts)

Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). `{ edits? }` previews unsaved changes.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
opts = {
  create_marketing_campaign_preview_request: Crossly::CreateMarketingCampaignPreviewRequest.new # CreateMarketingCampaignPreviewRequest | 
}

begin
  # Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). `{ edits? }` previews unsaved changes.
  result = api_instance.create_marketing_campaign_preview_by_id(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_preview_by_id: #{e}"
end
```

#### Using the create_marketing_campaign_preview_by_id_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateMarketingCampaignPreviewResponse>, Integer, Hash)> create_marketing_campaign_preview_by_id_with_http_info(id, opts)

```ruby
begin
  # Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). `{ edits? }` previews unsaved changes.
  data, status_code, headers = api_instance.create_marketing_campaign_preview_by_id_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateMarketingCampaignPreviewResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_preview_by_id_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_marketing_campaign_preview_request** | **CreateMarketingCampaignPreviewRequest** |  | [optional] |

### Return type

**CreateMarketingCampaignPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_marketing_campaign_send

> <MarketingCampaignResponse> create_marketing_campaign_send(id)

Send a draft now or schedule it: `{ scheduledAt? }` (ISO time, at most 60 days ahead; omitted = now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Send a draft now or schedule it: `{ scheduledAt? }` (ISO time, at most 60 days ahead; omitted = now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.
  result = api_instance.create_marketing_campaign_send(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_send: #{e}"
end
```

#### Using the create_marketing_campaign_send_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingCampaignResponse>, Integer, Hash)> create_marketing_campaign_send_with_http_info(id)

```ruby
begin
  # Send a draft now or schedule it: `{ scheduledAt? }` (ISO time, at most 60 days ahead; omitted = now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.
  data, status_code, headers = api_instance.create_marketing_campaign_send_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingCampaignResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_send_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_marketing_campaign_test

> <CreateMarketingCampaignTestResponse> create_marketing_campaign_test(id)

Send the campaign to one address (`{ email }`), subject marked [Test], from the store’s own sender.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Send the campaign to one address (`{ email }`), subject marked [Test], from the store’s own sender.
  result = api_instance.create_marketing_campaign_test(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_test: #{e}"
end
```

#### Using the create_marketing_campaign_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateMarketingCampaignTestResponse>, Integer, Hash)> create_marketing_campaign_test_with_http_info(id)

```ruby
begin
  # Send the campaign to one address (`{ email }`), subject marked [Test], from the store’s own sender.
  data, status_code, headers = api_instance.create_marketing_campaign_test_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateMarketingCampaignTestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_campaign_test_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateMarketingCampaignTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_marketing_segment

> <MarketingSegmentResponse> create_marketing_segment

Create a segment: `{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }`. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new

begin
  # Create a segment: `{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }`. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.
  result = api_instance.create_marketing_segment
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_segment: #{e}"
end
```

#### Using the create_marketing_segment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingSegmentResponse>, Integer, Hash)> create_marketing_segment_with_http_info

```ruby
begin
  # Create a segment: `{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }`. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.
  data, status_code, headers = api_instance.create_marketing_segment_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingSegmentResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_segment_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_marketing_segment_member

> <MarketingSegmentResponse> create_marketing_segment_member(id)

Add customers to a segment by hand: `{ handles?: string[], emails?: string[] }` (≤ 500 each). They are members whatever the conditions say.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Add customers to a segment by hand: `{ handles?: string[], emails?: string[] }` (≤ 500 each). They are members whatever the conditions say.
  result = api_instance.create_marketing_segment_member(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_segment_member: #{e}"
end
```

#### Using the create_marketing_segment_member_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingSegmentResponse>, Integer, Hash)> create_marketing_segment_member_with_http_info(id)

```ruby
begin
  # Add customers to a segment by hand: `{ handles?: string[], emails?: string[] }` (≤ 500 each). They are members whatever the conditions say.
  data, status_code, headers = api_instance.create_marketing_segment_member_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingSegmentResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_segment_member_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_marketing_segment_preview

> <CreateMarketingSegmentPreviewResponse> create_marketing_segment_preview

Count who a rule set would hold, without saving it: `{ count, subscribedCount, sample, truncated }`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new

begin
  # Count who a rule set would hold, without saving it: `{ count, subscribedCount, sample, truncated }`.
  result = api_instance.create_marketing_segment_preview
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_segment_preview: #{e}"
end
```

#### Using the create_marketing_segment_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateMarketingSegmentPreviewResponse>, Integer, Hash)> create_marketing_segment_preview_with_http_info

```ruby
begin
  # Count who a rule set would hold, without saving it: `{ count, subscribedCount, sample, truncated }`.
  data, status_code, headers = api_instance.create_marketing_segment_preview_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateMarketingSegmentPreviewResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_segment_preview_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateMarketingSegmentPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_marketing_subscriber

> <MarketingSubscriberResponse> create_marketing_subscriber

Add one address to the store’s list: `{ email, name?, tags?, attested: true }`. `attested` confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new

begin
  # Add one address to the store’s list: `{ email, name?, tags?, attested: true }`. `attested` confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.
  result = api_instance.create_marketing_subscriber
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_subscriber: #{e}"
end
```

#### Using the create_marketing_subscriber_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingSubscriberResponse>, Integer, Hash)> create_marketing_subscriber_with_http_info

```ruby
begin
  # Add one address to the store’s list: `{ email, name?, tags?, attested: true }`. `attested` confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.
  data, status_code, headers = api_instance.create_marketing_subscriber_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingSubscriberResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_subscriber_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_marketing_subscriber_import

> <CreateMarketingSubscriberImportResponse> create_marketing_subscriber_import

Import up to 5,000 addresses: `{ rows: [{ email, name?, tags? }], tags?, attested: true }`. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new

begin
  # Import up to 5,000 addresses: `{ rows: [{ email, name?, tags? }], tags?, attested: true }`. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).
  result = api_instance.create_marketing_subscriber_import
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_subscriber_import: #{e}"
end
```

#### Using the create_marketing_subscriber_import_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateMarketingSubscriberImportResponse>, Integer, Hash)> create_marketing_subscriber_import_with_http_info

```ruby
begin
  # Import up to 5,000 addresses: `{ rows: [{ email, name?, tags? }], tags?, attested: true }`. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).
  data, status_code, headers = api_instance.create_marketing_subscriber_import_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateMarketingSubscriberImportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_subscriber_import_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateMarketingSubscriberImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_marketing_subscriber_unsubscribe

> <MarketingSubscriberResponse> create_marketing_subscriber_unsubscribe(id)

Take a subscriber off the store’s list. Only the person can join again, from the store’s site.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Take a subscriber off the store’s list. Only the person can join again, from the store’s site.
  result = api_instance.create_marketing_subscriber_unsubscribe(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_subscriber_unsubscribe: #{e}"
end
```

#### Using the create_marketing_subscriber_unsubscribe_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingSubscriberResponse>, Integer, Hash)> create_marketing_subscriber_unsubscribe_with_http_info(id)

```ruby
begin
  # Take a subscriber off the store’s list. Only the person can join again, from the store’s site.
  data, status_code, headers = api_instance.create_marketing_subscriber_unsubscribe_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingSubscriberResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->create_marketing_subscriber_unsubscribe_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_marketing_campaign

> delete_marketing_campaign(id)

Delete a draft or canceled campaign. A sent campaign keeps its results.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Delete a draft or canceled campaign. A sent campaign keeps its results.
  api_instance.delete_marketing_campaign(id)
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->delete_marketing_campaign: #{e}"
end
```

#### Using the delete_marketing_campaign_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_marketing_campaign_with_http_info(id)

```ruby
begin
  # Delete a draft or canceled campaign. A sent campaign keeps its results.
  data, status_code, headers = api_instance.delete_marketing_campaign_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->delete_marketing_campaign_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

nil (empty response body)

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_marketing_segment

> delete_marketing_segment(id)

Delete a segment. A discount code kept to it stops applying until another segment is picked.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Delete a segment. A discount code kept to it stops applying until another segment is picked.
  api_instance.delete_marketing_segment(id)
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->delete_marketing_segment: #{e}"
end
```

#### Using the delete_marketing_segment_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_marketing_segment_with_http_info(id)

```ruby
begin
  # Delete a segment. A discount code kept to it stops applying until another segment is picked.
  data, status_code, headers = api_instance.delete_marketing_segment_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->delete_marketing_segment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

nil (empty response body)

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_marketing_campaign

> <MarketingCampaignResponse> get_marketing_campaign(id)

One campaign: its content, audience, status and counts.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # One campaign: its content, audience, status and counts.
  result = api_instance.get_marketing_campaign(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->get_marketing_campaign: #{e}"
end
```

#### Using the get_marketing_campaign_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingCampaignResponse>, Integer, Hash)> get_marketing_campaign_with_http_info(id)

```ruby
begin
  # One campaign: its content, audience, status and counts.
  data, status_code, headers = api_instance.get_marketing_campaign_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingCampaignResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->get_marketing_campaign_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_marketing_segment

> <MarketingSegmentResponse> get_marketing_segment(id)

One segment.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # One segment.
  result = api_instance.get_marketing_segment(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->get_marketing_segment: #{e}"
end
```

#### Using the get_marketing_segment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingSegmentResponse>, Integer, Hash)> get_marketing_segment_with_http_info(id)

```ruby
begin
  # One segment.
  data, status_code, headers = api_instance.get_marketing_segment_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingSegmentResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->get_marketing_segment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_marketing_campaign_sends

> <ListMarketingCampaignSendsResponse> list_marketing_campaign_sends(id)

The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. `?status&page&pageSize` (≤ 200).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. `?status&page&pageSize` (≤ 200).
  result = api_instance.list_marketing_campaign_sends(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->list_marketing_campaign_sends: #{e}"
end
```

#### Using the list_marketing_campaign_sends_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListMarketingCampaignSendsResponse>, Integer, Hash)> list_marketing_campaign_sends_with_http_info(id)

```ruby
begin
  # The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. `?status&page&pageSize` (≤ 200).
  data, status_code, headers = api_instance.list_marketing_campaign_sends_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListMarketingCampaignSendsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->list_marketing_campaign_sends_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**ListMarketingCampaignSendsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_marketing_campaigns

> <ListMarketingCampaignsResponse> list_marketing_campaigns

The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: `q` (name), `status`, `page`, `pageSize` (≤ 100).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new

begin
  # The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: `q` (name), `status`, `page`, `pageSize` (≤ 100).
  result = api_instance.list_marketing_campaigns
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->list_marketing_campaigns: #{e}"
end
```

#### Using the list_marketing_campaigns_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListMarketingCampaignsResponse>, Integer, Hash)> list_marketing_campaigns_with_http_info

```ruby
begin
  # The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: `q` (name), `status`, `page`, `pageSize` (≤ 100).
  data, status_code, headers = api_instance.list_marketing_campaigns_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListMarketingCampaignsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->list_marketing_campaigns_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListMarketingCampaignsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_marketing_flows

> <ListMarketingFlowsResponse> list_marketing_flows

The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new

begin
  # The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.
  result = api_instance.list_marketing_flows
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->list_marketing_flows: #{e}"
end
```

#### Using the list_marketing_flows_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListMarketingFlowsResponse>, Integer, Hash)> list_marketing_flows_with_http_info

```ruby
begin
  # The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.
  data, status_code, headers = api_instance.list_marketing_flows_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListMarketingFlowsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->list_marketing_flows_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListMarketingFlowsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_marketing_segments

> <ListMarketingSegmentsResponse> list_marketing_segments

The store’s segments, newest first, each with its rules and last member count.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new

begin
  # The store’s segments, newest first, each with its rules and last member count.
  result = api_instance.list_marketing_segments
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->list_marketing_segments: #{e}"
end
```

#### Using the list_marketing_segments_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListMarketingSegmentsResponse>, Integer, Hash)> list_marketing_segments_with_http_info

```ruby
begin
  # The store’s segments, newest first, each with its rules and last member count.
  data, status_code, headers = api_instance.list_marketing_segments_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListMarketingSegmentsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->list_marketing_segments_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListMarketingSegmentsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_marketing_subscribers

> <ListMarketingSubscribersResponse> list_marketing_subscribers

The store’s email list, newest first. Filters: `q` (email or name), `source`, `status` (subscribed | unsubscribed | all; default subscribed), `tag`, `sort` (newest | oldest | email), `page`, `pageSize` (≤ 100).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new

begin
  # The store’s email list, newest first. Filters: `q` (email or name), `source`, `status` (subscribed | unsubscribed | all; default subscribed), `tag`, `sort` (newest | oldest | email), `page`, `pageSize` (≤ 100).
  result = api_instance.list_marketing_subscribers
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->list_marketing_subscribers: #{e}"
end
```

#### Using the list_marketing_subscribers_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListMarketingSubscribersResponse>, Integer, Hash)> list_marketing_subscribers_with_http_info

```ruby
begin
  # The store’s email list, newest first. Filters: `q` (email or name), `source`, `status` (subscribed | unsubscribed | all; default subscribed), `tag`, `sort` (newest | oldest | email), `page`, `pageSize` (≤ 100).
  data, status_code, headers = api_instance.list_marketing_subscribers_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListMarketingSubscribersResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->list_marketing_subscribers_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListMarketingSubscribersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_marketing_campaign

> <MarketingCampaignResponse> update_marketing_campaign(id)

Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.
  result = api_instance.update_marketing_campaign(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->update_marketing_campaign: #{e}"
end
```

#### Using the update_marketing_campaign_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingCampaignResponse>, Integer, Hash)> update_marketing_campaign_with_http_info(id)

```ruby
begin
  # Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.
  data, status_code, headers = api_instance.update_marketing_campaign_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingCampaignResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->update_marketing_campaign_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_marketing_flow

> <UpdateMarketingFlowResponse> update_marketing_flow(kind)

Change a flow: `{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }`. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
kind = 'abandoned_cart' # String | 

begin
  # Change a flow: `{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }`. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.
  result = api_instance.update_marketing_flow(kind)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->update_marketing_flow: #{e}"
end
```

#### Using the update_marketing_flow_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateMarketingFlowResponse>, Integer, Hash)> update_marketing_flow_with_http_info(kind)

```ruby
begin
  # Change a flow: `{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }`. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.
  data, status_code, headers = api_instance.update_marketing_flow_with_http_info(kind)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateMarketingFlowResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->update_marketing_flow_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **kind** | **String** |  |  |

### Return type

**UpdateMarketingFlowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_marketing_segment

> <MarketingSegmentResponse> update_marketing_segment(id)

Rename a segment or replace its rules: `{ name?, rules? }`. The member count is refreshed.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Rename a segment or replace its rules: `{ name?, rules? }`. The member count is refreshed.
  result = api_instance.update_marketing_segment(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->update_marketing_segment: #{e}"
end
```

#### Using the update_marketing_segment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingSegmentResponse>, Integer, Hash)> update_marketing_segment_with_http_info(id)

```ruby
begin
  # Rename a segment or replace its rules: `{ name?, rules? }`. The member count is refreshed.
  data, status_code, headers = api_instance.update_marketing_segment_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingSegmentResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->update_marketing_segment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_marketing_subscriber_tag

> <MarketingSubscriberResponse> update_marketing_subscriber_tag(id)

Replace a subscriber’s tags: `{ tags: string[] }` (≤ 20).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::MarketingApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Replace a subscriber’s tags: `{ tags: string[] }` (≤ 20).
  result = api_instance.update_marketing_subscriber_tag(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->update_marketing_subscriber_tag: #{e}"
end
```

#### Using the update_marketing_subscriber_tag_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MarketingSubscriberResponse>, Integer, Hash)> update_marketing_subscriber_tag_with_http_info(id)

```ruby
begin
  # Replace a subscriber’s tags: `{ tags: string[] }` (≤ 20).
  data, status_code, headers = api_instance.update_marketing_subscriber_tag_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MarketingSubscriberResponse>
rescue Crossly::ApiError => e
  puts "Error when calling MarketingApi->update_marketing_subscriber_tag_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

