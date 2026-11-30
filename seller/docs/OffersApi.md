# Crossly::OffersApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_offer_respond**](OffersApi.md#create_offer_respond) | **POST** /v1/offers/{id}/respond | Accept, decline, or counter a buyer offer on a Crossly marketplace listing. The response carries floorCents and floorSource (listing | item | break_even | null): your floor for that listing, null for a bundle. |
| [**create_offer_rule**](OffersApi.md#create_offer_rule) | **POST** /v1/offer-rules | Make offer rules for a marketplace. |
| [**create_offer_rule_copy**](OffersApi.md#create_offer_rule_copy) | **POST** /v1/offer-rules/{id}/copy | Copy offer rules to other marketplaces. |
| [**delete_offer_rule**](OffersApi.md#delete_offer_rule) | **DELETE** /v1/offer-rules/{id} | Remove offer rules. Their past runs stay in the workflow history. |
| [**get_listing_offer_floor**](OffersApi.md#get_listing_offer_floor) | **GET** /v1/listings/{id}/offer-floor | The lowest price an offer may be accepted or countered at for this listing on a platform: grossCents, origin (listing | item | break_even | null), text, and the same as floorCents + floorSource. |
| [**get_offer**](OffersApi.md#get_offer) | **GET** /v1/offers | List buyer offers on your Crossly marketplace listings, including bundles. |
| [**get_offer_rule**](OffersApi.md#get_offer_rule) | **GET** /v1/offer-rules/{id} | One offer rule set. |
| [**list_offer_rule_activity**](OffersApi.md#list_offer_rule_activity) | **GET** /v1/offer-rules/activity | What the offer rules did, newest first: one row per like or watch, with the offer sent or why it was skipped. |
| [**list_offer_rules**](OffersApi.md#list_offer_rules) | **GET** /v1/offer-rules | List offer rules: one rule set per marketplace with its price bands, exclusions, delay and follow-ups. |
| [**update_offer_rule**](OffersApi.md#update_offer_rule) | **PATCH** /v1/offer-rules/{id} | Change offer rules (name, the whole config) or turn them on / off with &#x60;active&#x60;. |


## create_offer_respond

> <CreateOfferRespondResponse> create_offer_respond(id, create_offer_respond_request)

Accept, decline, or counter a buyer offer on a Crossly marketplace listing. The response carries floorCents and floorSource (listing | item | break_even | null): your floor for that listing, null for a bundle.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::OffersApi.new
id = 'id_example' # String | Offer UUID.
create_offer_respond_request = Crossly::CreateOfferRespondRequest.new({action: 'accept'}) # CreateOfferRespondRequest | 

begin
  # Accept, decline, or counter a buyer offer on a Crossly marketplace listing. The response carries floorCents and floorSource (listing | item | break_even | null): your floor for that listing, null for a bundle.
  result = api_instance.create_offer_respond(id, create_offer_respond_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->create_offer_respond: #{e}"
end
```

#### Using the create_offer_respond_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateOfferRespondResponse>, Integer, Hash)> create_offer_respond_with_http_info(id, create_offer_respond_request)

```ruby
begin
  # Accept, decline, or counter a buyer offer on a Crossly marketplace listing. The response carries floorCents and floorSource (listing | item | break_even | null): your floor for that listing, null for a bundle.
  data, status_code, headers = api_instance.create_offer_respond_with_http_info(id, create_offer_respond_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateOfferRespondResponse>
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->create_offer_respond_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Offer UUID. |  |
| **create_offer_respond_request** | **CreateOfferRespondRequest** |  |  |

### Return type

**CreateOfferRespondResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_offer_rule

> <CreateOfferRuleResponse> create_offer_rule(opts)

Make offer rules for a marketplace.

Bands are price ranges in cents (`toCents` exclusive, null = unlimited on the last band) with a discount each; `basis` \"original\" prices the band and the offer off the listing's first recorded price. Every offer respects the seller's offer floor. 400 with the reason when bands overlap, a follow-up comes sooner than the marketplace allows or the total discount is too deep; 409 `offer_rule_set_exists` when the marketplace already has rules in this store; 402 at the plan's automation limit.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::OffersApi.new
opts = {
  create_offer_rule_request: Crossly::CreateOfferRuleRequest.new({platform: 'platform_example', config: Crossly::CreateOfferRuleRequestConfig.new({bands: [Crossly::CreateOfferRuleRequestConfigBands.new({from_cents: 3.56, to_cents: 3.56, discount_percent: 3.56})]})}) # CreateOfferRuleRequest | 
}

begin
  # Make offer rules for a marketplace.
  result = api_instance.create_offer_rule(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->create_offer_rule: #{e}"
end
```

#### Using the create_offer_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateOfferRuleResponse>, Integer, Hash)> create_offer_rule_with_http_info(opts)

```ruby
begin
  # Make offer rules for a marketplace.
  data, status_code, headers = api_instance.create_offer_rule_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateOfferRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->create_offer_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_offer_rule_request** | **CreateOfferRuleRequest** |  | [optional] |

### Return type

**CreateOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_offer_rule_copy

> <CreateOfferRuleCopyResponse> create_offer_rule_copy(id, opts)

Copy offer rules to other marketplaces.

Each platform reports `created` (new rules, off), `updated` (with overwrite), `exists`, `unsupported` or `invalid` (with the reason: e.g. a follow-up sooner than that marketplace allows).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::OffersApi.new
id = 'id_example' # String | 
opts = {
  create_offer_rule_copy_request: Crossly::CreateOfferRuleCopyRequest.new({platforms: ['platforms_example']}) # CreateOfferRuleCopyRequest | 
}

begin
  # Copy offer rules to other marketplaces.
  result = api_instance.create_offer_rule_copy(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->create_offer_rule_copy: #{e}"
end
```

#### Using the create_offer_rule_copy_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateOfferRuleCopyResponse>, Integer, Hash)> create_offer_rule_copy_with_http_info(id, opts)

```ruby
begin
  # Copy offer rules to other marketplaces.
  data, status_code, headers = api_instance.create_offer_rule_copy_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateOfferRuleCopyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->create_offer_rule_copy_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_offer_rule_copy_request** | **CreateOfferRuleCopyRequest** |  | [optional] |

### Return type

**CreateOfferRuleCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_offer_rule

> <DeleteStoryResponse> delete_offer_rule(id)

Remove offer rules. Their past runs stay in the workflow history.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::OffersApi.new
id = 'id_example' # String | 

begin
  # Remove offer rules. Their past runs stay in the workflow history.
  result = api_instance.delete_offer_rule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->delete_offer_rule: #{e}"
end
```

#### Using the delete_offer_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteStoryResponse>, Integer, Hash)> delete_offer_rule_with_http_info(id)

```ruby
begin
  # Remove offer rules. Their past runs stay in the workflow history.
  data, status_code, headers = api_instance.delete_offer_rule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteStoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->delete_offer_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DeleteStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_offer_floor

> <GetListingOfferFloorResponse> get_listing_offer_floor(platform, id)

The lowest price an offer may be accepted or countered at for this listing on a platform: grossCents, origin (listing | item | break_even | null), text, and the same as floorCents + floorSource.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::OffersApi.new
platform = 'platform_example' # String | 
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # The lowest price an offer may be accepted or countered at for this listing on a platform: grossCents, origin (listing | item | break_even | null), text, and the same as floorCents + floorSource.
  result = api_instance.get_listing_offer_floor(platform, id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->get_listing_offer_floor: #{e}"
end
```

#### Using the get_listing_offer_floor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingOfferFloorResponse>, Integer, Hash)> get_listing_offer_floor_with_http_info(platform, id)

```ruby
begin
  # The lowest price an offer may be accepted or countered at for this listing on a platform: grossCents, origin (listing | item | break_even | null), text, and the same as floorCents + floorSource.
  data, status_code, headers = api_instance.get_listing_offer_floor_with_http_info(platform, id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingOfferFloorResponse>
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->get_listing_offer_floor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **platform** | **String** |  |  |
| **id** | **String** |  |  |

### Return type

**GetListingOfferFloorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_offer

> <GetOfferResponse> get_offer(opts)

List buyer offers on your Crossly marketplace listings, including bundles.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::OffersApi.new
opts = {
  status: 'pending', # String | Filter to one status. Omit for all.
  limit: 56 # Integer | 
}

begin
  # List buyer offers on your Crossly marketplace listings, including bundles.
  result = api_instance.get_offer(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->get_offer: #{e}"
end
```

#### Using the get_offer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetOfferResponse>, Integer, Hash)> get_offer_with_http_info(opts)

```ruby
begin
  # List buyer offers on your Crossly marketplace listings, including bundles.
  data, status_code, headers = api_instance.get_offer_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetOfferResponse>
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->get_offer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | Filter to one status. Omit for all. | [optional] |
| **limit** | **Integer** |  | [optional][default to 50] |

### Return type

**GetOfferResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_offer_rule

> <GetOfferRuleResponse> get_offer_rule(id)

One offer rule set.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::OffersApi.new
id = 'id_example' # String | 

begin
  # One offer rule set.
  result = api_instance.get_offer_rule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->get_offer_rule: #{e}"
end
```

#### Using the get_offer_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetOfferRuleResponse>, Integer, Hash)> get_offer_rule_with_http_info(id)

```ruby
begin
  # One offer rule set.
  data, status_code, headers = api_instance.get_offer_rule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetOfferRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->get_offer_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_offer_rule_activity

> <ListOfferRuleActivityResponse> list_offer_rule_activity(opts)

What the offer rules did, newest first: one row per like or watch, with the offer sent or why it was skipped.

`outcome` is sent, skipped, waiting or failed; `step` names the check that decided it and `reason` says why in plain words (an excluded condition, outside every band, under the floor, offered recently…).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::OffersApi.new
opts = {
  rule_set_id: 'rule_set_id_example', # String | 
  limit: 8.14 # Float | 
}

begin
  # What the offer rules did, newest first: one row per like or watch, with the offer sent or why it was skipped.
  result = api_instance.list_offer_rule_activity(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->list_offer_rule_activity: #{e}"
end
```

#### Using the list_offer_rule_activity_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListOfferRuleActivityResponse>, Integer, Hash)> list_offer_rule_activity_with_http_info(opts)

```ruby
begin
  # What the offer rules did, newest first: one row per like or watch, with the offer sent or why it was skipped.
  data, status_code, headers = api_instance.list_offer_rule_activity_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListOfferRuleActivityResponse>
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->list_offer_rule_activity_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **rule_set_id** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |

### Return type

**ListOfferRuleActivityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_offer_rules

> <ListOfferRulesResponse> list_offer_rules

List offer rules: one rule set per marketplace with its price bands, exclusions, delay and follow-ups.

`active` is the rule set's workflow switch. `meta.platforms` lists the marketplaces a rule set can be made for, who it offers to there (`likers` or `watchers`), the shortest follow-up gap and the deepest total discount.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::OffersApi.new

begin
  # List offer rules: one rule set per marketplace with its price bands, exclusions, delay and follow-ups.
  result = api_instance.list_offer_rules
  p result
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->list_offer_rules: #{e}"
end
```

#### Using the list_offer_rules_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListOfferRulesResponse>, Integer, Hash)> list_offer_rules_with_http_info

```ruby
begin
  # List offer rules: one rule set per marketplace with its price bands, exclusions, delay and follow-ups.
  data, status_code, headers = api_instance.list_offer_rules_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListOfferRulesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->list_offer_rules_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListOfferRulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_offer_rule

> <CreateOfferRuleResponse> update_offer_rule(id, opts)

Change offer rules (name, the whole config) or turn them on / off with `active`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::OffersApi.new
id = 'id_example' # String | 
opts = {
  update_offer_rule_request: Crossly::UpdateOfferRuleRequest.new # UpdateOfferRuleRequest | 
}

begin
  # Change offer rules (name, the whole config) or turn them on / off with `active`.
  result = api_instance.update_offer_rule(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->update_offer_rule: #{e}"
end
```

#### Using the update_offer_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateOfferRuleResponse>, Integer, Hash)> update_offer_rule_with_http_info(id, opts)

```ruby
begin
  # Change offer rules (name, the whole config) or turn them on / off with `active`.
  data, status_code, headers = api_instance.update_offer_rule_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateOfferRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling OffersApi->update_offer_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_offer_rule_request** | **UpdateOfferRuleRequest** |  | [optional] |

### Return type

**CreateOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

