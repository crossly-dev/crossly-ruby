# Crossly::AutomationApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_automation_pause**](AutomationApi.md#create_automation_pause) | **POST** /v1/automation/pause | Pause every automation of the store. |
| [**create_automation_resume**](AutomationApi.md#create_automation_resume) | **POST** /v1/automation/resume | Resume the store&#39;s automations. |
| [**create_automation_rule**](AutomationApi.md#create_automation_rule) | **POST** /v1/automation/rules | Create an automation rule. |
| [**create_automation_rule_import**](AutomationApi.md#create_automation_rule_import) | **POST** /v1/automation/rules/import | Import one or more rules from recipe JSON (single or bundle). |
| [**create_automation_rule_run_now**](AutomationApi.md#create_automation_rule_run_now) | **POST** /v1/automation/rules/{id}/run-now | Fire an automation rule immediately. |
| [**create_automation_rule_toggle**](AutomationApi.md#create_automation_rule_toggle) | **POST** /v1/automation/rules/{id}/toggle | Flip an automation rule between active and inactive. |
| [**create_automation_rule_validate_recipe**](AutomationApi.md#create_automation_rule_validate_recipe) | **POST** /v1/automation/rules/validate-recipe | Dry-run validate one or more recipes against the live catalog. |
| [**create_automation_sharing_schedule**](AutomationApi.md#create_automation_sharing_schedule) | **POST** /v1/automation/sharing-schedules | Create a sharing schedule for one marketplace: action (share | bump), source (closet | party with partyIds), order, pace, perRunCap, dailyCap, window { start, end }, days (0 &#x3D; Sunday), roundsPerDay, timezone, filters, followBack, returnShare. Unsent settings default; it starts on unless enabled is false. |
| [**create_automation_sharing_schedule_run**](AutomationApi.md#create_automation_sharing_schedule_run) | **POST** /v1/automation/sharing-schedules/{id}/run | Share now: run one round of the schedule right away (the store&#39;s automation guardrails still apply). |
| [**create_reprice_event_approve**](AutomationApi.md#create_reprice_event_approve) | **POST** /v1/reprice-events/{id}/approve | Apply a pending reprice proposal: the recorded price goes to the recorded platform listing. Proposals older than three days expire instead. |
| [**create_reprice_event_skip**](AutomationApi.md#create_reprice_event_skip) | **POST** /v1/reprice-events/{id}/skip | Skip a pending reprice proposal; the price stays as it is. |
| [**create_repricing_assignment**](AutomationApi.md#create_repricing_assignment) | **POST** /v1/repricing/assignments | Reprice a listing set, a saved listings view or a category with one strategy. The floor is never breached (breakEvenFloor raises it to cover cost); approvalMode \&quot;ask\&quot; records each change for approval instead of applying it. |
| [**delete_automation_rule**](AutomationApi.md#delete_automation_rule) | **DELETE** /v1/automation/rules/{id} | Delete an automation rule. |
| [**delete_automation_sharing_schedule**](AutomationApi.md#delete_automation_sharing_schedule) | **DELETE** /v1/automation/sharing-schedules/{id} | Remove a sharing schedule. Its workflow is archived; its runs stay readable. |
| [**delete_repricing_assignment**](AutomationApi.md#delete_repricing_assignment) | **DELETE** /v1/repricing/assignments/{id} | Stop a repricing assignment. Its past decisions stay in /v1/reprice-events. |
| [**get_automation_activity**](AutomationApi.md#get_automation_activity) | **GET** /v1/automation/activity | What your sharing and engagement bots did, what runs next, and today&#39;s cap usage. |
| [**get_automation_activity_outcome**](AutomationApi.md#get_automation_activity_outcome) | **GET** /v1/automation/activity/outcomes | What sharing and relisting earned: likes, offers and sales in the 72 hours after. |
| [**get_automation_catalog**](AutomationApi.md#get_automation_catalog) | **GET** /v1/automation/catalog | Supported triggerType / actionType / conditionType values for automation rules. |
| [**get_automation_guardrail**](AutomationApi.md#get_automation_guardrail) | **GET** /v1/automation/guardrails | Get the store&#39;s automation guardrails. |
| [**get_automation_guardrail_usage**](AutomationApi.md#get_automation_guardrail_usage) | **GET** /v1/automation/guardrails/usage | Get today&#39;s automation usage against the daily limits. |
| [**get_automation_rule**](AutomationApi.md#get_automation_rule) | **GET** /v1/automation/rules/{id} | Get a single automation rule. |
| [**get_automation_rule_export**](AutomationApi.md#get_automation_rule_export) | **GET** /v1/automation/rules/export | Export the user&#39;s full rule library as a portable recipe bundle. |
| [**get_automation_rule_export_by_id**](AutomationApi.md#get_automation_rule_export_by_id) | **GET** /v1/automation/rules/{id}/export | Export a single automation rule as a portable recipe. |
| [**get_automation_sharing_schedule**](AutomationApi.md#get_automation_sharing_schedule) | **GET** /v1/automation/sharing-schedules/{id} | One sharing schedule. |
| [**get_repricing_strategy**](AutomationApi.md#get_repricing_strategy) | **GET** /v1/repricing/strategies | The repricing strategies with the settings each takes, the settings every strategy takes, how often an assignment can check, and the approval modes. |
| [**list_automation_activity_events**](AutomationApi.md#list_automation_activity_events) | **GET** /v1/automation/activity/events | The activity tracker: every share, relist, bump, offer and follow your automations made. |
| [**list_automation_rules**](AutomationApi.md#list_automation_rules) | **GET** /v1/automation/rules | List automation rules. |
| [**list_automation_runs**](AutomationApi.md#list_automation_runs) | **GET** /v1/automation/runs | Per-fire history for automation rules and workflow chain runs. |
| [**list_automation_sharing_schedule_options**](AutomationApi.md#list_automation_sharing_schedule_options) | **GET** /v1/automation/sharing-schedules/options | Every marketplace a sharing schedule can run on, with what it supports: share and/or bump, parties, follow-back and return shares. |
| [**list_automation_sharing_schedules**](AutomationApi.md#list_automation_sharing_schedules) | **GET** /v1/automation/sharing-schedules | Sharing schedules: per marketplace, what is shared or bumped, in which order and pace, in which active window, how many rounds a day, with on/off, the last and the next run. |
| [**list_reprice_events**](AutomationApi.md#list_reprice_events) | **GET** /v1/reprice-events | Reprice decisions, newest first: applied, held at a floor, or pending approval (pending&#x3D;true for only those waiting). |
| [**list_repricing_assignments**](AutomationApi.md#list_repricing_assignments) | **GET** /v1/repricing/assignments | Repricing assignments: which listings are repriced with which strategy, floor and approval mode, with the last price moved, the next check and how many changes wait for approval. |
| [**update_automation_guardrail**](AutomationApi.md#update_automation_guardrail) | **PUT** /v1/automation/guardrails | Update the store&#39;s automation guardrails. |
| [**update_automation_rule**](AutomationApi.md#update_automation_rule) | **PUT** /v1/automation/rules/{id} | Update an automation rule (full replace). |
| [**update_automation_sharing_schedule**](AutomationApi.md#update_automation_sharing_schedule) | **PATCH** /v1/automation/sharing-schedules/{id} | Change a sharing schedule (any setting; the marketplace is fixed), or pause / resume it with enabled. |
| [**update_repricing_assignment**](AutomationApi.md#update_repricing_assignment) | **PATCH** /v1/repricing/assignments/{id} | Change a repricing assignment (any field; a new strategy starts from the params sent with it), or pause / resume it with enabled. |


## create_automation_pause

> <AutomationResponse> create_automation_pause(opts)

Pause every automation of the store.

Runs still start and queue, but every step that shares, follows, relists, sends offers or changes prices skips with \"Paused\". `until` (ISO time) lifts the pause by itself; without it the pause holds until resumed.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
opts = {
  create_automation_pause_request: Crossly::CreateAutomationPauseRequest.new # CreateAutomationPauseRequest | 
}

begin
  # Pause every automation of the store.
  result = api_instance.create_automation_pause(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_pause: #{e}"
end
```

#### Using the create_automation_pause_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AutomationResponse>, Integer, Hash)> create_automation_pause_with_http_info(opts)

```ruby
begin
  # Pause every automation of the store.
  data, status_code, headers = api_instance.create_automation_pause_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AutomationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_pause_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_automation_pause_request** | **CreateAutomationPauseRequest** |  | [optional] |

### Return type

**AutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_automation_resume

> <AutomationResponse> create_automation_resume

Resume the store's automations.

Lifts the pause.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # Resume the store's automations.
  result = api_instance.create_automation_resume
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_resume: #{e}"
end
```

#### Using the create_automation_resume_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AutomationResponse>, Integer, Hash)> create_automation_resume_with_http_info

```ruby
begin
  # Resume the store's automations.
  data, status_code, headers = api_instance.create_automation_resume_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AutomationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_resume_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**AutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_automation_rule

> <ListAutomationRulesItem> create_automation_rule

Create an automation rule.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # Create an automation rule.
  result = api_instance.create_automation_rule
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_rule: #{e}"
end
```

#### Using the create_automation_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListAutomationRulesItem>, Integer, Hash)> create_automation_rule_with_http_info

```ruby
begin
  # Create an automation rule.
  data, status_code, headers = api_instance.create_automation_rule_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListAutomationRulesItem>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_rule_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListAutomationRulesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_automation_rule_import

> <CreateAutomationRuleImportResponse> create_automation_rule_import(create_automation_rule_import_request, opts)

Import one or more rules from recipe JSON (single or bundle).

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
create_automation_rule_import_request = Crossly::CreateAutomationRuleImportRequest.new({schema_version: 3.56}) # CreateAutomationRuleImportRequest | 
opts = {
  activate: true # Boolean | 
}

begin
  # Import one or more rules from recipe JSON (single or bundle).
  result = api_instance.create_automation_rule_import(create_automation_rule_import_request, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_rule_import: #{e}"
end
```

#### Using the create_automation_rule_import_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateAutomationRuleImportResponse>, Integer, Hash)> create_automation_rule_import_with_http_info(create_automation_rule_import_request, opts)

```ruby
begin
  # Import one or more rules from recipe JSON (single or bundle).
  data, status_code, headers = api_instance.create_automation_rule_import_with_http_info(create_automation_rule_import_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateAutomationRuleImportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_rule_import_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_automation_rule_import_request** | **CreateAutomationRuleImportRequest** |  |  |
| **activate** | **Boolean** |  | [optional][default to false] |

### Return type

**CreateAutomationRuleImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_automation_rule_run_now

> <CreateAutomationRuleRunNowResponse> create_automation_rule_run_now(id)

Fire an automation rule immediately.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Fire an automation rule immediately.
  result = api_instance.create_automation_rule_run_now(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_rule_run_now: #{e}"
end
```

#### Using the create_automation_rule_run_now_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateAutomationRuleRunNowResponse>, Integer, Hash)> create_automation_rule_run_now_with_http_info(id)

```ruby
begin
  # Fire an automation rule immediately.
  data, status_code, headers = api_instance.create_automation_rule_run_now_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateAutomationRuleRunNowResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_rule_run_now_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateAutomationRuleRunNowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_automation_rule_toggle

> <GetAutomationRuleResponse> create_automation_rule_toggle(id)

Flip an automation rule between active and inactive.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Flip an automation rule between active and inactive.
  result = api_instance.create_automation_rule_toggle(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_rule_toggle: #{e}"
end
```

#### Using the create_automation_rule_toggle_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetAutomationRuleResponse>, Integer, Hash)> create_automation_rule_toggle_with_http_info(id)

```ruby
begin
  # Flip an automation rule between active and inactive.
  data, status_code, headers = api_instance.create_automation_rule_toggle_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetAutomationRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_rule_toggle_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetAutomationRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_automation_rule_validate_recipe

> <CreateAutomationRuleValidateRecipeResponse> create_automation_rule_validate_recipe(create_automation_rule_validate_recipe_request)

Dry-run validate one or more recipes against the live catalog.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
create_automation_rule_validate_recipe_request = Crossly::CreateAutomationRuleValidateRecipeRequest.new({schema_version: 3.56}) # CreateAutomationRuleValidateRecipeRequest | 

begin
  # Dry-run validate one or more recipes against the live catalog.
  result = api_instance.create_automation_rule_validate_recipe(create_automation_rule_validate_recipe_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_rule_validate_recipe: #{e}"
end
```

#### Using the create_automation_rule_validate_recipe_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateAutomationRuleValidateRecipeResponse>, Integer, Hash)> create_automation_rule_validate_recipe_with_http_info(create_automation_rule_validate_recipe_request)

```ruby
begin
  # Dry-run validate one or more recipes against the live catalog.
  data, status_code, headers = api_instance.create_automation_rule_validate_recipe_with_http_info(create_automation_rule_validate_recipe_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateAutomationRuleValidateRecipeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_rule_validate_recipe_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_automation_rule_validate_recipe_request** | **CreateAutomationRuleValidateRecipeRequest** |  |  |

### Return type

**CreateAutomationRuleValidateRecipeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_automation_sharing_schedule

> <AutomationSharingScheduleResponse> create_automation_sharing_schedule(opts)

Create a sharing schedule for one marketplace: action (share | bump), source (closet | party with partyIds), order, pace, perRunCap, dailyCap, window { start, end }, days (0 = Sunday), roundsPerDay, timezone, filters, followBack, returnShare. Unsent settings default; it starts on unless enabled is false.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
opts = {
  create_automation_sharing_schedule_request: Crossly::CreateAutomationSharingScheduleRequest.new({platform: 'platform_example'}) # CreateAutomationSharingScheduleRequest | 
}

begin
  # Create a sharing schedule for one marketplace: action (share | bump), source (closet | party with partyIds), order, pace, perRunCap, dailyCap, window { start, end }, days (0 = Sunday), roundsPerDay, timezone, filters, followBack, returnShare. Unsent settings default; it starts on unless enabled is false.
  result = api_instance.create_automation_sharing_schedule(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_sharing_schedule: #{e}"
end
```

#### Using the create_automation_sharing_schedule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AutomationSharingScheduleResponse>, Integer, Hash)> create_automation_sharing_schedule_with_http_info(opts)

```ruby
begin
  # Create a sharing schedule for one marketplace: action (share | bump), source (closet | party with partyIds), order, pace, perRunCap, dailyCap, window { start, end }, days (0 = Sunday), roundsPerDay, timezone, filters, followBack, returnShare. Unsent settings default; it starts on unless enabled is false.
  data, status_code, headers = api_instance.create_automation_sharing_schedule_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AutomationSharingScheduleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_sharing_schedule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_automation_sharing_schedule_request** | **CreateAutomationSharingScheduleRequest** |  | [optional] |

### Return type

**AutomationSharingScheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_automation_sharing_schedule_run

> <CreateAutomationSharingScheduleRunResponse> create_automation_sharing_schedule_run(id)

Share now: run one round of the schedule right away (the store's automation guardrails still apply).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = 'id_example' # String | 

begin
  # Share now: run one round of the schedule right away (the store's automation guardrails still apply).
  result = api_instance.create_automation_sharing_schedule_run(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_sharing_schedule_run: #{e}"
end
```

#### Using the create_automation_sharing_schedule_run_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateAutomationSharingScheduleRunResponse>, Integer, Hash)> create_automation_sharing_schedule_run_with_http_info(id)

```ruby
begin
  # Share now: run one round of the schedule right away (the store's automation guardrails still apply).
  data, status_code, headers = api_instance.create_automation_sharing_schedule_run_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateAutomationSharingScheduleRunResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_automation_sharing_schedule_run_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateAutomationSharingScheduleRunResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_reprice_event_approve

> <CreateRepriceEventSkipResponse> create_reprice_event_approve(id)

Apply a pending reprice proposal: the recorded price goes to the recorded platform listing. Proposals older than three days expire instead.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = 'id_example' # String | 

begin
  # Apply a pending reprice proposal: the recorded price goes to the recorded platform listing. Proposals older than three days expire instead.
  result = api_instance.create_reprice_event_approve(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_reprice_event_approve: #{e}"
end
```

#### Using the create_reprice_event_approve_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateRepriceEventSkipResponse>, Integer, Hash)> create_reprice_event_approve_with_http_info(id)

```ruby
begin
  # Apply a pending reprice proposal: the recorded price goes to the recorded platform listing. Proposals older than three days expire instead.
  data, status_code, headers = api_instance.create_reprice_event_approve_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateRepriceEventSkipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_reprice_event_approve_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateRepriceEventSkipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_reprice_event_skip

> <CreateRepriceEventSkipResponse> create_reprice_event_skip(id)

Skip a pending reprice proposal; the price stays as it is.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = 'id_example' # String | 

begin
  # Skip a pending reprice proposal; the price stays as it is.
  result = api_instance.create_reprice_event_skip(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_reprice_event_skip: #{e}"
end
```

#### Using the create_reprice_event_skip_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateRepriceEventSkipResponse>, Integer, Hash)> create_reprice_event_skip_with_http_info(id)

```ruby
begin
  # Skip a pending reprice proposal; the price stays as it is.
  data, status_code, headers = api_instance.create_reprice_event_skip_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateRepriceEventSkipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_reprice_event_skip_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateRepriceEventSkipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_repricing_assignment

> <CreateRepricingAssignmentResponse> create_repricing_assignment(opts)

Reprice a listing set, a saved listings view or a category with one strategy. The floor is never breached (breakEvenFloor raises it to cover cost); approvalMode \"ask\" records each change for approval instead of applying it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
opts = {
  create_repricing_assignment_request: Crossly::CreateRepricingAssignmentRequest.new({scope: Crossly::CreateRepricingAssignmentRequestScope.new({kind: 'kind_example'}), strategy: 'undercut_lowest'}) # CreateRepricingAssignmentRequest | 
}

begin
  # Reprice a listing set, a saved listings view or a category with one strategy. The floor is never breached (breakEvenFloor raises it to cover cost); approvalMode \"ask\" records each change for approval instead of applying it.
  result = api_instance.create_repricing_assignment(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_repricing_assignment: #{e}"
end
```

#### Using the create_repricing_assignment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateRepricingAssignmentResponse>, Integer, Hash)> create_repricing_assignment_with_http_info(opts)

```ruby
begin
  # Reprice a listing set, a saved listings view or a category with one strategy. The floor is never breached (breakEvenFloor raises it to cover cost); approvalMode \"ask\" records each change for approval instead of applying it.
  data, status_code, headers = api_instance.create_repricing_assignment_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateRepricingAssignmentResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->create_repricing_assignment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_repricing_assignment_request** | **CreateRepricingAssignmentRequest** |  | [optional] |

### Return type

**CreateRepricingAssignmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_automation_rule

> <OkResponse> delete_automation_rule(id)

Delete an automation rule.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Delete an automation rule.
  result = api_instance.delete_automation_rule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->delete_automation_rule: #{e}"
end
```

#### Using the delete_automation_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OkResponse>, Integer, Hash)> delete_automation_rule_with_http_info(id)

```ruby
begin
  # Delete an automation rule.
  data, status_code, headers = api_instance.delete_automation_rule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->delete_automation_rule_with_http_info: #{e}"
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


## delete_automation_sharing_schedule

> <DeleteStoryResponse> delete_automation_sharing_schedule(id)

Remove a sharing schedule. Its workflow is archived; its runs stay readable.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = 'id_example' # String | 

begin
  # Remove a sharing schedule. Its workflow is archived; its runs stay readable.
  result = api_instance.delete_automation_sharing_schedule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->delete_automation_sharing_schedule: #{e}"
end
```

#### Using the delete_automation_sharing_schedule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteStoryResponse>, Integer, Hash)> delete_automation_sharing_schedule_with_http_info(id)

```ruby
begin
  # Remove a sharing schedule. Its workflow is archived; its runs stay readable.
  data, status_code, headers = api_instance.delete_automation_sharing_schedule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteStoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->delete_automation_sharing_schedule_with_http_info: #{e}"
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


## delete_repricing_assignment

> <DeleteStoryResponse> delete_repricing_assignment(id)

Stop a repricing assignment. Its past decisions stay in /v1/reprice-events.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = 'id_example' # String | 

begin
  # Stop a repricing assignment. Its past decisions stay in /v1/reprice-events.
  result = api_instance.delete_repricing_assignment(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->delete_repricing_assignment: #{e}"
end
```

#### Using the delete_repricing_assignment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteStoryResponse>, Integer, Hash)> delete_repricing_assignment_with_http_info(id)

```ruby
begin
  # Stop a repricing assignment. Its past decisions stay in /v1/reprice-events.
  data, status_code, headers = api_instance.delete_repricing_assignment_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteStoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->delete_repricing_assignment_with_http_info: #{e}"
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


## get_automation_activity

> <GetAutomationActivityResponse> get_automation_activity(opts)

What your sharing and engagement bots did, what runs next, and today's cap usage.

`summary`: per marketplace, how many closet / community / party shares, relists, bumps, offers sent, follows and unfollows went out in the range (`counts`), with `failed` and `skipped`. `next`: the next scheduled fires of the workflows that take those actions. `caps`: today's counters against the daily limits (`used` / `cap`). `summary.partial` is true when the range held more steps than one read covers.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
opts = {
  range: '24h' # String | The window: last 24 hours, 7 days or 30 days.
}

begin
  # What your sharing and engagement bots did, what runs next, and today's cap usage.
  result = api_instance.get_automation_activity(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_activity: #{e}"
end
```

#### Using the get_automation_activity_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetAutomationActivityResponse>, Integer, Hash)> get_automation_activity_with_http_info(opts)

```ruby
begin
  # What your sharing and engagement bots did, what runs next, and today's cap usage.
  data, status_code, headers = api_instance.get_automation_activity_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetAutomationActivityResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_activity_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **range** | **String** | The window: last 24 hours, 7 days or 30 days. | [optional][default to &#39;24h&#39;] |

### Return type

**GetAutomationActivityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_automation_activity_outcome

> <GetAutomationActivityOutcomeResponse> get_automation_activity_outcome(opts)

What sharing and relisting earned: likes, offers and sales in the 72 hours after.

`treated`: listings shared, relisted or bumped in the range, with likes, offers and sales `per` action in the 72 hours after it (`byKind` splits share / relist / bump). `untreated`: listings live somewhere with none of those in the range, `per` listing per 72 hours. `lift` = treated ÷ untreated (null when there is nothing to compare).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
opts = {
  range: '24h' # String | The window: last 24 hours, 7 days or 30 days.
}

begin
  # What sharing and relisting earned: likes, offers and sales in the 72 hours after.
  result = api_instance.get_automation_activity_outcome(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_activity_outcome: #{e}"
end
```

#### Using the get_automation_activity_outcome_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetAutomationActivityOutcomeResponse>, Integer, Hash)> get_automation_activity_outcome_with_http_info(opts)

```ruby
begin
  # What sharing and relisting earned: likes, offers and sales in the 72 hours after.
  data, status_code, headers = api_instance.get_automation_activity_outcome_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetAutomationActivityOutcomeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_activity_outcome_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **range** | **String** | The window: last 24 hours, 7 days or 30 days. | [optional][default to &#39;24h&#39;] |

### Return type

**GetAutomationActivityOutcomeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_automation_catalog

> <GetAutomationCatalogResponse> get_automation_catalog

Supported triggerType / actionType / conditionType values for automation rules.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # Supported triggerType / actionType / conditionType values for automation rules.
  result = api_instance.get_automation_catalog
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_catalog: #{e}"
end
```

#### Using the get_automation_catalog_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetAutomationCatalogResponse>, Integer, Hash)> get_automation_catalog_with_http_info

```ruby
begin
  # Supported triggerType / actionType / conditionType values for automation rules.
  data, status_code, headers = api_instance.get_automation_catalog_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetAutomationCatalogResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_catalog_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetAutomationCatalogResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_automation_guardrail

> <AutomationResponse> get_automation_guardrail

Get the store's automation guardrails.

`paused` / `pausedUntil` (and `pausedNow`, whether the pause is in force), `quietHours` ({ start, end, tz, days }), `platformCaps` (the seller's own daily limits; missing = recommended), `limits` (every daily limit in force with its recommended value), and price safety: `maxSingleDropBps`, `maxDropPer30dBps`, `protectedTags`, `minMarginBps` (basis points; null = off). `timezone` is the zone days and quiet hours are counted in.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # Get the store's automation guardrails.
  result = api_instance.get_automation_guardrail
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_guardrail: #{e}"
end
```

#### Using the get_automation_guardrail_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AutomationResponse>, Integer, Hash)> get_automation_guardrail_with_http_info

```ruby
begin
  # Get the store's automation guardrails.
  data, status_code, headers = api_instance.get_automation_guardrail_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AutomationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_guardrail_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**AutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_automation_guardrail_usage

> <GetAutomationGuardrailUsageResponse> get_automation_guardrail_usage

Get today's automation usage against the daily limits.

One row per marketplace and action (`shares`, `follows`, `relists`, `offers`, `price_changes`) with `used` today, the `cap` in force and the `recommended` value. `day` is the local day in `timezone`; counters reset at local midnight.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # Get today's automation usage against the daily limits.
  result = api_instance.get_automation_guardrail_usage
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_guardrail_usage: #{e}"
end
```

#### Using the get_automation_guardrail_usage_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetAutomationGuardrailUsageResponse>, Integer, Hash)> get_automation_guardrail_usage_with_http_info

```ruby
begin
  # Get today's automation usage against the daily limits.
  data, status_code, headers = api_instance.get_automation_guardrail_usage_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetAutomationGuardrailUsageResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_guardrail_usage_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetAutomationGuardrailUsageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_automation_rule

> <GetAutomationRuleResponse> get_automation_rule(id)

Get a single automation rule.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Get a single automation rule.
  result = api_instance.get_automation_rule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_rule: #{e}"
end
```

#### Using the get_automation_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetAutomationRuleResponse>, Integer, Hash)> get_automation_rule_with_http_info(id)

```ruby
begin
  # Get a single automation rule.
  data, status_code, headers = api_instance.get_automation_rule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetAutomationRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetAutomationRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_automation_rule_export

> <GetAutomationRuleExportResponse> get_automation_rule_export

Export the user's full rule library as a portable recipe bundle.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # Export the user's full rule library as a portable recipe bundle.
  result = api_instance.get_automation_rule_export
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_rule_export: #{e}"
end
```

#### Using the get_automation_rule_export_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetAutomationRuleExportResponse>, Integer, Hash)> get_automation_rule_export_with_http_info

```ruby
begin
  # Export the user's full rule library as a portable recipe bundle.
  data, status_code, headers = api_instance.get_automation_rule_export_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetAutomationRuleExportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_rule_export_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetAutomationRuleExportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_automation_rule_export_by_id

> <GetAutomationRuleExportByIdResponse> get_automation_rule_export_by_id(id)

Export a single automation rule as a portable recipe.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Export a single automation rule as a portable recipe.
  result = api_instance.get_automation_rule_export_by_id(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_rule_export_by_id: #{e}"
end
```

#### Using the get_automation_rule_export_by_id_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetAutomationRuleExportByIdResponse>, Integer, Hash)> get_automation_rule_export_by_id_with_http_info(id)

```ruby
begin
  # Export a single automation rule as a portable recipe.
  data, status_code, headers = api_instance.get_automation_rule_export_by_id_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetAutomationRuleExportByIdResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_rule_export_by_id_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetAutomationRuleExportByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_automation_sharing_schedule

> <AutomationSharingScheduleResponse> get_automation_sharing_schedule(id)

One sharing schedule.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = 'id_example' # String | 

begin
  # One sharing schedule.
  result = api_instance.get_automation_sharing_schedule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_sharing_schedule: #{e}"
end
```

#### Using the get_automation_sharing_schedule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AutomationSharingScheduleResponse>, Integer, Hash)> get_automation_sharing_schedule_with_http_info(id)

```ruby
begin
  # One sharing schedule.
  data, status_code, headers = api_instance.get_automation_sharing_schedule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AutomationSharingScheduleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_automation_sharing_schedule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**AutomationSharingScheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_repricing_strategy

> <GetRepricingStrategyResponse> get_repricing_strategy

The repricing strategies with the settings each takes, the settings every strategy takes, how often an assignment can check, and the approval modes.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # The repricing strategies with the settings each takes, the settings every strategy takes, how often an assignment can check, and the approval modes.
  result = api_instance.get_repricing_strategy
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_repricing_strategy: #{e}"
end
```

#### Using the get_repricing_strategy_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetRepricingStrategyResponse>, Integer, Hash)> get_repricing_strategy_with_http_info

```ruby
begin
  # The repricing strategies with the settings each takes, the settings every strategy takes, how often an assignment can check, and the approval modes.
  data, status_code, headers = api_instance.get_repricing_strategy_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetRepricingStrategyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->get_repricing_strategy_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetRepricingStrategyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_automation_activity_events

> <ListAutomationActivityEventsResponse> list_automation_activity_events(opts)

The activity tracker: every share, relist, bump, offer and follow your automations made.

Newest first. Each row: `at`, `platform`, `action`, `status` (done | failed | skipped), the `listingId` and `listingTitle` (or the follow `target`), `reason` + `reasonLabel` when skipped (excluded by filter, daily cap reached, likers got an offer recently…), `error` when failed, and the workflow and run.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
opts = {
  range: '24h', # String | The window: last 24 hours, 7 days or 30 days.
  view: 'shares', # String | Only one family of actions.
  action: 'self_share', # String | 
  platform: 'platform_example', # String | A marketplace id, e.g. poshmark.
  status: 'done', # String | 
  workflow_id: '38400000-8cf0-11bd-b23e-10b96e4ef00d', # String | 
  page: 56, # Integer | 
  limit: 56 # Integer | 
}

begin
  # The activity tracker: every share, relist, bump, offer and follow your automations made.
  result = api_instance.list_automation_activity_events(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_automation_activity_events: #{e}"
end
```

#### Using the list_automation_activity_events_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListAutomationActivityEventsResponse>, Integer, Hash)> list_automation_activity_events_with_http_info(opts)

```ruby
begin
  # The activity tracker: every share, relist, bump, offer and follow your automations made.
  data, status_code, headers = api_instance.list_automation_activity_events_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListAutomationActivityEventsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_automation_activity_events_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **range** | **String** | The window: last 24 hours, 7 days or 30 days. | [optional][default to &#39;24h&#39;] |
| **view** | **String** | Only one family of actions. | [optional] |
| **action** | **String** |  | [optional] |
| **platform** | **String** | A marketplace id, e.g. poshmark. | [optional] |
| **status** | **String** |  | [optional] |
| **workflow_id** | **String** |  | [optional] |
| **page** | **Integer** |  | [optional][default to 1] |
| **limit** | **Integer** |  | [optional][default to 25] |

### Return type

**ListAutomationActivityEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_automation_rules

> <ListAutomationRulesResponse> list_automation_rules

List automation rules.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # List automation rules.
  result = api_instance.list_automation_rules
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_automation_rules: #{e}"
end
```

#### Using the list_automation_rules_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListAutomationRulesResponse>, Integer, Hash)> list_automation_rules_with_http_info

```ruby
begin
  # List automation rules.
  data, status_code, headers = api_instance.list_automation_rules_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListAutomationRulesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_automation_rules_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListAutomationRulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_automation_runs

> <ListAutomationRunsResponse> list_automation_runs(opts)

Per-fire history for automation rules and workflow chain runs.

Deprecated: use /v1/workflow-runs.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
opts = {
  rule_id: '38400000-8cf0-11bd-b23e-10b96e4ef00d', # String | 
  chain_id: '38400000-8cf0-11bd-b23e-10b96e4ef00d', # String | 
  limit: 56 # Integer | 
}

begin
  # Per-fire history for automation rules and workflow chain runs.
  result = api_instance.list_automation_runs(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_automation_runs: #{e}"
end
```

#### Using the list_automation_runs_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListAutomationRunsResponse>, Integer, Hash)> list_automation_runs_with_http_info(opts)

```ruby
begin
  # Per-fire history for automation rules and workflow chain runs.
  data, status_code, headers = api_instance.list_automation_runs_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListAutomationRunsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_automation_runs_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **rule_id** | **String** |  | [optional] |
| **chain_id** | **String** |  | [optional] |
| **limit** | **Integer** |  | [optional][default to 100] |

### Return type

**ListAutomationRunsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_automation_sharing_schedule_options

> <ListAutomationSharingScheduleOptionsResponse> list_automation_sharing_schedule_options

Every marketplace a sharing schedule can run on, with what it supports: share and/or bump, parties, follow-back and return shares.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # Every marketplace a sharing schedule can run on, with what it supports: share and/or bump, parties, follow-back and return shares.
  result = api_instance.list_automation_sharing_schedule_options
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_automation_sharing_schedule_options: #{e}"
end
```

#### Using the list_automation_sharing_schedule_options_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListAutomationSharingScheduleOptionsResponse>, Integer, Hash)> list_automation_sharing_schedule_options_with_http_info

```ruby
begin
  # Every marketplace a sharing schedule can run on, with what it supports: share and/or bump, parties, follow-back and return shares.
  data, status_code, headers = api_instance.list_automation_sharing_schedule_options_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListAutomationSharingScheduleOptionsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_automation_sharing_schedule_options_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListAutomationSharingScheduleOptionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_automation_sharing_schedules

> <ListAutomationSharingSchedulesResponse> list_automation_sharing_schedules

Sharing schedules: per marketplace, what is shared or bumped, in which order and pace, in which active window, how many rounds a day, with on/off, the last and the next run.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # Sharing schedules: per marketplace, what is shared or bumped, in which order and pace, in which active window, how many rounds a day, with on/off, the last and the next run.
  result = api_instance.list_automation_sharing_schedules
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_automation_sharing_schedules: #{e}"
end
```

#### Using the list_automation_sharing_schedules_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListAutomationSharingSchedulesResponse>, Integer, Hash)> list_automation_sharing_schedules_with_http_info

```ruby
begin
  # Sharing schedules: per marketplace, what is shared or bumped, in which order and pace, in which active window, how many rounds a day, with on/off, the last and the next run.
  data, status_code, headers = api_instance.list_automation_sharing_schedules_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListAutomationSharingSchedulesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_automation_sharing_schedules_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListAutomationSharingSchedulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_reprice_events

> <ListRepriceEventsResponse> list_reprice_events(opts)

Reprice decisions, newest first: applied, held at a floor, or pending approval (pending=true for only those waiting).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
opts = {
  pending: 'true', # String | 
  listing_id: 'listing_id_example', # String | 
  limit: 8.14 # Float | 
}

begin
  # Reprice decisions, newest first: applied, held at a floor, or pending approval (pending=true for only those waiting).
  result = api_instance.list_reprice_events(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_reprice_events: #{e}"
end
```

#### Using the list_reprice_events_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListRepriceEventsResponse>, Integer, Hash)> list_reprice_events_with_http_info(opts)

```ruby
begin
  # Reprice decisions, newest first: applied, held at a floor, or pending approval (pending=true for only those waiting).
  data, status_code, headers = api_instance.list_reprice_events_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListRepriceEventsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_reprice_events_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pending** | **String** |  | [optional] |
| **listing_id** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |

### Return type

**ListRepriceEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_repricing_assignments

> <ListRepricingAssignmentsResponse> list_repricing_assignments

Repricing assignments: which listings are repriced with which strategy, floor and approval mode, with the last price moved, the next check and how many changes wait for approval.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new

begin
  # Repricing assignments: which listings are repriced with which strategy, floor and approval mode, with the last price moved, the next check and how many changes wait for approval.
  result = api_instance.list_repricing_assignments
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_repricing_assignments: #{e}"
end
```

#### Using the list_repricing_assignments_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListRepricingAssignmentsResponse>, Integer, Hash)> list_repricing_assignments_with_http_info

```ruby
begin
  # Repricing assignments: which listings are repriced with which strategy, floor and approval mode, with the last price moved, the next check and how many changes wait for approval.
  data, status_code, headers = api_instance.list_repricing_assignments_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListRepricingAssignmentsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->list_repricing_assignments_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListRepricingAssignmentsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_automation_guardrail

> <AutomationResponse> update_automation_guardrail(opts)

Update the store's automation guardrails.

Only the fields sent change. `platformCaps` replaces the seller's own daily limits (`{ poshmark: { shares: 6000 } }`; a missing action uses the recommended limit, max 100000). `quietHours` is `{ start: \"HH:MM\", end: \"HH:MM\", tz?, days? }` (days 0 = Sunday) or null. Price safety is in basis points (2500 = 25%), null = off. Returns the guardrails.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
opts = {
  update_automation_guardrail_request: Crossly::UpdateAutomationGuardrailRequest.new # UpdateAutomationGuardrailRequest | 
}

begin
  # Update the store's automation guardrails.
  result = api_instance.update_automation_guardrail(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->update_automation_guardrail: #{e}"
end
```

#### Using the update_automation_guardrail_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AutomationResponse>, Integer, Hash)> update_automation_guardrail_with_http_info(opts)

```ruby
begin
  # Update the store's automation guardrails.
  data, status_code, headers = api_instance.update_automation_guardrail_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AutomationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->update_automation_guardrail_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_automation_guardrail_request** | **UpdateAutomationGuardrailRequest** |  | [optional] |

### Return type

**AutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_automation_rule

> <GetAutomationRuleResponse> update_automation_rule(id)

Update an automation rule (full replace).

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Update an automation rule (full replace).
  result = api_instance.update_automation_rule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->update_automation_rule: #{e}"
end
```

#### Using the update_automation_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetAutomationRuleResponse>, Integer, Hash)> update_automation_rule_with_http_info(id)

```ruby
begin
  # Update an automation rule (full replace).
  data, status_code, headers = api_instance.update_automation_rule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetAutomationRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->update_automation_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetAutomationRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_automation_sharing_schedule

> <AutomationSharingScheduleResponse> update_automation_sharing_schedule(id, opts)

Change a sharing schedule (any setting; the marketplace is fixed), or pause / resume it with enabled.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = 'id_example' # String | 
opts = {
  update_automation_sharing_schedule_request: Crossly::UpdateAutomationSharingScheduleRequest.new # UpdateAutomationSharingScheduleRequest | 
}

begin
  # Change a sharing schedule (any setting; the marketplace is fixed), or pause / resume it with enabled.
  result = api_instance.update_automation_sharing_schedule(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->update_automation_sharing_schedule: #{e}"
end
```

#### Using the update_automation_sharing_schedule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AutomationSharingScheduleResponse>, Integer, Hash)> update_automation_sharing_schedule_with_http_info(id, opts)

```ruby
begin
  # Change a sharing schedule (any setting; the marketplace is fixed), or pause / resume it with enabled.
  data, status_code, headers = api_instance.update_automation_sharing_schedule_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AutomationSharingScheduleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->update_automation_sharing_schedule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_automation_sharing_schedule_request** | **UpdateAutomationSharingScheduleRequest** |  | [optional] |

### Return type

**AutomationSharingScheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_repricing_assignment

> <CreateRepricingAssignmentResponse> update_repricing_assignment(id, opts)

Change a repricing assignment (any field; a new strategy starts from the params sent with it), or pause / resume it with enabled.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::AutomationApi.new
id = 'id_example' # String | 
opts = {
  update_repricing_assignment_request: Crossly::UpdateRepricingAssignmentRequest.new # UpdateRepricingAssignmentRequest | 
}

begin
  # Change a repricing assignment (any field; a new strategy starts from the params sent with it), or pause / resume it with enabled.
  result = api_instance.update_repricing_assignment(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->update_repricing_assignment: #{e}"
end
```

#### Using the update_repricing_assignment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateRepricingAssignmentResponse>, Integer, Hash)> update_repricing_assignment_with_http_info(id, opts)

```ruby
begin
  # Change a repricing assignment (any field; a new strategy starts from the params sent with it), or pause / resume it with enabled.
  data, status_code, headers = api_instance.update_repricing_assignment_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateRepricingAssignmentResponse>
rescue Crossly::ApiError => e
  puts "Error when calling AutomationApi->update_repricing_assignment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_repricing_assignment_request** | **UpdateRepricingAssignmentRequest** |  | [optional] |

### Return type

**CreateRepricingAssignmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

