# Crossly::HubApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_hub_agent_change**](HubApi.md#create_hub_agent_change) | **POST** /v1/hub/agent-changes | Stage a Hub write for the seller to approve instead of running it: &#x60;tool&#x60; (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), &#x60;params&#x60; (path ids the tool needs), &#x60;fields&#x60; (the body its own /v1 route takes), &#x60;summary&#x60; (one line the seller reads) and &#x60;reason&#x60;. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved. |
| [**create_hub_agent_change_apply**](HubApi.md#create_hub_agent_change_apply) | **POST** /v1/hub/agent-changes/{id}/apply | Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). &#x60;statusCode&#x60; and &#x60;response&#x60; are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved. |
| [**create_hub_agent_change_withdraw**](HubApi.md#create_hub_agent_change_withdraw) | **POST** /v1/hub/agent-changes/{id}/withdraw | Withdraw an agent change nobody applied yet (pending or approved): it never runs. |
| [**get_hub_agent_change**](HubApi.md#get_hub_agent_change) | **GET** /v1/hub/agent-changes/{id} | One agent change: what it does, its status, the decision and, once applied, the route’s answer. |
| [**get_hub_agent_guardrail**](HubApi.md#get_hub_agent_guardrail) | **GET** /v1/hub/agent-guardrails | The store’s agent guardrails: &#x60;maxDiscountPct&#x60; (the biggest discount an agent may stage), &#x60;offerFloorPct&#x60; (no price under this % of list), &#x60;maxBatchItems&#x60; (most items one change touches), &#x60;expiryHours&#x60; (how long a change waits for a decision). The seller sets them in the app. |
| [**list_hub_agent_changes**](HubApi.md#list_hub_agent_changes) | **GET** /v1/hub/agent-changes | The store’s agent changes, newest first: &#x60;status&#x60; open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). This is the Hub’s attention queue for agents. |


## create_hub_agent_change

> <HubAgentChangeResponse> create_hub_agent_change(opts)

Stage a Hub write for the seller to approve instead of running it: `tool` (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), `params` (path ids the tool needs), `fields` (the body its own /v1 route takes), `summary` (one line the seller reads) and `reason`. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::HubApi.new
opts = {
  create_hub_agent_change_request: Crossly::CreateHubAgentChangeRequest.new({tool: 'discount_code_create', summary: 'summary_example'}) # CreateHubAgentChangeRequest | 
}

begin
  # Stage a Hub write for the seller to approve instead of running it: `tool` (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), `params` (path ids the tool needs), `fields` (the body its own /v1 route takes), `summary` (one line the seller reads) and `reason`. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.
  result = api_instance.create_hub_agent_change(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->create_hub_agent_change: #{e}"
end
```

#### Using the create_hub_agent_change_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<HubAgentChangeResponse>, Integer, Hash)> create_hub_agent_change_with_http_info(opts)

```ruby
begin
  # Stage a Hub write for the seller to approve instead of running it: `tool` (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), `params` (path ids the tool needs), `fields` (the body its own /v1 route takes), `summary` (one line the seller reads) and `reason`. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.
  data, status_code, headers = api_instance.create_hub_agent_change_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <HubAgentChangeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->create_hub_agent_change_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_hub_agent_change_request** | **CreateHubAgentChangeRequest** |  | [optional] |

### Return type

**HubAgentChangeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_hub_agent_change_apply

> <CreateHubAgentChangeApplyResponse> create_hub_agent_change_apply(id)

Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). `statusCode` and `response` are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::HubApi.new
id = 'id_example' # String | 

begin
  # Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). `statusCode` and `response` are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.
  result = api_instance.create_hub_agent_change_apply(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->create_hub_agent_change_apply: #{e}"
end
```

#### Using the create_hub_agent_change_apply_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateHubAgentChangeApplyResponse>, Integer, Hash)> create_hub_agent_change_apply_with_http_info(id)

```ruby
begin
  # Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). `statusCode` and `response` are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.
  data, status_code, headers = api_instance.create_hub_agent_change_apply_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateHubAgentChangeApplyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->create_hub_agent_change_apply_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateHubAgentChangeApplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_hub_agent_change_withdraw

> <HubAgentChangeResponse> create_hub_agent_change_withdraw(id)

Withdraw an agent change nobody applied yet (pending or approved): it never runs.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::HubApi.new
id = 'id_example' # String | 

begin
  # Withdraw an agent change nobody applied yet (pending or approved): it never runs.
  result = api_instance.create_hub_agent_change_withdraw(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->create_hub_agent_change_withdraw: #{e}"
end
```

#### Using the create_hub_agent_change_withdraw_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<HubAgentChangeResponse>, Integer, Hash)> create_hub_agent_change_withdraw_with_http_info(id)

```ruby
begin
  # Withdraw an agent change nobody applied yet (pending or approved): it never runs.
  data, status_code, headers = api_instance.create_hub_agent_change_withdraw_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <HubAgentChangeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->create_hub_agent_change_withdraw_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**HubAgentChangeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_hub_agent_change

> <HubAgentChangeResponse> get_hub_agent_change(id)

One agent change: what it does, its status, the decision and, once applied, the route’s answer.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::HubApi.new
id = 'id_example' # String | 

begin
  # One agent change: what it does, its status, the decision and, once applied, the route’s answer.
  result = api_instance.get_hub_agent_change(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->get_hub_agent_change: #{e}"
end
```

#### Using the get_hub_agent_change_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<HubAgentChangeResponse>, Integer, Hash)> get_hub_agent_change_with_http_info(id)

```ruby
begin
  # One agent change: what it does, its status, the decision and, once applied, the route’s answer.
  data, status_code, headers = api_instance.get_hub_agent_change_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <HubAgentChangeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->get_hub_agent_change_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**HubAgentChangeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_hub_agent_guardrail

> <GetHubAgentGuardrailResponse> get_hub_agent_guardrail

The store’s agent guardrails: `maxDiscountPct` (the biggest discount an agent may stage), `offerFloorPct` (no price under this % of list), `maxBatchItems` (most items one change touches), `expiryHours` (how long a change waits for a decision). The seller sets them in the app.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::HubApi.new

begin
  # The store’s agent guardrails: `maxDiscountPct` (the biggest discount an agent may stage), `offerFloorPct` (no price under this % of list), `maxBatchItems` (most items one change touches), `expiryHours` (how long a change waits for a decision). The seller sets them in the app.
  result = api_instance.get_hub_agent_guardrail
  p result
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->get_hub_agent_guardrail: #{e}"
end
```

#### Using the get_hub_agent_guardrail_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetHubAgentGuardrailResponse>, Integer, Hash)> get_hub_agent_guardrail_with_http_info

```ruby
begin
  # The store’s agent guardrails: `maxDiscountPct` (the biggest discount an agent may stage), `offerFloorPct` (no price under this % of list), `maxBatchItems` (most items one change touches), `expiryHours` (how long a change waits for a decision). The seller sets them in the app.
  data, status_code, headers = api_instance.get_hub_agent_guardrail_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetHubAgentGuardrailResponse>
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->get_hub_agent_guardrail_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetHubAgentGuardrailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_hub_agent_changes

> <ListHubAgentChangesResponse> list_hub_agent_changes(opts)

The store’s agent changes, newest first: `status` open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; `page`, `pageSize` (≤ 100). This is the Hub’s attention queue for agents.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::HubApi.new
opts = {
  status: 'all', # String | open = pending + approved (default), all, or one status.
  page: 8.14, # Float | 
  page_size: 8.14 # Float | 
}

begin
  # The store’s agent changes, newest first: `status` open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; `page`, `pageSize` (≤ 100). This is the Hub’s attention queue for agents.
  result = api_instance.list_hub_agent_changes(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->list_hub_agent_changes: #{e}"
end
```

#### Using the list_hub_agent_changes_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListHubAgentChangesResponse>, Integer, Hash)> list_hub_agent_changes_with_http_info(opts)

```ruby
begin
  # The store’s agent changes, newest first: `status` open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; `page`, `pageSize` (≤ 100). This is the Hub’s attention queue for agents.
  data, status_code, headers = api_instance.list_hub_agent_changes_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListHubAgentChangesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling HubApi->list_hub_agent_changes_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | open &#x3D; pending + approved (default), all, or one status. | [optional] |
| **page** | **Float** |  | [optional] |
| **page_size** | **Float** |  | [optional] |

### Return type

**ListHubAgentChangesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

