# Crossly::DiscountsApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_automatic_discount**](DiscountsApi.md#create_automatic_discount) | **POST** /v1/automatic-discounts | Create an automatic discount. |
| [**create_automatic_discount_preview**](DiscountsApi.md#create_automatic_discount_preview) | **POST** /v1/automatic-discounts/preview | Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets. |
| [**create_discount_code**](DiscountsApi.md#create_discount_code) | **POST** /v1/discount-codes | Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking. |
| [**create_discount_code_generate**](DiscountsApi.md#create_discount_code_generate) | **POST** /v1/discount-codes/{id}/generate | Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits). |
| [**create_discount_code_pause_all**](DiscountsApi.md#create_discount_code_pause_all) | **POST** /v1/discount-codes/pause-all | Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed. |
| [**create_discount_code_status**](DiscountsApi.md#create_discount_code_status) | **POST** /v1/discount-codes/{id}/status | Pause, resume (active) or archive a discount code. |
| [**create_discount_gift_card**](DiscountsApi.md#create_discount_gift_card) | **POST** /v1/discounts/gift-cards | Issue a store gift card (no payment): &#x60;{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }&#x60;. The code is emailed to the recipient and redeems to credit at the store. |
| [**create_discount_gift_card_resend**](DiscountsApi.md#create_discount_gift_card_resend) | **POST** /v1/discounts/gift-cards/{id}/resend | Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working. |
| [**create_discount_gift_card_void**](DiscountsApi.md#create_discount_gift_card_void) | **POST** /v1/discounts/gift-cards/{id}/void | Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided. |
| [**create_discount_holder**](DiscountsApi.md#create_discount_holder) | **POST** /v1/discounts/holders | Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted). |
| [**create_discount_offer_rule_send_now**](DiscountsApi.md#create_discount_offer_rule_send_now) | **POST** /v1/discounts/offer-rules/send-now | Crossly shop: send a percent-off offer to the watchers of every watched live listing (or &#x60;listingIds&#x60;). |
| [**create_discount_sale**](DiscountsApi.md#create_discount_sale) | **POST** /v1/discounts/sales | Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor. |
| [**create_discount_sale_end**](DiscountsApi.md#create_discount_sale_end) | **POST** /v1/discounts/sales/{id}/end | End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot. |
| [**create_promo_rule**](DiscountsApi.md#create_promo_rule) | **POST** /v1/promo-rules | Create a store promo rule. |
| [**create_promo_rule_preview**](DiscountsApi.md#create_promo_rule_preview) | **POST** /v1/promo-rules/preview | Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply. |
| [**create_promo_rule_status**](DiscountsApi.md#create_promo_rule_status) | **POST** /v1/promo-rules/{id}/status | Pause, resume or archive a store promo rule. |
| [**delete_automatic_discount**](DiscountsApi.md#delete_automatic_discount) | **DELETE** /v1/automatic-discounts/{id} | Delete an automatic discount. |
| [**delete_discount_holder**](DiscountsApi.md#delete_discount_holder) | **DELETE** /v1/discounts/holders/{id} | Delete a Collection holders deal. Returns &#x60;{ ok }&#x60;. |
| [**delete_promo_rule**](DiscountsApi.md#delete_promo_rule) | **DELETE** /v1/promo-rules/{id} | Delete a store promo rule; carts stop getting it at once. |
| [**get_discount_code**](DiscountsApi.md#get_discount_code) | **GET** /v1/discount-codes/{id} | One discount code with its rules and usage. |
| [**get_discount_code_share**](DiscountsApi.md#get_discount_code_share) | **GET** /v1/discount-codes/{id}/share | The share link that pre-applies the code at checkout (the store page with ?code&#x3D;) and a QR code of it as a PNG data URL. |
| [**get_discount_gift_card_setting**](DiscountsApi.md#get_discount_gift_card_setting) | **GET** /v1/discounts/gift-cards/settings | The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null &#x3D; never). |
| [**get_discount_holder**](DiscountsApi.md#get_discount_holder) | **GET** /v1/discounts/holders/{id} | One Collection holders deal with its usage (uses, cents given). |
| [**get_discount_offer_rule**](DiscountsApi.md#get_discount_offer_rule) | **GET** /v1/discounts/offer-rules | Your \&quot;send offers to interested buyers\&quot; rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups. |
| [**get_promo_rule**](DiscountsApi.md#get_promo_rule) | **GET** /v1/promo-rules/{id} | One store promo rule. |
| [**list_automatic_discounts**](DiscountsApi.md#list_automatic_discounts) | **GET** /v1/automatic-discounts | Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule. |
| [**list_discount_code_redemptions**](DiscountsApi.md#list_discount_code_redemptions) | **GET** /v1/discount-codes/{id}/redemptions | A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first. |
| [**list_discount_codes**](DiscountsApi.md#list_discount_codes) | **GET** /v1/discount-codes | Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage. |
| [**list_discount_gift_cards**](DiscountsApi.md#list_discount_gift_cards) | **GET** /v1/discounts/gift-cards | The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with &#x60;meta.summary&#x60;: sold, issued, redeemed and the balance outstanding. Codes are never returned. |
| [**list_discount_holders**](DiscountsApi.md#list_discount_holders) | **GET** /v1/discounts/holders | The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits. |
| [**list_discount_offer_rule_activity**](DiscountsApi.md#list_discount_offer_rule_activity) | **GET** /v1/discounts/offer-rules/activity | Run history of the offer-rule workflows (&#x60;page&#x60;, &#x60;pageSize&#x60;). |
| [**list_discount_sales**](DiscountsApi.md#list_discount_sales) | **GET** /v1/discounts/sales | Your timed sales, newest first: live, scheduled or ended (&#x60;status&#x60; filters), with the workflow that runs each. |
| [**list_promo_rules**](DiscountsApi.md#list_promo_rules) | **GET** /v1/promo-rules | Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking. |
| [**update_automatic_discount**](DiscountsApi.md#update_automatic_discount) | **PUT** /v1/automatic-discounts/{id} | Replace an automatic discount. |
| [**update_discount_code**](DiscountsApi.md#update_discount_code) | **PATCH** /v1/discount-codes/{id} | Update a discount code. The code itself can be renamed only until it is first used. |
| [**update_discount_gift_card_setting**](DiscountsApi.md#update_discount_gift_card_setting) | **PUT** /v1/discounts/gift-cards/settings | Patch the store’s gift card settings: &#x60;{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }&#x60;. |
| [**update_discount_holder**](DiscountsApi.md#update_discount_holder) | **PUT** /v1/discounts/holders/{id} | Replace a Collection holders deal. |
| [**update_discount_offer_rule**](DiscountsApi.md#update_discount_offer_rule) | **PUT** /v1/discounts/offer-rules | Save the offer rules. |
| [**update_promo_rule**](DiscountsApi.md#update_promo_rule) | **PUT** /v1/promo-rules/{id} | Replace a store promo rule. |


## create_automatic_discount

> <CreateAutomaticDiscountResponse> create_automatic_discount(create_automatic_discount_request)

Create an automatic discount.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
create_automatic_discount_request = Crossly::CreateAutomaticDiscountRequest.new({name: 'name_example', kind: 'quantity', tiers: [Crossly::MinQtyPercentBps.new({min_qty: 3.56, percent_bps: 3.56})]}) # CreateAutomaticDiscountRequest | 

begin
  # Create an automatic discount.
  result = api_instance.create_automatic_discount(create_automatic_discount_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_automatic_discount: #{e}"
end
```

#### Using the create_automatic_discount_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateAutomaticDiscountResponse>, Integer, Hash)> create_automatic_discount_with_http_info(create_automatic_discount_request)

```ruby
begin
  # Create an automatic discount.
  data, status_code, headers = api_instance.create_automatic_discount_with_http_info(create_automatic_discount_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateAutomaticDiscountResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_automatic_discount_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_automatic_discount_request** | **CreateAutomaticDiscountRequest** |  |  |

### Return type

**CreateAutomaticDiscountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_automatic_discount_preview

> <CreateAutomaticDiscountPreviewResponse> create_automatic_discount_preview(create_automatic_discount_preview_request)

Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
create_automatic_discount_preview_request = Crossly::CreateAutomaticDiscountPreviewRequest.new({cart: [Crossly::CreateAutomaticDiscountPreviewRequestCart.new({platform_listing_id: 'platform_listing_id_example', quantity: 3.56})]}) # CreateAutomaticDiscountPreviewRequest | 

begin
  # Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.
  result = api_instance.create_automatic_discount_preview(create_automatic_discount_preview_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_automatic_discount_preview: #{e}"
end
```

#### Using the create_automatic_discount_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateAutomaticDiscountPreviewResponse>, Integer, Hash)> create_automatic_discount_preview_with_http_info(create_automatic_discount_preview_request)

```ruby
begin
  # Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.
  data, status_code, headers = api_instance.create_automatic_discount_preview_with_http_info(create_automatic_discount_preview_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateAutomaticDiscountPreviewResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_automatic_discount_preview_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_automatic_discount_preview_request** | **CreateAutomaticDiscountPreviewRequest** |  |  |

### Return type

**CreateAutomaticDiscountPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_discount_code

> <DiscountCodeResponse> create_discount_code(create_discount_code_request)

Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
create_discount_code_request = Crossly::CreateDiscountCodeRequest.new({code: 'code_example', kind: 'fixed'}) # CreateDiscountCodeRequest | 

begin
  # Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.
  result = api_instance.create_discount_code(create_discount_code_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_code: #{e}"
end
```

#### Using the create_discount_code_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DiscountCodeResponse>, Integer, Hash)> create_discount_code_with_http_info(create_discount_code_request)

```ruby
begin
  # Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.
  data, status_code, headers = api_instance.create_discount_code_with_http_info(create_discount_code_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DiscountCodeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_code_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_discount_code_request** | **CreateDiscountCodeRequest** |  |  |

### Return type

**DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_discount_code_generate

> <CreateDiscountCodeGenerateResponse> create_discount_code_generate(id, create_discount_code_generate_request)

Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 
create_discount_code_generate_request = Crossly::CreateDiscountCodeGenerateRequest.new({count: 3.56}) # CreateDiscountCodeGenerateRequest | 

begin
  # Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).
  result = api_instance.create_discount_code_generate(id, create_discount_code_generate_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_code_generate: #{e}"
end
```

#### Using the create_discount_code_generate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateDiscountCodeGenerateResponse>, Integer, Hash)> create_discount_code_generate_with_http_info(id, create_discount_code_generate_request)

```ruby
begin
  # Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).
  data, status_code, headers = api_instance.create_discount_code_generate_with_http_info(id, create_discount_code_generate_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateDiscountCodeGenerateResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_code_generate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_discount_code_generate_request** | **CreateDiscountCodeGenerateRequest** |  |  |

### Return type

**CreateDiscountCodeGenerateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_discount_code_pause_all

> <CreateDiscountCodePauseAllResponse> create_discount_code_pause_all(create_discount_code_pause_all_request)

Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
create_discount_code_pause_all_request = Crossly::CreateDiscountCodePauseAllRequest.new({paused: false}) # CreateDiscountCodePauseAllRequest | 

begin
  # Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.
  result = api_instance.create_discount_code_pause_all(create_discount_code_pause_all_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_code_pause_all: #{e}"
end
```

#### Using the create_discount_code_pause_all_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateDiscountCodePauseAllResponse>, Integer, Hash)> create_discount_code_pause_all_with_http_info(create_discount_code_pause_all_request)

```ruby
begin
  # Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.
  data, status_code, headers = api_instance.create_discount_code_pause_all_with_http_info(create_discount_code_pause_all_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateDiscountCodePauseAllResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_code_pause_all_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_discount_code_pause_all_request** | **CreateDiscountCodePauseAllRequest** |  |  |

### Return type

**CreateDiscountCodePauseAllResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_discount_code_status

> <DiscountCodeResponse> create_discount_code_status(id, create_promo_rule_status_request)

Pause, resume (active) or archive a discount code.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 
create_promo_rule_status_request = Crossly::CreatePromoRuleStatusRequest.new({status: 'active'}) # CreatePromoRuleStatusRequest | 

begin
  # Pause, resume (active) or archive a discount code.
  result = api_instance.create_discount_code_status(id, create_promo_rule_status_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_code_status: #{e}"
end
```

#### Using the create_discount_code_status_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DiscountCodeResponse>, Integer, Hash)> create_discount_code_status_with_http_info(id, create_promo_rule_status_request)

```ruby
begin
  # Pause, resume (active) or archive a discount code.
  data, status_code, headers = api_instance.create_discount_code_status_with_http_info(id, create_promo_rule_status_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DiscountCodeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_code_status_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_promo_rule_status_request** | **CreatePromoRuleStatusRequest** |  |  |

### Return type

**DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_discount_gift_card

> <DiscountGiftCardResponse> create_discount_gift_card

Issue a store gift card (no payment): `{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }`. The code is emailed to the recipient and redeems to credit at the store.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new

begin
  # Issue a store gift card (no payment): `{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }`. The code is emailed to the recipient and redeems to credit at the store.
  result = api_instance.create_discount_gift_card
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_gift_card: #{e}"
end
```

#### Using the create_discount_gift_card_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DiscountGiftCardResponse>, Integer, Hash)> create_discount_gift_card_with_http_info

```ruby
begin
  # Issue a store gift card (no payment): `{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }`. The code is emailed to the recipient and redeems to credit at the store.
  data, status_code, headers = api_instance.create_discount_gift_card_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DiscountGiftCardResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_gift_card_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_discount_gift_card_resend

> <DiscountGiftCardResponse> create_discount_gift_card_resend(id)

Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.
  result = api_instance.create_discount_gift_card_resend(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_gift_card_resend: #{e}"
end
```

#### Using the create_discount_gift_card_resend_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DiscountGiftCardResponse>, Integer, Hash)> create_discount_gift_card_resend_with_http_info(id)

```ruby
begin
  # Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.
  data, status_code, headers = api_instance.create_discount_gift_card_resend_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DiscountGiftCardResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_gift_card_resend_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_discount_gift_card_void

> <DiscountGiftCardResponse> create_discount_gift_card_void(id)

Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.
  result = api_instance.create_discount_gift_card_void(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_gift_card_void: #{e}"
end
```

#### Using the create_discount_gift_card_void_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DiscountGiftCardResponse>, Integer, Hash)> create_discount_gift_card_void_with_http_info(id)

```ruby
begin
  # Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.
  data, status_code, headers = api_instance.create_discount_gift_card_void_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DiscountGiftCardResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_gift_card_void_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_discount_holder

> <CreateDiscountHolderResponse> create_discount_holder

Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new

begin
  # Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).
  result = api_instance.create_discount_holder
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_holder: #{e}"
end
```

#### Using the create_discount_holder_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateDiscountHolderResponse>, Integer, Hash)> create_discount_holder_with_http_info

```ruby
begin
  # Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).
  data, status_code, headers = api_instance.create_discount_holder_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateDiscountHolderResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_holder_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_discount_offer_rule_send_now

> <CreateDiscountOfferRuleSendNowResponse> create_discount_offer_rule_send_now

Crossly shop: send a percent-off offer to the watchers of every watched live listing (or `listingIds`).

Body `{ percentOff (1-50), expiresInHours? (1-168, default 48), message?, listingIds? }`. A listing whose offer would be under the seller's offer floor is skipped (`skipped`).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new

begin
  # Crossly shop: send a percent-off offer to the watchers of every watched live listing (or `listingIds`).
  result = api_instance.create_discount_offer_rule_send_now
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_offer_rule_send_now: #{e}"
end
```

#### Using the create_discount_offer_rule_send_now_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateDiscountOfferRuleSendNowResponse>, Integer, Hash)> create_discount_offer_rule_send_now_with_http_info

```ruby
begin
  # Crossly shop: send a percent-off offer to the watchers of every watched live listing (or `listingIds`).
  data, status_code, headers = api_instance.create_discount_offer_rule_send_now_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateDiscountOfferRuleSendNowResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_offer_rule_send_now_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateDiscountOfferRuleSendNowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_discount_sale

> <CreateDiscountSaleResponse> create_discount_sale

Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.

Body `{ name, discountType: \"percent\" | \"fixed_price\", percentOff? (1-75), fixedPriceCents?, startsAt?, endsAt, platforms?, filter?: { tagsAny?, labelsAny?, category?, minAgeDays?, maxAgeDays? }, floorCents? }`. Runs the store's sale workflow once (`runId`); the sale appears in GET /v1/discounts/sales a moment later and its prices go back when it ends. Only marketplaces whose prices can be put back take part.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new

begin
  # Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.
  result = api_instance.create_discount_sale
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_sale: #{e}"
end
```

#### Using the create_discount_sale_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateDiscountSaleResponse>, Integer, Hash)> create_discount_sale_with_http_info

```ruby
begin
  # Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.
  data, status_code, headers = api_instance.create_discount_sale_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateDiscountSaleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_sale_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateDiscountSaleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_discount_sale_end

> <CreateDiscountSaleEndResponse> create_discount_sale_end(id)

End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 

begin
  # End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.
  result = api_instance.create_discount_sale_end(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_sale_end: #{e}"
end
```

#### Using the create_discount_sale_end_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateDiscountSaleEndResponse>, Integer, Hash)> create_discount_sale_end_with_http_info(id)

```ruby
begin
  # End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.
  data, status_code, headers = api_instance.create_discount_sale_end_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateDiscountSaleEndResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_discount_sale_end_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateDiscountSaleEndResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_promo_rule

> <PromoRuleResponse> create_promo_rule(create_promo_rule_request)

Create a store promo rule.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
create_promo_rule_request = Crossly::CreatePromoRuleRequest.new({name: 'name_example', kind: 'tiered_bundle', reward: Crossly::CreatePromoRuleRequestReward.new}) # CreatePromoRuleRequest | 

begin
  # Create a store promo rule.
  result = api_instance.create_promo_rule(create_promo_rule_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_promo_rule: #{e}"
end
```

#### Using the create_promo_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PromoRuleResponse>, Integer, Hash)> create_promo_rule_with_http_info(create_promo_rule_request)

```ruby
begin
  # Create a store promo rule.
  data, status_code, headers = api_instance.create_promo_rule_with_http_info(create_promo_rule_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PromoRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_promo_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_promo_rule_request** | **CreatePromoRuleRequest** |  |  |

### Return type

**PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_promo_rule_preview

> <CreatePromoRulePreviewResponse> create_promo_rule_preview(create_promo_rule_preview_request)

Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
create_promo_rule_preview_request = Crossly::CreatePromoRulePreviewRequest.new({cart: [Crossly::CreateAutomaticDiscountPreviewRequestCart.new({platform_listing_id: 'platform_listing_id_example', quantity: 3.56})]}) # CreatePromoRulePreviewRequest | 

begin
  # Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.
  result = api_instance.create_promo_rule_preview(create_promo_rule_preview_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_promo_rule_preview: #{e}"
end
```

#### Using the create_promo_rule_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreatePromoRulePreviewResponse>, Integer, Hash)> create_promo_rule_preview_with_http_info(create_promo_rule_preview_request)

```ruby
begin
  # Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.
  data, status_code, headers = api_instance.create_promo_rule_preview_with_http_info(create_promo_rule_preview_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreatePromoRulePreviewResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_promo_rule_preview_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_promo_rule_preview_request** | **CreatePromoRulePreviewRequest** |  |  |

### Return type

**CreatePromoRulePreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_promo_rule_status

> <PromoRuleResponse> create_promo_rule_status(id, create_promo_rule_status_request)

Pause, resume or archive a store promo rule.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 
create_promo_rule_status_request = Crossly::CreatePromoRuleStatusRequest.new({status: 'active'}) # CreatePromoRuleStatusRequest | 

begin
  # Pause, resume or archive a store promo rule.
  result = api_instance.create_promo_rule_status(id, create_promo_rule_status_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_promo_rule_status: #{e}"
end
```

#### Using the create_promo_rule_status_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PromoRuleResponse>, Integer, Hash)> create_promo_rule_status_with_http_info(id, create_promo_rule_status_request)

```ruby
begin
  # Pause, resume or archive a store promo rule.
  data, status_code, headers = api_instance.create_promo_rule_status_with_http_info(id, create_promo_rule_status_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PromoRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->create_promo_rule_status_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_promo_rule_status_request** | **CreatePromoRuleStatusRequest** |  |  |

### Return type

**PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_automatic_discount

> <DeleteLiveClipResponse> delete_automatic_discount(id)

Delete an automatic discount.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 

begin
  # Delete an automatic discount.
  result = api_instance.delete_automatic_discount(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->delete_automatic_discount: #{e}"
end
```

#### Using the delete_automatic_discount_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_automatic_discount_with_http_info(id)

```ruby
begin
  # Delete an automatic discount.
  data, status_code, headers = api_instance.delete_automatic_discount_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->delete_automatic_discount_with_http_info: #{e}"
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


## delete_discount_holder

> <OkResponse> delete_discount_holder(id)

Delete a Collection holders deal. Returns `{ ok }`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Delete a Collection holders deal. Returns `{ ok }`.
  result = api_instance.delete_discount_holder(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->delete_discount_holder: #{e}"
end
```

#### Using the delete_discount_holder_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OkResponse>, Integer, Hash)> delete_discount_holder_with_http_info(id)

```ruby
begin
  # Delete a Collection holders deal. Returns `{ ok }`.
  data, status_code, headers = api_instance.delete_discount_holder_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->delete_discount_holder_with_http_info: #{e}"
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


## delete_promo_rule

> <DeleteLiveClipResponse> delete_promo_rule(id)

Delete a store promo rule; carts stop getting it at once.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 

begin
  # Delete a store promo rule; carts stop getting it at once.
  result = api_instance.delete_promo_rule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->delete_promo_rule: #{e}"
end
```

#### Using the delete_promo_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_promo_rule_with_http_info(id)

```ruby
begin
  # Delete a store promo rule; carts stop getting it at once.
  data, status_code, headers = api_instance.delete_promo_rule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->delete_promo_rule_with_http_info: #{e}"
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


## get_discount_code

> <GetDiscountCodeResponse> get_discount_code(id)

One discount code with its rules and usage.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 

begin
  # One discount code with its rules and usage.
  result = api_instance.get_discount_code(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_discount_code: #{e}"
end
```

#### Using the get_discount_code_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetDiscountCodeResponse>, Integer, Hash)> get_discount_code_with_http_info(id)

```ruby
begin
  # One discount code with its rules and usage.
  data, status_code, headers = api_instance.get_discount_code_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetDiscountCodeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_discount_code_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetDiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_discount_code_share

> <GetDiscountCodeShareResponse> get_discount_code_share(id)

The share link that pre-applies the code at checkout (the store page with ?code=) and a QR code of it as a PNG data URL.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 

begin
  # The share link that pre-applies the code at checkout (the store page with ?code=) and a QR code of it as a PNG data URL.
  result = api_instance.get_discount_code_share(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_discount_code_share: #{e}"
end
```

#### Using the get_discount_code_share_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetDiscountCodeShareResponse>, Integer, Hash)> get_discount_code_share_with_http_info(id)

```ruby
begin
  # The share link that pre-applies the code at checkout (the store page with ?code=) and a QR code of it as a PNG data URL.
  data, status_code, headers = api_instance.get_discount_code_share_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetDiscountCodeShareResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_discount_code_share_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetDiscountCodeShareResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_discount_gift_card_setting

> <GetDiscountGiftCardSettingResponse> get_discount_gift_card_setting

The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null = never).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new

begin
  # The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null = never).
  result = api_instance.get_discount_gift_card_setting
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_discount_gift_card_setting: #{e}"
end
```

#### Using the get_discount_gift_card_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetDiscountGiftCardSettingResponse>, Integer, Hash)> get_discount_gift_card_setting_with_http_info

```ruby
begin
  # The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null = never).
  data, status_code, headers = api_instance.get_discount_gift_card_setting_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetDiscountGiftCardSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_discount_gift_card_setting_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetDiscountGiftCardSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_discount_holder

> <GetDiscountHolderResponse> get_discount_holder(id)

One Collection holders deal with its usage (uses, cents given).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # One Collection holders deal with its usage (uses, cents given).
  result = api_instance.get_discount_holder(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_discount_holder: #{e}"
end
```

#### Using the get_discount_holder_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetDiscountHolderResponse>, Integer, Hash)> get_discount_holder_with_http_info(id)

```ruby
begin
  # One Collection holders deal with its usage (uses, cents given).
  data, status_code, headers = api_instance.get_discount_holder_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetDiscountHolderResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_discount_holder_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_discount_offer_rule

> <GetDiscountOfferRuleResponse> get_discount_offer_rule

Your \"send offers to interested buyers\" rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new

begin
  # Your \"send offers to interested buyers\" rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.
  result = api_instance.get_discount_offer_rule
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_discount_offer_rule: #{e}"
end
```

#### Using the get_discount_offer_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetDiscountOfferRuleResponse>, Integer, Hash)> get_discount_offer_rule_with_http_info

```ruby
begin
  # Your \"send offers to interested buyers\" rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.
  data, status_code, headers = api_instance.get_discount_offer_rule_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetDiscountOfferRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_discount_offer_rule_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetDiscountOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_promo_rule

> <PromoRuleResponse> get_promo_rule(id)

One store promo rule.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 

begin
  # One store promo rule.
  result = api_instance.get_promo_rule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_promo_rule: #{e}"
end
```

#### Using the get_promo_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PromoRuleResponse>, Integer, Hash)> get_promo_rule_with_http_info(id)

```ruby
begin
  # One store promo rule.
  data, status_code, headers = api_instance.get_promo_rule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PromoRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->get_promo_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_automatic_discounts

> <ListAutomaticDiscountsResponse> list_automatic_discounts(opts)

Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
opts = {
  q: 'q_example', # String | 
  status: 'status_example', # String | 
  page: 8.14, # Float | 
  page_size: 8.14 # Float | 
}

begin
  # Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.
  result = api_instance.list_automatic_discounts(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_automatic_discounts: #{e}"
end
```

#### Using the list_automatic_discounts_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListAutomaticDiscountsResponse>, Integer, Hash)> list_automatic_discounts_with_http_info(opts)

```ruby
begin
  # Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.
  data, status_code, headers = api_instance.list_automatic_discounts_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListAutomaticDiscountsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_automatic_discounts_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **q** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **page** | **Float** |  | [optional] |
| **page_size** | **Float** |  | [optional] |

### Return type

**ListAutomaticDiscountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_discount_code_redemptions

> <ListDiscountCodeRedemptionsResponse> list_discount_code_redemptions(id, opts)

A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 
opts = {
  limit: 8.14, # Float | 
  offset: 8.14 # Float | 
}

begin
  # A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.
  result = api_instance.list_discount_code_redemptions(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_code_redemptions: #{e}"
end
```

#### Using the list_discount_code_redemptions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListDiscountCodeRedemptionsResponse>, Integer, Hash)> list_discount_code_redemptions_with_http_info(id, opts)

```ruby
begin
  # A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.
  data, status_code, headers = api_instance.list_discount_code_redemptions_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListDiscountCodeRedemptionsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_code_redemptions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **limit** | **Float** |  | [optional] |
| **offset** | **Float** |  | [optional] |

### Return type

**ListDiscountCodeRedemptionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_discount_codes

> <ListDiscountCodesResponse> list_discount_codes(opts)

Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
opts = {
  q: 'q_example', # String | 
  status: 'status_example', # String | 
  page: 8.14, # Float | 
  page_size: 8.14 # Float | 
}

begin
  # Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.
  result = api_instance.list_discount_codes(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_codes: #{e}"
end
```

#### Using the list_discount_codes_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListDiscountCodesResponse>, Integer, Hash)> list_discount_codes_with_http_info(opts)

```ruby
begin
  # Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.
  data, status_code, headers = api_instance.list_discount_codes_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListDiscountCodesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_codes_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **q** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **page** | **Float** |  | [optional] |
| **page_size** | **Float** |  | [optional] |

### Return type

**ListDiscountCodesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_discount_gift_cards

> <ListDiscountGiftCardsResponse> list_discount_gift_cards

The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with `meta.summary`: sold, issued, redeemed and the balance outstanding. Codes are never returned.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new

begin
  # The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with `meta.summary`: sold, issued, redeemed and the balance outstanding. Codes are never returned.
  result = api_instance.list_discount_gift_cards
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_gift_cards: #{e}"
end
```

#### Using the list_discount_gift_cards_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListDiscountGiftCardsResponse>, Integer, Hash)> list_discount_gift_cards_with_http_info

```ruby
begin
  # The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with `meta.summary`: sold, issued, redeemed and the balance outstanding. Codes are never returned.
  data, status_code, headers = api_instance.list_discount_gift_cards_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListDiscountGiftCardsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_gift_cards_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListDiscountGiftCardsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_discount_holders

> <ListDiscountHoldersResponse> list_discount_holders(opts)

The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
opts = {
  q: 'q_example', # String | 
  status: 'status_example', # String | 
  page: 8.14, # Float | 
  page_size: 8.14 # Float | 
}

begin
  # The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.
  result = api_instance.list_discount_holders(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_holders: #{e}"
end
```

#### Using the list_discount_holders_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListDiscountHoldersResponse>, Integer, Hash)> list_discount_holders_with_http_info(opts)

```ruby
begin
  # The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.
  data, status_code, headers = api_instance.list_discount_holders_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListDiscountHoldersResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_holders_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **q** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **page** | **Float** |  | [optional] |
| **page_size** | **Float** |  | [optional] |

### Return type

**ListDiscountHoldersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_discount_offer_rule_activity

> <ListWorkflowRunsResponse> list_discount_offer_rule_activity

Run history of the offer-rule workflows (`page`, `pageSize`).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new

begin
  # Run history of the offer-rule workflows (`page`, `pageSize`).
  result = api_instance.list_discount_offer_rule_activity
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_offer_rule_activity: #{e}"
end
```

#### Using the list_discount_offer_rule_activity_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListWorkflowRunsResponse>, Integer, Hash)> list_discount_offer_rule_activity_with_http_info

```ruby
begin
  # Run history of the offer-rule workflows (`page`, `pageSize`).
  data, status_code, headers = api_instance.list_discount_offer_rule_activity_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListWorkflowRunsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_offer_rule_activity_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListWorkflowRunsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_discount_sales

> <ListDiscountSalesResponse> list_discount_sales(opts)

Your timed sales, newest first: live, scheduled or ended (`status` filters), with the workflow that runs each.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
opts = {
  status: 'live' # String | 
}

begin
  # Your timed sales, newest first: live, scheduled or ended (`status` filters), with the workflow that runs each.
  result = api_instance.list_discount_sales(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_sales: #{e}"
end
```

#### Using the list_discount_sales_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListDiscountSalesResponse>, Integer, Hash)> list_discount_sales_with_http_info(opts)

```ruby
begin
  # Your timed sales, newest first: live, scheduled or ended (`status` filters), with the workflow that runs each.
  data, status_code, headers = api_instance.list_discount_sales_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListDiscountSalesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_discount_sales_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** |  | [optional] |

### Return type

**ListDiscountSalesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_promo_rules

> <ListPromoRulesResponse> list_promo_rules(opts)

Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
opts = {
  archived: true # Boolean | 
}

begin
  # Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.
  result = api_instance.list_promo_rules(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_promo_rules: #{e}"
end
```

#### Using the list_promo_rules_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListPromoRulesResponse>, Integer, Hash)> list_promo_rules_with_http_info(opts)

```ruby
begin
  # Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.
  data, status_code, headers = api_instance.list_promo_rules_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListPromoRulesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->list_promo_rules_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **archived** | **Boolean** |  | [optional] |

### Return type

**ListPromoRulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_automatic_discount

> <CreateAutomaticDiscountResponse> update_automatic_discount(id, create_automatic_discount_request)

Replace an automatic discount.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 
create_automatic_discount_request = Crossly::CreateAutomaticDiscountRequest.new({name: 'name_example', kind: 'quantity', tiers: [Crossly::MinQtyPercentBps.new({min_qty: 3.56, percent_bps: 3.56})]}) # CreateAutomaticDiscountRequest | 

begin
  # Replace an automatic discount.
  result = api_instance.update_automatic_discount(id, create_automatic_discount_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_automatic_discount: #{e}"
end
```

#### Using the update_automatic_discount_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateAutomaticDiscountResponse>, Integer, Hash)> update_automatic_discount_with_http_info(id, create_automatic_discount_request)

```ruby
begin
  # Replace an automatic discount.
  data, status_code, headers = api_instance.update_automatic_discount_with_http_info(id, create_automatic_discount_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateAutomaticDiscountResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_automatic_discount_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_automatic_discount_request** | **CreateAutomaticDiscountRequest** |  |  |

### Return type

**CreateAutomaticDiscountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_discount_code

> <DiscountCodeResponse> update_discount_code(id, update_discount_code_request)

Update a discount code. The code itself can be renamed only until it is first used.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 
update_discount_code_request = Crossly::UpdateDiscountCodeRequest.new # UpdateDiscountCodeRequest | 

begin
  # Update a discount code. The code itself can be renamed only until it is first used.
  result = api_instance.update_discount_code(id, update_discount_code_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_discount_code: #{e}"
end
```

#### Using the update_discount_code_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DiscountCodeResponse>, Integer, Hash)> update_discount_code_with_http_info(id, update_discount_code_request)

```ruby
begin
  # Update a discount code. The code itself can be renamed only until it is first used.
  data, status_code, headers = api_instance.update_discount_code_with_http_info(id, update_discount_code_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DiscountCodeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_discount_code_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_discount_code_request** | **UpdateDiscountCodeRequest** |  |  |

### Return type

**DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_discount_gift_card_setting

> <GetDiscountGiftCardSettingResponse> update_discount_gift_card_setting

Patch the store’s gift card settings: `{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new

begin
  # Patch the store’s gift card settings: `{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }`.
  result = api_instance.update_discount_gift_card_setting
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_discount_gift_card_setting: #{e}"
end
```

#### Using the update_discount_gift_card_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetDiscountGiftCardSettingResponse>, Integer, Hash)> update_discount_gift_card_setting_with_http_info

```ruby
begin
  # Patch the store’s gift card settings: `{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }`.
  data, status_code, headers = api_instance.update_discount_gift_card_setting_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetDiscountGiftCardSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_discount_gift_card_setting_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetDiscountGiftCardSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_discount_holder

> <CreateDiscountHolderResponse> update_discount_holder(id)

Replace a Collection holders deal.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Replace a Collection holders deal.
  result = api_instance.update_discount_holder(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_discount_holder: #{e}"
end
```

#### Using the update_discount_holder_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateDiscountHolderResponse>, Integer, Hash)> update_discount_holder_with_http_info(id)

```ruby
begin
  # Replace a Collection holders deal.
  data, status_code, headers = api_instance.update_discount_holder_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateDiscountHolderResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_discount_holder_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_discount_offer_rule

> <GetDiscountOfferRuleResponse> update_discount_offer_rule

Save the offer rules.

Body `{ bands: [{ minCents, maxCents|null, percentOff }], exclusions?: { nwt?, categories?, listedUnderHours?, labels?, skus? }, platforms: [{ platform, enabled, minPercent? }], followUps?: [{ afterDays, extraPercent }] (up to 2, within 7 days), minInterested? }`. Each marketplace's own minimum applies (Poshmark and Mercari 10%, eBay 5% to 50%, Crossly 1% to 50%); no offer goes under the seller's offer floor (net payout floor and break-even). Saved as one workflow per marketplace, active when enabled; their runs are in Automation run history.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new

begin
  # Save the offer rules.
  result = api_instance.update_discount_offer_rule
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_discount_offer_rule: #{e}"
end
```

#### Using the update_discount_offer_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetDiscountOfferRuleResponse>, Integer, Hash)> update_discount_offer_rule_with_http_info

```ruby
begin
  # Save the offer rules.
  data, status_code, headers = api_instance.update_discount_offer_rule_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetDiscountOfferRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_discount_offer_rule_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetDiscountOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_promo_rule

> <PromoRuleResponse> update_promo_rule(id, create_promo_rule_request)

Replace a store promo rule.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::DiscountsApi.new
id = 'id_example' # String | 
create_promo_rule_request = Crossly::CreatePromoRuleRequest.new({name: 'name_example', kind: 'tiered_bundle', reward: Crossly::CreatePromoRuleRequestReward.new}) # CreatePromoRuleRequest | 

begin
  # Replace a store promo rule.
  result = api_instance.update_promo_rule(id, create_promo_rule_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_promo_rule: #{e}"
end
```

#### Using the update_promo_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PromoRuleResponse>, Integer, Hash)> update_promo_rule_with_http_info(id, create_promo_rule_request)

```ruby
begin
  # Replace a store promo rule.
  data, status_code, headers = api_instance.update_promo_rule_with_http_info(id, create_promo_rule_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PromoRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling DiscountsApi->update_promo_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_promo_rule_request** | **CreatePromoRuleRequest** |  |  |

### Return type

**PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

