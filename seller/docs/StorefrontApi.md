# Crossly::StorefrontApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_storefront_consignment_consignor**](StorefrontApi.md#create_storefront_consignment_consignor) | **POST** /v1/storefront/consignment/consignors | Add a consignor and their first agreement (the store’s default terms unless &#x60;agreement&#x60; is sent). A Stripe Connect payout method needs their &#x60;stripeAccountId&#x60;. |
| [**create_storefront_consignment_consignor_agreement**](StorefrontApi.md#create_storefront_consignment_consignor_agreement) | **POST** /v1/storefront/consignment/consignors/{id}/agreements | A new agreement for a consignor (new terms, or their signature: &#x60;signed&#x60; + &#x60;signatureName&#x60;). Items taken in from now on use it; items already in keep the split they came in on. |
| [**create_storefront_consignment_consignor_item**](StorefrontApi.md#create_storefront_consignment_consignor_item) | **POST** /v1/storefront/consignment/consignors/{id}/items | Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods). |
| [**create_storefront_consignment_consignor_payout**](StorefrontApi.md#create_storefront_consignment_consignor_payout) | **POST** /v1/storefront/consignment/consignors/{id}/payouts | Mark money paid to a consignor (&#x60;amountCents&#x60;, at most what is owed). &#x60;method&#x60; manual (default) or stripe_connect_transfer with the &#x60;stripeTransferId&#x60; you made. |
| [**create_storefront_consignment_intake_accept**](StorefrontApi.md#create_storefront_consignment_intake_accept) | **POST** /v1/storefront/consignment/intakes/{id}/accept | Accept a lot into inventory: one item per &#x60;items&#x60; entry (else &#x60;itemCount&#x60; items from the description), for &#x60;consignorId&#x60; or a new consignor from the sender. Items with photos get a Magic List AI draft (&#x60;magicDraft&#x60;, default true); nothing is published. |
| [**create_storefront_consignment_intake_decline**](StorefrontApi.md#create_storefront_consignment_intake_decline) | **POST** /v1/storefront/consignment/intakes/{id}/decline | Decline a lot, with an optional &#x60;reason&#x60;. |
| [**create_storefront_consignment_item_resolve**](StorefrontApi.md#create_storefront_consignment_item_resolve) | **POST** /v1/storefront/consignment/items/{id}/resolve | Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days). |
| [**create_storefront_highlight**](StorefrontApi.md#create_storefront_highlight) | **POST** /v1/storefront/highlights | Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store. |
| [**create_storefront_highlight_item**](StorefrontApi.md#create_storefront_highlight_item) | **POST** /v1/storefront/highlights/{id}/items | Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped. |
| [**create_storefront_profile_suggest_shelve**](StorefrontApi.md#create_storefront_profile_suggest_shelve) | **POST** /v1/storefront/profile/suggest-shelves | Profile shelves proposed from your top tags and categories (not saved). |
| [**create_storefront_review_import**](StorefrontApi.md#create_storefront_review_import) | **POST** /v1/storefront/reviews/import | Copy new feedback from eBay and Etsy now (or just &#x60;platform&#x60;). Each result says how many were added and updated, or why it did not run (not connected, already running). |
| [**create_storefront_review_reply**](StorefrontApi.md#create_storefront_review_reply) | **POST** /v1/storefront/reviews/{id}/reply | Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only. |
| [**create_storefront_review_suggest_reply**](StorefrontApi.md#create_storefront_review_suggest_reply) | **POST** /v1/storefront/reviews/{id}/suggest-reply | Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted. |
| [**create_storefront_section**](StorefrontApi.md#create_storefront_section) | **POST** /v1/storefront/sections | Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config. |
| [**create_storefront_site_post**](StorefrontApi.md#create_storefront_site_post) | **POST** /v1/storefront/site/posts | Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted. |
| [**create_storefront_site_post_publish**](StorefrontApi.md#create_storefront_site_post_publish) | **POST** /v1/storefront/site/posts/{id}/publish | Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap. |
| [**create_storefront_site_post_unpublish**](StorefrontApi.md#create_storefront_site_post_unpublish) | **POST** /v1/storefront/site/posts/{id}/unpublish | Take a Journal post down (its draft is kept). |
| [**create_storefront_site_preview**](StorefrontApi.md#create_storefront_site_preview) | **POST** /v1/storefront/site/preview | Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true). |
| [**create_storefront_site_publish**](StorefrontApi.md#create_storefront_site_publish) | **POST** /v1/storefront/site/publish | Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept). |
| [**create_storefront_site_resolve**](StorefrontApi.md#create_storefront_site_resolve) | **POST** /v1/storefront/site/resolve | The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match. |
| [**create_storefront_site_starter**](StorefrontApi.md#create_storefront_site_starter) | **POST** /v1/storefront/site/starter | Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first. |
| [**create_storefront_site_suggest**](StorefrontApi.md#create_storefront_site_suggest) | **POST** /v1/storefront/site/suggest | Auto-build: website sections proposed from your top tags and categories (not saved). |
| [**create_storefront_site_version_restore**](StorefrontApi.md#create_storefront_site_version_restore) | **POST** /v1/storefront/site/versions/{id}/restore | Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live. |
| [**create_storefront_trade_site_publish**](StorefrontApi.md#create_storefront_trade_site_publish) | **POST** /v1/storefront/trade-site/publish | Publish the trade site draft (a version is kept). |
| [**create_storefront_trade_site_resolve**](StorefrontApi.md#create_storefront_trade_site_resolve) | **POST** /v1/storefront/trade-site/resolve | The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match. |
| [**create_storefront_trade_site_starter**](StorefrontApi.md#create_storefront_trade_site_starter) | **POST** /v1/storefront/trade-site/starter | Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first. |
| [**create_storefront_trade_site_suggest**](StorefrontApi.md#create_storefront_trade_site_suggest) | **POST** /v1/storefront/trade-site/suggest | Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved. |
| [**delete_storefront_highlight**](StorefrontApi.md#delete_storefront_highlight) | **DELETE** /v1/storefront/highlights/{id} | Delete a highlight and its saved stories. The original stories are unaffected. |
| [**delete_storefront_highlight_item**](StorefrontApi.md#delete_storefront_highlight_item) | **DELETE** /v1/storefront/highlights/{id}/items/{itemId} | Remove one saved story from a highlight. |
| [**delete_storefront_section**](StorefrontApi.md#delete_storefront_section) | **DELETE** /v1/storefront/sections/{id} | Remove a section. Listings on a removed shelf stay live. |
| [**delete_storefront_site_post**](StorefrontApi.md#delete_storefront_site_post) | **DELETE** /v1/storefront/site/posts/{id} | Delete a Journal post. |
| [**get_storefront**](StorefrontApi.md#get_storefront) | **GET** /v1/storefront | Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published. |
| [**get_storefront_consignment_consignor**](StorefrontApi.md#get_storefront_consignment_consignor) | **GET** /v1/storefront/consignment/consignors/{id} | One consignor: their agreements (newest &#x3D; current), items (active, sold, ended, with share and due date) and payouts. |
| [**get_storefront_consignment_consignor_statement**](StorefrontApi.md#get_storefront_consignment_consignor_statement) | **GET** /v1/storefront/consignment/consignors/{id}/statement | A consignor’s statement for &#x60;month&#x60; (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed. |
| [**get_storefront_consignment_needs_you**](StorefrontApi.md#get_storefront_consignment_needs_you) | **GET** /v1/storefront/consignment/needs-you | What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names). |
| [**get_storefront_consignment_setting**](StorefrontApi.md#get_storefront_consignment_setting) | **GET** /v1/storefront/consignment/settings | Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold). |
| [**get_storefront_merch**](StorefrontApi.md#get_storefront_merch) | **GET** /v1/storefront/merch | Your store&#39;s live listings by tag, category, condition and brand, with the price range: what product sources can select. |
| [**get_storefront_profile**](StorefrontApi.md#get_storefront_profile) | **GET** /v1/storefront/profile | Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options. |
| [**get_storefront_review_summary**](StorefrontApi.md#get_storefront_review_summary) | **GET** /v1/storefront/reviews/summary | The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when. |
| [**get_storefront_shipping**](StorefrontApi.md#get_storefront_shipping) | **GET** /v1/storefront/shipping | Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store). |
| [**get_storefront_site**](StorefrontApi.md#get_storefront_site) | **GET** /v1/storefront/site | Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain. |
| [**get_storefront_site_post**](StorefrontApi.md#get_storefront_site_post) | **GET** /v1/storefront/site/posts/{id} | One Journal post: its draft, what is live, status and dates. |
| [**get_storefront_trade_site**](StorefrontApi.md#get_storefront_trade_site) | **GET** /v1/storefront/trade-site | Your store&#39;s trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only). |
| [**list_storefront_consignment_consignors**](StorefrontApi.md#list_storefront_consignment_consignors) | **GET** /v1/storefront/consignment/consignors | Your consignors with items, sold and owed (cents). Filters: &#x60;q&#x60; (name, email, phone), &#x60;status&#x60; (active | archived | all), &#x60;owed&#x60; (owed | all), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). |
| [**list_storefront_consignment_intakes**](StorefrontApi.md#list_storefront_consignment_intakes) | **GET** /v1/storefront/consignment/intakes | Lots sent through your public Consign with us page. &#x60;status&#x60; pending (default) | accepted | declined | all, &#x60;page&#x60;, &#x60;pageSize&#x60;. |
| [**list_storefront_highlights**](StorefrontApi.md#list_storefront_highlights) | **GET** /v1/storefront/highlights | Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included. |
| [**list_storefront_reviews**](StorefrontApi.md#list_storefront_reviews) | **GET** /v1/storefront/reviews | Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: &#x60;q&#x60; (text or item), &#x60;source&#x60; (crossly | ebay | etsy | all), &#x60;rating&#x60; (1-5 | all), &#x60;reply&#x60; (needs | replied | all), &#x60;visibility&#x60; (shown | hidden | featured | all), &#x60;sort&#x60; (newest | oldest | lowest | highest), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). |
| [**list_storefront_sections**](StorefrontApi.md#list_storefront_sections) | **GET** /v1/storefront/sections | Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves. |
| [**list_storefront_site_posts**](StorefrontApi.md#list_storefront_site_posts) | **GET** /v1/storefront/site/posts | Your website&#39;s Journal posts (drafts and published), newest change first. |
| [**list_storefront_site_versions**](StorefrontApi.md#list_storefront_site_versions) | **GET** /v1/storefront/site/versions | Saved versions of the website, newest first (publish, restore and template points; up to 30). |
| [**list_storefront_story_archive**](StorefrontApi.md#list_storefront_story_archive) | **GET** /v1/storefront/stories/archive | Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before &#x3D; meta.nextCursor of the previous page. |
| [**update_storefront**](StorefrontApi.md#update_storefront) | **PUT** /v1/storefront | Update your storefront design. Omitted fields are unchanged, null clears. published&#x3D;false keeps the design as a draft and buyers see the standard storefront. |
| [**update_storefront_consignment_consignor**](StorefrontApi.md#update_storefront_consignment_consignor) | **PATCH** /v1/storefront/consignment/consignors/{id} | Change a consignor’s contact, payout method, notes or default split, or archive them (&#x60;archived: true&#x60;). |
| [**update_storefront_consignment_setting**](StorefrontApi.md#update_storefront_consignment_setting) | **PATCH** /v1/storefront/consignment/settings | Change the consignment settings: &#x60;accepting&#x60;, &#x60;showOnProfile&#x60;, &#x60;intro&#x60;, &#x60;terms&#x60; { splitBps, minPriceCents, durationDays, unsoldAction }. |
| [**update_storefront_highlight**](StorefrontApi.md#update_storefront_highlight) | **PATCH** /v1/storefront/highlights/{id} | Rename a highlight or change its cover (coverUrl null &#x3D; use the first story). |
| [**update_storefront_highlight_item_order**](StorefrontApi.md#update_storefront_highlight_item_order) | **PUT** /v1/storefront/highlights/{id}/items/order | Set the order of a highlight’s saved stories: every item id, first to last. |
| [**update_storefront_highlight_order**](StorefrontApi.md#update_storefront_highlight_order) | **PUT** /v1/storefront/highlights/order | Set the highlight order in one call: every highlight id, first to last. |
| [**update_storefront_profile**](StorefrontApi.md#update_storefront_profile) | **PUT** /v1/storefront/profile | Replace your shop profile (a complete ShopProfile). Saved straight away. |
| [**update_storefront_review**](StorefrontApi.md#update_storefront_review) | **PATCH** /v1/storefront/reviews/{id} | Take a review off your showcase (&#x60;hidden&#x60;) or pin it to its front (&#x60;featured&#x60;). Hiding never removes a review from your public list or your rating. |
| [**update_storefront_section**](StorefrontApi.md#update_storefront_section) | **PATCH** /v1/storefront/sections/{id} | Rename, show/hide, refill (listings shelves) or reconfigure a section. |
| [**update_storefront_section_reorder**](StorefrontApi.md#update_storefront_section_reorder) | **PUT** /v1/storefront/sections/reorder | Set the section order in one atomic call: every section id, top to bottom. |
| [**update_storefront_shipping**](StorefrontApi.md#update_storefront_shipping) | **PUT** /v1/storefront/shipping | Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin). |
| [**update_storefront_site_draft**](StorefrontApi.md#update_storefront_site_draft) | **PUT** /v1/storefront/site/draft | Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish. |
| [**update_storefront_site_enabled**](StorefrontApi.md#update_storefront_site_enabled) | **PUT** /v1/storefront/site/enabled | Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile. |
| [**update_storefront_site_post**](StorefrontApi.md#update_storefront_site_post) | **PUT** /v1/storefront/site/posts/{id} | Save a Journal post&#39;s draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish. |
| [**update_storefront_trade_site_draft**](StorefrontApi.md#update_storefront_trade_site_draft) | **PUT** /v1/storefront/trade-site/draft | Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized. |
| [**update_storefront_trade_site_enabled**](StorefrontApi.md#update_storefront_trade_site_enabled) | **PUT** /v1/storefront/trade-site/enabled | Switch the trade site on (needs a publish first) or off. |
| [**update_storefront_trade_site_gating**](StorefrontApi.md#update_storefront_trade_site_gating) | **PUT** /v1/storefront/trade-site/gating | Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page). |


## create_storefront_consignment_consignor

> <CreateStorefrontConsignmentConsignorResponse> create_storefront_consignment_consignor(opts)

Add a consignor and their first agreement (the store’s default terms unless `agreement` is sent). A Stripe Connect payout method needs their `stripeAccountId`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  create_storefront_consignment_consignor_request: Crossly::CreateStorefrontConsignmentConsignorRequest.new({name: 'name_example'}) # CreateStorefrontConsignmentConsignorRequest | 
}

begin
  # Add a consignor and their first agreement (the store’s default terms unless `agreement` is sent). A Stripe Connect payout method needs their `stripeAccountId`.
  result = api_instance.create_storefront_consignment_consignor(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_consignor: #{e}"
end
```

#### Using the create_storefront_consignment_consignor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontConsignmentConsignorResponse>, Integer, Hash)> create_storefront_consignment_consignor_with_http_info(opts)

```ruby
begin
  # Add a consignor and their first agreement (the store’s default terms unless `agreement` is sent). A Stripe Connect payout method needs their `stripeAccountId`.
  data, status_code, headers = api_instance.create_storefront_consignment_consignor_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontConsignmentConsignorResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_consignor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_storefront_consignment_consignor_request** | **CreateStorefrontConsignmentConsignorRequest** |  | [optional] |

### Return type

**CreateStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_consignment_consignor_agreement

> <CreateStorefrontConsignmentConsignorAgreementResponse> create_storefront_consignment_consignor_agreement(id, opts)

A new agreement for a consignor (new terms, or their signature: `signed` + `signatureName`). Items taken in from now on use it; items already in keep the split they came in on.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  create_storefront_consignment_consignor_agreement_request: Crossly::CreateStorefrontConsignmentConsignorAgreementRequest.new({terms: Crossly::CreateStorefrontConsignmentConsignorAgreementRequestTerms.new({split_bps: 3.56, min_price_cents: 3.56, duration_days: 3.56, unsold_action: 'reduce'})}) # CreateStorefrontConsignmentConsignorAgreementRequest | 
}

begin
  # A new agreement for a consignor (new terms, or their signature: `signed` + `signatureName`). Items taken in from now on use it; items already in keep the split they came in on.
  result = api_instance.create_storefront_consignment_consignor_agreement(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_consignor_agreement: #{e}"
end
```

#### Using the create_storefront_consignment_consignor_agreement_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontConsignmentConsignorAgreementResponse>, Integer, Hash)> create_storefront_consignment_consignor_agreement_with_http_info(id, opts)

```ruby
begin
  # A new agreement for a consignor (new terms, or their signature: `signed` + `signatureName`). Items taken in from now on use it; items already in keep the split they came in on.
  data, status_code, headers = api_instance.create_storefront_consignment_consignor_agreement_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontConsignmentConsignorAgreementResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_consignor_agreement_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_storefront_consignment_consignor_agreement_request** | **CreateStorefrontConsignmentConsignorAgreementRequest** |  | [optional] |

### Return type

**CreateStorefrontConsignmentConsignorAgreementResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_consignment_consignor_item

> <DeleteLiveClipResponse> create_storefront_consignment_consignor_item(id, opts)

Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  list_vault_market_supply_declared_values_item: Crossly::ListVaultMarketSupplyDeclaredValuesItem.new({inventory_item_id: 'inventory_item_id_example'}) # ListVaultMarketSupplyDeclaredValuesItem | 
}

begin
  # Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).
  result = api_instance.create_storefront_consignment_consignor_item(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_consignor_item: #{e}"
end
```

#### Using the create_storefront_consignment_consignor_item_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> create_storefront_consignment_consignor_item_with_http_info(id, opts)

```ruby
begin
  # Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).
  data, status_code, headers = api_instance.create_storefront_consignment_consignor_item_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_consignor_item_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **list_vault_market_supply_declared_values_item** | **ListVaultMarketSupplyDeclaredValuesItem** |  | [optional] |

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_consignment_consignor_payout

> <CreateStorefrontConsignmentConsignorPayoutResponse> create_storefront_consignment_consignor_payout(id, opts)

Mark money paid to a consignor (`amountCents`, at most what is owed). `method` manual (default) or stripe_connect_transfer with the `stripeTransferId` you made.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  create_storefront_consignment_consignor_payout_request: Crossly::CreateStorefrontConsignmentConsignorPayoutRequest.new({amount_cents: 3.56}) # CreateStorefrontConsignmentConsignorPayoutRequest | 
}

begin
  # Mark money paid to a consignor (`amountCents`, at most what is owed). `method` manual (default) or stripe_connect_transfer with the `stripeTransferId` you made.
  result = api_instance.create_storefront_consignment_consignor_payout(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_consignor_payout: #{e}"
end
```

#### Using the create_storefront_consignment_consignor_payout_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontConsignmentConsignorPayoutResponse>, Integer, Hash)> create_storefront_consignment_consignor_payout_with_http_info(id, opts)

```ruby
begin
  # Mark money paid to a consignor (`amountCents`, at most what is owed). `method` manual (default) or stripe_connect_transfer with the `stripeTransferId` you made.
  data, status_code, headers = api_instance.create_storefront_consignment_consignor_payout_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontConsignmentConsignorPayoutResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_consignor_payout_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_storefront_consignment_consignor_payout_request** | **CreateStorefrontConsignmentConsignorPayoutRequest** |  | [optional] |

### Return type

**CreateStorefrontConsignmentConsignorPayoutResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_consignment_intake_accept

> <CreateStorefrontConsignmentIntakeAcceptResponse> create_storefront_consignment_intake_accept(id, opts)

Accept a lot into inventory: one item per `items` entry (else `itemCount` items from the description), for `consignorId` or a new consignor from the sender. Items with photos get a Magic List AI draft (`magicDraft`, default true); nothing is published.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  create_storefront_consignment_intake_accept_request: Crossly::CreateStorefrontConsignmentIntakeAcceptRequest.new # CreateStorefrontConsignmentIntakeAcceptRequest | 
}

begin
  # Accept a lot into inventory: one item per `items` entry (else `itemCount` items from the description), for `consignorId` or a new consignor from the sender. Items with photos get a Magic List AI draft (`magicDraft`, default true); nothing is published.
  result = api_instance.create_storefront_consignment_intake_accept(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_intake_accept: #{e}"
end
```

#### Using the create_storefront_consignment_intake_accept_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontConsignmentIntakeAcceptResponse>, Integer, Hash)> create_storefront_consignment_intake_accept_with_http_info(id, opts)

```ruby
begin
  # Accept a lot into inventory: one item per `items` entry (else `itemCount` items from the description), for `consignorId` or a new consignor from the sender. Items with photos get a Magic List AI draft (`magicDraft`, default true); nothing is published.
  data, status_code, headers = api_instance.create_storefront_consignment_intake_accept_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontConsignmentIntakeAcceptResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_intake_accept_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_storefront_consignment_intake_accept_request** | **CreateStorefrontConsignmentIntakeAcceptRequest** |  | [optional] |

### Return type

**CreateStorefrontConsignmentIntakeAcceptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_consignment_intake_decline

> <CreateStorefrontConsignmentIntakeDeclineResponse> create_storefront_consignment_intake_decline(id, opts)

Decline a lot, with an optional `reason`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  create_storefront_consignment_intake_decline_request: Crossly::CreateStorefrontConsignmentIntakeDeclineRequest.new # CreateStorefrontConsignmentIntakeDeclineRequest | 
}

begin
  # Decline a lot, with an optional `reason`.
  result = api_instance.create_storefront_consignment_intake_decline(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_intake_decline: #{e}"
end
```

#### Using the create_storefront_consignment_intake_decline_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontConsignmentIntakeDeclineResponse>, Integer, Hash)> create_storefront_consignment_intake_decline_with_http_info(id, opts)

```ruby
begin
  # Decline a lot, with an optional `reason`.
  data, status_code, headers = api_instance.create_storefront_consignment_intake_decline_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontConsignmentIntakeDeclineResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_intake_decline_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_storefront_consignment_intake_decline_request** | **CreateStorefrontConsignmentIntakeDeclineRequest** |  | [optional] |

### Return type

**CreateStorefrontConsignmentIntakeDeclineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_consignment_item_resolve

> <CreateStorefrontConsignmentItemResolveResponse> create_storefront_consignment_item_resolve(id, opts)

Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  create_storefront_consignment_item_resolve_request: Crossly::CreateStorefrontConsignmentItemResolveRequest.new({resolution: 'returned'}) # CreateStorefrontConsignmentItemResolveRequest | 
}

begin
  # Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).
  result = api_instance.create_storefront_consignment_item_resolve(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_item_resolve: #{e}"
end
```

#### Using the create_storefront_consignment_item_resolve_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontConsignmentItemResolveResponse>, Integer, Hash)> create_storefront_consignment_item_resolve_with_http_info(id, opts)

```ruby
begin
  # Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).
  data, status_code, headers = api_instance.create_storefront_consignment_item_resolve_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontConsignmentItemResolveResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_consignment_item_resolve_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_storefront_consignment_item_resolve_request** | **CreateStorefrontConsignmentItemResolveRequest** |  | [optional] |

### Return type

**CreateStorefrontConsignmentItemResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_highlight

> <CreateStorefrontHighlightResponse> create_storefront_highlight(opts)

Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  create_storefront_highlight_request: Crossly::CreateStorefrontHighlightRequest.new({title: 'title_example'}) # CreateStorefrontHighlightRequest | 
}

begin
  # Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.
  result = api_instance.create_storefront_highlight(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_highlight: #{e}"
end
```

#### Using the create_storefront_highlight_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontHighlightResponse>, Integer, Hash)> create_storefront_highlight_with_http_info(opts)

```ruby
begin
  # Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.
  data, status_code, headers = api_instance.create_storefront_highlight_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontHighlightResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_highlight_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_storefront_highlight_request** | **CreateStorefrontHighlightRequest** |  | [optional] |

### Return type

**CreateStorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_highlight_item

> <StorefrontHighlightResponse> create_storefront_highlight_item(id, opts)

Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  create_storefront_highlight_item_request: Crossly::CreateStorefrontHighlightItemRequest.new({story_ids: ['story_ids_example']}) # CreateStorefrontHighlightItemRequest | 
}

begin
  # Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.
  result = api_instance.create_storefront_highlight_item(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_highlight_item: #{e}"
end
```

#### Using the create_storefront_highlight_item_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontHighlightResponse>, Integer, Hash)> create_storefront_highlight_item_with_http_info(id, opts)

```ruby
begin
  # Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.
  data, status_code, headers = api_instance.create_storefront_highlight_item_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontHighlightResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_highlight_item_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_storefront_highlight_item_request** | **CreateStorefrontHighlightItemRequest** |  | [optional] |

### Return type

**StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_profile_suggest_shelve

> <CreateStorefrontProfileSuggestShelveResponse> create_storefront_profile_suggest_shelve

Profile shelves proposed from your top tags and categories (not saved).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Profile shelves proposed from your top tags and categories (not saved).
  result = api_instance.create_storefront_profile_suggest_shelve
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_profile_suggest_shelve: #{e}"
end
```

#### Using the create_storefront_profile_suggest_shelve_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontProfileSuggestShelveResponse>, Integer, Hash)> create_storefront_profile_suggest_shelve_with_http_info

```ruby
begin
  # Profile shelves proposed from your top tags and categories (not saved).
  data, status_code, headers = api_instance.create_storefront_profile_suggest_shelve_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontProfileSuggestShelveResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_profile_suggest_shelve_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateStorefrontProfileSuggestShelveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_storefront_review_import

> <CreateStorefrontReviewImportResponse> create_storefront_review_import(opts)

Copy new feedback from eBay and Etsy now (or just `platform`). Each result says how many were added and updated, or why it did not run (not connected, already running).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  create_storefront_review_import_request: Crossly::CreateStorefrontReviewImportRequest.new # CreateStorefrontReviewImportRequest | 
}

begin
  # Copy new feedback from eBay and Etsy now (or just `platform`). Each result says how many were added and updated, or why it did not run (not connected, already running).
  result = api_instance.create_storefront_review_import(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_review_import: #{e}"
end
```

#### Using the create_storefront_review_import_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontReviewImportResponse>, Integer, Hash)> create_storefront_review_import_with_http_info(opts)

```ruby
begin
  # Copy new feedback from eBay and Etsy now (or just `platform`). Each result says how many were added and updated, or why it did not run (not connected, already running).
  data, status_code, headers = api_instance.create_storefront_review_import_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontReviewImportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_review_import_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_storefront_review_import_request** | **CreateStorefrontReviewImportRequest** |  | [optional] |

### Return type

**CreateStorefrontReviewImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_review_reply

> <UpdateStorefrontReviewResponse> create_storefront_review_reply(id, opts)

Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  body_request: Crossly::BodyRequest.new({body: 'body_example'}) # BodyRequest | 
}

begin
  # Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.
  result = api_instance.create_storefront_review_reply(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_review_reply: #{e}"
end
```

#### Using the create_storefront_review_reply_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateStorefrontReviewResponse>, Integer, Hash)> create_storefront_review_reply_with_http_info(id, opts)

```ruby
begin
  # Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.
  data, status_code, headers = api_instance.create_storefront_review_reply_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateStorefrontReviewResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_review_reply_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **body_request** | **BodyRequest** |  | [optional] |

### Return type

**UpdateStorefrontReviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_review_suggest_reply

> <CreateStorefrontReviewSuggestReplyResponse> create_storefront_review_suggest_reply(id, opts)

Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  create_storefront_review_suggest_reply_request: Crossly::CreateStorefrontReviewSuggestReplyRequest.new # CreateStorefrontReviewSuggestReplyRequest | 
}

begin
  # Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.
  result = api_instance.create_storefront_review_suggest_reply(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_review_suggest_reply: #{e}"
end
```

#### Using the create_storefront_review_suggest_reply_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontReviewSuggestReplyResponse>, Integer, Hash)> create_storefront_review_suggest_reply_with_http_info(id, opts)

```ruby
begin
  # Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.
  data, status_code, headers = api_instance.create_storefront_review_suggest_reply_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontReviewSuggestReplyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_review_suggest_reply_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_storefront_review_suggest_reply_request** | **CreateStorefrontReviewSuggestReplyRequest** |  | [optional] |

### Return type

**CreateStorefrontReviewSuggestReplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_section

> <StorefrontSectionResponse> create_storefront_section(opts)

Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  create_storefront_section_request: Crossly::CreateStorefrontSectionRequest.new # CreateStorefrontSectionRequest | 
}

begin
  # Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.
  result = api_instance.create_storefront_section(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_section: #{e}"
end
```

#### Using the create_storefront_section_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontSectionResponse>, Integer, Hash)> create_storefront_section_with_http_info(opts)

```ruby
begin
  # Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.
  data, status_code, headers = api_instance.create_storefront_section_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontSectionResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_section_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_storefront_section_request** | **CreateStorefrontSectionRequest** |  | [optional] |

### Return type

**StorefrontSectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_site_post

> <StorefrontSitePostResponse> create_storefront_site_post(opts)

Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  create_storefront_site_post_request: Crossly::CreateStorefrontSitePostRequest.new # CreateStorefrontSitePostRequest | 
}

begin
  # Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.
  result = api_instance.create_storefront_site_post(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_post: #{e}"
end
```

#### Using the create_storefront_site_post_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontSitePostResponse>, Integer, Hash)> create_storefront_site_post_with_http_info(opts)

```ruby
begin
  # Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.
  data, status_code, headers = api_instance.create_storefront_site_post_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontSitePostResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_post_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_storefront_site_post_request** | **CreateStorefrontSitePostRequest** |  | [optional] |

### Return type

**StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_site_post_publish

> <StorefrontSitePostResponse> create_storefront_site_post_publish(id)

Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 

begin
  # Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.
  result = api_instance.create_storefront_site_post_publish(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_post_publish: #{e}"
end
```

#### Using the create_storefront_site_post_publish_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontSitePostResponse>, Integer, Hash)> create_storefront_site_post_publish_with_http_info(id)

```ruby
begin
  # Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.
  data, status_code, headers = api_instance.create_storefront_site_post_publish_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontSitePostResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_post_publish_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_storefront_site_post_unpublish

> <StorefrontSitePostResponse> create_storefront_site_post_unpublish(id)

Take a Journal post down (its draft is kept).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 

begin
  # Take a Journal post down (its draft is kept).
  result = api_instance.create_storefront_site_post_unpublish(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_post_unpublish: #{e}"
end
```

#### Using the create_storefront_site_post_unpublish_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontSitePostResponse>, Integer, Hash)> create_storefront_site_post_unpublish_with_http_info(id)

```ruby
begin
  # Take a Journal post down (its draft is kept).
  data, status_code, headers = api_instance.create_storefront_site_post_unpublish_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontSitePostResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_post_unpublish_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_storefront_site_preview

> <CreateStorefrontSitePreviewResponse> create_storefront_site_preview

Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).
  result = api_instance.create_storefront_site_preview
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_preview: #{e}"
end
```

#### Using the create_storefront_site_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontSitePreviewResponse>, Integer, Hash)> create_storefront_site_preview_with_http_info

```ruby
begin
  # Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).
  data, status_code, headers = api_instance.create_storefront_site_preview_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontSitePreviewResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_preview_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateStorefrontSitePreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_storefront_site_publish

> <StorefrontResponse2> create_storefront_site_publish

Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).
  result = api_instance.create_storefront_site_publish
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_publish: #{e}"
end
```

#### Using the create_storefront_site_publish_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse2>, Integer, Hash)> create_storefront_site_publish_with_http_info

```ruby
begin
  # Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).
  data, status_code, headers = api_instance.create_storefront_site_publish_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse2>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_publish_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_storefront_site_resolve

> <CreateStorefrontSiteResolveResponse> create_storefront_site_resolve

The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.
  result = api_instance.create_storefront_site_resolve
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_resolve: #{e}"
end
```

#### Using the create_storefront_site_resolve_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontSiteResolveResponse>, Integer, Hash)> create_storefront_site_resolve_with_http_info

```ruby
begin
  # The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.
  data, status_code, headers = api_instance.create_storefront_site_resolve_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontSiteResolveResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_resolve_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateStorefrontSiteResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_storefront_site_starter

> <StorefrontResponse2> create_storefront_site_starter

Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.
  result = api_instance.create_storefront_site_starter
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_starter: #{e}"
end
```

#### Using the create_storefront_site_starter_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse2>, Integer, Hash)> create_storefront_site_starter_with_http_info

```ruby
begin
  # Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.
  data, status_code, headers = api_instance.create_storefront_site_starter_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse2>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_starter_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_storefront_site_suggest

> <CreateStorefrontSiteSuggestResponse> create_storefront_site_suggest

Auto-build: website sections proposed from your top tags and categories (not saved).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Auto-build: website sections proposed from your top tags and categories (not saved).
  result = api_instance.create_storefront_site_suggest
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_suggest: #{e}"
end
```

#### Using the create_storefront_site_suggest_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontSiteSuggestResponse>, Integer, Hash)> create_storefront_site_suggest_with_http_info

```ruby
begin
  # Auto-build: website sections proposed from your top tags and categories (not saved).
  data, status_code, headers = api_instance.create_storefront_site_suggest_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontSiteSuggestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_suggest_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateStorefrontSiteSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_storefront_site_version_restore

> <StorefrontResponse3> create_storefront_site_version_restore(id)

Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 

begin
  # Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.
  result = api_instance.create_storefront_site_version_restore(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_version_restore: #{e}"
end
```

#### Using the create_storefront_site_version_restore_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse3>, Integer, Hash)> create_storefront_site_version_restore_with_http_info(id)

```ruby
begin
  # Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.
  data, status_code, headers = api_instance.create_storefront_site_version_restore_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse3>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_site_version_restore_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_storefront_trade_site_publish

> <StorefrontResponse2> create_storefront_trade_site_publish(opts)

Publish the trade site draft (a version is kept).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  create_storefront_trade_site_publish_request: Crossly::CreateStorefrontTradeSitePublishRequest.new # CreateStorefrontTradeSitePublishRequest | 
}

begin
  # Publish the trade site draft (a version is kept).
  result = api_instance.create_storefront_trade_site_publish(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_trade_site_publish: #{e}"
end
```

#### Using the create_storefront_trade_site_publish_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse2>, Integer, Hash)> create_storefront_trade_site_publish_with_http_info(opts)

```ruby
begin
  # Publish the trade site draft (a version is kept).
  data, status_code, headers = api_instance.create_storefront_trade_site_publish_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse2>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_trade_site_publish_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_storefront_trade_site_publish_request** | **CreateStorefrontTradeSitePublishRequest** |  | [optional] |

### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_trade_site_resolve

> <CreateStorefrontSiteResolveResponse> create_storefront_trade_site_resolve(opts)

The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  create_storefront_trade_site_resolve_request: Crossly::CreateStorefrontTradeSiteResolveRequest.new({source: 3.56}) # CreateStorefrontTradeSiteResolveRequest | 
}

begin
  # The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.
  result = api_instance.create_storefront_trade_site_resolve(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_trade_site_resolve: #{e}"
end
```

#### Using the create_storefront_trade_site_resolve_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontSiteResolveResponse>, Integer, Hash)> create_storefront_trade_site_resolve_with_http_info(opts)

```ruby
begin
  # The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.
  data, status_code, headers = api_instance.create_storefront_trade_site_resolve_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontSiteResolveResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_trade_site_resolve_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_storefront_trade_site_resolve_request** | **CreateStorefrontTradeSiteResolveRequest** |  | [optional] |

### Return type

**CreateStorefrontSiteResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_trade_site_starter

> <StorefrontResponse2> create_storefront_trade_site_starter(opts)

Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  create_storefront_trade_site_starter_request: Crossly::CreateStorefrontTradeSiteStarterRequest.new({starter_id: 'trade_classic'}) # CreateStorefrontTradeSiteStarterRequest | 
}

begin
  # Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.
  result = api_instance.create_storefront_trade_site_starter(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_trade_site_starter: #{e}"
end
```

#### Using the create_storefront_trade_site_starter_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse2>, Integer, Hash)> create_storefront_trade_site_starter_with_http_info(opts)

```ruby
begin
  # Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.
  data, status_code, headers = api_instance.create_storefront_trade_site_starter_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse2>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_trade_site_starter_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_storefront_trade_site_starter_request** | **CreateStorefrontTradeSiteStarterRequest** |  | [optional] |

### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_storefront_trade_site_suggest

> <CreateStorefrontSiteSuggestResponse> create_storefront_trade_site_suggest

Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.
  result = api_instance.create_storefront_trade_site_suggest
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_trade_site_suggest: #{e}"
end
```

#### Using the create_storefront_trade_site_suggest_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontSiteSuggestResponse>, Integer, Hash)> create_storefront_trade_site_suggest_with_http_info

```ruby
begin
  # Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.
  data, status_code, headers = api_instance.create_storefront_trade_site_suggest_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontSiteSuggestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->create_storefront_trade_site_suggest_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateStorefrontSiteSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_storefront_highlight

> <DeleteStoryResponse> delete_storefront_highlight(id)

Delete a highlight and its saved stories. The original stories are unaffected.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 

begin
  # Delete a highlight and its saved stories. The original stories are unaffected.
  result = api_instance.delete_storefront_highlight(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->delete_storefront_highlight: #{e}"
end
```

#### Using the delete_storefront_highlight_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteStoryResponse>, Integer, Hash)> delete_storefront_highlight_with_http_info(id)

```ruby
begin
  # Delete a highlight and its saved stories. The original stories are unaffected.
  data, status_code, headers = api_instance.delete_storefront_highlight_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteStoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->delete_storefront_highlight_with_http_info: #{e}"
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


## delete_storefront_highlight_item

> <StorefrontHighlightResponse> delete_storefront_highlight_item(id, item_id)

Remove one saved story from a highlight.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
item_id = 'item_id_example' # String | 

begin
  # Remove one saved story from a highlight.
  result = api_instance.delete_storefront_highlight_item(id, item_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->delete_storefront_highlight_item: #{e}"
end
```

#### Using the delete_storefront_highlight_item_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontHighlightResponse>, Integer, Hash)> delete_storefront_highlight_item_with_http_info(id, item_id)

```ruby
begin
  # Remove one saved story from a highlight.
  data, status_code, headers = api_instance.delete_storefront_highlight_item_with_http_info(id, item_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontHighlightResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->delete_storefront_highlight_item_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **item_id** | **String** |  |  |

### Return type

**StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_storefront_section

> <DeleteLiveClipResponse> delete_storefront_section(id)

Remove a section. Listings on a removed shelf stay live.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 

begin
  # Remove a section. Listings on a removed shelf stay live.
  result = api_instance.delete_storefront_section(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->delete_storefront_section: #{e}"
end
```

#### Using the delete_storefront_section_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_storefront_section_with_http_info(id)

```ruby
begin
  # Remove a section. Listings on a removed shelf stay live.
  data, status_code, headers = api_instance.delete_storefront_section_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->delete_storefront_section_with_http_info: #{e}"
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


## delete_storefront_site_post

> <DeleteLiveClipResponse> delete_storefront_site_post(id)

Delete a Journal post.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 

begin
  # Delete a Journal post.
  result = api_instance.delete_storefront_site_post(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->delete_storefront_site_post: #{e}"
end
```

#### Using the delete_storefront_site_post_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_storefront_site_post_with_http_info(id)

```ruby
begin
  # Delete a Journal post.
  data, status_code, headers = api_instance.delete_storefront_site_post_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->delete_storefront_site_post_with_http_info: #{e}"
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


## get_storefront

> <GetStorefrontResponse> get_storefront

Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.
  result = api_instance.get_storefront
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront: #{e}"
end
```

#### Using the get_storefront_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontResponse>, Integer, Hash)> get_storefront_with_http_info

```ruby
begin
  # Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.
  data, status_code, headers = api_instance.get_storefront_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetStorefrontResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_consignment_consignor

> <GetStorefrontConsignmentConsignorResponse> get_storefront_consignment_consignor(id)

One consignor: their agreements (newest = current), items (active, sold, ended, with share and due date) and payouts.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 

begin
  # One consignor: their agreements (newest = current), items (active, sold, ended, with share and due date) and payouts.
  result = api_instance.get_storefront_consignment_consignor(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_consignment_consignor: #{e}"
end
```

#### Using the get_storefront_consignment_consignor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontConsignmentConsignorResponse>, Integer, Hash)> get_storefront_consignment_consignor_with_http_info(id)

```ruby
begin
  # One consignor: their agreements (newest = current), items (active, sold, ended, with share and due date) and payouts.
  data, status_code, headers = api_instance.get_storefront_consignment_consignor_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontConsignmentConsignorResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_consignment_consignor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_consignment_consignor_statement

> <GetStorefrontConsignmentConsignorStatementResponse> get_storefront_consignment_consignor_statement(id, month)

A consignor’s statement for `month` (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
month = 'month_example' # String | 

begin
  # A consignor’s statement for `month` (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.
  result = api_instance.get_storefront_consignment_consignor_statement(id, month)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_consignment_consignor_statement: #{e}"
end
```

#### Using the get_storefront_consignment_consignor_statement_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontConsignmentConsignorStatementResponse>, Integer, Hash)> get_storefront_consignment_consignor_statement_with_http_info(id, month)

```ruby
begin
  # A consignor’s statement for `month` (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.
  data, status_code, headers = api_instance.get_storefront_consignment_consignor_statement_with_http_info(id, month)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontConsignmentConsignorStatementResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_consignment_consignor_statement_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **month** | **String** |  |  |

### Return type

**GetStorefrontConsignmentConsignorStatementResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_consignment_needs_you

> <GetStorefrontConsignmentNeedsYouResponse> get_storefront_consignment_needs_you(opts)

What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  limit: 8.14 # Float | 
}

begin
  # What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).
  result = api_instance.get_storefront_consignment_needs_you(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_consignment_needs_you: #{e}"
end
```

#### Using the get_storefront_consignment_needs_you_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontConsignmentNeedsYouResponse>, Integer, Hash)> get_storefront_consignment_needs_you_with_http_info(opts)

```ruby
begin
  # What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).
  data, status_code, headers = api_instance.get_storefront_consignment_needs_you_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontConsignmentNeedsYouResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_consignment_needs_you_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Float** |  | [optional] |

### Return type

**GetStorefrontConsignmentNeedsYouResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_consignment_setting

> <GetStorefrontConsignmentSettingResponse> get_storefront_consignment_setting

Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).
  result = api_instance.get_storefront_consignment_setting
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_consignment_setting: #{e}"
end
```

#### Using the get_storefront_consignment_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontConsignmentSettingResponse>, Integer, Hash)> get_storefront_consignment_setting_with_http_info

```ruby
begin
  # Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).
  data, status_code, headers = api_instance.get_storefront_consignment_setting_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontConsignmentSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_consignment_setting_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetStorefrontConsignmentSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_merch

> <GetStorefrontMerchResponse> get_storefront_merch

Your store's live listings by tag, category, condition and brand, with the price range: what product sources can select.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Your store's live listings by tag, category, condition and brand, with the price range: what product sources can select.
  result = api_instance.get_storefront_merch
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_merch: #{e}"
end
```

#### Using the get_storefront_merch_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontMerchResponse>, Integer, Hash)> get_storefront_merch_with_http_info

```ruby
begin
  # Your store's live listings by tag, category, condition and brand, with the price range: what product sources can select.
  data, status_code, headers = api_instance.get_storefront_merch_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontMerchResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_merch_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetStorefrontMerchResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_profile

> <GetStorefrontProfileResponse> get_storefront_profile

Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.
  result = api_instance.get_storefront_profile
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_profile: #{e}"
end
```

#### Using the get_storefront_profile_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontProfileResponse>, Integer, Hash)> get_storefront_profile_with_http_info

```ruby
begin
  # Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.
  data, status_code, headers = api_instance.get_storefront_profile_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontProfileResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_profile_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetStorefrontProfileResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_review_summary

> <GetStorefrontReviewSummaryResponse> get_storefront_review_summary

The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.
  result = api_instance.get_storefront_review_summary
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_review_summary: #{e}"
end
```

#### Using the get_storefront_review_summary_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontReviewSummaryResponse>, Integer, Hash)> get_storefront_review_summary_with_http_info

```ruby
begin
  # The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.
  data, status_code, headers = api_instance.get_storefront_review_summary_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontReviewSummaryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_review_summary_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetStorefrontReviewSummaryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_shipping

> <GetStorefrontShippingResponse> get_storefront_shipping

Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).
  result = api_instance.get_storefront_shipping
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_shipping: #{e}"
end
```

#### Using the get_storefront_shipping_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontShippingResponse>, Integer, Hash)> get_storefront_shipping_with_http_info

```ruby
begin
  # Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).
  data, status_code, headers = api_instance.get_storefront_shipping_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontShippingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_shipping_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetStorefrontShippingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_site

> <StorefrontResponse3> get_storefront_site

Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.
  result = api_instance.get_storefront_site
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_site: #{e}"
end
```

#### Using the get_storefront_site_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse3>, Integer, Hash)> get_storefront_site_with_http_info

```ruby
begin
  # Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.
  data, status_code, headers = api_instance.get_storefront_site_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse3>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_site_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_site_post

> <StorefrontSitePostResponse> get_storefront_site_post(id)

One Journal post: its draft, what is live, status and dates.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 

begin
  # One Journal post: its draft, what is live, status and dates.
  result = api_instance.get_storefront_site_post(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_site_post: #{e}"
end
```

#### Using the get_storefront_site_post_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontSitePostResponse>, Integer, Hash)> get_storefront_site_post_with_http_info(id)

```ruby
begin
  # One Journal post: its draft, what is live, status and dates.
  data, status_code, headers = api_instance.get_storefront_site_post_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontSitePostResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_site_post_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_storefront_trade_site

> <StorefrontResponse3> get_storefront_trade_site

Your store's trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Your store's trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).
  result = api_instance.get_storefront_trade_site
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_trade_site: #{e}"
end
```

#### Using the get_storefront_trade_site_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse3>, Integer, Hash)> get_storefront_trade_site_with_http_info

```ruby
begin
  # Your store's trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).
  data, status_code, headers = api_instance.get_storefront_trade_site_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse3>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->get_storefront_trade_site_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_storefront_consignment_consignors

> <ListStorefrontConsignmentConsignorsResponse> list_storefront_consignment_consignors(opts)

Your consignors with items, sold and owed (cents). Filters: `q` (name, email, phone), `status` (active | archived | all), `owed` (owed | all), `page`, `pageSize` (≤ 100).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  q: 'q_example', # String | 
  status: 'active', # String | 
  owed: 'all', # String | owed = something is owed to them right now.
  page: 8.14, # Float | 
  page_size: 8.14 # Float | 
}

begin
  # Your consignors with items, sold and owed (cents). Filters: `q` (name, email, phone), `status` (active | archived | all), `owed` (owed | all), `page`, `pageSize` (≤ 100).
  result = api_instance.list_storefront_consignment_consignors(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_consignment_consignors: #{e}"
end
```

#### Using the list_storefront_consignment_consignors_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStorefrontConsignmentConsignorsResponse>, Integer, Hash)> list_storefront_consignment_consignors_with_http_info(opts)

```ruby
begin
  # Your consignors with items, sold and owed (cents). Filters: `q` (name, email, phone), `status` (active | archived | all), `owed` (owed | all), `page`, `pageSize` (≤ 100).
  data, status_code, headers = api_instance.list_storefront_consignment_consignors_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStorefrontConsignmentConsignorsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_consignment_consignors_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **q** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **owed** | **String** | owed &#x3D; something is owed to them right now. | [optional] |
| **page** | **Float** |  | [optional] |
| **page_size** | **Float** |  | [optional] |

### Return type

**ListStorefrontConsignmentConsignorsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_storefront_consignment_intakes

> <ListStorefrontConsignmentIntakesResponse> list_storefront_consignment_intakes(opts)

Lots sent through your public Consign with us page. `status` pending (default) | accepted | declined | all, `page`, `pageSize`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  status: 'all', # String | 
  page: 8.14, # Float | 
  page_size: 8.14 # Float | 
}

begin
  # Lots sent through your public Consign with us page. `status` pending (default) | accepted | declined | all, `page`, `pageSize`.
  result = api_instance.list_storefront_consignment_intakes(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_consignment_intakes: #{e}"
end
```

#### Using the list_storefront_consignment_intakes_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStorefrontConsignmentIntakesResponse>, Integer, Hash)> list_storefront_consignment_intakes_with_http_info(opts)

```ruby
begin
  # Lots sent through your public Consign with us page. `status` pending (default) | accepted | declined | all, `page`, `pageSize`.
  data, status_code, headers = api_instance.list_storefront_consignment_intakes_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStorefrontConsignmentIntakesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_consignment_intakes_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** |  | [optional] |
| **page** | **Float** |  | [optional] |
| **page_size** | **Float** |  | [optional] |

### Return type

**ListStorefrontConsignmentIntakesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_storefront_highlights

> <ListStorefrontHighlightsResponse> list_storefront_highlights

Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.
  result = api_instance.list_storefront_highlights
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_highlights: #{e}"
end
```

#### Using the list_storefront_highlights_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStorefrontHighlightsResponse>, Integer, Hash)> list_storefront_highlights_with_http_info

```ruby
begin
  # Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.
  data, status_code, headers = api_instance.list_storefront_highlights_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStorefrontHighlightsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_highlights_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListStorefrontHighlightsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_storefront_reviews

> <ListStorefrontReviewsResponse> list_storefront_reviews(opts)

Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: `q` (text or item), `source` (crossly | ebay | etsy | all), `rating` (1-5 | all), `reply` (needs | replied | all), `visibility` (shown | hidden | featured | all), `sort` (newest | oldest | lowest | highest), `page`, `pageSize` (≤ 100).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  q: 'q_example', # String | 
  source: 'all', # String | REVIEW_SOURCES, or all.
  rating: 'all', # String | 
  reply: 'all', # String | needs = no reply yet; replied = has one.
  visibility: 'all', # String | shown = on the showcase; hidden = taken off it; featured = pinned.
  sort: 'newest', # String | 
  page: 8.14, # Float | 
  page_size: 8.14 # Float | 
}

begin
  # Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: `q` (text or item), `source` (crossly | ebay | etsy | all), `rating` (1-5 | all), `reply` (needs | replied | all), `visibility` (shown | hidden | featured | all), `sort` (newest | oldest | lowest | highest), `page`, `pageSize` (≤ 100).
  result = api_instance.list_storefront_reviews(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_reviews: #{e}"
end
```

#### Using the list_storefront_reviews_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStorefrontReviewsResponse>, Integer, Hash)> list_storefront_reviews_with_http_info(opts)

```ruby
begin
  # Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: `q` (text or item), `source` (crossly | ebay | etsy | all), `rating` (1-5 | all), `reply` (needs | replied | all), `visibility` (shown | hidden | featured | all), `sort` (newest | oldest | lowest | highest), `page`, `pageSize` (≤ 100).
  data, status_code, headers = api_instance.list_storefront_reviews_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStorefrontReviewsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_reviews_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **q** | **String** |  | [optional] |
| **source** | **String** | REVIEW_SOURCES, or all. | [optional] |
| **rating** | **String** |  | [optional] |
| **reply** | **String** | needs &#x3D; no reply yet; replied &#x3D; has one. | [optional] |
| **visibility** | **String** | shown &#x3D; on the showcase; hidden &#x3D; taken off it; featured &#x3D; pinned. | [optional] |
| **sort** | **String** |  | [optional] |
| **page** | **Float** |  | [optional] |
| **page_size** | **Float** |  | [optional] |

### Return type

**ListStorefrontReviewsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_storefront_sections

> <StorefrontResponse4> list_storefront_sections

Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.
  result = api_instance.list_storefront_sections
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_sections: #{e}"
end
```

#### Using the list_storefront_sections_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse4>, Integer, Hash)> list_storefront_sections_with_http_info

```ruby
begin
  # Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.
  data, status_code, headers = api_instance.list_storefront_sections_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse4>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_sections_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**StorefrontResponse4**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_storefront_site_posts

> <ListStorefrontSitePostsResponse> list_storefront_site_posts

Your website's Journal posts (drafts and published), newest change first.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Your website's Journal posts (drafts and published), newest change first.
  result = api_instance.list_storefront_site_posts
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_site_posts: #{e}"
end
```

#### Using the list_storefront_site_posts_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStorefrontSitePostsResponse>, Integer, Hash)> list_storefront_site_posts_with_http_info

```ruby
begin
  # Your website's Journal posts (drafts and published), newest change first.
  data, status_code, headers = api_instance.list_storefront_site_posts_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStorefrontSitePostsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_site_posts_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListStorefrontSitePostsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_storefront_site_versions

> <ListStorefrontSiteVersionsResponse> list_storefront_site_versions

Saved versions of the website, newest first (publish, restore and template points; up to 30).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Saved versions of the website, newest first (publish, restore and template points; up to 30).
  result = api_instance.list_storefront_site_versions
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_site_versions: #{e}"
end
```

#### Using the list_storefront_site_versions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStorefrontSiteVersionsResponse>, Integer, Hash)> list_storefront_site_versions_with_http_info

```ruby
begin
  # Saved versions of the website, newest first (publish, restore and template points; up to 30).
  data, status_code, headers = api_instance.list_storefront_site_versions_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStorefrontSiteVersionsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_site_versions_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListStorefrontSiteVersionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_storefront_story_archive

> <ListStorefrontStoryArchiveResponse> list_storefront_story_archive(opts)

Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before = meta.nextCursor of the previous page.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  before: 'before_example', # String | 
  limit: 8.14 # Float | 
}

begin
  # Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before = meta.nextCursor of the previous page.
  result = api_instance.list_storefront_story_archive(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_story_archive: #{e}"
end
```

#### Using the list_storefront_story_archive_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStorefrontStoryArchiveResponse>, Integer, Hash)> list_storefront_story_archive_with_http_info(opts)

```ruby
begin
  # Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before = meta.nextCursor of the previous page.
  data, status_code, headers = api_instance.list_storefront_story_archive_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStorefrontStoryArchiveResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->list_storefront_story_archive_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **before** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |

### Return type

**ListStorefrontStoryArchiveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_storefront

> <GetStorefrontResponse> update_storefront(opts)

Update your storefront design. Omitted fields are unchanged, null clears. published=false keeps the design as a draft and buyers see the standard storefront.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  update_storefront_request: Crossly::UpdateStorefrontRequest.new # UpdateStorefrontRequest | 
}

begin
  # Update your storefront design. Omitted fields are unchanged, null clears. published=false keeps the design as a draft and buyers see the standard storefront.
  result = api_instance.update_storefront(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront: #{e}"
end
```

#### Using the update_storefront_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontResponse>, Integer, Hash)> update_storefront_with_http_info(opts)

```ruby
begin
  # Update your storefront design. Omitted fields are unchanged, null clears. published=false keeps the design as a draft and buyers see the standard storefront.
  data, status_code, headers = api_instance.update_storefront_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_storefront_request** | **UpdateStorefrontRequest** |  | [optional] |

### Return type

**GetStorefrontResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_consignment_consignor

> <CreateStorefrontConsignmentConsignorResponse> update_storefront_consignment_consignor(id, opts)

Change a consignor’s contact, payout method, notes or default split, or archive them (`archived: true`).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  update_storefront_consignment_consignor_request: Crossly::UpdateStorefrontConsignmentConsignorRequest.new # UpdateStorefrontConsignmentConsignorRequest | 
}

begin
  # Change a consignor’s contact, payout method, notes or default split, or archive them (`archived: true`).
  result = api_instance.update_storefront_consignment_consignor(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_consignment_consignor: #{e}"
end
```

#### Using the update_storefront_consignment_consignor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStorefrontConsignmentConsignorResponse>, Integer, Hash)> update_storefront_consignment_consignor_with_http_info(id, opts)

```ruby
begin
  # Change a consignor’s contact, payout method, notes or default split, or archive them (`archived: true`).
  data, status_code, headers = api_instance.update_storefront_consignment_consignor_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStorefrontConsignmentConsignorResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_consignment_consignor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_storefront_consignment_consignor_request** | **UpdateStorefrontConsignmentConsignorRequest** |  | [optional] |

### Return type

**CreateStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_consignment_setting

> <GetStorefrontConsignmentSettingResponse> update_storefront_consignment_setting(opts)

Change the consignment settings: `accepting`, `showOnProfile`, `intro`, `terms` { splitBps, minPriceCents, durationDays, unsoldAction }.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  update_storefront_consignment_setting_request: Crossly::UpdateStorefrontConsignmentSettingRequest.new # UpdateStorefrontConsignmentSettingRequest | 
}

begin
  # Change the consignment settings: `accepting`, `showOnProfile`, `intro`, `terms` { splitBps, minPriceCents, durationDays, unsoldAction }.
  result = api_instance.update_storefront_consignment_setting(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_consignment_setting: #{e}"
end
```

#### Using the update_storefront_consignment_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontConsignmentSettingResponse>, Integer, Hash)> update_storefront_consignment_setting_with_http_info(opts)

```ruby
begin
  # Change the consignment settings: `accepting`, `showOnProfile`, `intro`, `terms` { splitBps, minPriceCents, durationDays, unsoldAction }.
  data, status_code, headers = api_instance.update_storefront_consignment_setting_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontConsignmentSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_consignment_setting_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_storefront_consignment_setting_request** | **UpdateStorefrontConsignmentSettingRequest** |  | [optional] |

### Return type

**GetStorefrontConsignmentSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_highlight

> <StorefrontHighlightResponse> update_storefront_highlight(id, opts)

Rename a highlight or change its cover (coverUrl null = use the first story).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  update_storefront_highlight_request: Crossly::UpdateStorefrontHighlightRequest.new # UpdateStorefrontHighlightRequest | 
}

begin
  # Rename a highlight or change its cover (coverUrl null = use the first story).
  result = api_instance.update_storefront_highlight(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_highlight: #{e}"
end
```

#### Using the update_storefront_highlight_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontHighlightResponse>, Integer, Hash)> update_storefront_highlight_with_http_info(id, opts)

```ruby
begin
  # Rename a highlight or change its cover (coverUrl null = use the first story).
  data, status_code, headers = api_instance.update_storefront_highlight_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontHighlightResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_highlight_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_storefront_highlight_request** | **UpdateStorefrontHighlightRequest** |  | [optional] |

### Return type

**StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_highlight_item_order

> <StorefrontHighlightResponse> update_storefront_highlight_item_order(id, opts)

Set the order of a highlight’s saved stories: every item id, first to last.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  create_sale_bulk_delete_request: Crossly::CreateSaleBulkDeleteRequest.new({ids: ['ids_example']}) # CreateSaleBulkDeleteRequest | 
}

begin
  # Set the order of a highlight’s saved stories: every item id, first to last.
  result = api_instance.update_storefront_highlight_item_order(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_highlight_item_order: #{e}"
end
```

#### Using the update_storefront_highlight_item_order_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontHighlightResponse>, Integer, Hash)> update_storefront_highlight_item_order_with_http_info(id, opts)

```ruby
begin
  # Set the order of a highlight’s saved stories: every item id, first to last.
  data, status_code, headers = api_instance.update_storefront_highlight_item_order_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontHighlightResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_highlight_item_order_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_sale_bulk_delete_request** | **CreateSaleBulkDeleteRequest** |  | [optional] |

### Return type

**StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_highlight_order

> <ListStorefrontHighlightsResponse> update_storefront_highlight_order(opts)

Set the highlight order in one call: every highlight id, first to last.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  create_sale_bulk_delete_request: Crossly::CreateSaleBulkDeleteRequest.new({ids: ['ids_example']}) # CreateSaleBulkDeleteRequest | 
}

begin
  # Set the highlight order in one call: every highlight id, first to last.
  result = api_instance.update_storefront_highlight_order(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_highlight_order: #{e}"
end
```

#### Using the update_storefront_highlight_order_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStorefrontHighlightsResponse>, Integer, Hash)> update_storefront_highlight_order_with_http_info(opts)

```ruby
begin
  # Set the highlight order in one call: every highlight id, first to last.
  data, status_code, headers = api_instance.update_storefront_highlight_order_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStorefrontHighlightsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_highlight_order_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_sale_bulk_delete_request** | **CreateSaleBulkDeleteRequest** |  | [optional] |

### Return type

**ListStorefrontHighlightsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_profile

> <UpdateStorefrontProfileResponse> update_storefront_profile

Replace your shop profile (a complete ShopProfile). Saved straight away.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Replace your shop profile (a complete ShopProfile). Saved straight away.
  result = api_instance.update_storefront_profile
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_profile: #{e}"
end
```

#### Using the update_storefront_profile_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateStorefrontProfileResponse>, Integer, Hash)> update_storefront_profile_with_http_info

```ruby
begin
  # Replace your shop profile (a complete ShopProfile). Saved straight away.
  data, status_code, headers = api_instance.update_storefront_profile_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateStorefrontProfileResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_profile_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**UpdateStorefrontProfileResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_storefront_review

> <UpdateStorefrontReviewResponse> update_storefront_review(id, opts)

Take a review off your showcase (`hidden`) or pin it to its front (`featured`). Hiding never removes a review from your public list or your rating.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  update_storefront_review_request: Crossly::UpdateStorefrontReviewRequest.new # UpdateStorefrontReviewRequest | 
}

begin
  # Take a review off your showcase (`hidden`) or pin it to its front (`featured`). Hiding never removes a review from your public list or your rating.
  result = api_instance.update_storefront_review(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_review: #{e}"
end
```

#### Using the update_storefront_review_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateStorefrontReviewResponse>, Integer, Hash)> update_storefront_review_with_http_info(id, opts)

```ruby
begin
  # Take a review off your showcase (`hidden`) or pin it to its front (`featured`). Hiding never removes a review from your public list or your rating.
  data, status_code, headers = api_instance.update_storefront_review_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateStorefrontReviewResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_review_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_storefront_review_request** | **UpdateStorefrontReviewRequest** |  | [optional] |

### Return type

**UpdateStorefrontReviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_section

> <StorefrontSectionResponse> update_storefront_section(id, opts)

Rename, show/hide, refill (listings shelves) or reconfigure a section.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  update_storefront_section_request: Crossly::UpdateStorefrontSectionRequest.new # UpdateStorefrontSectionRequest | 
}

begin
  # Rename, show/hide, refill (listings shelves) or reconfigure a section.
  result = api_instance.update_storefront_section(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_section: #{e}"
end
```

#### Using the update_storefront_section_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontSectionResponse>, Integer, Hash)> update_storefront_section_with_http_info(id, opts)

```ruby
begin
  # Rename, show/hide, refill (listings shelves) or reconfigure a section.
  data, status_code, headers = api_instance.update_storefront_section_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontSectionResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_section_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_storefront_section_request** | **UpdateStorefrontSectionRequest** |  | [optional] |

### Return type

**StorefrontSectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_section_reorder

> <StorefrontResponse4> update_storefront_section_reorder(create_sale_bulk_delete_request)

Set the section order in one atomic call: every section id, top to bottom.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
create_sale_bulk_delete_request = Crossly::CreateSaleBulkDeleteRequest.new({ids: ['ids_example']}) # CreateSaleBulkDeleteRequest | 

begin
  # Set the section order in one atomic call: every section id, top to bottom.
  result = api_instance.update_storefront_section_reorder(create_sale_bulk_delete_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_section_reorder: #{e}"
end
```

#### Using the update_storefront_section_reorder_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse4>, Integer, Hash)> update_storefront_section_reorder_with_http_info(create_sale_bulk_delete_request)

```ruby
begin
  # Set the section order in one atomic call: every section id, top to bottom.
  data, status_code, headers = api_instance.update_storefront_section_reorder_with_http_info(create_sale_bulk_delete_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse4>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_section_reorder_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_sale_bulk_delete_request** | **CreateSaleBulkDeleteRequest** |  |  |

### Return type

**StorefrontResponse4**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_shipping

> <GetStorefrontShippingResponse> update_storefront_shipping(update_storefront_shipping_request)

Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
update_storefront_shipping_request = Crossly::UpdateStorefrontShippingRequest.new # UpdateStorefrontShippingRequest | 

begin
  # Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).
  result = api_instance.update_storefront_shipping(update_storefront_shipping_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_shipping: #{e}"
end
```

#### Using the update_storefront_shipping_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStorefrontShippingResponse>, Integer, Hash)> update_storefront_shipping_with_http_info(update_storefront_shipping_request)

```ruby
begin
  # Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).
  data, status_code, headers = api_instance.update_storefront_shipping_with_http_info(update_storefront_shipping_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStorefrontShippingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_shipping_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_storefront_shipping_request** | **UpdateStorefrontShippingRequest** |  |  |

### Return type

**GetStorefrontShippingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_site_draft

> <StorefrontResponse2> update_storefront_site_draft

Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.
  result = api_instance.update_storefront_site_draft
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_site_draft: #{e}"
end
```

#### Using the update_storefront_site_draft_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse2>, Integer, Hash)> update_storefront_site_draft_with_http_info

```ruby
begin
  # Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.
  data, status_code, headers = api_instance.update_storefront_site_draft_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse2>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_site_draft_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_storefront_site_enabled

> <StorefrontResponse3> update_storefront_site_enabled

Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new

begin
  # Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.
  result = api_instance.update_storefront_site_enabled
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_site_enabled: #{e}"
end
```

#### Using the update_storefront_site_enabled_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse3>, Integer, Hash)> update_storefront_site_enabled_with_http_info

```ruby
begin
  # Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.
  data, status_code, headers = api_instance.update_storefront_site_enabled_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse3>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_site_enabled_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_storefront_site_post

> <StorefrontSitePostResponse> update_storefront_site_post(id, opts)

Save a Journal post's draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
id = 'id_example' # String | 
opts = {
  create_storefront_site_post_request: Crossly::CreateStorefrontSitePostRequest.new # CreateStorefrontSitePostRequest | 
}

begin
  # Save a Journal post's draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.
  result = api_instance.update_storefront_site_post(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_site_post: #{e}"
end
```

#### Using the update_storefront_site_post_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontSitePostResponse>, Integer, Hash)> update_storefront_site_post_with_http_info(id, opts)

```ruby
begin
  # Save a Journal post's draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.
  data, status_code, headers = api_instance.update_storefront_site_post_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontSitePostResponse>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_site_post_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_storefront_site_post_request** | **CreateStorefrontSitePostRequest** |  | [optional] |

### Return type

**StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_trade_site_draft

> <StorefrontResponse2> update_storefront_trade_site_draft(opts)

Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  update_storefront_trade_site_draft_request: Crossly::UpdateStorefrontTradeSiteDraftRequest.new({design: 3.56}) # UpdateStorefrontTradeSiteDraftRequest | 
}

begin
  # Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.
  result = api_instance.update_storefront_trade_site_draft(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_trade_site_draft: #{e}"
end
```

#### Using the update_storefront_trade_site_draft_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse2>, Integer, Hash)> update_storefront_trade_site_draft_with_http_info(opts)

```ruby
begin
  # Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.
  data, status_code, headers = api_instance.update_storefront_trade_site_draft_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse2>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_trade_site_draft_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_storefront_trade_site_draft_request** | **UpdateStorefrontTradeSiteDraftRequest** |  | [optional] |

### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_trade_site_enabled

> <StorefrontResponse3> update_storefront_trade_site_enabled(opts)

Switch the trade site on (needs a publish first) or off.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  enabled_request: Crossly::EnabledRequest.new({enabled: false}) # EnabledRequest | 
}

begin
  # Switch the trade site on (needs a publish first) or off.
  result = api_instance.update_storefront_trade_site_enabled(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_trade_site_enabled: #{e}"
end
```

#### Using the update_storefront_trade_site_enabled_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse3>, Integer, Hash)> update_storefront_trade_site_enabled_with_http_info(opts)

```ruby
begin
  # Switch the trade site on (needs a publish first) or off.
  data, status_code, headers = api_instance.update_storefront_trade_site_enabled_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse3>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_trade_site_enabled_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **enabled_request** | **EnabledRequest** |  | [optional] |

### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_storefront_trade_site_gating

> <StorefrontResponse3> update_storefront_trade_site_gating(opts)

Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::StorefrontApi.new
opts = {
  update_storefront_trade_site_gating_request: Crossly::UpdateStorefrontTradeSiteGatingRequest.new({gating: 'public'}) # UpdateStorefrontTradeSiteGatingRequest | 
}

begin
  # Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).
  result = api_instance.update_storefront_trade_site_gating(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_trade_site_gating: #{e}"
end
```

#### Using the update_storefront_trade_site_gating_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StorefrontResponse3>, Integer, Hash)> update_storefront_trade_site_gating_with_http_info(opts)

```ruby
begin
  # Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).
  data, status_code, headers = api_instance.update_storefront_trade_site_gating_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StorefrontResponse3>
rescue Crossly::ApiError => e
  puts "Error when calling StorefrontApi->update_storefront_trade_site_gating_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_storefront_trade_site_gating_request** | **UpdateStorefrontTradeSiteGatingRequest** |  | [optional] |

### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

