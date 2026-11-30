# Crossly::CustomDataApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_custom_channel**](CustomDataApi.md#create_custom_channel) | **POST** /v1/custom-channels | Add a custom channel to the store: name, an optional chip colour (#rrggbb) and an optional URL template with {sku} / {listing_id} that pre-fills each listing’s link there. |
| [**create_custom_field**](CustomDataApi.md#create_custom_field) | **POST** /v1/custom-fields | Add a custom listing field to the store: key (lowercase, e.g. lot_number; fixed once made), label, type (text, number, select, date), the choices of a select, and whether the listings grid shows it. |
| [**delete_custom_channel**](CustomDataApi.md#delete_custom_channel) | **DELETE** /v1/custom-channels/{id} | Remove a custom channel. Listings’ live and ended rows on it go; sold rows stay as sale history. |
| [**delete_custom_field**](CustomDataApi.md#delete_custom_field) | **DELETE** /v1/custom-fields/{id} | Remove a custom field and every listing’s value of it. |
| [**get_custom_channel**](CustomDataApi.md#get_custom_channel) | **GET** /v1/custom-channels/{id} | Get one custom channel of the store. |
| [**get_custom_field**](CustomDataApi.md#get_custom_field) | **GET** /v1/custom-fields/{id} | Get one custom listing field of the store. |
| [**get_listing_custom_data**](CustomDataApi.md#get_listing_custom_data) | **GET** /v1/listings/{id}/custom-data | A listing&#39;s custom data: its status on each of its store&#39;s custom channels (null &#x3D; not on it) and its custom field values by key. |
| [**list_custom_channels**](CustomDataApi.md#list_custom_channels) | **GET** /v1/custom-channels | List the store&#39;s custom channels: marketplaces Crossly has no integration for (Amazon, a consignment shop) whose listing status the seller sets by hand. Each carries its &#x60;custom:&lt;id&gt;&#x60; platform key. |
| [**list_custom_fields**](CustomDataApi.md#list_custom_fields) | **GET** /v1/custom-fields | List the store&#39;s custom listing fields in form order: key (the &#x60;cf&#x60; filter and CSV column name), label, type (text, number, select, date), the choices of a select and whether the listings grid shows it. |
| [**update_custom_channel**](CustomDataApi.md#update_custom_channel) | **PATCH** /v1/custom-channels/{id} | Rename a custom channel or change its colour or URL template. |
| [**update_custom_field**](CustomDataApi.md#update_custom_field) | **PATCH** /v1/custom-fields/{id} | Change a custom field’s label, choices (a removed choice is cleared from listings), grid column or order. |
| [**update_listing_custom_channel**](CustomDataApi.md#update_listing_custom_channel) | **PUT** /v1/listings/{id}/custom-channels/{channelId} | Mark a listing listed, sold or ended on a custom channel, with its link and price there. The first sold records a manual sale of one unit, which ends the item on every other marketplace. |
| [**update_listing_custom_field**](CustomDataApi.md#update_listing_custom_field) | **PUT** /v1/listings/{id}/custom-fields | Set a listing&#39;s custom field values by key; null or an empty string clears one. Keys not sent are kept. |


## create_custom_channel

> <CustomChannelResponse> create_custom_channel

Add a custom channel to the store: name, an optional chip colour (#rrggbb) and an optional URL template with {sku} / {listing_id} that pre-fills each listing’s link there.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new

begin
  # Add a custom channel to the store: name, an optional chip colour (#rrggbb) and an optional URL template with {sku} / {listing_id} that pre-fills each listing’s link there.
  result = api_instance.create_custom_channel
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->create_custom_channel: #{e}"
end
```

#### Using the create_custom_channel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomChannelResponse>, Integer, Hash)> create_custom_channel_with_http_info

```ruby
begin
  # Add a custom channel to the store: name, an optional chip colour (#rrggbb) and an optional URL template with {sku} / {listing_id} that pre-fills each listing’s link there.
  data, status_code, headers = api_instance.create_custom_channel_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomChannelResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->create_custom_channel_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CustomChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_custom_field

> <CustomFieldResponse> create_custom_field

Add a custom listing field to the store: key (lowercase, e.g. lot_number; fixed once made), label, type (text, number, select, date), the choices of a select, and whether the listings grid shows it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new

begin
  # Add a custom listing field to the store: key (lowercase, e.g. lot_number; fixed once made), label, type (text, number, select, date), the choices of a select, and whether the listings grid shows it.
  result = api_instance.create_custom_field
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->create_custom_field: #{e}"
end
```

#### Using the create_custom_field_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomFieldResponse>, Integer, Hash)> create_custom_field_with_http_info

```ruby
begin
  # Add a custom listing field to the store: key (lowercase, e.g. lot_number; fixed once made), label, type (text, number, select, date), the choices of a select, and whether the listings grid shows it.
  data, status_code, headers = api_instance.create_custom_field_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomFieldResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->create_custom_field_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CustomFieldResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_custom_channel

> <DeleteCustomChannelResponse> delete_custom_channel(id)

Remove a custom channel. Listings’ live and ended rows on it go; sold rows stay as sale history.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Remove a custom channel. Listings’ live and ended rows on it go; sold rows stay as sale history.
  result = api_instance.delete_custom_channel(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->delete_custom_channel: #{e}"
end
```

#### Using the delete_custom_channel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteCustomChannelResponse>, Integer, Hash)> delete_custom_channel_with_http_info(id)

```ruby
begin
  # Remove a custom channel. Listings’ live and ended rows on it go; sold rows stay as sale history.
  data, status_code, headers = api_instance.delete_custom_channel_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteCustomChannelResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->delete_custom_channel_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DeleteCustomChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_custom_field

> <DeleteCustomFieldResponse> delete_custom_field(id)

Remove a custom field and every listing’s value of it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Remove a custom field and every listing’s value of it.
  result = api_instance.delete_custom_field(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->delete_custom_field: #{e}"
end
```

#### Using the delete_custom_field_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteCustomFieldResponse>, Integer, Hash)> delete_custom_field_with_http_info(id)

```ruby
begin
  # Remove a custom field and every listing’s value of it.
  data, status_code, headers = api_instance.delete_custom_field_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteCustomFieldResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->delete_custom_field_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DeleteCustomFieldResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_custom_channel

> <CustomChannelResponse> get_custom_channel(id)

Get one custom channel of the store.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Get one custom channel of the store.
  result = api_instance.get_custom_channel(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->get_custom_channel: #{e}"
end
```

#### Using the get_custom_channel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomChannelResponse>, Integer, Hash)> get_custom_channel_with_http_info(id)

```ruby
begin
  # Get one custom channel of the store.
  data, status_code, headers = api_instance.get_custom_channel_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomChannelResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->get_custom_channel_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CustomChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_custom_field

> <CustomFieldResponse> get_custom_field(id)

Get one custom listing field of the store.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Get one custom listing field of the store.
  result = api_instance.get_custom_field(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->get_custom_field: #{e}"
end
```

#### Using the get_custom_field_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomFieldResponse>, Integer, Hash)> get_custom_field_with_http_info(id)

```ruby
begin
  # Get one custom listing field of the store.
  data, status_code, headers = api_instance.get_custom_field_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomFieldResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->get_custom_field_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CustomFieldResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_custom_data

> <GetListingCustomDataResponse> get_listing_custom_data(id)

A listing's custom data: its status on each of its store's custom channels (null = not on it) and its custom field values by key.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # A listing's custom data: its status on each of its store's custom channels (null = not on it) and its custom field values by key.
  result = api_instance.get_listing_custom_data(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->get_listing_custom_data: #{e}"
end
```

#### Using the get_listing_custom_data_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingCustomDataResponse>, Integer, Hash)> get_listing_custom_data_with_http_info(id)

```ruby
begin
  # A listing's custom data: its status on each of its store's custom channels (null = not on it) and its custom field values by key.
  data, status_code, headers = api_instance.get_listing_custom_data_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingCustomDataResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->get_listing_custom_data_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetListingCustomDataResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_custom_channels

> <ListCustomChannelsResponse> list_custom_channels

List the store's custom channels: marketplaces Crossly has no integration for (Amazon, a consignment shop) whose listing status the seller sets by hand. Each carries its `custom:<id>` platform key.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new

begin
  # List the store's custom channels: marketplaces Crossly has no integration for (Amazon, a consignment shop) whose listing status the seller sets by hand. Each carries its `custom:<id>` platform key.
  result = api_instance.list_custom_channels
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->list_custom_channels: #{e}"
end
```

#### Using the list_custom_channels_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListCustomChannelsResponse>, Integer, Hash)> list_custom_channels_with_http_info

```ruby
begin
  # List the store's custom channels: marketplaces Crossly has no integration for (Amazon, a consignment shop) whose listing status the seller sets by hand. Each carries its `custom:<id>` platform key.
  data, status_code, headers = api_instance.list_custom_channels_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListCustomChannelsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->list_custom_channels_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListCustomChannelsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_custom_fields

> <ListCustomFieldsResponse> list_custom_fields

List the store's custom listing fields in form order: key (the `cf` filter and CSV column name), label, type (text, number, select, date), the choices of a select and whether the listings grid shows it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new

begin
  # List the store's custom listing fields in form order: key (the `cf` filter and CSV column name), label, type (text, number, select, date), the choices of a select and whether the listings grid shows it.
  result = api_instance.list_custom_fields
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->list_custom_fields: #{e}"
end
```

#### Using the list_custom_fields_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListCustomFieldsResponse>, Integer, Hash)> list_custom_fields_with_http_info

```ruby
begin
  # List the store's custom listing fields in form order: key (the `cf` filter and CSV column name), label, type (text, number, select, date), the choices of a select and whether the listings grid shows it.
  data, status_code, headers = api_instance.list_custom_fields_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListCustomFieldsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->list_custom_fields_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListCustomFieldsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_custom_channel

> <CustomChannelResponse> update_custom_channel(id)

Rename a custom channel or change its colour or URL template.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Rename a custom channel or change its colour or URL template.
  result = api_instance.update_custom_channel(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->update_custom_channel: #{e}"
end
```

#### Using the update_custom_channel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomChannelResponse>, Integer, Hash)> update_custom_channel_with_http_info(id)

```ruby
begin
  # Rename a custom channel or change its colour or URL template.
  data, status_code, headers = api_instance.update_custom_channel_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomChannelResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->update_custom_channel_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CustomChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_custom_field

> <CustomFieldResponse> update_custom_field(id)

Change a custom field’s label, choices (a removed choice is cleared from listings), grid column or order.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Change a custom field’s label, choices (a removed choice is cleared from listings), grid column or order.
  result = api_instance.update_custom_field(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->update_custom_field: #{e}"
end
```

#### Using the update_custom_field_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomFieldResponse>, Integer, Hash)> update_custom_field_with_http_info(id)

```ruby
begin
  # Change a custom field’s label, choices (a removed choice is cleared from listings), grid column or order.
  data, status_code, headers = api_instance.update_custom_field_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomFieldResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->update_custom_field_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CustomFieldResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_listing_custom_channel

> <UpdateListingCustomChannelResponse> update_listing_custom_channel(id, channel_id)

Mark a listing listed, sold or ended on a custom channel, with its link and price there. The first sold records a manual sale of one unit, which ends the item on every other marketplace.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
channel_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Mark a listing listed, sold or ended on a custom channel, with its link and price there. The first sold records a manual sale of one unit, which ends the item on every other marketplace.
  result = api_instance.update_listing_custom_channel(id, channel_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->update_listing_custom_channel: #{e}"
end
```

#### Using the update_listing_custom_channel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateListingCustomChannelResponse>, Integer, Hash)> update_listing_custom_channel_with_http_info(id, channel_id)

```ruby
begin
  # Mark a listing listed, sold or ended on a custom channel, with its link and price there. The first sold records a manual sale of one unit, which ends the item on every other marketplace.
  data, status_code, headers = api_instance.update_listing_custom_channel_with_http_info(id, channel_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateListingCustomChannelResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->update_listing_custom_channel_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **channel_id** | **String** |  |  |

### Return type

**UpdateListingCustomChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_listing_custom_field

> <GetListingCustomDataResponse> update_listing_custom_field(id)

Set a listing's custom field values by key; null or an empty string clears one. Keys not sent are kept.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::CustomDataApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Set a listing's custom field values by key; null or an empty string clears one. Keys not sent are kept.
  result = api_instance.update_listing_custom_field(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->update_listing_custom_field: #{e}"
end
```

#### Using the update_listing_custom_field_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingCustomDataResponse>, Integer, Hash)> update_listing_custom_field_with_http_info(id)

```ruby
begin
  # Set a listing's custom field values by key; null or an empty string clears one. Keys not sent are kept.
  data, status_code, headers = api_instance.update_listing_custom_field_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingCustomDataResponse>
rescue Crossly::ApiError => e
  puts "Error when calling CustomDataApi->update_listing_custom_field_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetListingCustomDataResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

