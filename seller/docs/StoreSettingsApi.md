# Crossly::StoreSettingsApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_store_setting_copy**](StoreSettingsApi.md#create_store_setting_copy) | **POST** /v1/store-settings/copy | Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others. |
| [**create_store_setting_import**](StoreSettingsApi.md#create_store_setting_import) | **POST** /v1/store-settings/import | Import a settings file (from the export) into one of your stores. |
| [**create_store_setting_import_preview**](StoreSettingsApi.md#create_store_setting_import_preview) | **POST** /v1/store-settings/import/preview | Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove. |
| [**get_store_setting_copy_preview**](StoreSettingsApi.md#get_store_setting_copy_preview) | **GET** /v1/store-settings/copy/preview | Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove. |
| [**get_store_setting_export**](StoreSettingsApi.md#get_store_setting_export) | **GET** /v1/store-settings/export | Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file. |


## create_store_setting_copy

> <CreateStoreSettingCopyResponse> create_store_setting_copy(create_store_setting_copy_request)

Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StoreSettingsApi.new
create_store_setting_copy_request = Crossly::CreateStoreSettingCopyRequest.new({from_storefront_id: 'from_storefront_id_example', to_storefront_ids: ['to_storefront_ids_example']}) # CreateStoreSettingCopyRequest | 

begin
  # Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.
  result = api_instance.create_store_setting_copy(create_store_setting_copy_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StoreSettingsApi->create_store_setting_copy: #{e}"
end
```

#### Using the create_store_setting_copy_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStoreSettingCopyResponse>, Integer, Hash)> create_store_setting_copy_with_http_info(create_store_setting_copy_request)

```ruby
begin
  # Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.
  data, status_code, headers = api_instance.create_store_setting_copy_with_http_info(create_store_setting_copy_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStoreSettingCopyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StoreSettingsApi->create_store_setting_copy_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_store_setting_copy_request** | **CreateStoreSettingCopyRequest** |  |  |

### Return type

**CreateStoreSettingCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_store_setting_import

> <CreateStoreSettingImportResponse> create_store_setting_import(create_store_setting_import_request)

Import a settings file (from the export) into one of your stores.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StoreSettingsApi.new
create_store_setting_import_request = Crossly::CreateStoreSettingImportRequest.new({storefront_id: 'storefront_id_example', document: Crossly::CreateStoreSettingImportRequestDocument.new({format: 'crossly.store-settings', version: 37, families: { key: 3.56}})}) # CreateStoreSettingImportRequest | 

begin
  # Import a settings file (from the export) into one of your stores.
  result = api_instance.create_store_setting_import(create_store_setting_import_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StoreSettingsApi->create_store_setting_import: #{e}"
end
```

#### Using the create_store_setting_import_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStoreSettingImportResponse>, Integer, Hash)> create_store_setting_import_with_http_info(create_store_setting_import_request)

```ruby
begin
  # Import a settings file (from the export) into one of your stores.
  data, status_code, headers = api_instance.create_store_setting_import_with_http_info(create_store_setting_import_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStoreSettingImportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StoreSettingsApi->create_store_setting_import_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_store_setting_import_request** | **CreateStoreSettingImportRequest** |  |  |

### Return type

**CreateStoreSettingImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_store_setting_import_preview

> <CreateStoreSettingImportResponse> create_store_setting_import_preview(create_store_setting_import_request)

Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StoreSettingsApi.new
create_store_setting_import_request = Crossly::CreateStoreSettingImportRequest.new({storefront_id: 'storefront_id_example', document: Crossly::CreateStoreSettingImportRequestDocument.new({format: 'crossly.store-settings', version: 37, families: { key: 3.56}})}) # CreateStoreSettingImportRequest | 

begin
  # Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.
  result = api_instance.create_store_setting_import_preview(create_store_setting_import_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StoreSettingsApi->create_store_setting_import_preview: #{e}"
end
```

#### Using the create_store_setting_import_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStoreSettingImportResponse>, Integer, Hash)> create_store_setting_import_preview_with_http_info(create_store_setting_import_request)

```ruby
begin
  # Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.
  data, status_code, headers = api_instance.create_store_setting_import_preview_with_http_info(create_store_setting_import_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStoreSettingImportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StoreSettingsApi->create_store_setting_import_preview_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_store_setting_import_request** | **CreateStoreSettingImportRequest** |  |  |

### Return type

**CreateStoreSettingImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_store_setting_copy_preview

> <CreateStoreSettingCopyResponse> get_store_setting_copy_preview(from_storefront_id, to_storefront_ids, opts)

Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StoreSettingsApi.new
from_storefront_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
to_storefront_ids = 'to_storefront_ids_example' # String | Target store ids, comma-separated (at most 50).
opts = {
  families: 'families_example', # String | Comma-separated groups, or 'all' (default).
  mode: 'merge' # String | 
}

begin
  # Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.
  result = api_instance.get_store_setting_copy_preview(from_storefront_id, to_storefront_ids, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StoreSettingsApi->get_store_setting_copy_preview: #{e}"
end
```

#### Using the get_store_setting_copy_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStoreSettingCopyResponse>, Integer, Hash)> get_store_setting_copy_preview_with_http_info(from_storefront_id, to_storefront_ids, opts)

```ruby
begin
  # Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.
  data, status_code, headers = api_instance.get_store_setting_copy_preview_with_http_info(from_storefront_id, to_storefront_ids, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStoreSettingCopyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StoreSettingsApi->get_store_setting_copy_preview_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **from_storefront_id** | **String** |  |  |
| **to_storefront_ids** | **String** | Target store ids, comma-separated (at most 50). |  |
| **families** | **String** | Comma-separated groups, or &#39;all&#39; (default). | [optional] |
| **mode** | **String** |  | [optional][default to &#39;merge&#39;] |

### Return type

**CreateStoreSettingCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_store_setting_export

> <GetStoreSettingExportResponse> get_store_setting_export(storefront_id, opts)

Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StoreSettingsApi.new
storefront_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
opts = {
  families: 'families_example' # String | Comma-separated groups, or 'all' (default).
}

begin
  # Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.
  result = api_instance.get_store_setting_export(storefront_id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StoreSettingsApi->get_store_setting_export: #{e}"
end
```

#### Using the get_store_setting_export_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStoreSettingExportResponse>, Integer, Hash)> get_store_setting_export_with_http_info(storefront_id, opts)

```ruby
begin
  # Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.
  data, status_code, headers = api_instance.get_store_setting_export_with_http_info(storefront_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStoreSettingExportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StoreSettingsApi->get_store_setting_export_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **storefront_id** | **String** |  |  |
| **families** | **String** | Comma-separated groups, or &#39;all&#39; (default). | [optional] |

### Return type

**GetStoreSettingExportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

