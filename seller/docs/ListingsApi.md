# Crossly::ListingsApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_ai_detection_dispute**](ListingsApi.md#create_ai_detection_dispute) | **POST** /v1/ai-detections/{id}/dispute | Dispute an AI-image detection on your photo (sends it to Crossly review). |
| [**create_event**](ListingsApi.md#create_event) | **POST** /v1/events | Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours. |
| [**create_event_publish**](ListingsApi.md#create_event_publish) | **POST** /v1/events/{id}/publish | Publish an event: its page goes live, and with notifyFollowers your followers are told once. |
| [**create_listing**](ListingsApi.md#create_listing) | **POST** /v1/listings | Create a listing and fan out crosspost jobs across platforms. |
| [**create_listing_bulk**](ListingsApi.md#create_listing_bulk) | **POST** /v1/listings/bulk | Create up to 50 listings in one call, with a result per item. |
| [**create_listing_bulk_attach_show**](ListingsApi.md#create_listing_bulk_attach_show) | **POST** /v1/listings/bulk-attach-show | Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent). |
| [**create_listing_bulk_automation**](ListingsApi.md#create_listing_bulk_automation) | **POST** /v1/listings/bulk-automation | Run a one-click bulk automation (offers, share, relist, price drop) on a selection. |
| [**create_listing_bulk_automation_preview**](ListingsApi.md#create_listing_bulk_automation_preview) | **POST** /v1/listings/bulk-automation/preview | Preview a one-click bulk automation: which listings are eligible and why the others are skipped. |
| [**create_listing_bulk_check_status**](ListingsApi.md#create_listing_bulk_check_status) | **POST** /v1/listings/bulk-check-status | Check listing status on platforms |
| [**create_listing_bulk_crosspost**](ListingsApi.md#create_listing_bulk_crosspost) | **POST** /v1/listings/bulk-crosspost | Bulk crosspost (no delist phase) |
| [**create_listing_bulk_crosspost_preflight**](ListingsApi.md#create_listing_bulk_crosspost_preflight) | **POST** /v1/listings/bulk-crosspost/preflight | Preflight a bulk crosspost: which marketplaces can take the selection |
| [**create_listing_bulk_delete**](ListingsApi.md#create_listing_bulk_delete) | **POST** /v1/listings/bulk-delete | Bulk archive + delist |
| [**create_listing_bulk_delist**](ListingsApi.md#create_listing_bulk_delist) | **POST** /v1/listings/bulk-delist | Bulk delist from platforms |
| [**create_listing_bulk_delist_preview**](ListingsApi.md#create_listing_bulk_delist_preview) | **POST** /v1/listings/bulk-delist-preview | Preview which marketplaces a delist would touch |
| [**create_listing_bulk_duplicate**](ListingsApi.md#create_listing_bulk_duplicate) | **POST** /v1/listings/bulk-duplicate | One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused. |
| [**create_listing_bulk_hard_delete**](ListingsApi.md#create_listing_bulk_hard_delete) | **POST** /v1/listings/bulk-hard-delete | Permanently delete listings (live ones need allowLive) |
| [**create_listing_bulk_relist**](ListingsApi.md#create_listing_bulk_relist) | **POST** /v1/listings/bulk-relist | Bulk relist across platforms |
| [**create_listing_bulk_update**](ListingsApi.md#create_listing_bulk_update) | **POST** /v1/listings/bulk-update | Bulk update listing fields |
| [**create_listing_bulk_update_preview**](ListingsApi.md#create_listing_bulk_update_preview) | **POST** /v1/listings/bulk-update/preview | Preview a bulk listing field update |
| [**create_listing_by_id**](ListingsApi.md#create_listing_by_id) | **POST** /v1/listings/by-ids | Fetch hydrated listings by ID |
| [**create_listing_change_set_revert**](ListingsApi.md#create_listing_change_set_revert) | **POST** /v1/listings/change-sets/{id}/revert | Undo a change set. |
| [**create_listing_check_duplicate**](ListingsApi.md#create_listing_check_duplicate) | **POST** /v1/listings/check-duplicates | Check whether the seller already owns something matching this title/photo, and what to do about it. |
| [**create_listing_combine**](ListingsApi.md#create_listing_combine) | **POST** /v1/listings/combine | Combine duplicate listings into one: sums their stock, delists and archives the rest. |
| [**create_listing_csv_export**](ListingsApi.md#create_listing_csv_export) | **POST** /v1/listings/csv/export | Export listings as CSV: the listings list query as &#x60;filter&#x60;, or &#x60;listingIds&#x60;, with &#x60;columns&#x60; [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding). |
| [**create_listing_csv_import_commit**](ListingsApi.md#create_listing_csv_import_commit) | **POST** /v1/listings/csv/import/commit | Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written. |
| [**create_listing_csv_import_validate**](ListingsApi.md#create_listing_csv_import_validate) | **POST** /v1/listings/csv/import/validate | Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems. |
| [**create_listing_delist_outcome_retry**](ListingsApi.md#create_listing_delist_outcome_retry) | **POST** /v1/listings/delist-outcomes/{id}/retry | Retry a sale&#39;s failed delist on one marketplace. |
| [**create_listing_discrepancy_resolve**](ListingsApi.md#create_listing_discrepancy_resolve) | **POST** /v1/listings/{id}/discrepancies/{discrepancyId}/resolve | Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss. |
| [**create_listing_duplicate**](ListingsApi.md#create_listing_duplicate) | **POST** /v1/listings/{id}/duplicate | Copy a listing into 1-50 new drafts titled like the original (no \&quot;[COPY]\&quot; suffix; &#x60;duplicatedFromId&#x60; links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar). |
| [**create_listing_import_by_url**](ListingsApi.md#create_listing_import_by_url) | **POST** /v1/listings/{id}/import-by-url | Attach a real platform listing to this listing by pasting its live URL. |
| [**create_listing_issue_dismiss**](ListingsApi.md#create_listing_issue_dismiss) | **POST** /v1/listings/issues/{key}/dismiss | Dismiss a listing issue for 7 or 30 days, or for good. |
| [**create_listing_issue_fix**](ListingsApi.md#create_listing_issue_fix) | **POST** /v1/listings/issues/{key}/fix | Run a listing issue&#39;s one-click fix. |
| [**create_listing_magic_fill**](ListingsApi.md#create_listing_magic_fill) | **POST** /v1/listings/{id}/magic-fill | Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution. |
| [**create_listing_marketplace_fit**](ListingsApi.md#create_listing_marketplace_fit) | **POST** /v1/listings/marketplace-fit | Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through. |
| [**create_listing_merge**](ListingsApi.md#create_listing_merge) | **POST** /v1/listings/merge | Merge the same item listed on different marketplaces into one listing; all stay live. |
| [**create_listing_photo_cleanup**](ListingsApi.md#create_listing_photo_cleanup) | **POST** /v1/listings/photos/cleanup | Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan&#39;s monthly photo edits (failed photos are free). Returns a jobId to poll. |
| [**create_listing_photo_variant_revert**](ListingsApi.md#create_listing_photo_variant_revert) | **POST** /v1/listings/photos/variants/{variantId}/revert | Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing). |
| [**create_listing_proposal**](ListingsApi.md#create_listing_proposal) | **POST** /v1/listings/proposals | Propose listing changes for review. |
| [**create_listing_proposal_apply**](ListingsApi.md#create_listing_proposal_apply) | **POST** /v1/listings/proposals/{id}/apply | Approve proposed changes. |
| [**create_listing_proposal_regenerate**](ListingsApi.md#create_listing_proposal_regenerate) | **POST** /v1/listings/proposals/{id}/regenerate | Rewrite proposed changes with a new instruction. |
| [**create_listing_proposal_reject**](ListingsApi.md#create_listing_proposal_reject) | **POST** /v1/listings/proposals/{id}/reject | Reject proposed changes. |
| [**create_listing_publish_task_discard**](ListingsApi.md#create_listing_publish_task_discard) | **POST** /v1/listings/publish-tasks/{id}/discard | Discard a failed publish task. |
| [**create_listing_publish_task_retry**](ListingsApi.md#create_listing_publish_task_retry) | **POST** /v1/listings/publish-tasks/retry | Retry failed publish tasks. |
| [**create_listing_revision_restore**](ListingsApi.md#create_listing_revision_restore) | **POST** /v1/listings/{id}/revisions/{revisionId}/restore | Restore a listing to an earlier version. |
| [**create_listing_schedule**](ListingsApi.md#create_listing_schedule) | **POST** /v1/listings/schedule | Schedule a publish, delist or relist of listings for a time, or on a drip over days. |
| [**create_listing_search_parse**](ListingsApi.md#create_listing_search_parse) | **POST** /v1/listings/search/parse | Turn a request in words (\&quot;sold Nike over $50 this month\&quot;) into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in &#x60;dropped&#x60;. |
| [**create_listing_tag_bulk**](ListingsApi.md#create_listing_tag_bulk) | **POST** /v1/listings/tags/bulk | Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). &#x60;dryRun&#x60; reports what would change. |
| [**create_listing_tag_rename**](ListingsApi.md#create_listing_tag_rename) | **POST** /v1/listings/tags/rename | Rename a tag on every listing; merges into &#x60;to&#x60; when it already exists. |
| [**create_listing_unschedule**](ListingsApi.md#create_listing_unschedule) | **POST** /v1/listings/{id}/unschedule | Take a listing off the scheduled queue. |
| [**create_listing_word_check**](ListingsApi.md#create_listing_word_check) | **POST** /v1/listings/word-check | Check a listing&#39;s words against the store&#39;s word alerts. |
| [**create_listing_word_rule**](ListingsApi.md#create_listing_word_rule) | **POST** /v1/listing-word-rules | Add a word alert to the store. |
| [**create_live_destination**](ListingsApi.md#create_live_destination) | **POST** /v1/live/destinations | Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned. |
| [**create_live_destination_test**](ListingsApi.md#create_live_destination_test) | **POST** /v1/live/destinations/{id}/test | Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video. |
| [**create_live_stream**](ListingsApi.md#create_live_stream) | **POST** /v1/live-streams | Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); &#x60;fromVault&#x60; names those that ship from your Crossly vault. |
| [**create_live_stream_clip**](ListingsApi.md#create_live_stream_clip) | **POST** /v1/live-streams/{id}/clips | Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block. |
| [**create_live_stream_connection**](ListingsApi.md#create_live_stream_connection) | **POST** /v1/live-streams/{id}/connection | The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured&#x3D;false (with a reason) when the deployment has no streaming provider. |
| [**create_live_stream_connection_rotate**](ListingsApi.md#create_live_stream_connection_rotate) | **POST** /v1/live-streams/{id}/connection/rotate | Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live. |
| [**create_live_stream_end**](ListingsApi.md#create_live_stream_end) | **POST** /v1/live-streams/{id}/end | End the show. Idempotent. |
| [**create_live_stream_next_lineup**](ListingsApi.md#create_live_stream_next_lineup) | **POST** /v1/live-streams/next/lineup | Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly. |
| [**create_live_stream_pin_launch**](ListingsApi.md#create_live_stream_pin_launch) | **POST** /v1/live-streams/{id}/pin-launch | Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns &#x60;{ ok }&#x60;. |
| [**create_live_stream_start**](ListingsApi.md#create_live_stream_start) | **POST** /v1/live-streams/{id}/start | Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended. |
| [**create_passport**](ListingsApi.md#create_passport) | **POST** /v1/passports | Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts). |
| [**create_passport_draft**](ListingsApi.md#create_passport_draft) | **POST** /v1/passports/drafts | Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped. |
| [**create_passport_draft_activate**](ListingsApi.md#create_passport_draft_activate) | **POST** /v1/passports/drafts/{id}/activate | Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link. |
| [**create_passport_draft_capture_link**](ListingsApi.md#create_passport_draft_capture_link) | **POST** /v1/passports/drafts/{id}/capture-link | A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old. |
| [**create_passport_print**](ListingsApi.md#create_passport_print) | **POST** /v1/passports/print | Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card. |
| [**create_passport_revoke**](ListingsApi.md#create_passport_revoke) | **POST** /v1/passports/{id}/revoke | Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history. |
| [**create_passport_tag**](ListingsApi.md#create_passport_tag) | **POST** /v1/passports/{id}/tag | Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item. |
| [**create_rental_bulk_rentable**](ListingsApi.md#create_rental_bulk_rentable) | **POST** /v1/rentals/bulk-rentable | Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price). |
| [**create_shop_limit_request**](ListingsApi.md#create_shop_limit_request) | **POST** /v1/shop-limits/requests | Ask for a higher Crossly Shop selling limit. |
| [**create_story**](ListingsApi.md#create_story) | **POST** /v1/stories | Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after. |
| [**create_variation_group**](ListingsApi.md#create_variation_group) | **POST** /v1/variation-groups | Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\&quot;buy any 3\&quot;). |
| [**create_variation_group_generate**](ListingsApi.md#create_variation_group_generate) | **POST** /v1/variation-groups/generate | Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group. |
| [**create_variation_group_generate_matrix**](ListingsApi.md#create_variation_group_generate_matrix) | **POST** /v1/variation-groups/generate-matrix | Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU. |
| [**create_variation_group_publish**](ListingsApi.md#create_variation_group_publish) | **POST** /v1/variation-groups/{id}/publish | Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome. |
| [**create_video_studio_finalize**](ListingsApi.md#create_video_studio_finalize) | **POST** /v1/video-studio/finalize | Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing&#39;s video. |
| [**create_video_studio_upload_url**](ListingsApi.md#create_video_studio_upload_url) | **POST** /v1/video-studio/upload-url | Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload. |
| [**delete_event**](ListingsApi.md#delete_event) | **DELETE** /v1/events/{id} | Delete a draft, or cancel a published event (its page then says it was called off). |
| [**delete_listing**](ListingsApi.md#delete_listing) | **DELETE** /v1/listings/{id} | Delist a listing (optionally narrowed to specific platforms via ?platforms&#x3D;). |
| [**delete_listing_tag**](ListingsApi.md#delete_listing_tag) | **DELETE** /v1/listings/tags/{tag} | Remove a tag (any case) from every listing. |
| [**delete_listing_word_rule**](ListingsApi.md#delete_listing_word_rule) | **DELETE** /v1/listing-word-rules/{id} | Remove a word alert. |
| [**delete_live_clip**](ListingsApi.md#delete_live_clip) | **DELETE** /v1/live-clips/{clipId} | Take a clip down. |
| [**delete_live_destination**](ListingsApi.md#delete_live_destination) | **DELETE** /v1/live/destinations/{id} | Remove a simulcast destination. Refused while a live show is sending to it. |
| [**delete_live_stream_pin_launch**](ListingsApi.md#delete_live_stream_pin_launch) | **DELETE** /v1/live-streams/{id}/pin-launch | Unpin the launch from your live show. Returns &#x60;{ ok }&#x60;. |
| [**delete_rental_offer**](ListingsApi.md#delete_rental_offer) | **DELETE** /v1/rentals/offers/{platformListingId} | Stop offering a listing for rent (existing bookings stand). |
| [**delete_story**](ListingsApi.md#delete_story) | **DELETE** /v1/stories/{id} | Take one story slide down before it expires. |
| [**delete_variation_group**](ListingsApi.md#delete_variation_group) | **DELETE** /v1/variation-groups/{id} | Dissolve a group. Its options stay as ordinary listings. |
| [**get_event**](ListingsApi.md#get_event) | **GET** /v1/events/{id} | One of your events. |
| [**get_event_analytic**](ListingsApi.md#get_event_analytic) | **GET** /v1/events/{id}/analytics | Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents). |
| [**get_listing**](ListingsApi.md#get_listing) | **GET** /v1/listings/{id} | Get one listing with its platform rows. |
| [**get_listing_change_set**](ListingsApi.md#get_listing_change_set) | **GET** /v1/listings/change-sets/{id} | Get a change set with its revisions. |
| [**get_listing_csv_column**](ListingsApi.md#get_listing_csv_column) | **GET** /v1/listings/csv/columns | The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets. |
| [**get_listing_default**](ListingsApi.md#get_listing_default) | **GET** /v1/listing-defaults | Get the store&#39;s listing defaults. |
| [**get_listing_facet**](ListingsApi.md#get_listing_facet) | **GET** /v1/listings/facets | Distinct brands + categories across listings + inventory. |
| [**get_listing_photo_cleanup**](ListingsApi.md#get_listing_photo_cleanup) | **GET** /v1/listings/photos/cleanup/{jobId} | A photo cleanup&#39;s progress and every photo it replaced (sourceUrl → url, with the variant id to revert). |
| [**get_listing_proposal**](ListingsApi.md#get_listing_proposal) | **GET** /v1/listings/proposals/{id} | Get a proposal with its items. |
| [**get_listing_readiness**](ListingsApi.md#get_listing_readiness) | **GET** /v1/listings/{id}/readiness | Check whether a listing has everything each marketplace requires before publishing. |
| [**get_listing_sku_exist**](ListingsApi.md#get_listing_sku_exist) | **GET** /v1/listings/sku-exists | Check whether a SKU is already used by one of this user&#39;s items. |
| [**get_listing_word_rule**](ListingsApi.md#get_listing_word_rule) | **GET** /v1/listing-word-rules | List the store&#39;s word alerts. |
| [**get_live_destination**](ListingsApi.md#get_live_destination) | **GET** /v1/live/destinations | The store&#39;s simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported&#x3D;false when this deployment&#39;s video provider cannot re-broadcast. |
| [**get_live_setting**](ListingsApi.md#get_live_setting) | **GET** /v1/live-settings | The store&#39;s live-show defaults: the control room&#39;s preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool&#39;s starting entry rule (follow | comment + keyword | tip) and winner count. |
| [**get_live_show_upcoming**](ListingsApi.md#get_live_show_upcoming) | **GET** /v1/live/shows/upcoming | Your shows that can still take listings (scheduled or live), soonest first. include&#x3D;whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire). |
| [**get_live_stream_analytic**](ListingsApi.md#get_live_stream_analytic) | **GET** /v1/live-streams/{id}/analytics | A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales. |
| [**get_live_stream_destination**](ListingsApi.md#get_live_stream_destination) | **GET** /v1/live-streams/{id}/destinations | Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly&#39;s chat and checkout. |
| [**get_live_stream_promote**](ListingsApi.md#get_live_stream_promote) | **GET** /v1/live-streams/{id}/promote | A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email). |
| [**get_live_stream_promote_setting**](ListingsApi.md#get_live_stream_promote_setting) | **GET** /v1/live-streams/promote-settings | Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send). |
| [**get_live_stream_recap**](ListingsApi.md#get_live_stream_recap) | **GET** /v1/live-streams/{id}/recap | The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL. |
| [**get_passport**](ListingsApi.md#get_passport) | **GET** /v1/passports/{id} | One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading. |
| [**get_passport_draft**](ListingsApi.md#get_passport_draft) | **GET** /v1/passports/drafts/{id} | A passport draft and its passports (photos, serial, tag and label state of each). |
| [**get_passport_print**](ListingsApi.md#get_passport_print) | **GET** /v1/passports/print/{jobId} | Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate. |
| [**get_pricing_setting**](ListingsApi.md#get_pricing_setting) | **GET** /v1/pricing/settings | Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default. |
| [**get_pricing_sold_comp**](ListingsApi.md#get_pricing_sold_comp) | **GET** /v1/pricing/sold-comps | What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds. |
| [**get_rental_policy**](ListingsApi.md#get_rental_policy) | **GET** /v1/rentals/policy | The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath. |
| [**get_rental_setting**](ListingsApi.md#get_rental_setting) | **GET** /v1/rentals/settings | The store’s rental defaults (every item inherits them) and its payout timing. |
| [**get_shop_limit**](ListingsApi.md#get_shop_limit) | **GET** /v1/shop-limits | Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step. |
| [**get_stockx_catalog**](ListingsApi.md#get_stockx_catalog) | **GET** /v1/stockx/catalog | Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on. |
| [**get_stockx_catalog_variant_market_data**](ListingsApi.md#get_stockx_catalog_variant_market_data) | **GET** /v1/stockx/catalog/{productId}/variants/{variantId}/market-data | Lowest ask, highest bid and suggested prices for one StockX size. |
| [**get_story_analytic**](ListingsApi.md#get_story_analytic) | **GET** /v1/stories/{id}/analytics | One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired. |
| [**list_calendar**](ListingsApi.md#list_calendar) | **GET** /v1/calendar | Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends. |
| [**list_event_attendees**](ListingsApi.md#list_event_attendees) | **GET** /v1/events/{id}/attendees | Who RSVPd: display name, avatar, going or interested, and when. No contact details. |
| [**list_events**](ListingsApi.md#list_events) | **GET** /v1/events | Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts. |
| [**list_listing_ai_detections**](ListingsApi.md#list_listing_ai_detections) | **GET** /v1/listings/{id}/ai-detections | Crossly&#39;s AI-image detections for a listing&#39;s photos. |
| [**list_listing_change_sets**](ListingsApi.md#list_listing_change_sets) | **GET** /v1/listings/change-sets | List change sets (edits that can be undone). |
| [**list_listing_delist_outcomes**](ListingsApi.md#list_listing_delist_outcomes) | **GET** /v1/listings/delist-outcomes | List delist outcomes: per sale, what happened on every other marketplace. |
| [**list_listing_discrepancies**](ListingsApi.md#list_listing_discrepancies) | **GET** /v1/listings/{id}/discrepancies | List detected marketplace-drift discrepancies for a listing. |
| [**list_listing_ids**](ListingsApi.md#list_listing_ids) | **GET** /v1/listings/ids | Filter listings → return matching id list (no pagination). |
| [**list_listing_issues**](ListingsApi.md#list_listing_issues) | **GET** /v1/listings/issues | List listing issues: what needs attention across the inventory, each with a one-click fix. |
| [**list_listing_proposals**](ListingsApi.md#list_listing_proposals) | **GET** /v1/listings/proposals | List proposed listing changes. |
| [**list_listing_publish_tasks**](ListingsApi.md#list_listing_publish_tasks) | **GET** /v1/listings/publish-tasks | List publish tasks (the Publishing queue). |
| [**list_listing_revisions**](ListingsApi.md#list_listing_revisions) | **GET** /v1/listings/{id}/revisions | List a listing&#39;s revisions. |
| [**list_listing_scheduled**](ListingsApi.md#list_listing_scheduled) | **GET** /v1/listings/scheduled | List the scheduled queue: every publish, delist and relist booked in a window, soonest first. |
| [**list_listing_tag_suggest**](ListingsApi.md#list_listing_tag_suggest) | **GET** /v1/listings/tags/suggest | Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); &#x60;known&#x60; &#x3D; you already use the tag. |
| [**list_listing_tags**](ListingsApi.md#list_listing_tags) | **GET** /v1/listings/tags | Your listing tags with how many listings carry each, most used first (case-insensitive; &#x60;q&#x60; filters). |
| [**list_listings**](ListingsApi.md#list_listings) | **GET** /v1/listings | List active platform listings. |
| [**list_live_stream_clips**](ListingsApi.md#list_live_stream_clips) | **GET** /v1/live-streams/{id}/clips | The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells. |
| [**list_live_streams**](ListingsApi.md#list_live_streams) | **GET** /v1/live-streams | Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers. |
| [**list_passport_events**](ListingsApi.md#list_passport_events) | **GET** /v1/passports/{id}/events | A passport’s event history, newest first (never a buyer or a price). |
| [**list_passport_print_targets**](ListingsApi.md#list_passport_print_targets) | **GET** /v1/passports/print-targets | Your printer agents (online, printers, default) and the passport label templates each can print. |
| [**list_passports**](ListingsApi.md#list_passports) | **GET** /v1/passports | Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries. |
| [**list_rental_offers**](ListingsApi.md#list_rental_offers) | **GET** /v1/rentals/offers | What you offer for rent. Each offer carries &#x60;policy&#x60;: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with &#x60;returnPolicyOverride&#x60; when the offer writes its own return text. |
| [**list_stockx_catalog_variants**](ListingsApi.md#list_stockx_catalog_variants) | **GET** /v1/stockx/catalog/{productId}/variants | List the sizes (variants) of a StockX catalog product. |
| [**list_stories**](ListingsApi.md#list_stories) | **GET** /v1/stories | Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing. |
| [**list_story_auto**](ListingsApi.md#list_story_auto) | **GET** /v1/stories/auto | Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it. |
| [**update_event**](ListingsApi.md#update_event) | **PATCH** /v1/events/{id} | Edit an event. Omitted fields are unchanged; null clears. |
| [**update_hotspot**](ListingsApi.md#update_hotspot) | **PUT** /v1/hotspots | Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12. |
| [**update_listing**](ListingsApi.md#update_listing) | **PATCH** /v1/listings/{id} | Edit a listing and fan out update jobs to existing platform listings. |
| [**update_listing_assignee**](ListingsApi.md#update_listing_assignee) | **PATCH** /v1/listings/assignee | Assign many listings to a teammate, round robin across several, or unassign them (null). |
| [**update_listing_assignee_by_id**](ListingsApi.md#update_listing_assignee_by_id) | **PATCH** /v1/listings/{id}/assignee | Assign one listing to a teammate, or unassign it (null). |
| [**update_listing_csv_preset**](ListingsApi.md#update_listing_csv_preset) | **PUT** /v1/listings/csv/presets | Replace the store&#39;s saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }). |
| [**update_listing_custom**](ListingsApi.md#update_listing_custom) | **PUT** /v1/listings/{id}/customs | Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears. |
| [**update_listing_default**](ListingsApi.md#update_listing_default) | **PUT** /v1/listing-defaults | Update the store&#39;s listing defaults. |
| [**update_listing_platform_listing**](ListingsApi.md#update_listing_platform_listing) | **PATCH** /v1/listings/{id}/platform-listings/{plId} | Set one marketplace copy&#39;s price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy&#39;s own currency. |
| [**update_listing_word_rule**](ListingsApi.md#update_listing_word_rule) | **PATCH** /v1/listing-word-rules/{id} | Change a word alert. |
| [**update_live_destination**](ListingsApi.md#update_live_destination) | **PATCH** /v1/live/destinations/{id} | Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows). |
| [**update_live_setting**](ListingsApi.md#update_live_setting) | **PUT** /v1/live-settings | Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }. |
| [**update_live_stream**](ListingsApi.md#update_live_stream) | **PATCH** /v1/live-streams/{id} | Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder). |
| [**update_live_stream_destination**](ListingsApi.md#update_live_stream_destination) | **PUT** /v1/live-streams/{id}/destinations | Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended. |
| [**update_live_stream_lineup**](ListingsApi.md#update_live_stream_lineup) | **PUT** /v1/live-streams/{id}/lineup | Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. &#x60;fromVault&#x60; names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted &#x3D; every item keeps its source): when one sells the vault ships it, you never pack it. |
| [**update_live_stream_promote**](ListingsApi.md#update_live_stream_promote) | **PUT** /v1/live-streams/{id}/promote | Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended. |
| [**update_live_stream_promote_setting**](ListingsApi.md#update_live_stream_promote_setting) | **PUT** /v1/live-streams/promote-settings | Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress. |
| [**update_passport**](ListingsApi.md#update_passport) | **PATCH** /v1/passports/{id} | Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with). |
| [**update_passport_draft**](ListingsApi.md#update_passport_draft) | **PATCH** /v1/passports/drafts/{id} | Move a draft to a step, pick its label template, add items or remove draft passports. |
| [**update_pricing_setting**](ListingsApi.md#update_pricing_setting) | **PUT** /v1/pricing/settings | Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings. |
| [**update_rental_offer**](ListingsApi.md#update_rental_offer) | **PUT** /v1/rentals/offers/{platformListingId} | Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address. |
| [**update_rental_setting**](ListingsApi.md#update_rental_setting) | **PUT** /v1/rentals/settings | Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back). |
| [**update_story_auto**](ListingsApi.md#update_story_auto) | **PUT** /v1/stories/auto/{kind} | Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits. |
| [**update_variation_group**](ListingsApi.md#update_variation_group) | **PATCH** /v1/variation-groups/{id} | Retitle a group, rename its axis, or change a group&#39;s purchase rule (written into every member&#39;s description). |


## create_ai_detection_dispute

> <CreateAiDetectionDisputeResponse> create_ai_detection_dispute(id)

Dispute an AI-image detection on your photo (sends it to Crossly review).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Dispute an AI-image detection on your photo (sends it to Crossly review).
  result = api_instance.create_ai_detection_dispute(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_ai_detection_dispute: #{e}"
end
```

#### Using the create_ai_detection_dispute_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateAiDetectionDisputeResponse>, Integer, Hash)> create_ai_detection_dispute_with_http_info(id)

```ruby
begin
  # Dispute an AI-image detection on your photo (sends it to Crossly review).
  data, status_code, headers = api_instance.create_ai_detection_dispute_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateAiDetectionDisputeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_ai_detection_dispute_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateAiDetectionDisputeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_event

> <EventResponse> create_event(create_event_request)

Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_event_request = Crossly::CreateEventRequest.new({kind: 'sale', title: 'title_example', starts_at: 'starts_at_example'}) # CreateEventRequest | 

begin
  # Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.
  result = api_instance.create_event(create_event_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_event: #{e}"
end
```

#### Using the create_event_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EventResponse>, Integer, Hash)> create_event_with_http_info(create_event_request)

```ruby
begin
  # Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.
  data, status_code, headers = api_instance.create_event_with_http_info(create_event_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EventResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_event_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_event_request** | **CreateEventRequest** |  |  |

### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_event_publish

> <EventResponse> create_event_publish(id)

Publish an event: its page goes live, and with notifyFollowers your followers are told once.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Publish an event: its page goes live, and with notifyFollowers your followers are told once.
  result = api_instance.create_event_publish(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_event_publish: #{e}"
end
```

#### Using the create_event_publish_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EventResponse>, Integer, Hash)> create_event_publish_with_http_info(id)

```ruby
begin
  # Publish an event: its page goes live, and with notifyFollowers your followers are told once.
  data, status_code, headers = api_instance.create_event_publish_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EventResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_event_publish_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_listing

> <CreateListingResponse> create_listing(create_listing_request)

Create a listing and fan out crosspost jobs across platforms.

Listing fields go in `data`. Channel apps can also send `categoryId` (GET /v1/categories/search), `itemSpecifics` (validated against GET /v1/categories/:id/aspects; `warnings` lists soft problems), `condition`, `brand`, per-marketplace `overrides` and `policies` (preset ids from GET /v1/policies), folded in the way the web form does: an override replaces the master value on that marketplace, anything derived only fills blanks.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_request = Crossly::CreateListingRequest.new({platforms: ['platforms_example'], data: { key: 3.56}}) # CreateListingRequest | 

begin
  # Create a listing and fan out crosspost jobs across platforms.
  result = api_instance.create_listing(create_listing_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing: #{e}"
end
```

#### Using the create_listing_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingResponse>, Integer, Hash)> create_listing_with_http_info(create_listing_request)

```ruby
begin
  # Create a listing and fan out crosspost jobs across platforms.
  data, status_code, headers = api_instance.create_listing_with_http_info(create_listing_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_request** | **CreateListingRequest** |  |  |

### Return type

**CreateListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk

> <CreateListingBulkResponse> create_listing_bulk(create_listing_bulk_request)

Create up to 50 listings in one call, with a result per item.

Each item is a POST /v1/listings body plus a required `clientReferenceId` (your id for it). Items run in order and independently: `data[i].status` is `created`, `existing` (that reference was already used — the listing is returned, nothing is created) or `error` with the code the single route would give. `error` means no listing exists for the item. A listing that was saved but could not be sent to a platform (e.g. no weight) is `created`, with that platform in `skipped` (reason, code, details). `meta` counts each. Retrying a batch only creates what is missing.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_request = Crossly::CreateListingBulkRequest.new({items: [3.56]}) # CreateListingBulkRequest | 

begin
  # Create up to 50 listings in one call, with a result per item.
  result = api_instance.create_listing_bulk(create_listing_bulk_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk: #{e}"
end
```

#### Using the create_listing_bulk_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkResponse>, Integer, Hash)> create_listing_bulk_with_http_info(create_listing_bulk_request)

```ruby
begin
  # Create up to 50 listings in one call, with a result per item.
  data, status_code, headers = api_instance.create_listing_bulk_with_http_info(create_listing_bulk_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_request** | **CreateListingBulkRequest** |  |  |

### Return type

**CreateListingBulkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_attach_show

> <CreateListingBulkAttachShowResponse> create_listing_bulk_attach_show

Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).
  result = api_instance.create_listing_bulk_attach_show
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_attach_show: #{e}"
end
```

#### Using the create_listing_bulk_attach_show_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkAttachShowResponse>, Integer, Hash)> create_listing_bulk_attach_show_with_http_info

```ruby
begin
  # Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).
  data, status_code, headers = api_instance.create_listing_bulk_attach_show_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkAttachShowResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_attach_show_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateListingBulkAttachShowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_listing_bulk_automation

> <CreateListingBulkAutomationResponse> create_listing_bulk_automation

Run a one-click bulk automation (offers, share, relist, price drop) on a selection.

Body `{ verb, listingIds, params, filters? }`. `verb`: `offer_likers` (params `{ percent | amountCents, base?: \"current\" | \"original\", shippingDiscount?, message?, platforms? }`: a private offer to likers, and to eBay watchers; each marketplace's minimum discount, cooldown and per-listing count apply, and no offer goes below the seller's offer floor or break-even), `share` (`{ platforms? }`), `relist` (`{ platforms?, minAgeDays? }`) or `price_drop` (`{ percent | amountCents, floorCents?, platforms? }`). Up to 500 listings. Each listing comes back with `eligible`, the `platforms` it runs on and why any copy was `skipped`; `skippedWhy` counts the reasons. Starts one workflow run per kind of step (listed in `runs`, visible in the seller's Automation run history); the automation guardrails and plan limits apply to every step.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Run a one-click bulk automation (offers, share, relist, price drop) on a selection.
  result = api_instance.create_listing_bulk_automation
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_automation: #{e}"
end
```

#### Using the create_listing_bulk_automation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkAutomationResponse>, Integer, Hash)> create_listing_bulk_automation_with_http_info

```ruby
begin
  # Run a one-click bulk automation (offers, share, relist, price drop) on a selection.
  data, status_code, headers = api_instance.create_listing_bulk_automation_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkAutomationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_automation_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateListingBulkAutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_listing_bulk_automation_preview

> <CreateAiExtractReceiptResponse> create_listing_bulk_automation_preview

Preview a one-click bulk automation: which listings are eligible and why the others are skipped.

Body `{ verb, listingIds, params, filters? }`. `verb`: `offer_likers` (params `{ percent | amountCents, base?: \"current\" | \"original\", shippingDiscount?, message?, platforms? }`: a private offer to likers, and to eBay watchers; each marketplace's minimum discount, cooldown and per-listing count apply, and no offer goes below the seller's offer floor or break-even), `share` (`{ platforms? }`), `relist` (`{ platforms?, minAgeDays? }`) or `price_drop` (`{ percent | amountCents, floorCents?, platforms? }`). Up to 500 listings. Each listing comes back with `eligible`, the `platforms` it runs on and why any copy was `skipped`; `skippedWhy` counts the reasons. Changes nothing.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Preview a one-click bulk automation: which listings are eligible and why the others are skipped.
  result = api_instance.create_listing_bulk_automation_preview
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_automation_preview: #{e}"
end
```

#### Using the create_listing_bulk_automation_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateAiExtractReceiptResponse>, Integer, Hash)> create_listing_bulk_automation_preview_with_http_info

```ruby
begin
  # Preview a one-click bulk automation: which listings are eligible and why the others are skipped.
  data, status_code, headers = api_instance.create_listing_bulk_automation_preview_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateAiExtractReceiptResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_automation_preview_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateAiExtractReceiptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_listing_bulk_check_status

> <CreateListingBulkDeleteResponse> create_listing_bulk_check_status(create_listing_bulk_delete_request)

Check listing status on platforms

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_delete_request = Crossly::CreateListingBulkDeleteRequest.new({listing_ids: ['listing_ids_example']}) # CreateListingBulkDeleteRequest | 

begin
  # Check listing status on platforms
  result = api_instance.create_listing_bulk_check_status(create_listing_bulk_delete_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_check_status: #{e}"
end
```

#### Using the create_listing_bulk_check_status_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkDeleteResponse>, Integer, Hash)> create_listing_bulk_check_status_with_http_info(create_listing_bulk_delete_request)

```ruby
begin
  # Check listing status on platforms
  data, status_code, headers = api_instance.create_listing_bulk_check_status_with_http_info(create_listing_bulk_delete_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkDeleteResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_check_status_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_delete_request** | **CreateListingBulkDeleteRequest** |  |  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_crosspost

> <CreateListingBulkCrosspostResponse> create_listing_bulk_crosspost(create_listing_bulk_crosspost_request)

Bulk crosspost (no delist phase)

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_crosspost_request = Crossly::CreateListingBulkCrosspostRequest.new({listing_ids: ['listing_ids_example']}) # CreateListingBulkCrosspostRequest | 

begin
  # Bulk crosspost (no delist phase)
  result = api_instance.create_listing_bulk_crosspost(create_listing_bulk_crosspost_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_crosspost: #{e}"
end
```

#### Using the create_listing_bulk_crosspost_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkCrosspostResponse>, Integer, Hash)> create_listing_bulk_crosspost_with_http_info(create_listing_bulk_crosspost_request)

```ruby
begin
  # Bulk crosspost (no delist phase)
  data, status_code, headers = api_instance.create_listing_bulk_crosspost_with_http_info(create_listing_bulk_crosspost_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkCrosspostResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_crosspost_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_crosspost_request** | **CreateListingBulkCrosspostRequest** |  |  |

### Return type

**CreateListingBulkCrosspostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_crosspost_preflight

> <CreateListingBulkCrosspostPreflightResponse> create_listing_bulk_crosspost_preflight(create_listing_bulk_crosspost_preflight_request)

Preflight a bulk crosspost: which marketplaces can take the selection

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_crosspost_preflight_request = Crossly::CreateListingBulkCrosspostPreflightRequest.new({listing_ids: ['listing_ids_example']}) # CreateListingBulkCrosspostPreflightRequest | 

begin
  # Preflight a bulk crosspost: which marketplaces can take the selection
  result = api_instance.create_listing_bulk_crosspost_preflight(create_listing_bulk_crosspost_preflight_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_crosspost_preflight: #{e}"
end
```

#### Using the create_listing_bulk_crosspost_preflight_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkCrosspostPreflightResponse>, Integer, Hash)> create_listing_bulk_crosspost_preflight_with_http_info(create_listing_bulk_crosspost_preflight_request)

```ruby
begin
  # Preflight a bulk crosspost: which marketplaces can take the selection
  data, status_code, headers = api_instance.create_listing_bulk_crosspost_preflight_with_http_info(create_listing_bulk_crosspost_preflight_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkCrosspostPreflightResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_crosspost_preflight_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_crosspost_preflight_request** | **CreateListingBulkCrosspostPreflightRequest** |  |  |

### Return type

**CreateListingBulkCrosspostPreflightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_delete

> <CreateListingBulkDeleteResponse> create_listing_bulk_delete(create_listing_bulk_delete_request)

Bulk archive + delist

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_delete_request = Crossly::CreateListingBulkDeleteRequest.new({listing_ids: ['listing_ids_example']}) # CreateListingBulkDeleteRequest | 

begin
  # Bulk archive + delist
  result = api_instance.create_listing_bulk_delete(create_listing_bulk_delete_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_delete: #{e}"
end
```

#### Using the create_listing_bulk_delete_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkDeleteResponse>, Integer, Hash)> create_listing_bulk_delete_with_http_info(create_listing_bulk_delete_request)

```ruby
begin
  # Bulk archive + delist
  data, status_code, headers = api_instance.create_listing_bulk_delete_with_http_info(create_listing_bulk_delete_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkDeleteResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_delete_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_delete_request** | **CreateListingBulkDeleteRequest** |  |  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_delist

> <CreateListingBulkDeleteResponse> create_listing_bulk_delist(create_listing_bulk_delete_request)

Bulk delist from platforms

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_delete_request = Crossly::CreateListingBulkDeleteRequest.new({listing_ids: ['listing_ids_example']}) # CreateListingBulkDeleteRequest | 

begin
  # Bulk delist from platforms
  result = api_instance.create_listing_bulk_delist(create_listing_bulk_delete_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_delist: #{e}"
end
```

#### Using the create_listing_bulk_delist_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkDeleteResponse>, Integer, Hash)> create_listing_bulk_delist_with_http_info(create_listing_bulk_delete_request)

```ruby
begin
  # Bulk delist from platforms
  data, status_code, headers = api_instance.create_listing_bulk_delist_with_http_info(create_listing_bulk_delete_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkDeleteResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_delist_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_delete_request** | **CreateListingBulkDeleteRequest** |  |  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_delist_preview

> <CreateListingBulkDelistPreviewResponse> create_listing_bulk_delist_preview(create_listing_bulk_delete_request)

Preview which marketplaces a delist would touch

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_delete_request = Crossly::CreateListingBulkDeleteRequest.new({listing_ids: ['listing_ids_example']}) # CreateListingBulkDeleteRequest | 

begin
  # Preview which marketplaces a delist would touch
  result = api_instance.create_listing_bulk_delist_preview(create_listing_bulk_delete_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_delist_preview: #{e}"
end
```

#### Using the create_listing_bulk_delist_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkDelistPreviewResponse>, Integer, Hash)> create_listing_bulk_delist_preview_with_http_info(create_listing_bulk_delete_request)

```ruby
begin
  # Preview which marketplaces a delist would touch
  data, status_code, headers = api_instance.create_listing_bulk_delist_preview_with_http_info(create_listing_bulk_delete_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkDelistPreviewResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_delist_preview_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_delete_request** | **CreateListingBulkDeleteRequest** |  |  |

### Return type

**CreateListingBulkDelistPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_duplicate

> <CreateListingBulkDuplicateResponse> create_listing_bulk_duplicate(create_listing_bulk_duplicate_request)

One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_duplicate_request = Crossly::CreateListingBulkDuplicateRequest.new({ids: ['ids_example']}) # CreateListingBulkDuplicateRequest | 

begin
  # One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.
  result = api_instance.create_listing_bulk_duplicate(create_listing_bulk_duplicate_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_duplicate: #{e}"
end
```

#### Using the create_listing_bulk_duplicate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkDuplicateResponse>, Integer, Hash)> create_listing_bulk_duplicate_with_http_info(create_listing_bulk_duplicate_request)

```ruby
begin
  # One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.
  data, status_code, headers = api_instance.create_listing_bulk_duplicate_with_http_info(create_listing_bulk_duplicate_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkDuplicateResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_duplicate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_duplicate_request** | **CreateListingBulkDuplicateRequest** |  |  |

### Return type

**CreateListingBulkDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_hard_delete

> <CreateListingBulkHardDeleteResponse> create_listing_bulk_hard_delete(create_listing_bulk_delete_request)

Permanently delete listings (live ones need allowLive)

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_delete_request = Crossly::CreateListingBulkDeleteRequest.new({listing_ids: ['listing_ids_example']}) # CreateListingBulkDeleteRequest | 

begin
  # Permanently delete listings (live ones need allowLive)
  result = api_instance.create_listing_bulk_hard_delete(create_listing_bulk_delete_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_hard_delete: #{e}"
end
```

#### Using the create_listing_bulk_hard_delete_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkHardDeleteResponse>, Integer, Hash)> create_listing_bulk_hard_delete_with_http_info(create_listing_bulk_delete_request)

```ruby
begin
  # Permanently delete listings (live ones need allowLive)
  data, status_code, headers = api_instance.create_listing_bulk_hard_delete_with_http_info(create_listing_bulk_delete_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkHardDeleteResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_hard_delete_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_delete_request** | **CreateListingBulkDeleteRequest** |  |  |

### Return type

**CreateListingBulkHardDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_relist

> <CreateListingBulkDeleteResponse> create_listing_bulk_relist(create_listing_bulk_relist_request)

Bulk relist across platforms

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_relist_request = Crossly::CreateListingBulkRelistRequest.new({listing_ids: ['listing_ids_example']}) # CreateListingBulkRelistRequest | 

begin
  # Bulk relist across platforms
  result = api_instance.create_listing_bulk_relist(create_listing_bulk_relist_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_relist: #{e}"
end
```

#### Using the create_listing_bulk_relist_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkDeleteResponse>, Integer, Hash)> create_listing_bulk_relist_with_http_info(create_listing_bulk_relist_request)

```ruby
begin
  # Bulk relist across platforms
  data, status_code, headers = api_instance.create_listing_bulk_relist_with_http_info(create_listing_bulk_relist_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkDeleteResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_relist_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_relist_request** | **CreateListingBulkRelistRequest** |  |  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_update

> <CreateListingBulkUpdateResponse> create_listing_bulk_update(create_listing_bulk_update_request)

Bulk update listing fields

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_update_request = Crossly::CreateListingBulkUpdateRequest.new({rows: [Crossly::CreateListingBulkUpdateRequestRows.new({id: 'id_example', fields: Crossly::CreateListingBulkUpdateRequestRowsFields.new})]}) # CreateListingBulkUpdateRequest | 

begin
  # Bulk update listing fields
  result = api_instance.create_listing_bulk_update(create_listing_bulk_update_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_update: #{e}"
end
```

#### Using the create_listing_bulk_update_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkUpdateResponse>, Integer, Hash)> create_listing_bulk_update_with_http_info(create_listing_bulk_update_request)

```ruby
begin
  # Bulk update listing fields
  data, status_code, headers = api_instance.create_listing_bulk_update_with_http_info(create_listing_bulk_update_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkUpdateResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_update_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_update_request** | **CreateListingBulkUpdateRequest** |  |  |

### Return type

**CreateListingBulkUpdateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_bulk_update_preview

> <CreateListingBulkUpdatePreviewResponse> create_listing_bulk_update_preview(create_listing_bulk_update_preview_request)

Preview a bulk listing field update

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_bulk_update_preview_request = Crossly::CreateListingBulkUpdatePreviewRequest.new({listing_ids: ['listing_ids_example'], updates: Crossly::CreateListingBulkUpdatePreviewRequestUpdates.new}) # CreateListingBulkUpdatePreviewRequest | 

begin
  # Preview a bulk listing field update
  result = api_instance.create_listing_bulk_update_preview(create_listing_bulk_update_preview_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_update_preview: #{e}"
end
```

#### Using the create_listing_bulk_update_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingBulkUpdatePreviewResponse>, Integer, Hash)> create_listing_bulk_update_preview_with_http_info(create_listing_bulk_update_preview_request)

```ruby
begin
  # Preview a bulk listing field update
  data, status_code, headers = api_instance.create_listing_bulk_update_preview_with_http_info(create_listing_bulk_update_preview_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingBulkUpdatePreviewResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_bulk_update_preview_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_bulk_update_preview_request** | **CreateListingBulkUpdatePreviewRequest** |  |  |

### Return type

**CreateListingBulkUpdatePreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_by_id

> <CreateListingByIdResponse> create_listing_by_id(create_listing_by_id_request)

Fetch hydrated listings by ID

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_by_id_request = Crossly::CreateListingByIdRequest.new({ids: ['ids_example']}) # CreateListingByIdRequest | 

begin
  # Fetch hydrated listings by ID
  result = api_instance.create_listing_by_id(create_listing_by_id_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_by_id: #{e}"
end
```

#### Using the create_listing_by_id_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingByIdResponse>, Integer, Hash)> create_listing_by_id_with_http_info(create_listing_by_id_request)

```ruby
begin
  # Fetch hydrated listings by ID
  data, status_code, headers = api_instance.create_listing_by_id_with_http_info(create_listing_by_id_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingByIdResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_by_id_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_by_id_request** | **CreateListingByIdRequest** |  |  |

### Return type

**CreateListingByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_change_set_revert

> <CreateListingChangeSetRevertResponse> create_listing_change_set_revert(id)

Undo a change set.

Puts every listing of the change set back to its old values and pushes them to the marketplaces. Returns `changeSetId` (the undo, itself undoable), `reverted`, `skipped` ([{ listingId, field }]) and `bulkJobId`. 409 `change_set_already_reverted` when it was undone already; 400 `change_set_nothing_to_revert` when every field was edited again since, `change_set_revert_too_large` over 100 listings for fields other than title / description / price.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Undo a change set.
  result = api_instance.create_listing_change_set_revert(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_change_set_revert: #{e}"
end
```

#### Using the create_listing_change_set_revert_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingChangeSetRevertResponse>, Integer, Hash)> create_listing_change_set_revert_with_http_info(id)

```ruby
begin
  # Undo a change set.
  data, status_code, headers = api_instance.create_listing_change_set_revert_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingChangeSetRevertResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_change_set_revert_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateListingChangeSetRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_listing_check_duplicate

> <CreateListingCheckDuplicateResponse> create_listing_check_duplicate(opts)

Check whether the seller already owns something matching this title/photo, and what to do about it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  create_listing_check_duplicate_request: Crossly::CreateListingCheckDuplicateRequest.new # CreateListingCheckDuplicateRequest | 
}

begin
  # Check whether the seller already owns something matching this title/photo, and what to do about it.
  result = api_instance.create_listing_check_duplicate(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_check_duplicate: #{e}"
end
```

#### Using the create_listing_check_duplicate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingCheckDuplicateResponse>, Integer, Hash)> create_listing_check_duplicate_with_http_info(opts)

```ruby
begin
  # Check whether the seller already owns something matching this title/photo, and what to do about it.
  data, status_code, headers = api_instance.create_listing_check_duplicate_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingCheckDuplicateResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_check_duplicate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_check_duplicate_request** | **CreateListingCheckDuplicateRequest** |  | [optional] |

### Return type

**CreateListingCheckDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_combine

> <CreateListingCombineResponse> create_listing_combine(create_listing_merge_request)

Combine duplicate listings into one: sums their stock, delists and archives the rest.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_merge_request = Crossly::CreateListingMergeRequest.new({keep_listing_id: 'keep_listing_id_example', merge_listing_ids: ['merge_listing_ids_example']}) # CreateListingMergeRequest | 

begin
  # Combine duplicate listings into one: sums their stock, delists and archives the rest.
  result = api_instance.create_listing_combine(create_listing_merge_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_combine: #{e}"
end
```

#### Using the create_listing_combine_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingCombineResponse>, Integer, Hash)> create_listing_combine_with_http_info(create_listing_merge_request)

```ruby
begin
  # Combine duplicate listings into one: sums their stock, delists and archives the rest.
  data, status_code, headers = api_instance.create_listing_combine_with_http_info(create_listing_merge_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingCombineResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_combine_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_merge_request** | **CreateListingMergeRequest** |  |  |

### Return type

**CreateListingCombineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_csv_export

> String create_listing_csv_export

Export listings as CSV: the listings list query as `filter`, or `listingIds`, with `columns` [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Export listings as CSV: the listings list query as `filter`, or `listingIds`, with `columns` [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).
  result = api_instance.create_listing_csv_export
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_csv_export: #{e}"
end
```

#### Using the create_listing_csv_export_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> create_listing_csv_export_with_http_info

```ruby
begin
  # Export listings as CSV: the listings list query as `filter`, or `listingIds`, with `columns` [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).
  data, status_code, headers = api_instance.create_listing_csv_export_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_csv_export_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**String**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/csv, application/json


## create_listing_csv_import_commit

> <CreateListingCsvImportCommitResponse> create_listing_csv_import_commit(create_listing_csv_import_commit_request)

Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_csv_import_commit_request = Crossly::CreateListingCsvImportCommitRequest.new({csv: 'csv_example'}) # CreateListingCsvImportCommitRequest | 

begin
  # Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.
  result = api_instance.create_listing_csv_import_commit(create_listing_csv_import_commit_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_csv_import_commit: #{e}"
end
```

#### Using the create_listing_csv_import_commit_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingCsvImportCommitResponse>, Integer, Hash)> create_listing_csv_import_commit_with_http_info(create_listing_csv_import_commit_request)

```ruby
begin
  # Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.
  data, status_code, headers = api_instance.create_listing_csv_import_commit_with_http_info(create_listing_csv_import_commit_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingCsvImportCommitResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_csv_import_commit_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_csv_import_commit_request** | **CreateListingCsvImportCommitRequest** |  |  |

### Return type

**CreateListingCsvImportCommitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_csv_import_validate

> <CreateListingCsvImportValidateResponse> create_listing_csv_import_validate(create_listing_csv_import_commit_request)

Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_csv_import_commit_request = Crossly::CreateListingCsvImportCommitRequest.new({csv: 'csv_example'}) # CreateListingCsvImportCommitRequest | 

begin
  # Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.
  result = api_instance.create_listing_csv_import_validate(create_listing_csv_import_commit_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_csv_import_validate: #{e}"
end
```

#### Using the create_listing_csv_import_validate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingCsvImportValidateResponse>, Integer, Hash)> create_listing_csv_import_validate_with_http_info(create_listing_csv_import_commit_request)

```ruby
begin
  # Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.
  data, status_code, headers = api_instance.create_listing_csv_import_validate_with_http_info(create_listing_csv_import_commit_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingCsvImportValidateResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_csv_import_validate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_csv_import_commit_request** | **CreateListingCsvImportCommitRequest** |  |  |

### Return type

**CreateListingCsvImportValidateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_delist_outcome_retry

> <CreateListingDelistOutcomeRetryResponse> create_listing_delist_outcome_retry(id, create_listing_delist_outcome_retry_request)

Retry a sale's failed delist on one marketplace.

Returns { saleId, platform, code, message }: `pending` when the delist was sent again, `already_delisted` when the listing is no longer live there. 404 `not_found` without that outcome; 409 `conflict` when it did not fail.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
create_listing_delist_outcome_retry_request = Crossly::CreateListingDelistOutcomeRetryRequest.new({platform: 'platform_example'}) # CreateListingDelistOutcomeRetryRequest | 

begin
  # Retry a sale's failed delist on one marketplace.
  result = api_instance.create_listing_delist_outcome_retry(id, create_listing_delist_outcome_retry_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_delist_outcome_retry: #{e}"
end
```

#### Using the create_listing_delist_outcome_retry_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingDelistOutcomeRetryResponse>, Integer, Hash)> create_listing_delist_outcome_retry_with_http_info(id, create_listing_delist_outcome_retry_request)

```ruby
begin
  # Retry a sale's failed delist on one marketplace.
  data, status_code, headers = api_instance.create_listing_delist_outcome_retry_with_http_info(id, create_listing_delist_outcome_retry_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingDelistOutcomeRetryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_delist_outcome_retry_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_listing_delist_outcome_retry_request** | **CreateListingDelistOutcomeRetryRequest** |  |  |

### Return type

**CreateListingDelistOutcomeRetryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_discrepancy_resolve

> <CreateListingDiscrepancyResolveResponse> create_listing_discrepancy_resolve(id, discrepancy_id, create_listing_discrepancy_resolve_request)

Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
discrepancy_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
create_listing_discrepancy_resolve_request = Crossly::CreateListingDiscrepancyResolveRequest.new({action: 'relist'}) # CreateListingDiscrepancyResolveRequest | 

begin
  # Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.
  result = api_instance.create_listing_discrepancy_resolve(id, discrepancy_id, create_listing_discrepancy_resolve_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_discrepancy_resolve: #{e}"
end
```

#### Using the create_listing_discrepancy_resolve_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingDiscrepancyResolveResponse>, Integer, Hash)> create_listing_discrepancy_resolve_with_http_info(id, discrepancy_id, create_listing_discrepancy_resolve_request)

```ruby
begin
  # Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.
  data, status_code, headers = api_instance.create_listing_discrepancy_resolve_with_http_info(id, discrepancy_id, create_listing_discrepancy_resolve_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingDiscrepancyResolveResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_discrepancy_resolve_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **discrepancy_id** | **String** |  |  |
| **create_listing_discrepancy_resolve_request** | **CreateListingDiscrepancyResolveRequest** |  |  |

### Return type

**CreateListingDiscrepancyResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_duplicate

> <CreateListingDuplicateResponse> create_listing_duplicate(id, create_listing_duplicate_request)

Copy a listing into 1-50 new drafts titled like the original (no \"[COPY]\" suffix; `duplicatedFromId` links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
create_listing_duplicate_request = Crossly::CreateListingDuplicateRequest.new # CreateListingDuplicateRequest | 

begin
  # Copy a listing into 1-50 new drafts titled like the original (no \"[COPY]\" suffix; `duplicatedFromId` links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).
  result = api_instance.create_listing_duplicate(id, create_listing_duplicate_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_duplicate: #{e}"
end
```

#### Using the create_listing_duplicate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingDuplicateResponse>, Integer, Hash)> create_listing_duplicate_with_http_info(id, create_listing_duplicate_request)

```ruby
begin
  # Copy a listing into 1-50 new drafts titled like the original (no \"[COPY]\" suffix; `duplicatedFromId` links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).
  data, status_code, headers = api_instance.create_listing_duplicate_with_http_info(id, create_listing_duplicate_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingDuplicateResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_duplicate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_listing_duplicate_request** | **CreateListingDuplicateRequest** |  |  |

### Return type

**CreateListingDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_import_by_url

> <CreateListingImportByUrlResponse> create_listing_import_by_url(id, create_listing_import_by_url_request)

Attach a real platform listing to this listing by pasting its live URL.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
create_listing_import_by_url_request = Crossly::CreateListingImportByUrlRequest.new({platform: 'platform_example', url: 'url_example'}) # CreateListingImportByUrlRequest | 

begin
  # Attach a real platform listing to this listing by pasting its live URL.
  result = api_instance.create_listing_import_by_url(id, create_listing_import_by_url_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_import_by_url: #{e}"
end
```

#### Using the create_listing_import_by_url_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingImportByUrlResponse>, Integer, Hash)> create_listing_import_by_url_with_http_info(id, create_listing_import_by_url_request)

```ruby
begin
  # Attach a real platform listing to this listing by pasting its live URL.
  data, status_code, headers = api_instance.create_listing_import_by_url_with_http_info(id, create_listing_import_by_url_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingImportByUrlResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_import_by_url_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_listing_import_by_url_request** | **CreateListingImportByUrlRequest** |  |  |

### Return type

**CreateListingImportByUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_issue_dismiss

> <CreateListingIssueDismissResponse> create_listing_issue_dismiss(key, create_listing_issue_dismiss_request)

Dismiss a listing issue for 7 or 30 days, or for good.

Returns { key, until } (until null = for good). The issue leaves the queue while it lasts.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
key = 'key_example' # String | The issue key (from GET /api/v1/listings/issues).
create_listing_issue_dismiss_request = Crossly::CreateListingIssueDismissRequest.new({days: Crossly::CreateListingIssueDismissRequestDaysOneOf::N7}) # CreateListingIssueDismissRequest | 

begin
  # Dismiss a listing issue for 7 or 30 days, or for good.
  result = api_instance.create_listing_issue_dismiss(key, create_listing_issue_dismiss_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_issue_dismiss: #{e}"
end
```

#### Using the create_listing_issue_dismiss_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingIssueDismissResponse>, Integer, Hash)> create_listing_issue_dismiss_with_http_info(key, create_listing_issue_dismiss_request)

```ruby
begin
  # Dismiss a listing issue for 7 or 30 days, or for good.
  data, status_code, headers = api_instance.create_listing_issue_dismiss_with_http_info(key, create_listing_issue_dismiss_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingIssueDismissResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_issue_dismiss_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **key** | **String** | The issue key (from GET /api/v1/listings/issues). |  |
| **create_listing_issue_dismiss_request** | **CreateListingIssueDismissRequest** |  |  |

### Return type

**CreateListingIssueDismissResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_issue_fix

> <CreateListingIssueFixResponse> create_listing_issue_fix(key)

Run a listing issue's one-click fix.

delist (sold_but_live, partially_delisted), push_quantity, apply_price (the suggested price), retry_publish, check_status or link_inventory. Returns { key, verb, status, message, bulkJobId }: status `queued` (sent to the marketplace), `done` or `cleared` (nothing left to fix). 400 `manual_fix` for add_sku.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
key = 'key_example' # String | The issue key (from GET /api/v1/listings/issues).

begin
  # Run a listing issue's one-click fix.
  result = api_instance.create_listing_issue_fix(key)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_issue_fix: #{e}"
end
```

#### Using the create_listing_issue_fix_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingIssueFixResponse>, Integer, Hash)> create_listing_issue_fix_with_http_info(key)

```ruby
begin
  # Run a listing issue's one-click fix.
  data, status_code, headers = api_instance.create_listing_issue_fix_with_http_info(key)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingIssueFixResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_issue_fix_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **key** | **String** | The issue key (from GET /api/v1/listings/issues). |  |

### Return type

**CreateListingIssueFixResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_listing_magic_fill

> <CreateListingMagicFillResponse> create_listing_magic_fill(id, create_listing_magic_fill_request)

Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
create_listing_magic_fill_request = Crossly::CreateListingMagicFillRequest.new({platform: 'platform_example'}) # CreateListingMagicFillRequest | 

begin
  # Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.
  result = api_instance.create_listing_magic_fill(id, create_listing_magic_fill_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_magic_fill: #{e}"
end
```

#### Using the create_listing_magic_fill_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingMagicFillResponse>, Integer, Hash)> create_listing_magic_fill_with_http_info(id, create_listing_magic_fill_request)

```ruby
begin
  # Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.
  data, status_code, headers = api_instance.create_listing_magic_fill_with_http_info(id, create_listing_magic_fill_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingMagicFillResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_magic_fill_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_listing_magic_fill_request** | **CreateListingMagicFillRequest** |  |  |

### Return type

**CreateListingMagicFillResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_marketplace_fit

> <CreateListingMarketplaceFitResponse> create_listing_marketplace_fit(create_listing_marketplace_fit_request)

Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.

Pass `listingIds` (up to 200), or describe the item with `categoryId` (master category), `brand` and `price` (major units); `platforms` narrows the marketplaces (default: every one you are connected to). Each row: `listPriceCents` (per-platform override, else your price rules), `feeCents` and `feeSource` (schedule | history | flat), `estNetCents`, your `medianDaysToSell` and 30-day `sellThrough` there over the last 365 days for that category/brand, `sampleSize`, `estimated` (the segment had fewer than 5 sales there, so your overall figures were used), `score`, `recommended` (top 3) and a plain-words `reason`. Best first. A listingIds set with none of yours is a 404.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_marketplace_fit_request = Crossly::CreateListingMarketplaceFitRequest.new # CreateListingMarketplaceFitRequest | 

begin
  # Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.
  result = api_instance.create_listing_marketplace_fit(create_listing_marketplace_fit_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_marketplace_fit: #{e}"
end
```

#### Using the create_listing_marketplace_fit_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingMarketplaceFitResponse>, Integer, Hash)> create_listing_marketplace_fit_with_http_info(create_listing_marketplace_fit_request)

```ruby
begin
  # Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.
  data, status_code, headers = api_instance.create_listing_marketplace_fit_with_http_info(create_listing_marketplace_fit_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingMarketplaceFitResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_marketplace_fit_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_marketplace_fit_request** | **CreateListingMarketplaceFitRequest** |  |  |

### Return type

**CreateListingMarketplaceFitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_merge

> <CreateListingMergeResponse> create_listing_merge(create_listing_merge_request)

Merge the same item listed on different marketplaces into one listing; all stay live.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_merge_request = Crossly::CreateListingMergeRequest.new({keep_listing_id: 'keep_listing_id_example', merge_listing_ids: ['merge_listing_ids_example']}) # CreateListingMergeRequest | 

begin
  # Merge the same item listed on different marketplaces into one listing; all stay live.
  result = api_instance.create_listing_merge(create_listing_merge_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_merge: #{e}"
end
```

#### Using the create_listing_merge_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingMergeResponse>, Integer, Hash)> create_listing_merge_with_http_info(create_listing_merge_request)

```ruby
begin
  # Merge the same item listed on different marketplaces into one listing; all stay live.
  data, status_code, headers = api_instance.create_listing_merge_with_http_info(create_listing_merge_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingMergeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_merge_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_merge_request** | **CreateListingMergeRequest** |  |  |

### Return type

**CreateListingMergeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_photo_cleanup

> <CreateListingPhotoCleanupResponse> create_listing_photo_cleanup(create_listing_photo_cleanup_request)

Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan's monthly photo edits (failed photos are free). Returns a jobId to poll.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_photo_cleanup_request = Crossly::CreateListingPhotoCleanupRequest.new({ops: ['ops_example']}) # CreateListingPhotoCleanupRequest | 

begin
  # Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan's monthly photo edits (failed photos are free). Returns a jobId to poll.
  result = api_instance.create_listing_photo_cleanup(create_listing_photo_cleanup_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_photo_cleanup: #{e}"
end
```

#### Using the create_listing_photo_cleanup_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingPhotoCleanupResponse>, Integer, Hash)> create_listing_photo_cleanup_with_http_info(create_listing_photo_cleanup_request)

```ruby
begin
  # Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan's monthly photo edits (failed photos are free). Returns a jobId to poll.
  data, status_code, headers = api_instance.create_listing_photo_cleanup_with_http_info(create_listing_photo_cleanup_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingPhotoCleanupResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_photo_cleanup_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_photo_cleanup_request** | **CreateListingPhotoCleanupRequest** |  |  |

### Return type

**CreateListingPhotoCleanupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_photo_variant_revert

> <CreateListingPhotoVariantRevertResponse> create_listing_photo_variant_revert(variant_id)

Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
variant_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).
  result = api_instance.create_listing_photo_variant_revert(variant_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_photo_variant_revert: #{e}"
end
```

#### Using the create_listing_photo_variant_revert_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingPhotoVariantRevertResponse>, Integer, Hash)> create_listing_photo_variant_revert_with_http_info(variant_id)

```ruby
begin
  # Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).
  data, status_code, headers = api_instance.create_listing_photo_variant_revert_with_http_info(variant_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingPhotoVariantRevertResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_photo_variant_revert_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **variant_id** | **String** |  |  |

### Return type

**CreateListingPhotoVariantRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_listing_proposal

> <ListingProposalResponse> create_listing_proposal(opts)

Propose listing changes for review.

Exactly one of: `{ listingIds, generate: { fields: [title, description, specifics, tags], instructions? } }` (the AI writes each listing in the background: 202 with `status: generating`, poll GET /:id), `{ items: [{ listingId, field, after }] }` (fields: title, description, price, condition, brand, size, colors, tags) or `{ rows }` (a bulk-update rows body with \"set\" ops only). Values equal to the listing's are dropped; ones the store's automation guardrails stop are `blocked` with a `reason`. 400 `ai_key_required` without a usable AI key, `proposal_not_stageable` for an op that is not a \"set\".

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  create_listing_proposal_request: Crossly::CreateListingProposalRequest.new # CreateListingProposalRequest | 
}

begin
  # Propose listing changes for review.
  result = api_instance.create_listing_proposal(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_proposal: #{e}"
end
```

#### Using the create_listing_proposal_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListingProposalResponse>, Integer, Hash)> create_listing_proposal_with_http_info(opts)

```ruby
begin
  # Propose listing changes for review.
  data, status_code, headers = api_instance.create_listing_proposal_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListingProposalResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_proposal_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_proposal_request** | **CreateListingProposalRequest** |  | [optional] |

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_proposal_apply

> <CreateListingProposalApplyResponse> create_listing_proposal_apply(id, opts)

Approve proposed changes.

Writes the chosen pending items (`itemIds`, or `all: true`) to the listings and pushes them to the marketplaces. An item whose listing changed since it was proposed, or that the guardrails stop, is `blocked` instead. Returns `proposal`, `applied`, `blocked`, `failed` and `changeSetId` (undo it with POST /v1/listings/change-sets/:id/revert). 409 `proposal_not_ready` while the AI is still writing it; 400 `proposal_nothing_pending` when none of the items sent is still pending.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  create_listing_proposal_apply_request: Crossly::CreateListingProposalApplyRequest.new # CreateListingProposalApplyRequest | 
}

begin
  # Approve proposed changes.
  result = api_instance.create_listing_proposal_apply(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_proposal_apply: #{e}"
end
```

#### Using the create_listing_proposal_apply_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingProposalApplyResponse>, Integer, Hash)> create_listing_proposal_apply_with_http_info(id, opts)

```ruby
begin
  # Approve proposed changes.
  data, status_code, headers = api_instance.create_listing_proposal_apply_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingProposalApplyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_proposal_apply_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_listing_proposal_apply_request** | **CreateListingProposalApplyRequest** |  | [optional] |

### Return type

**CreateListingProposalApplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_proposal_regenerate

> <ListingProposalResponse> create_listing_proposal_regenerate(id, opts)

Rewrite proposed changes with a new instruction.

The AI writes the chosen pending items (`itemIds`; none = every pending one, at most 25 listings) again following `instructions`. Each counts as one AI enhancement. 409 `proposal_not_ready` while the AI is still writing it; 400 `proposal_nothing_pending` when none of the items sent is still pending.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  create_listing_proposal_regenerate_request: Crossly::CreateListingProposalRegenerateRequest.new({instructions: 'instructions_example'}) # CreateListingProposalRegenerateRequest | 
}

begin
  # Rewrite proposed changes with a new instruction.
  result = api_instance.create_listing_proposal_regenerate(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_proposal_regenerate: #{e}"
end
```

#### Using the create_listing_proposal_regenerate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListingProposalResponse>, Integer, Hash)> create_listing_proposal_regenerate_with_http_info(id, opts)

```ruby
begin
  # Rewrite proposed changes with a new instruction.
  data, status_code, headers = api_instance.create_listing_proposal_regenerate_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListingProposalResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_proposal_regenerate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_listing_proposal_regenerate_request** | **CreateListingProposalRegenerateRequest** |  | [optional] |

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_proposal_reject

> <ListingProposalResponse> create_listing_proposal_reject(id, opts)

Reject proposed changes.

Rejects the chosen pending items (`itemIds`; none = every pending item). Nothing is written. 409 `proposal_not_ready` while the AI is still writing it; 400 `proposal_nothing_pending` when none of the items sent is still pending.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  create_inventory_csv_export_request: Crossly::CreateInventoryCsvExportRequest.new # CreateInventoryCsvExportRequest | 
}

begin
  # Reject proposed changes.
  result = api_instance.create_listing_proposal_reject(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_proposal_reject: #{e}"
end
```

#### Using the create_listing_proposal_reject_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListingProposalResponse>, Integer, Hash)> create_listing_proposal_reject_with_http_info(id, opts)

```ruby
begin
  # Reject proposed changes.
  data, status_code, headers = api_instance.create_listing_proposal_reject_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListingProposalResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_proposal_reject_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_inventory_csv_export_request** | **CreateInventoryCsvExportRequest** |  | [optional] |

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_publish_task_discard

> <CreateListingPublishTaskDiscardResponse> create_listing_publish_task_discard(id)

Discard a failed publish task.

Moves a failed task to `done` as `discarded`; nothing is sent to the marketplace. 404 for a task that is not yours; 409 for one that is not failed or was already retried or discarded.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Discard a failed publish task.
  result = api_instance.create_listing_publish_task_discard(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_publish_task_discard: #{e}"
end
```

#### Using the create_listing_publish_task_discard_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingPublishTaskDiscardResponse>, Integer, Hash)> create_listing_publish_task_discard_with_http_info(id)

```ruby
begin
  # Discard a failed publish task.
  data, status_code, headers = api_instance.create_listing_publish_task_discard_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingPublishTaskDiscardResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_publish_task_discard_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateListingPublishTaskDiscardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_listing_publish_task_retry

> <CreateListingPublishTaskRetryResponse> create_listing_publish_task_retry(create_listing_publish_task_retry_request)

Retry failed publish tasks.

Body `{ taskIds: uuid[] (1-200), confirmOverFreeQuota? }`. Returns `{ retried: [{ taskId, bulkJobId }], skipped: [{ taskId, reason }] }`: a task that is not failed, already live on the marketplace, or refused by a plan or marketplace limit is skipped with the reason, never an error for the whole call.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_publish_task_retry_request = Crossly::CreateListingPublishTaskRetryRequest.new({task_ids: ['task_ids_example']}) # CreateListingPublishTaskRetryRequest | 

begin
  # Retry failed publish tasks.
  result = api_instance.create_listing_publish_task_retry(create_listing_publish_task_retry_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_publish_task_retry: #{e}"
end
```

#### Using the create_listing_publish_task_retry_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingPublishTaskRetryResponse>, Integer, Hash)> create_listing_publish_task_retry_with_http_info(create_listing_publish_task_retry_request)

```ruby
begin
  # Retry failed publish tasks.
  data, status_code, headers = api_instance.create_listing_publish_task_retry_with_http_info(create_listing_publish_task_retry_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingPublishTaskRetryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_publish_task_retry_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_publish_task_retry_request** | **CreateListingPublishTaskRetryRequest** |  |  |

### Return type

**CreateListingPublishTaskRetryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_revision_restore

> <CreateListingChangeSetRevertResponse> create_listing_revision_restore(id, revision_id)

Restore a listing to an earlier version.

Puts the listing back to how it was before that revision: every field it or a later revision changed. 400 `revision_nothing_to_restore` when the listing already matches.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
revision_id = 'revision_id_example' # String | 

begin
  # Restore a listing to an earlier version.
  result = api_instance.create_listing_revision_restore(id, revision_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_revision_restore: #{e}"
end
```

#### Using the create_listing_revision_restore_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingChangeSetRevertResponse>, Integer, Hash)> create_listing_revision_restore_with_http_info(id, revision_id)

```ruby
begin
  # Restore a listing to an earlier version.
  data, status_code, headers = api_instance.create_listing_revision_restore_with_http_info(id, revision_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingChangeSetRevertResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_revision_restore_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **revision_id** | **String** |  |  |

### Return type

**CreateListingChangeSetRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_listing_schedule

> <CreateListingScheduleResponse> create_listing_schedule(create_listing_schedule_request)

Schedule a publish, delist or relist of listings for a time, or on a drip over days.

`verb` publish (default), delist or relist. mode `at`: every listing at `at`. mode `drip`: `perDay` a day from `startAt`, or spread across `times` (\"HH:MM\" in `tz`) each day. publish: `platforms` = where to publish (omitted = keep the ones booked); new marketplaces pass the plan, the monthly crosspost cap and the fee check (`confirmOverFreeQuota`). delist / relist: `platforms` omitted = every marketplace it is live on. Booking a listing again moves it. Returns { verb, scheduled, skipped[], firstAt, lastAt, days, message }.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_schedule_request = Crossly::CreateListingScheduleRequest.new({ids: ['ids_example'], mode: 'at'}) # CreateListingScheduleRequest | 

begin
  # Schedule a publish, delist or relist of listings for a time, or on a drip over days.
  result = api_instance.create_listing_schedule(create_listing_schedule_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_schedule: #{e}"
end
```

#### Using the create_listing_schedule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingScheduleResponse>, Integer, Hash)> create_listing_schedule_with_http_info(create_listing_schedule_request)

```ruby
begin
  # Schedule a publish, delist or relist of listings for a time, or on a drip over days.
  data, status_code, headers = api_instance.create_listing_schedule_with_http_info(create_listing_schedule_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingScheduleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_schedule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_schedule_request** | **CreateListingScheduleRequest** |  |  |

### Return type

**CreateListingScheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_search_parse

> <CreateListingSearchParseResponse> create_listing_search_parse(create_listing_search_parse_request)

Turn a request in words (\"sold Nike over $50 this month\") into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in `dropped`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_search_parse_request = Crossly::CreateListingSearchParseRequest.new({q: 'q_example'}) # CreateListingSearchParseRequest | 

begin
  # Turn a request in words (\"sold Nike over $50 this month\") into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in `dropped`.
  result = api_instance.create_listing_search_parse(create_listing_search_parse_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_search_parse: #{e}"
end
```

#### Using the create_listing_search_parse_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingSearchParseResponse>, Integer, Hash)> create_listing_search_parse_with_http_info(create_listing_search_parse_request)

```ruby
begin
  # Turn a request in words (\"sold Nike over $50 this month\") into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in `dropped`.
  data, status_code, headers = api_instance.create_listing_search_parse_with_http_info(create_listing_search_parse_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingSearchParseResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_search_parse_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_search_parse_request** | **CreateListingSearchParseRequest** |  |  |

### Return type

**CreateListingSearchParseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_tag_bulk

> <CreateListingTagBulkResponse> create_listing_tag_bulk(create_listing_tag_bulk_request)

Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). `dryRun` reports what would change.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_tag_bulk_request = Crossly::CreateListingTagBulkRequest.new({listing_ids: ['listing_ids_example']}) # CreateListingTagBulkRequest | 

begin
  # Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). `dryRun` reports what would change.
  result = api_instance.create_listing_tag_bulk(create_listing_tag_bulk_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_tag_bulk: #{e}"
end
```

#### Using the create_listing_tag_bulk_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingTagBulkResponse>, Integer, Hash)> create_listing_tag_bulk_with_http_info(create_listing_tag_bulk_request)

```ruby
begin
  # Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). `dryRun` reports what would change.
  data, status_code, headers = api_instance.create_listing_tag_bulk_with_http_info(create_listing_tag_bulk_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingTagBulkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_tag_bulk_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_tag_bulk_request** | **CreateListingTagBulkRequest** |  |  |

### Return type

**CreateListingTagBulkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_tag_rename

> <CreateListingTagRenameResponse> create_listing_tag_rename(create_listing_tag_rename_request)

Rename a tag on every listing; merges into `to` when it already exists.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_listing_tag_rename_request = Crossly::CreateListingTagRenameRequest.new({from: 'from_example', to: 'to_example'}) # CreateListingTagRenameRequest | 

begin
  # Rename a tag on every listing; merges into `to` when it already exists.
  result = api_instance.create_listing_tag_rename(create_listing_tag_rename_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_tag_rename: #{e}"
end
```

#### Using the create_listing_tag_rename_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingTagRenameResponse>, Integer, Hash)> create_listing_tag_rename_with_http_info(create_listing_tag_rename_request)

```ruby
begin
  # Rename a tag on every listing; merges into `to` when it already exists.
  data, status_code, headers = api_instance.create_listing_tag_rename_with_http_info(create_listing_tag_rename_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingTagRenameResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_tag_rename_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_tag_rename_request** | **CreateListingTagRenameRequest** |  |  |

### Return type

**CreateListingTagRenameResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_unschedule

> <CreateListingUnscheduleResponse> create_listing_unschedule(id, create_listing_unschedule_request)

Take a listing off the scheduled queue.

Clears its scheduled publish (a draft stays a draft) and cancels its pending delist / relist. `verb` or `actionId` clears only that booking. Returns { listingId, cleared, message }.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
create_listing_unschedule_request = Crossly::CreateListingUnscheduleRequest.new # CreateListingUnscheduleRequest | 

begin
  # Take a listing off the scheduled queue.
  result = api_instance.create_listing_unschedule(id, create_listing_unschedule_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_unschedule: #{e}"
end
```

#### Using the create_listing_unschedule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingUnscheduleResponse>, Integer, Hash)> create_listing_unschedule_with_http_info(id, create_listing_unschedule_request)

```ruby
begin
  # Take a listing off the scheduled queue.
  data, status_code, headers = api_instance.create_listing_unschedule_with_http_info(id, create_listing_unschedule_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingUnscheduleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_unschedule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_listing_unschedule_request** | **CreateListingUnscheduleRequest** |  |  |

### Return type

**CreateListingUnscheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_listing_word_check

> <CreateListingWordCheckResponse> create_listing_word_check

Check a listing's words against the store's word alerts.

Body: { title?, description?, tags?, brand?, platforms? (marketplace ids; omitted = only the rules that apply everywhere, reported as \"all\"), overrides? ({ <platform>: { title?, description?, tags?, brand? } }, checked instead for that marketplace) }. Returns `blocked` (marketplaces a block hit stops) and `results` [{ platform, blocked, reason, hits: [{ ruleId, pattern, match, field, tagIndex?, start, end, severity, note }] }]. Nothing is saved.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Check a listing's words against the store's word alerts.
  result = api_instance.create_listing_word_check
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_word_check: #{e}"
end
```

#### Using the create_listing_word_check_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingWordCheckResponse>, Integer, Hash)> create_listing_word_check_with_http_info

```ruby
begin
  # Check a listing's words against the store's word alerts.
  data, status_code, headers = api_instance.create_listing_word_check_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingWordCheckResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_word_check_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateListingWordCheckResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_listing_word_rule

> <CreateListingWordRuleResponse> create_listing_word_rule

Add a word alert to the store.

Body: { platform? (a marketplace id or \"all\", default all), pattern (≤ 200 characters), match? (word: the whole word or phrase, any case | regex: your own pattern, any case), fields? (title, description, tags, brand; [] = all), severity? (warn | block: a block hit stops that marketplace's publish), note?, enabled? }. A regex that matches empty text or nests repeats is a 400. Returns the rule.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Add a word alert to the store.
  result = api_instance.create_listing_word_rule
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_word_rule: #{e}"
end
```

#### Using the create_listing_word_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingWordRuleResponse>, Integer, Hash)> create_listing_word_rule_with_http_info

```ruby
begin
  # Add a word alert to the store.
  data, status_code, headers = api_instance.create_listing_word_rule_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingWordRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_listing_word_rule_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_live_destination

> <LiveDestinationResponse> create_live_destination(opts)

Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  create_live_destination_request: Crossly::CreateLiveDestinationRequest.new({platform: 'custom', stream_key: 'stream_key_example'}) # CreateLiveDestinationRequest | 
}

begin
  # Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.
  result = api_instance.create_live_destination(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_destination: #{e}"
end
```

#### Using the create_live_destination_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LiveDestinationResponse>, Integer, Hash)> create_live_destination_with_http_info(opts)

```ruby
begin
  # Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.
  data, status_code, headers = api_instance.create_live_destination_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LiveDestinationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_destination_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_live_destination_request** | **CreateLiveDestinationRequest** |  | [optional] |

### Return type

**LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_live_destination_test

> <LiveDestinationResponse> create_live_destination_test(id)

Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.
  result = api_instance.create_live_destination_test(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_destination_test: #{e}"
end
```

#### Using the create_live_destination_test_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LiveDestinationResponse>, Integer, Hash)> create_live_destination_test_with_http_info(id)

```ruby
begin
  # Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.
  data, status_code, headers = api_instance.create_live_destination_test_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LiveDestinationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_destination_test_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_live_stream

> <LiveStreamResponse> create_live_stream(create_live_stream_request)

Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); `fromVault` names those that ship from your Crossly vault.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_live_stream_request = Crossly::CreateLiveStreamRequest.new({title: 'title_example', scheduled_at: 'scheduled_at_example'}) # CreateLiveStreamRequest | 

begin
  # Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); `fromVault` names those that ship from your Crossly vault.
  result = api_instance.create_live_stream(create_live_stream_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream: #{e}"
end
```

#### Using the create_live_stream_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LiveStreamResponse>, Integer, Hash)> create_live_stream_with_http_info(create_live_stream_request)

```ruby
begin
  # Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); `fromVault` names those that ship from your Crossly vault.
  data, status_code, headers = api_instance.create_live_stream_with_http_info(create_live_stream_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LiveStreamResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_live_stream_request** | **CreateLiveStreamRequest** |  |  |

### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_live_stream_clip

> <CreateLiveStreamClipResponse> create_live_stream_clip(id, opts)

Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  create_live_stream_clip_request: Crossly::CreateLiveStreamClipRequest.new({start_sec: 3.56, end_sec: 3.56}) # CreateLiveStreamClipRequest | 
}

begin
  # Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.
  result = api_instance.create_live_stream_clip(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_clip: #{e}"
end
```

#### Using the create_live_stream_clip_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateLiveStreamClipResponse>, Integer, Hash)> create_live_stream_clip_with_http_info(id, opts)

```ruby
begin
  # Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.
  data, status_code, headers = api_instance.create_live_stream_clip_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateLiveStreamClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_clip_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_live_stream_clip_request** | **CreateLiveStreamClipRequest** |  | [optional] |

### Return type

**CreateLiveStreamClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_live_stream_connection

> <CreateLiveStreamConnectionResponse> create_live_stream_connection(id)

The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured=false (with a reason) when the deployment has no streaming provider.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured=false (with a reason) when the deployment has no streaming provider.
  result = api_instance.create_live_stream_connection(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_connection: #{e}"
end
```

#### Using the create_live_stream_connection_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateLiveStreamConnectionResponse>, Integer, Hash)> create_live_stream_connection_with_http_info(id)

```ruby
begin
  # The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured=false (with a reason) when the deployment has no streaming provider.
  data, status_code, headers = api_instance.create_live_stream_connection_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateLiveStreamConnectionResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_connection_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateLiveStreamConnectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_live_stream_connection_rotate

> <CreateLiveStreamConnectionResponse> create_live_stream_connection_rotate(id)

Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.
  result = api_instance.create_live_stream_connection_rotate(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_connection_rotate: #{e}"
end
```

#### Using the create_live_stream_connection_rotate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateLiveStreamConnectionResponse>, Integer, Hash)> create_live_stream_connection_rotate_with_http_info(id)

```ruby
begin
  # Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.
  data, status_code, headers = api_instance.create_live_stream_connection_rotate_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateLiveStreamConnectionResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_connection_rotate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateLiveStreamConnectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_live_stream_end

> <LiveStreamResponse> create_live_stream_end(id)

End the show. Idempotent.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # End the show. Idempotent.
  result = api_instance.create_live_stream_end(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_end: #{e}"
end
```

#### Using the create_live_stream_end_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LiveStreamResponse>, Integer, Hash)> create_live_stream_end_with_http_info(id)

```ruby
begin
  # End the show. Idempotent.
  data, status_code, headers = api_instance.create_live_stream_end_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LiveStreamResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_end_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_live_stream_next_lineup

> <CreateLiveStreamNextLineupResponse> create_live_stream_next_lineup(create_live_stream_next_lineup_request)

Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_live_stream_next_lineup_request = Crossly::CreateLiveStreamNextLineupRequest.new({vault_item_id: 'vault_item_id_example'}) # CreateLiveStreamNextLineupRequest | 

begin
  # Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.
  result = api_instance.create_live_stream_next_lineup(create_live_stream_next_lineup_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_next_lineup: #{e}"
end
```

#### Using the create_live_stream_next_lineup_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateLiveStreamNextLineupResponse>, Integer, Hash)> create_live_stream_next_lineup_with_http_info(create_live_stream_next_lineup_request)

```ruby
begin
  # Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.
  data, status_code, headers = api_instance.create_live_stream_next_lineup_with_http_info(create_live_stream_next_lineup_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateLiveStreamNextLineupResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_next_lineup_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_live_stream_next_lineup_request** | **CreateLiveStreamNextLineupRequest** |  |  |

### Return type

**CreateLiveStreamNextLineupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_live_stream_pin_launch

> <OkResponse> create_live_stream_pin_launch(id)

Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns `{ ok }`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns `{ ok }`.
  result = api_instance.create_live_stream_pin_launch(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_pin_launch: #{e}"
end
```

#### Using the create_live_stream_pin_launch_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OkResponse>, Integer, Hash)> create_live_stream_pin_launch_with_http_info(id)

```ruby
begin
  # Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns `{ ok }`.
  data, status_code, headers = api_instance.create_live_stream_pin_launch_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_pin_launch_with_http_info: #{e}"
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


## create_live_stream_start

> <LiveStreamResponse> create_live_stream_start(id)

Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.
  result = api_instance.create_live_stream_start(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_start: #{e}"
end
```

#### Using the create_live_stream_start_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LiveStreamResponse>, Integer, Hash)> create_live_stream_start_with_http_info(id)

```ruby
begin
  # Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.
  data, status_code, headers = api_instance.create_live_stream_start_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LiveStreamResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_live_stream_start_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_passport

> <PassportResponse> create_passport(create_passport_request)

Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_passport_request = Crossly::CreatePassportRequest.new # CreatePassportRequest | 

begin
  # Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).
  result = api_instance.create_passport(create_passport_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport: #{e}"
end
```

#### Using the create_passport_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PassportResponse>, Integer, Hash)> create_passport_with_http_info(create_passport_request)

```ruby
begin
  # Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).
  data, status_code, headers = api_instance.create_passport_with_http_info(create_passport_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PassportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_passport_request** | **CreatePassportRequest** |  |  |

### Return type

**PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_passport_draft

> <PassportDraftResponse> create_passport_draft(opts)

Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  create_passport_draft_request: Crossly::CreatePassportDraftRequest.new # CreatePassportDraftRequest | 
}

begin
  # Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.
  result = api_instance.create_passport_draft(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_draft: #{e}"
end
```

#### Using the create_passport_draft_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PassportDraftResponse>, Integer, Hash)> create_passport_draft_with_http_info(opts)

```ruby
begin
  # Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.
  data, status_code, headers = api_instance.create_passport_draft_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PassportDraftResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_draft_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_passport_draft_request** | **CreatePassportDraftRequest** |  | [optional] |

### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_passport_draft_activate

> <PassportDraftResponse> create_passport_draft_activate(id)

Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.
  result = api_instance.create_passport_draft_activate(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_draft_activate: #{e}"
end
```

#### Using the create_passport_draft_activate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PassportDraftResponse>, Integer, Hash)> create_passport_draft_activate_with_http_info(id)

```ruby
begin
  # Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.
  data, status_code, headers = api_instance.create_passport_draft_activate_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PassportDraftResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_draft_activate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_passport_draft_capture_link

> <CreatePassportDraftCaptureLinkResponse> create_passport_draft_capture_link(id)

A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.
  result = api_instance.create_passport_draft_capture_link(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_draft_capture_link: #{e}"
end
```

#### Using the create_passport_draft_capture_link_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreatePassportDraftCaptureLinkResponse>, Integer, Hash)> create_passport_draft_capture_link_with_http_info(id)

```ruby
begin
  # A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.
  data, status_code, headers = api_instance.create_passport_draft_capture_link_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreatePassportDraftCaptureLinkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_draft_capture_link_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreatePassportDraftCaptureLinkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_passport_print

> <CreatePassportPrintResponse> create_passport_print(opts)

Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  create_passport_print_request: Crossly::CreatePassportPrintRequest.new({passport_ids: ['passport_ids_example'], template: 'template_example'}) # CreatePassportPrintRequest | 
}

begin
  # Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.
  result = api_instance.create_passport_print(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_print: #{e}"
end
```

#### Using the create_passport_print_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreatePassportPrintResponse>, Integer, Hash)> create_passport_print_with_http_info(opts)

```ruby
begin
  # Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.
  data, status_code, headers = api_instance.create_passport_print_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreatePassportPrintResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_print_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_passport_print_request** | **CreatePassportPrintRequest** |  | [optional] |

### Return type

**CreatePassportPrintResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_passport_revoke

> <PassportResponse> create_passport_revoke(id)

Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.
  result = api_instance.create_passport_revoke(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_revoke: #{e}"
end
```

#### Using the create_passport_revoke_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PassportResponse>, Integer, Hash)> create_passport_revoke_with_http_info(id)

```ruby
begin
  # Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.
  data, status_code, headers = api_instance.create_passport_revoke_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PassportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_revoke_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_passport_tag

> <PassportResponse> create_passport_tag(id, create_passport_tag_request)

Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
create_passport_tag_request = Crossly::CreatePassportTagRequest.new({tag_uid: 'tag_uid_example'}) # CreatePassportTagRequest | 

begin
  # Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.
  result = api_instance.create_passport_tag(id, create_passport_tag_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_tag: #{e}"
end
```

#### Using the create_passport_tag_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PassportResponse>, Integer, Hash)> create_passport_tag_with_http_info(id, create_passport_tag_request)

```ruby
begin
  # Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.
  data, status_code, headers = api_instance.create_passport_tag_with_http_info(id, create_passport_tag_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PassportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_passport_tag_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_passport_tag_request** | **CreatePassportTagRequest** |  |  |

### Return type

**PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_rental_bulk_rentable

> <CreateRentalBulkRentableResponse> create_rental_bulk_rentable(create_rental_bulk_rentable_request)

Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_rental_bulk_rentable_request = Crossly::CreateRentalBulkRentableRequest.new({listing_ids: ['listing_ids_example']}) # CreateRentalBulkRentableRequest | 

begin
  # Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).
  result = api_instance.create_rental_bulk_rentable(create_rental_bulk_rentable_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_rental_bulk_rentable: #{e}"
end
```

#### Using the create_rental_bulk_rentable_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateRentalBulkRentableResponse>, Integer, Hash)> create_rental_bulk_rentable_with_http_info(create_rental_bulk_rentable_request)

```ruby
begin
  # Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).
  data, status_code, headers = api_instance.create_rental_bulk_rentable_with_http_info(create_rental_bulk_rentable_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateRentalBulkRentableResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_rental_bulk_rentable_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_rental_bulk_rentable_request** | **CreateRentalBulkRentableRequest** |  |  |

### Return type

**CreateRentalBulkRentableResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_shop_limit_request

> <CreateShopLimitRequestResponse> create_shop_limit_request(create_shop_limit_request_request)

Ask for a higher Crossly Shop selling limit.

One pending request at a time (409 otherwise). Approved on the spot when your last 90 days are clean (no auto-cancelled orders, disputes lost or chargebacks lost) and every number asked is at most twice your current limit; otherwise Crossly staff review it. `valueCents` is US cents.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_shop_limit_request_request = Crossly::CreateShopLimitRequestRequest.new({reason: 'reason_example'}) # CreateShopLimitRequestRequest | 

begin
  # Ask for a higher Crossly Shop selling limit.
  result = api_instance.create_shop_limit_request(create_shop_limit_request_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_shop_limit_request: #{e}"
end
```

#### Using the create_shop_limit_request_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateShopLimitRequestResponse>, Integer, Hash)> create_shop_limit_request_with_http_info(create_shop_limit_request_request)

```ruby
begin
  # Ask for a higher Crossly Shop selling limit.
  data, status_code, headers = api_instance.create_shop_limit_request_with_http_info(create_shop_limit_request_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateShopLimitRequestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_shop_limit_request_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_shop_limit_request_request** | **CreateShopLimitRequestRequest** |  |  |

### Return type

**CreateShopLimitRequestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_story

> <CreateStoryResponse> create_story(create_story_request)

Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_story_request = Crossly::CreateStoryRequest.new({slides: [Crossly::CreateStoryRequestSlides.new({media_url: 'media_url_example'})]}) # CreateStoryRequest | 

begin
  # Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.
  result = api_instance.create_story(create_story_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_story: #{e}"
end
```

#### Using the create_story_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateStoryResponse>, Integer, Hash)> create_story_with_http_info(create_story_request)

```ruby
begin
  # Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.
  data, status_code, headers = api_instance.create_story_with_http_info(create_story_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateStoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_story_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_story_request** | **CreateStoryRequest** |  |  |

### Return type

**CreateStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_variation_group

> <CreateVariationGroupResponse> create_variation_group(create_variation_group_request)

Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\"buy any 3\").

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_variation_group_request = Crossly::CreateVariationGroupRequest.new({members: [Crossly::CreateVariationGroupRequestMembers.new({listing_id: 'listing_id_example'})]}) # CreateVariationGroupRequest | 

begin
  # Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\"buy any 3\").
  result = api_instance.create_variation_group(create_variation_group_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_variation_group: #{e}"
end
```

#### Using the create_variation_group_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateVariationGroupResponse>, Integer, Hash)> create_variation_group_with_http_info(create_variation_group_request)

```ruby
begin
  # Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\"buy any 3\").
  data, status_code, headers = api_instance.create_variation_group_with_http_info(create_variation_group_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateVariationGroupResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_variation_group_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_variation_group_request** | **CreateVariationGroupRequest** |  |  |

### Return type

**CreateVariationGroupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_variation_group_generate

> <CreateVariationGroupGenerateResponse> create_variation_group_generate(create_variation_group_generate_request)

Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_variation_group_generate_request = Crossly::CreateVariationGroupGenerateRequest.new({source_listing_id: 'source_listing_id_example', axis_name: 'axis_name_example', source_value: 'source_value_example', options: [Crossly::CreateVariationGroupGenerateRequestOptions.new({value: 'value_example'})]}) # CreateVariationGroupGenerateRequest | 

begin
  # Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.
  result = api_instance.create_variation_group_generate(create_variation_group_generate_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_variation_group_generate: #{e}"
end
```

#### Using the create_variation_group_generate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateVariationGroupGenerateResponse>, Integer, Hash)> create_variation_group_generate_with_http_info(create_variation_group_generate_request)

```ruby
begin
  # Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.
  data, status_code, headers = api_instance.create_variation_group_generate_with_http_info(create_variation_group_generate_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateVariationGroupGenerateResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_variation_group_generate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_variation_group_generate_request** | **CreateVariationGroupGenerateRequest** |  |  |

### Return type

**CreateVariationGroupGenerateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_variation_group_generate_matrix

> <CreateVariationGroupGenerateMatrixResponse> create_variation_group_generate_matrix(create_variation_group_generate_matrix_request)

Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
create_variation_group_generate_matrix_request = Crossly::CreateVariationGroupGenerateMatrixRequest.new({source_listing_id: 'source_listing_id_example', axes: [Crossly::CreateVariationGroupGenerateMatrixRequestAxes.new({name: 'name_example', values: ['values_example']})], source_options: { key: 3.56}, cells: [Crossly::CreateVariationGroupGenerateMatrixRequestCells.new({options: { key: 3.56}})]}) # CreateVariationGroupGenerateMatrixRequest | 

begin
  # Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.
  result = api_instance.create_variation_group_generate_matrix(create_variation_group_generate_matrix_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_variation_group_generate_matrix: #{e}"
end
```

#### Using the create_variation_group_generate_matrix_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateVariationGroupGenerateMatrixResponse>, Integer, Hash)> create_variation_group_generate_matrix_with_http_info(create_variation_group_generate_matrix_request)

```ruby
begin
  # Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.
  data, status_code, headers = api_instance.create_variation_group_generate_matrix_with_http_info(create_variation_group_generate_matrix_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateVariationGroupGenerateMatrixResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_variation_group_generate_matrix_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_variation_group_generate_matrix_request** | **CreateVariationGroupGenerateMatrixRequest** |  |  |

### Return type

**CreateVariationGroupGenerateMatrixResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_variation_group_publish

> <CreateVariationGroupPublishResponse> create_variation_group_publish(id, create_variation_group_publish_request)

Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
create_variation_group_publish_request = Crossly::CreateVariationGroupPublishRequest.new({platforms: ['platforms_example']}) # CreateVariationGroupPublishRequest | 

begin
  # Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.
  result = api_instance.create_variation_group_publish(id, create_variation_group_publish_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_variation_group_publish: #{e}"
end
```

#### Using the create_variation_group_publish_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateVariationGroupPublishResponse>, Integer, Hash)> create_variation_group_publish_with_http_info(id, create_variation_group_publish_request)

```ruby
begin
  # Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.
  data, status_code, headers = api_instance.create_variation_group_publish_with_http_info(id, create_variation_group_publish_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateVariationGroupPublishResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_variation_group_publish_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_variation_group_publish_request** | **CreateVariationGroupPublishRequest** |  |  |

### Return type

**CreateVariationGroupPublishResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_video_studio_finalize

> <CreateVideoStudioFinalizeResponse> create_video_studio_finalize(opts)

Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing's video.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  create_video_studio_finalize_request: Crossly::CreateVideoStudioFinalizeRequest.new({object_key: 'object_key_example'}) # CreateVideoStudioFinalizeRequest | 
}

begin
  # Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing's video.
  result = api_instance.create_video_studio_finalize(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_video_studio_finalize: #{e}"
end
```

#### Using the create_video_studio_finalize_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateVideoStudioFinalizeResponse>, Integer, Hash)> create_video_studio_finalize_with_http_info(opts)

```ruby
begin
  # Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing's video.
  data, status_code, headers = api_instance.create_video_studio_finalize_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateVideoStudioFinalizeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_video_studio_finalize_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_video_studio_finalize_request** | **CreateVideoStudioFinalizeRequest** |  | [optional] |

### Return type

**CreateVideoStudioFinalizeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_video_studio_upload_url

> <CreateVideoStudioUploadUrlResponse> create_video_studio_upload_url

Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.
  result = api_instance.create_video_studio_upload_url
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_video_studio_upload_url: #{e}"
end
```

#### Using the create_video_studio_upload_url_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateVideoStudioUploadUrlResponse>, Integer, Hash)> create_video_studio_upload_url_with_http_info

```ruby
begin
  # Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.
  data, status_code, headers = api_instance.create_video_studio_upload_url_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateVideoStudioUploadUrlResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->create_video_studio_upload_url_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateVideoStudioUploadUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_event

> <DeleteEventResponse> delete_event(id)

Delete a draft, or cancel a published event (its page then says it was called off).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Delete a draft, or cancel a published event (its page then says it was called off).
  result = api_instance.delete_event(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_event: #{e}"
end
```

#### Using the delete_event_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteEventResponse>, Integer, Hash)> delete_event_with_http_info(id)

```ruby
begin
  # Delete a draft, or cancel a published event (its page then says it was called off).
  data, status_code, headers = api_instance.delete_event_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteEventResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_event_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DeleteEventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_listing

> <DeleteListingResponse> delete_listing(id, opts)

Delist a listing (optionally narrowed to specific platforms via ?platforms=).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
opts = {
  platforms: 'platforms_example', # String | Comma-separated platform slugs to limit the delist fan-out.
  platform_listing_ids: 'platform_listing_ids_example' # String | Comma-separated platform listing ids — end only those copies (e.g. one eBay site's copy).
}

begin
  # Delist a listing (optionally narrowed to specific platforms via ?platforms=).
  result = api_instance.delete_listing(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_listing: #{e}"
end
```

#### Using the delete_listing_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteListingResponse>, Integer, Hash)> delete_listing_with_http_info(id, opts)

```ruby
begin
  # Delist a listing (optionally narrowed to specific platforms via ?platforms=).
  data, status_code, headers = api_instance.delete_listing_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteListingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_listing_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **platforms** | **String** | Comma-separated platform slugs to limit the delist fan-out. | [optional] |
| **platform_listing_ids** | **String** | Comma-separated platform listing ids — end only those copies (e.g. one eBay site&#39;s copy). | [optional] |

### Return type

**DeleteListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_listing_tag

> <UpdatedResponse> delete_listing_tag(tag)

Remove a tag (any case) from every listing.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
tag = 'tag_example' # String | 

begin
  # Remove a tag (any case) from every listing.
  result = api_instance.delete_listing_tag(tag)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_listing_tag: #{e}"
end
```

#### Using the delete_listing_tag_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdatedResponse>, Integer, Hash)> delete_listing_tag_with_http_info(tag)

```ruby
begin
  # Remove a tag (any case) from every listing.
  data, status_code, headers = api_instance.delete_listing_tag_with_http_info(tag)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdatedResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_listing_tag_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tag** | **String** |  |  |

### Return type

**UpdatedResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_listing_word_rule

> <DeleteListingWordRuleResponse> delete_listing_word_rule(id)

Remove a word alert.

Removes the store's own rule (`deleted: true`). For a built-in it removes the store's changes, so Crossly's version applies again (`deleted: false`, `rule`).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Remove a word alert.
  result = api_instance.delete_listing_word_rule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_listing_word_rule: #{e}"
end
```

#### Using the delete_listing_word_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteListingWordRuleResponse>, Integer, Hash)> delete_listing_word_rule_with_http_info(id)

```ruby
begin
  # Remove a word alert.
  data, status_code, headers = api_instance.delete_listing_word_rule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteListingWordRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_listing_word_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DeleteListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_live_clip

> <DeleteLiveClipResponse> delete_live_clip(clip_id)

Take a clip down.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
clip_id = 'clip_id_example' # String | 

begin
  # Take a clip down.
  result = api_instance.delete_live_clip(clip_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_live_clip: #{e}"
end
```

#### Using the delete_live_clip_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_live_clip_with_http_info(clip_id)

```ruby
begin
  # Take a clip down.
  data, status_code, headers = api_instance.delete_live_clip_with_http_info(clip_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_live_clip_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **clip_id** | **String** |  |  |

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_live_destination

> <DeleteStoryResponse> delete_live_destination(id)

Remove a simulcast destination. Refused while a live show is sending to it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Remove a simulcast destination. Refused while a live show is sending to it.
  result = api_instance.delete_live_destination(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_live_destination: #{e}"
end
```

#### Using the delete_live_destination_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteStoryResponse>, Integer, Hash)> delete_live_destination_with_http_info(id)

```ruby
begin
  # Remove a simulcast destination. Refused while a live show is sending to it.
  data, status_code, headers = api_instance.delete_live_destination_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteStoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_live_destination_with_http_info: #{e}"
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


## delete_live_stream_pin_launch

> <OkResponse> delete_live_stream_pin_launch(id)

Unpin the launch from your live show. Returns `{ ok }`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Unpin the launch from your live show. Returns `{ ok }`.
  result = api_instance.delete_live_stream_pin_launch(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_live_stream_pin_launch: #{e}"
end
```

#### Using the delete_live_stream_pin_launch_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OkResponse>, Integer, Hash)> delete_live_stream_pin_launch_with_http_info(id)

```ruby
begin
  # Unpin the launch from your live show. Returns `{ ok }`.
  data, status_code, headers = api_instance.delete_live_stream_pin_launch_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_live_stream_pin_launch_with_http_info: #{e}"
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


## delete_rental_offer

> <DeleteLiveClipResponse> delete_rental_offer(platform_listing_id)

Stop offering a listing for rent (existing bookings stand).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
platform_listing_id = 'platform_listing_id_example' # String | 

begin
  # Stop offering a listing for rent (existing bookings stand).
  result = api_instance.delete_rental_offer(platform_listing_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_rental_offer: #{e}"
end
```

#### Using the delete_rental_offer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_rental_offer_with_http_info(platform_listing_id)

```ruby
begin
  # Stop offering a listing for rent (existing bookings stand).
  data, status_code, headers = api_instance.delete_rental_offer_with_http_info(platform_listing_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_rental_offer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **platform_listing_id** | **String** |  |  |

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_story

> <DeleteStoryResponse> delete_story(id)

Take one story slide down before it expires.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Take one story slide down before it expires.
  result = api_instance.delete_story(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_story: #{e}"
end
```

#### Using the delete_story_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteStoryResponse>, Integer, Hash)> delete_story_with_http_info(id)

```ruby
begin
  # Take one story slide down before it expires.
  data, status_code, headers = api_instance.delete_story_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteStoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_story_with_http_info: #{e}"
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


## delete_variation_group

> <DeleteLiveClipResponse> delete_variation_group(id)

Dissolve a group. Its options stay as ordinary listings.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Dissolve a group. Its options stay as ordinary listings.
  result = api_instance.delete_variation_group(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_variation_group: #{e}"
end
```

#### Using the delete_variation_group_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteLiveClipResponse>, Integer, Hash)> delete_variation_group_with_http_info(id)

```ruby
begin
  # Dissolve a group. Its options stay as ordinary listings.
  data, status_code, headers = api_instance.delete_variation_group_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteLiveClipResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->delete_variation_group_with_http_info: #{e}"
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


## get_event

> <EventResponse> get_event(id)

One of your events.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # One of your events.
  result = api_instance.get_event(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_event: #{e}"
end
```

#### Using the get_event_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EventResponse>, Integer, Hash)> get_event_with_http_info(id)

```ruby
begin
  # One of your events.
  data, status_code, headers = api_instance.get_event_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EventResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_event_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_event_analytic

> <GetEventAnalyticResponse> get_event_analytic(id)

Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).
  result = api_instance.get_event_analytic(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_event_analytic: #{e}"
end
```

#### Using the get_event_analytic_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetEventAnalyticResponse>, Integer, Hash)> get_event_analytic_with_http_info(id)

```ruby
begin
  # Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).
  data, status_code, headers = api_instance.get_event_analytic_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetEventAnalyticResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_event_analytic_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetEventAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing

> <GetListingResponse> get_listing(id)

Get one listing with its platform rows.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Get one listing with its platform rows.
  result = api_instance.get_listing(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing: #{e}"
end
```

#### Using the get_listing_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingResponse>, Integer, Hash)> get_listing_with_http_info(id)

```ruby
begin
  # Get one listing with its platform rows.
  data, status_code, headers = api_instance.get_listing_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_change_set

> <GetListingChangeSetResponse> get_listing_change_set(id)

Get a change set with its revisions.

The change set and up to 200 of its revisions, each with its field `diff` ({ field: { from, to } }).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Get a change set with its revisions.
  result = api_instance.get_listing_change_set(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_change_set: #{e}"
end
```

#### Using the get_listing_change_set_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingChangeSetResponse>, Integer, Hash)> get_listing_change_set_with_http_info(id)

```ruby
begin
  # Get a change set with its revisions.
  data, status_code, headers = api_instance.get_listing_change_set_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingChangeSetResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_change_set_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetListingChangeSetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_csv_column

> <GetListingCsvColumnResponse> get_listing_csv_column

The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.
  result = api_instance.get_listing_csv_column
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_csv_column: #{e}"
end
```

#### Using the get_listing_csv_column_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingCsvColumnResponse>, Integer, Hash)> get_listing_csv_column_with_http_info

```ruby
begin
  # The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.
  data, status_code, headers = api_instance.get_listing_csv_column_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingCsvColumnResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_csv_column_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetListingCsvColumnResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_default

> <GetListingDefaultResponse> get_listing_default

Get the store's listing defaults.

`ai` ({ tone: neutral | friendly | professional | humorous, length: standard | concise, `fillOptionalFields`, `instructions` { title, description, condition }, `templates` [{ id, name, prompt }] }), `descriptionFooter` (appended to every published description), `marketplaceFooters` (a marketplace's own footer, instead of the store's), `defaultMarketplaces` (where a new listing starts; [] = every listable one), `photoFit` (marketplace id → crop | pad_white | pad_black: how its photos are fitted to its frame on publish; absent = as uploaded), `staleAfterDays`, `requireSku` and `version`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Get the store's listing defaults.
  result = api_instance.get_listing_default
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_default: #{e}"
end
```

#### Using the get_listing_default_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingDefaultResponse>, Integer, Hash)> get_listing_default_with_http_info

```ruby
begin
  # Get the store's listing defaults.
  data, status_code, headers = api_instance.get_listing_default_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingDefaultResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_default_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetListingDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_facet

> <GetListingFacetResponse> get_listing_facet

Distinct brands + categories across listings + inventory.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Distinct brands + categories across listings + inventory.
  result = api_instance.get_listing_facet
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_facet: #{e}"
end
```

#### Using the get_listing_facet_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingFacetResponse>, Integer, Hash)> get_listing_facet_with_http_info

```ruby
begin
  # Distinct brands + categories across listings + inventory.
  data, status_code, headers = api_instance.get_listing_facet_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingFacetResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_facet_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetListingFacetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_photo_cleanup

> <GetListingPhotoCleanupResponse> get_listing_photo_cleanup(job_id)

A photo cleanup's progress and every photo it replaced (sourceUrl → url, with the variant id to revert).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
job_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # A photo cleanup's progress and every photo it replaced (sourceUrl → url, with the variant id to revert).
  result = api_instance.get_listing_photo_cleanup(job_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_photo_cleanup: #{e}"
end
```

#### Using the get_listing_photo_cleanup_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingPhotoCleanupResponse>, Integer, Hash)> get_listing_photo_cleanup_with_http_info(job_id)

```ruby
begin
  # A photo cleanup's progress and every photo it replaced (sourceUrl → url, with the variant id to revert).
  data, status_code, headers = api_instance.get_listing_photo_cleanup_with_http_info(job_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingPhotoCleanupResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_photo_cleanup_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **job_id** | **String** |  |  |

### Return type

**GetListingPhotoCleanupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_proposal

> <ListingProposalResponse> get_listing_proposal(id)

Get a proposal with its items.

Every item: the listing, the `field`, `before` (its value when proposed) and `after` (the proposed value), `status` and, when blocked or failed, the `reason`. Poll it while `status` is `generating`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Get a proposal with its items.
  result = api_instance.get_listing_proposal(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_proposal: #{e}"
end
```

#### Using the get_listing_proposal_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListingProposalResponse>, Integer, Hash)> get_listing_proposal_with_http_info(id)

```ruby
begin
  # Get a proposal with its items.
  data, status_code, headers = api_instance.get_listing_proposal_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListingProposalResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_proposal_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_readiness

> <GetListingReadinessResponse> get_listing_readiness(id, opts)

Check whether a listing has everything each marketplace requires before publishing.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
opts = {
  platforms: 'platforms_example' # String | Comma-separated platform ids.
}

begin
  # Check whether a listing has everything each marketplace requires before publishing.
  result = api_instance.get_listing_readiness(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_readiness: #{e}"
end
```

#### Using the get_listing_readiness_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingReadinessResponse>, Integer, Hash)> get_listing_readiness_with_http_info(id, opts)

```ruby
begin
  # Check whether a listing has everything each marketplace requires before publishing.
  data, status_code, headers = api_instance.get_listing_readiness_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingReadinessResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_readiness_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **platforms** | **String** | Comma-separated platform ids. | [optional] |

### Return type

**GetListingReadinessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_sku_exist

> <GetListingSkuExistResponse> get_listing_sku_exist(sku)

Check whether a SKU is already used by one of this user's items.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
sku = 'sku_example' # String | 

begin
  # Check whether a SKU is already used by one of this user's items.
  result = api_instance.get_listing_sku_exist(sku)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_sku_exist: #{e}"
end
```

#### Using the get_listing_sku_exist_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingSkuExistResponse>, Integer, Hash)> get_listing_sku_exist_with_http_info(sku)

```ruby
begin
  # Check whether a SKU is already used by one of this user's items.
  data, status_code, headers = api_instance.get_listing_sku_exist_with_http_info(sku)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingSkuExistResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_sku_exist_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **sku** | **String** |  |  |

### Return type

**GetListingSkuExistResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_listing_word_rule

> <GetListingWordRuleResponse> get_listing_word_rule

List the store's word alerts.

`rules`: [{ id, platform (a marketplace id or \"all\"), pattern, match (word | regex), fields ([] = title, description, tags and brand), severity (warn | block), note, enabled, builtIn }]. Crossly's built-ins come first with id `default:<key>`; a block-severity hit stops that marketplace's publish.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # List the store's word alerts.
  result = api_instance.get_listing_word_rule
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_word_rule: #{e}"
end
```

#### Using the get_listing_word_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingWordRuleResponse>, Integer, Hash)> get_listing_word_rule_with_http_info

```ruby
begin
  # List the store's word alerts.
  data, status_code, headers = api_instance.get_listing_word_rule_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingWordRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_listing_word_rule_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_live_destination

> <GetLiveDestinationResponse> get_live_destination

The store's simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported=false when this deployment's video provider cannot re-broadcast.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # The store's simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported=false when this deployment's video provider cannot re-broadcast.
  result = api_instance.get_live_destination
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_destination: #{e}"
end
```

#### Using the get_live_destination_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveDestinationResponse>, Integer, Hash)> get_live_destination_with_http_info

```ruby
begin
  # The store's simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported=false when this deployment's video provider cannot re-broadcast.
  data, status_code, headers = api_instance.get_live_destination_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveDestinationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_destination_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetLiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_live_setting

> <GetLiveSettingResponse> get_live_setting

The store's live-show defaults: the control room's preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool's starting entry rule (follow | comment + keyword | tip) and winner count.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # The store's live-show defaults: the control room's preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool's starting entry rule (follow | comment + keyword | tip) and winner count.
  result = api_instance.get_live_setting
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_setting: #{e}"
end
```

#### Using the get_live_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveSettingResponse>, Integer, Hash)> get_live_setting_with_http_info

```ruby
begin
  # The store's live-show defaults: the control room's preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool's starting entry rule (follow | comment + keyword | tip) and winner count.
  data, status_code, headers = api_instance.get_live_setting_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_setting_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetLiveSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_live_show_upcoming

> <GetLiveShowUpcomingResponse> get_live_show_upcoming(opts)

Your shows that can still take listings (scheduled or live), soonest first. include=whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  include: 'include_example' # String | 
}

begin
  # Your shows that can still take listings (scheduled or live), soonest first. include=whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).
  result = api_instance.get_live_show_upcoming(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_show_upcoming: #{e}"
end
```

#### Using the get_live_show_upcoming_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveShowUpcomingResponse>, Integer, Hash)> get_live_show_upcoming_with_http_info(opts)

```ruby
begin
  # Your shows that can still take listings (scheduled or live), soonest first. include=whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).
  data, status_code, headers = api_instance.get_live_show_upcoming_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveShowUpcomingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_show_upcoming_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **include** | **String** |  | [optional] |

### Return type

**GetLiveShowUpcomingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_live_stream_analytic

> <GetLiveStreamAnalyticResponse> get_live_stream_analytic(id)

A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.
  result = api_instance.get_live_stream_analytic(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_stream_analytic: #{e}"
end
```

#### Using the get_live_stream_analytic_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveStreamAnalyticResponse>, Integer, Hash)> get_live_stream_analytic_with_http_info(id)

```ruby
begin
  # A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.
  data, status_code, headers = api_instance.get_live_stream_analytic_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveStreamAnalyticResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_stream_analytic_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetLiveStreamAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_live_stream_destination

> <GetLiveStreamDestinationResponse> get_live_stream_destination(id)

Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly's chat and checkout.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly's chat and checkout.
  result = api_instance.get_live_stream_destination(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_stream_destination: #{e}"
end
```

#### Using the get_live_stream_destination_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveStreamDestinationResponse>, Integer, Hash)> get_live_stream_destination_with_http_info(id)

```ruby
begin
  # Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly's chat and checkout.
  data, status_code, headers = api_instance.get_live_stream_destination_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveStreamDestinationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_stream_destination_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetLiveStreamDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_live_stream_promote

> <GetLiveStreamPromoteResponse> get_live_stream_promote(id)

A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).
  result = api_instance.get_live_stream_promote(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_stream_promote: #{e}"
end
```

#### Using the get_live_stream_promote_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveStreamPromoteResponse>, Integer, Hash)> get_live_stream_promote_with_http_info(id)

```ruby
begin
  # A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).
  data, status_code, headers = api_instance.get_live_stream_promote_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveStreamPromoteResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_stream_promote_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetLiveStreamPromoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_live_stream_promote_setting

> <GetLiveStreamPromoteSettingResponse> get_live_stream_promote_setting

Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).
  result = api_instance.get_live_stream_promote_setting
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_stream_promote_setting: #{e}"
end
```

#### Using the get_live_stream_promote_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveStreamPromoteSettingResponse>, Integer, Hash)> get_live_stream_promote_setting_with_http_info

```ruby
begin
  # Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).
  data, status_code, headers = api_instance.get_live_stream_promote_setting_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveStreamPromoteSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_stream_promote_setting_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetLiveStreamPromoteSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_live_stream_recap

> <GetLiveStreamRecapResponse> get_live_stream_recap(id)

The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.
  result = api_instance.get_live_stream_recap(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_stream_recap: #{e}"
end
```

#### Using the get_live_stream_recap_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveStreamRecapResponse>, Integer, Hash)> get_live_stream_recap_with_http_info(id)

```ruby
begin
  # The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.
  data, status_code, headers = api_instance.get_live_stream_recap_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveStreamRecapResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_live_stream_recap_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetLiveStreamRecapResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_passport

> <GetPassportResponse> get_passport(id)

One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.
  result = api_instance.get_passport(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_passport: #{e}"
end
```

#### Using the get_passport_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetPassportResponse>, Integer, Hash)> get_passport_with_http_info(id)

```ruby
begin
  # One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.
  data, status_code, headers = api_instance.get_passport_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetPassportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_passport_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetPassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_passport_draft

> <PassportDraftResponse> get_passport_draft(id)

A passport draft and its passports (photos, serial, tag and label state of each).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # A passport draft and its passports (photos, serial, tag and label state of each).
  result = api_instance.get_passport_draft(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_passport_draft: #{e}"
end
```

#### Using the get_passport_draft_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PassportDraftResponse>, Integer, Hash)> get_passport_draft_with_http_info(id)

```ruby
begin
  # A passport draft and its passports (photos, serial, tag and label state of each).
  data, status_code, headers = api_instance.get_passport_draft_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PassportDraftResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_passport_draft_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_passport_print

> <GetPassportPrintResponse> get_passport_print(job_id)

Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
job_id = 'job_id_example' # String | 

begin
  # Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.
  result = api_instance.get_passport_print(job_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_passport_print: #{e}"
end
```

#### Using the get_passport_print_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetPassportPrintResponse>, Integer, Hash)> get_passport_print_with_http_info(job_id)

```ruby
begin
  # Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.
  data, status_code, headers = api_instance.get_passport_print_with_http_info(job_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetPassportPrintResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_passport_print_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **job_id** | **String** |  |  |

### Return type

**GetPassportPrintResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_pricing_setting

> <GetPricingSettingResponse> get_pricing_setting

Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.
  result = api_instance.get_pricing_setting
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_pricing_setting: #{e}"
end
```

#### Using the get_pricing_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetPricingSettingResponse>, Integer, Hash)> get_pricing_setting_with_http_info

```ruby
begin
  # Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.
  data, status_code, headers = api_instance.get_pricing_setting_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetPricingSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_pricing_setting_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetPricingSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_pricing_sold_comp

> <GetPricingSoldCompResponse> get_pricing_sold_comp(opts)

What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  market_sku_id: 'market_sku_id_example', # String | 
  condition: 'condition_example', # String | 
  listing_id: 'listing_id_example' # String | 
}

begin
  # What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.
  result = api_instance.get_pricing_sold_comp(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_pricing_sold_comp: #{e}"
end
```

#### Using the get_pricing_sold_comp_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetPricingSoldCompResponse>, Integer, Hash)> get_pricing_sold_comp_with_http_info(opts)

```ruby
begin
  # What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.
  data, status_code, headers = api_instance.get_pricing_sold_comp_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetPricingSoldCompResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_pricing_sold_comp_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market_sku_id** | **String** |  | [optional] |
| **condition** | **String** |  | [optional] |
| **listing_id** | **String** |  | [optional] |

### Return type

**GetPricingSoldCompResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_rental_policy

> <GetRentalPolicyResponse> get_rental_policy(opts)

The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  listing_id: 'listing_id_example' # String | 
}

begin
  # The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.
  result = api_instance.get_rental_policy(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_rental_policy: #{e}"
end
```

#### Using the get_rental_policy_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetRentalPolicyResponse>, Integer, Hash)> get_rental_policy_with_http_info(opts)

```ruby
begin
  # The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.
  data, status_code, headers = api_instance.get_rental_policy_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetRentalPolicyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_rental_policy_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **listing_id** | **String** |  | [optional] |

### Return type

**GetRentalPolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_rental_setting

> <GetRentalSettingResponse> get_rental_setting

The store’s rental defaults (every item inherits them) and its payout timing.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # The store’s rental defaults (every item inherits them) and its payout timing.
  result = api_instance.get_rental_setting
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_rental_setting: #{e}"
end
```

#### Using the get_rental_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetRentalSettingResponse>, Integer, Hash)> get_rental_setting_with_http_info

```ruby
begin
  # The store’s rental defaults (every item inherits them) and its payout timing.
  data, status_code, headers = api_instance.get_rental_setting_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetRentalSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_rental_setting_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetRentalSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_shop_limit

> <GetShopLimitResponse> get_shop_limit

Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.

Per seller account, shared by all your stores. Counts live + scheduled Crossly Shop listings once each; value is the US-dollar shop price x quantity (an auction at max(start, reserve, buy-now)). Drafts, sold/ended listings and Trade Block posts are not counted, and selling frees space at once. `unlimited` is true for sandbox sellers.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.
  result = api_instance.get_shop_limit
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_shop_limit: #{e}"
end
```

#### Using the get_shop_limit_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetShopLimitResponse>, Integer, Hash)> get_shop_limit_with_http_info

```ruby
begin
  # Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.
  data, status_code, headers = api_instance.get_shop_limit_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetShopLimitResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_shop_limit_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetShopLimitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_stockx_catalog

> <GetStockxCatalogResponse> get_stockx_catalog(q, opts)

Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
q = 'q_example' # String | 
opts = {
  page: 56, # Integer | 
  page_size: 56 # Integer | 
}

begin
  # Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.
  result = api_instance.get_stockx_catalog(q, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_stockx_catalog: #{e}"
end
```

#### Using the get_stockx_catalog_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStockxCatalogResponse>, Integer, Hash)> get_stockx_catalog_with_http_info(q, opts)

```ruby
begin
  # Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.
  data, status_code, headers = api_instance.get_stockx_catalog_with_http_info(q, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStockxCatalogResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_stockx_catalog_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **q** | **String** |  |  |
| **page** | **Integer** |  | [optional] |
| **page_size** | **Integer** |  | [optional] |

### Return type

**GetStockxCatalogResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_stockx_catalog_variant_market_data

> <GetStockxCatalogVariantMarketDataResponse> get_stockx_catalog_variant_market_data(product_id, variant_id, opts)

Lowest ask, highest bid and suggested prices for one StockX size.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
product_id = 'product_id_example' # String | 
variant_id = 'variant_id_example' # String | 
opts = {
  currency: 'currency_example' # String | 
}

begin
  # Lowest ask, highest bid and suggested prices for one StockX size.
  result = api_instance.get_stockx_catalog_variant_market_data(product_id, variant_id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_stockx_catalog_variant_market_data: #{e}"
end
```

#### Using the get_stockx_catalog_variant_market_data_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStockxCatalogVariantMarketDataResponse>, Integer, Hash)> get_stockx_catalog_variant_market_data_with_http_info(product_id, variant_id, opts)

```ruby
begin
  # Lowest ask, highest bid and suggested prices for one StockX size.
  data, status_code, headers = api_instance.get_stockx_catalog_variant_market_data_with_http_info(product_id, variant_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStockxCatalogVariantMarketDataResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_stockx_catalog_variant_market_data_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **product_id** | **String** |  |  |
| **variant_id** | **String** |  |  |
| **currency** | **String** |  | [optional] |

### Return type

**GetStockxCatalogVariantMarketDataResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_story_analytic

> <GetStoryAnalyticResponse> get_story_analytic(id)

One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.
  result = api_instance.get_story_analytic(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_story_analytic: #{e}"
end
```

#### Using the get_story_analytic_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetStoryAnalyticResponse>, Integer, Hash)> get_story_analytic_with_http_info(id)

```ruby
begin
  # One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.
  data, status_code, headers = api_instance.get_story_analytic_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetStoryAnalyticResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->get_story_analytic_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetStoryAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_calendar

> <ListCalendarResponse> list_calendar(opts)

Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.

Soonest first. Each entry: `kind`, `source` (the exact feature, e.g. brand_drop or auction), `title`, `startsAt` / `endsAt` (ISO 8601; an all-day entry runs 00:00Z to 00:00Z the day after its last), `href` (the dashboard page that manages it) and `conflict` with `conflicts[]` ({ id, reason }) when it clashes with another entry: a drop during a live show, a timed sale while you are on vacation. Default window: a week back to 60 days ahead; at most 186 days. `meta.partial` is true when a source could not be read.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  from: 'from_example', # String | Start: YYYY-MM-DD or an ISO 8601 date-time.
  to: 'to_example', # String | End: YYYY-MM-DD (that whole day) or an ISO 8601 date-time.
  kinds: 'kinds_example' # String | Comma list of kinds: scheduled_publish, drop, live_show, sale, event, rental, workflow_run, vacation, tax_deadline, goal_period_end. Default: every kind.
}

begin
  # Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.
  result = api_instance.list_calendar(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_calendar: #{e}"
end
```

#### Using the list_calendar_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListCalendarResponse>, Integer, Hash)> list_calendar_with_http_info(opts)

```ruby
begin
  # Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.
  data, status_code, headers = api_instance.list_calendar_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListCalendarResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_calendar_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **from** | **String** | Start: YYYY-MM-DD or an ISO 8601 date-time. | [optional] |
| **to** | **String** | End: YYYY-MM-DD (that whole day) or an ISO 8601 date-time. | [optional] |
| **kinds** | **String** | Comma list of kinds: scheduled_publish, drop, live_show, sale, event, rental, workflow_run, vacation, tax_deadline, goal_period_end. Default: every kind. | [optional] |

### Return type

**ListCalendarResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_event_attendees

> <ListEventAttendeesResponse> list_event_attendees(id)

Who RSVPd: display name, avatar, going or interested, and when. No contact details.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Who RSVPd: display name, avatar, going or interested, and when. No contact details.
  result = api_instance.list_event_attendees(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_event_attendees: #{e}"
end
```

#### Using the list_event_attendees_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListEventAttendeesResponse>, Integer, Hash)> list_event_attendees_with_http_info(id)

```ruby
begin
  # Who RSVPd: display name, avatar, going or interested, and when. No contact details.
  data, status_code, headers = api_instance.list_event_attendees_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListEventAttendeesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_event_attendees_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**ListEventAttendeesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_events

> <ListEventsResponse> list_events

Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.
  result = api_instance.list_events
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_events: #{e}"
end
```

#### Using the list_events_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListEventsResponse>, Integer, Hash)> list_events_with_http_info

```ruby
begin
  # Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.
  data, status_code, headers = api_instance.list_events_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListEventsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_events_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_ai_detections

> <ListListingAiDetectionsResponse> list_listing_ai_detections(id)

Crossly's AI-image detections for a listing's photos.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Crossly's AI-image detections for a listing's photos.
  result = api_instance.list_listing_ai_detections(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_ai_detections: #{e}"
end
```

#### Using the list_listing_ai_detections_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingAiDetectionsResponse>, Integer, Hash)> list_listing_ai_detections_with_http_info(id)

```ruby
begin
  # Crossly's AI-image detections for a listing's photos.
  data, status_code, headers = api_instance.list_listing_ai_detections_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingAiDetectionsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_ai_detections_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**ListListingAiDetectionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_change_sets

> <ListListingChangeSetsResponse> list_listing_change_sets(opts)

List change sets (edits that can be undone).

Every action that changed listings: `source` (editor, bulk_edit, grid, ai_improve, repricer, workflow, api, mcp, restore, revert), `rowCount` listings, the `fields` it touched, who made it (`actor.kind`: user, member, workflow, ai, api, mcp, system), `revertedAt` once undone and a `sample` of its listings. Filter with `source`. Kept 90 days. Newest first, keyset-paged: pass `meta.nextBefore` as `before` for the next page; absent on the last page.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  limit: 8.14, # Float | 
  before: 'before_example', # String | 
  source: 'api' # String | 
}

begin
  # List change sets (edits that can be undone).
  result = api_instance.list_listing_change_sets(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_change_sets: #{e}"
end
```

#### Using the list_listing_change_sets_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingChangeSetsResponse>, Integer, Hash)> list_listing_change_sets_with_http_info(opts)

```ruby
begin
  # List change sets (edits that can be undone).
  data, status_code, headers = api_instance.list_listing_change_sets_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingChangeSetsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_change_sets_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Float** |  | [optional] |
| **before** | **String** |  | [optional] |
| **source** | **String** |  | [optional] |

### Return type

**ListListingChangeSetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_delist_outcomes

> <ListListingDelistOutcomesResponse> list_listing_delist_outcomes(opts)

List delist outcomes: per sale, what happened on every other marketplace.

Sales newest first, the last 60 days by default (`from` reaches further, up to 90). Each row: `saleId`, `listingId`, `listingTitle`, `soldOn`, `detectedAt`, `qtySold`, `qtyRemaining` and `outcomes[]` ({ platform, accountSlot, code, at, error, attempt }), code one of delisted, delisted_after_offer_cancel, qty_decremented, not_listed, already_delisted, disabled_by_policy, failed_connection, failed_unexpected, pending. `status` narrows to sales with a failed outcome, one still pending, or all settled (done). Retry a failed one with POST /api/v1/listings/delist-outcomes/:saleId/retry.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  from: 'from_example', # String | Only sales from this time on (ISO date or date-time).
  status: 'all', # String | 
  listing_id: '38400000-8cf0-11bd-b23e-10b96e4ef00d', # String | Only this listing's sales.
  page: 56, # Integer | 
  limit: 56 # Integer | 
}

begin
  # List delist outcomes: per sale, what happened on every other marketplace.
  result = api_instance.list_listing_delist_outcomes(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_delist_outcomes: #{e}"
end
```

#### Using the list_listing_delist_outcomes_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingDelistOutcomesResponse>, Integer, Hash)> list_listing_delist_outcomes_with_http_info(opts)

```ruby
begin
  # List delist outcomes: per sale, what happened on every other marketplace.
  data, status_code, headers = api_instance.list_listing_delist_outcomes_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingDelistOutcomesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_delist_outcomes_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **from** | **String** | Only sales from this time on (ISO date or date-time). | [optional] |
| **status** | **String** |  | [optional] |
| **listing_id** | **String** | Only this listing&#39;s sales. | [optional] |
| **page** | **Integer** |  | [optional] |
| **limit** | **Integer** |  | [optional] |

### Return type

**ListListingDelistOutcomesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_discrepancies

> <ListListingDiscrepanciesResponse> list_listing_discrepancies(id)

List detected marketplace-drift discrepancies for a listing.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # List detected marketplace-drift discrepancies for a listing.
  result = api_instance.list_listing_discrepancies(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_discrepancies: #{e}"
end
```

#### Using the list_listing_discrepancies_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingDiscrepanciesResponse>, Integer, Hash)> list_listing_discrepancies_with_http_info(id)

```ruby
begin
  # List detected marketplace-drift discrepancies for a listing.
  data, status_code, headers = api_instance.list_listing_discrepancies_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingDiscrepanciesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_discrepancies_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**ListListingDiscrepanciesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_ids

> <ListListingIdsResponse> list_listing_ids

Filter listings → return matching id list (no pagination).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Filter listings → return matching id list (no pagination).
  result = api_instance.list_listing_ids
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_ids: #{e}"
end
```

#### Using the list_listing_ids_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingIdsResponse>, Integer, Hash)> list_listing_ids_with_http_info

```ruby
begin
  # Filter listings → return matching id list (no pagination).
  data, status_code, headers = api_instance.list_listing_ids_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingIdsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_ids_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListListingIdsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_issues

> <ListListingIssuesResponse> list_listing_issues(opts)

List listing issues: what needs attention across the inventory, each with a one-click fix.

Open (not dismissed) issues, most severe first. Each: `key`, `type` (one of sold_but_live, partially_delisted, qty_mismatch, price_drift, missing_sku, publish_failed, stale_sync, unlinked_live), `severity`, `listingId`, `listingTitle`, `platform`, `accountSlot`, `reason`, `fix` ({ verb, label }), and for qty_mismatch `listedQuantity` / `expectedQuantity`, for price_drift `listedPrice` / `suggestedPrice` / `currency`. `meta.counts` holds the open issues per type whatever `type` filter is on. Fix one with POST /api/v1/listings/issues/:key/fix, set one aside with POST /api/v1/listings/issues/:key/dismiss.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  type: 'all', # String | 
  listing_id: '38400000-8cf0-11bd-b23e-10b96e4ef00d', # String | Only this listing's issues.
  page: 56, # Integer | 
  limit: 56 # Integer | 
}

begin
  # List listing issues: what needs attention across the inventory, each with a one-click fix.
  result = api_instance.list_listing_issues(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_issues: #{e}"
end
```

#### Using the list_listing_issues_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingIssuesResponse>, Integer, Hash)> list_listing_issues_with_http_info(opts)

```ruby
begin
  # List listing issues: what needs attention across the inventory, each with a one-click fix.
  data, status_code, headers = api_instance.list_listing_issues_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingIssuesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_issues_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** |  | [optional] |
| **listing_id** | **String** | Only this listing&#39;s issues. | [optional] |
| **page** | **Integer** |  | [optional] |
| **limit** | **Integer** |  | [optional] |

### Return type

**ListListingIssuesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_proposals

> <ListListingProposalsResponse> list_listing_proposals(opts)

List proposed listing changes.

Proposals waiting for review or already reviewed: `source` (ai_bulk, mcp, workflow, manual, api), `status` (generating, open, closed, failed), item `counts` by status (pending, applied, rejected, blocked, failed) and `listingCount`. Filter with `status` (open, closed, all) and `source`. Newest first, keyset-paged: pass `meta.nextBefore` as `before` for the next page.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  status: 'all', # String | 
  source: 'api', # String | 
  limit: 8.14, # Float | 
  before: 'before_example' # String | 
}

begin
  # List proposed listing changes.
  result = api_instance.list_listing_proposals(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_proposals: #{e}"
end
```

#### Using the list_listing_proposals_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingProposalsResponse>, Integer, Hash)> list_listing_proposals_with_http_info(opts)

```ruby
begin
  # List proposed listing changes.
  data, status_code, headers = api_instance.list_listing_proposals_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingProposalsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_proposals_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** |  | [optional] |
| **source** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |
| **before** | **String** |  | [optional] |

### Return type

**ListListingProposalsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_publish_tasks

> <ListListingPublishTasksResponse> list_listing_publish_tasks(opts)

List publish tasks (the Publishing queue).

One row per listing × marketplace of a crosspost, update, delist or relist job in the last 30 days, newest first. `state`: `active` (default), `failed` or `done`. Optional `platform`, `listingId`. Keyset paging: pass `meta.nextCursor` back as `cursor`. `meta.counts` holds the total per state. Retry failed tasks with POST /v1/listings/publish-tasks/retry.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  state: 'active', # String | 
  limit: 8.14, # Float | 
  cursor: 'cursor_example', # String | 
  platform: 'platform_example', # String | 
  listing_id: 'listing_id_example' # String | 
}

begin
  # List publish tasks (the Publishing queue).
  result = api_instance.list_listing_publish_tasks(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_publish_tasks: #{e}"
end
```

#### Using the list_listing_publish_tasks_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingPublishTasksResponse>, Integer, Hash)> list_listing_publish_tasks_with_http_info(opts)

```ruby
begin
  # List publish tasks (the Publishing queue).
  data, status_code, headers = api_instance.list_listing_publish_tasks_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingPublishTasksResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_publish_tasks_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **state** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |
| **cursor** | **String** |  | [optional] |
| **platform** | **String** |  | [optional] |
| **listing_id** | **String** |  | [optional] |

### Return type

**ListListingPublishTasksResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_revisions

> <ListListingRevisionsResponse> list_listing_revisions(id, opts)

List a listing's revisions.

Each revision: `diff` ({ field: { from, to } } over title, description, price, quantity, condition, brand, size, color, tags, sku, images, category), the change set it belongs to (`changeSetId`, `source`, `label`), who made it (`actor`) and `revertedAt` when that change set was undone. Newest first, keyset-paged: pass `meta.nextBefore` as `before` for the next page; absent on the last page.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  limit: 8.14, # Float | 
  before: 'before_example' # String | 
}

begin
  # List a listing's revisions.
  result = api_instance.list_listing_revisions(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_revisions: #{e}"
end
```

#### Using the list_listing_revisions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingRevisionsResponse>, Integer, Hash)> list_listing_revisions_with_http_info(id, opts)

```ruby
begin
  # List a listing's revisions.
  data, status_code, headers = api_instance.list_listing_revisions_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingRevisionsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_revisions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **limit** | **Float** |  | [optional] |
| **before** | **String** |  | [optional] |

### Return type

**ListListingRevisionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_scheduled

> <ListListingScheduledResponse> list_listing_scheduled(opts)

List the scheduled queue: every publish, delist and relist booked in a window, soonest first.

Each entry: `key`, `listingId`, `title`, `imageUrl`, `listingStatus`, `verb` (publish, delist or relist), `platforms` (null = every marketplace the listing is live on when it fires), `runAt` and `actionId` (the delist / relist booking; null for a publish). Default window: now to 31 days on, at most 62 days. `meta` holds the window. Book or move with POST /api/v1/listings/schedule, clear with POST /api/v1/listings/:id/unschedule.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  from: Time.parse('2013-10-20T19:20:30+01:00'), # Time | 
  to: Time.parse('2013-10-20T19:20:30+01:00'), # Time | 
  verb: 'publish' # String | 
}

begin
  # List the scheduled queue: every publish, delist and relist booked in a window, soonest first.
  result = api_instance.list_listing_scheduled(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_scheduled: #{e}"
end
```

#### Using the list_listing_scheduled_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingScheduledResponse>, Integer, Hash)> list_listing_scheduled_with_http_info(opts)

```ruby
begin
  # List the scheduled queue: every publish, delist and relist booked in a window, soonest first.
  data, status_code, headers = api_instance.list_listing_scheduled_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingScheduledResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_scheduled_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **from** | **Time** |  | [optional] |
| **to** | **Time** |  | [optional] |
| **verb** | **String** |  | [optional] |

### Return type

**ListListingScheduledResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_tag_suggest

> <ListListingTagSuggestResponse> list_listing_tag_suggest(listing_id)

Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); `known` = you already use the tag.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
listing_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); `known` = you already use the tag.
  result = api_instance.list_listing_tag_suggest(listing_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_tag_suggest: #{e}"
end
```

#### Using the list_listing_tag_suggest_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingTagSuggestResponse>, Integer, Hash)> list_listing_tag_suggest_with_http_info(listing_id)

```ruby
begin
  # Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); `known` = you already use the tag.
  data, status_code, headers = api_instance.list_listing_tag_suggest_with_http_info(listing_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingTagSuggestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_tag_suggest_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **listing_id** | **String** |  |  |

### Return type

**ListListingTagSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listing_tags

> <ListListingTagsResponse> list_listing_tags(opts)

Your listing tags with how many listings carry each, most used first (case-insensitive; `q` filters).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  q: 'q_example', # String | 
  limit: 56 # Integer | 
}

begin
  # Your listing tags with how many listings carry each, most used first (case-insensitive; `q` filters).
  result = api_instance.list_listing_tags(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_tags: #{e}"
end
```

#### Using the list_listing_tags_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingTagsResponse>, Integer, Hash)> list_listing_tags_with_http_info(opts)

```ruby
begin
  # Your listing tags with how many listings carry each, most used first (case-insensitive; `q` filters).
  data, status_code, headers = api_instance.list_listing_tags_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingTagsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listing_tags_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **q** | **String** |  | [optional] |
| **limit** | **Integer** |  | [optional] |

### Return type

**ListListingTagsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_listings

> <ListListingsResponse> list_listings(opts)

List active platform listings.

Each row carries `pricing`: `avgAsking` (average price across its active marketplace rows, per-platform overrides and price rules applied) and `avgSale` (average price per unit sold, refunds netted), each `{ amount, currency, count }` or null. Never averaged across currencies.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  page: 56, # Integer | 
  limit: 56, # Integer | 
  platform: 'platform_example', # String | 
  status: 'status_example', # String | 
  sku: 'sku_example', # String | Exact SKU match: look up the row a supplier product maps to.
  updated_since: Time.parse('2013-10-20T19:20:30+01:00'), # Time | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw.
  kind: 'physical', # String | Physical goods or Web3 assets (NFT listings). Omit for both.
  tag: ['inner_example'], # Array<String> | Only listings carrying ANY of these tags (case-insensitive): repeat `tag` or comma-separate.
  still_live: true, # Boolean | Only listings still active on at least one marketplace. With status=sold: sold items still buyable somewhere (a delist failed, is pending or never ran).
  assignee: 'assignee_example', # String | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id.
  sort_by: 'created_at', # String | Order (default created_at). health = quality score (asc = worst first); days_listed = days since first listed (desc = stalest first); last_price_change = when the price last changed (asc = longest unchanged); likes / watchers / views = current marketplace engagement summed across channels. Ignored with updatedSince (a cursor walks oldest change first).
  sort_order: 'asc', # String | Default desc.
  listed_days_min: 56, # Integer | Listed at least this many days.
  listed_days_max: 56, # Integer | Listed at most this many days.
  no_price_change_days: 56, # Integer | The price has not changed for at least this many days.
  engagement_min: 56 # Integer | At least this many likes + watchers across the listing's marketplaces.
}

begin
  # List active platform listings.
  result = api_instance.list_listings(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listings: #{e}"
end
```

#### Using the list_listings_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingsResponse>, Integer, Hash)> list_listings_with_http_info(opts)

```ruby
begin
  # List active platform listings.
  data, status_code, headers = api_instance.list_listings_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_listings_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** |  | [optional][default to 1] |
| **limit** | **Integer** |  | [optional][default to 25] |
| **platform** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **sku** | **String** | Exact SKU match: look up the row a supplier product maps to. | [optional] |
| **updated_since** | **Time** | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw. | [optional] |
| **kind** | **String** | Physical goods or Web3 assets (NFT listings). Omit for both. | [optional] |
| **tag** | **Array&lt;String&gt;** | Only listings carrying ANY of these tags (case-insensitive): repeat &#x60;tag&#x60; or comma-separate. | [optional] |
| **still_live** | **Boolean** | Only listings still active on at least one marketplace. With status&#x3D;sold: sold items still buyable somewhere (a delist failed, is pending or never ran). | [optional] |
| **assignee** | **String** | Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | [optional] |
| **sort_by** | **String** | Order (default created_at). health &#x3D; quality score (asc &#x3D; worst first); days_listed &#x3D; days since first listed (desc &#x3D; stalest first); last_price_change &#x3D; when the price last changed (asc &#x3D; longest unchanged); likes / watchers / views &#x3D; current marketplace engagement summed across channels. Ignored with updatedSince (a cursor walks oldest change first). | [optional] |
| **sort_order** | **String** | Default desc. | [optional] |
| **listed_days_min** | **Integer** | Listed at least this many days. | [optional] |
| **listed_days_max** | **Integer** | Listed at most this many days. | [optional] |
| **no_price_change_days** | **Integer** | The price has not changed for at least this many days. | [optional] |
| **engagement_min** | **Integer** | At least this many likes + watchers across the listing&#39;s marketplaces. | [optional] |

### Return type

**ListListingsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_live_stream_clips

> <ListLiveStreamClipsResponse> list_live_stream_clips(id)

The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.
  result = api_instance.list_live_stream_clips(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_live_stream_clips: #{e}"
end
```

#### Using the list_live_stream_clips_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListLiveStreamClipsResponse>, Integer, Hash)> list_live_stream_clips_with_http_info(id)

```ruby
begin
  # The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.
  data, status_code, headers = api_instance.list_live_stream_clips_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListLiveStreamClipsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_live_stream_clips_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**ListLiveStreamClipsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_live_streams

> <ListLiveStreamsResponse> list_live_streams

Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.
  result = api_instance.list_live_streams
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_live_streams: #{e}"
end
```

#### Using the list_live_streams_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListLiveStreamsResponse>, Integer, Hash)> list_live_streams_with_http_info

```ruby
begin
  # Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.
  data, status_code, headers = api_instance.list_live_streams_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListLiveStreamsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_live_streams_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListLiveStreamsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_passport_events

> <ListPassportEventsResponse> list_passport_events(id)

A passport’s event history, newest first (never a buyer or a price).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # A passport’s event history, newest first (never a buyer or a price).
  result = api_instance.list_passport_events(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_passport_events: #{e}"
end
```

#### Using the list_passport_events_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListPassportEventsResponse>, Integer, Hash)> list_passport_events_with_http_info(id)

```ruby
begin
  # A passport’s event history, newest first (never a buyer or a price).
  data, status_code, headers = api_instance.list_passport_events_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListPassportEventsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_passport_events_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**ListPassportEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_passport_print_targets

> <ListPassportPrintTargetsResponse> list_passport_print_targets

Your printer agents (online, printers, default) and the passport label templates each can print.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Your printer agents (online, printers, default) and the passport label templates each can print.
  result = api_instance.list_passport_print_targets
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_passport_print_targets: #{e}"
end
```

#### Using the list_passport_print_targets_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListPassportPrintTargetsResponse>, Integer, Hash)> list_passport_print_targets_with_http_info

```ruby
begin
  # Your printer agents (online, printers, default) and the passport label templates each can print.
  data, status_code, headers = api_instance.list_passport_print_targets_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListPassportPrintTargetsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_passport_print_targets_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListPassportPrintTargetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_passports

> <ListPassportsResponse> list_passports(opts)

Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  q: 'q_example', # String | 
  status: 'active', # String | 
  custody: 'in_vault', # String | 
  tag: 'none', # String | 
  printed: 'no', # String | 
  item_id: 'item_id_example', # String | 
  platform_listing_id: 'platform_listing_id_example', # String | 
  cursor: 'cursor_example', # String | 
  limit: 8.14 # Float | 
}

begin
  # Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.
  result = api_instance.list_passports(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_passports: #{e}"
end
```

#### Using the list_passports_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListPassportsResponse>, Integer, Hash)> list_passports_with_http_info(opts)

```ruby
begin
  # Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.
  data, status_code, headers = api_instance.list_passports_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListPassportsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_passports_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **q** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **custody** | **String** |  | [optional] |
| **tag** | **String** |  | [optional] |
| **printed** | **String** |  | [optional] |
| **item_id** | **String** |  | [optional] |
| **platform_listing_id** | **String** |  | [optional] |
| **cursor** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |

### Return type

**ListPassportsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_rental_offers

> <ListRentalOffersResponse> list_rental_offers

What you offer for rent. Each offer carries `policy`: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with `returnPolicyOverride` when the offer writes its own return text.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # What you offer for rent. Each offer carries `policy`: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with `returnPolicyOverride` when the offer writes its own return text.
  result = api_instance.list_rental_offers
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_rental_offers: #{e}"
end
```

#### Using the list_rental_offers_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListRentalOffersResponse>, Integer, Hash)> list_rental_offers_with_http_info

```ruby
begin
  # What you offer for rent. Each offer carries `policy`: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with `returnPolicyOverride` when the offer writes its own return text.
  data, status_code, headers = api_instance.list_rental_offers_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListRentalOffersResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_rental_offers_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListRentalOffersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_stockx_catalog_variants

> <ListStockxCatalogVariantsResponse> list_stockx_catalog_variants(product_id)

List the sizes (variants) of a StockX catalog product.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
product_id = 'product_id_example' # String | 

begin
  # List the sizes (variants) of a StockX catalog product.
  result = api_instance.list_stockx_catalog_variants(product_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_stockx_catalog_variants: #{e}"
end
```

#### Using the list_stockx_catalog_variants_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStockxCatalogVariantsResponse>, Integer, Hash)> list_stockx_catalog_variants_with_http_info(product_id)

```ruby
begin
  # List the sizes (variants) of a StockX catalog product.
  data, status_code, headers = api_instance.list_stockx_catalog_variants_with_http_info(product_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStockxCatalogVariantsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_stockx_catalog_variants_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **product_id** | **String** |  |  |

### Return type

**ListStockxCatalogVariantsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_stories

> <ListStoriesResponse> list_stories

Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.
  result = api_instance.list_stories
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_stories: #{e}"
end
```

#### Using the list_stories_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStoriesResponse>, Integer, Hash)> list_stories_with_http_info

```ruby
begin
  # Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.
  data, status_code, headers = api_instance.list_stories_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStoriesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_stories_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListStoriesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_story_auto

> <ListStoryAutoResponse> list_story_auto

Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.
  result = api_instance.list_story_auto
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_story_auto: #{e}"
end
```

#### Using the list_story_auto_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListStoryAutoResponse>, Integer, Hash)> list_story_auto_with_http_info

```ruby
begin
  # Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.
  data, status_code, headers = api_instance.list_story_auto_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListStoryAutoResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->list_story_auto_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListStoryAutoResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_event

> <EventResponse> update_event(id, update_event_request)

Edit an event. Omitted fields are unchanged; null clears.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
update_event_request = Crossly::UpdateEventRequest.new # UpdateEventRequest | 

begin
  # Edit an event. Omitted fields are unchanged; null clears.
  result = api_instance.update_event(id, update_event_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_event: #{e}"
end
```

#### Using the update_event_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EventResponse>, Integer, Hash)> update_event_with_http_info(id, update_event_request)

```ruby
begin
  # Edit an event. Omitted fields are unchanged; null clears.
  data, status_code, headers = api_instance.update_event_with_http_info(id, update_event_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EventResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_event_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_event_request** | **UpdateEventRequest** |  |  |

### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_hotspot

> <UpdateHotspotResponse> update_hotspot(update_hotspot_request)

Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
update_hotspot_request = Crossly::UpdateHotspotRequest.new({target_type: 'story', target_id: 'target_id_example', spots: [Crossly::UpdateHotspotRequestSpots.new({platform_listing_id: 'platform_listing_id_example', x: 3.56, y: 3.56})]}) # UpdateHotspotRequest | 

begin
  # Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.
  result = api_instance.update_hotspot(update_hotspot_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_hotspot: #{e}"
end
```

#### Using the update_hotspot_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateHotspotResponse>, Integer, Hash)> update_hotspot_with_http_info(update_hotspot_request)

```ruby
begin
  # Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.
  data, status_code, headers = api_instance.update_hotspot_with_http_info(update_hotspot_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateHotspotResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_hotspot_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_hotspot_request** | **UpdateHotspotRequest** |  |  |

### Return type

**UpdateHotspotResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_listing

> <UpdateListingResponse> update_listing(id, update_listing_request)

Edit a listing and fan out update jobs to existing platform listings.

The fields to change go in `changes` (a sparse object, e.g. `{ \"changes\": { \"price\": 24.99 } }`). `data` is accepted as an alias of `changes` (the name create and bulk create use); sending both is a 400. Omit `platforms` to push the edit everywhere the listing is live.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
update_listing_request = Crossly::UpdateListingRequest.new # UpdateListingRequest | 

begin
  # Edit a listing and fan out update jobs to existing platform listings.
  result = api_instance.update_listing(id, update_listing_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing: #{e}"
end
```

#### Using the update_listing_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateListingResponse>, Integer, Hash)> update_listing_with_http_info(id, update_listing_request)

```ruby
begin
  # Edit a listing and fan out update jobs to existing platform listings.
  data, status_code, headers = api_instance.update_listing_with_http_info(id, update_listing_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateListingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_listing_request** | **UpdateListingRequest** |  |  |

### Return type

**UpdateListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_listing_assignee

> <UpdateOrderAssigneeResponse> update_listing_assignee

Assign many listings to a teammate, round robin across several, or unassign them (null).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Assign many listings to a teammate, round robin across several, or unassign them (null).
  result = api_instance.update_listing_assignee
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_assignee: #{e}"
end
```

#### Using the update_listing_assignee_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateOrderAssigneeResponse>, Integer, Hash)> update_listing_assignee_with_http_info

```ruby
begin
  # Assign many listings to a teammate, round robin across several, or unassign them (null).
  data, status_code, headers = api_instance.update_listing_assignee_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateOrderAssigneeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_assignee_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**UpdateOrderAssigneeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_listing_assignee_by_id

> <UpdateOrderAssigneeByIdResponse> update_listing_assignee_by_id(id)

Assign one listing to a teammate, or unassign it (null).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Assign one listing to a teammate, or unassign it (null).
  result = api_instance.update_listing_assignee_by_id(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_assignee_by_id: #{e}"
end
```

#### Using the update_listing_assignee_by_id_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateOrderAssigneeByIdResponse>, Integer, Hash)> update_listing_assignee_by_id_with_http_info(id)

```ruby
begin
  # Assign one listing to a teammate, or unassign it (null).
  data, status_code, headers = api_instance.update_listing_assignee_by_id_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateOrderAssigneeByIdResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_assignee_by_id_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**UpdateOrderAssigneeByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_listing_csv_preset

> <UpdateListingCsvPresetResponse> update_listing_csv_preset

Replace the store's saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Replace the store's saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).
  result = api_instance.update_listing_csv_preset
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_csv_preset: #{e}"
end
```

#### Using the update_listing_csv_preset_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateListingCsvPresetResponse>, Integer, Hash)> update_listing_csv_preset_with_http_info

```ruby
begin
  # Replace the store's saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).
  data, status_code, headers = api_instance.update_listing_csv_preset_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateListingCsvPresetResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_csv_preset_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**UpdateListingCsvPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_listing_custom

> <UpdateListingCustomResponse> update_listing_custom(id, update_listing_custom_request)

Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
update_listing_custom_request = Crossly::UpdateListingCustomRequest.new # UpdateListingCustomRequest | 

begin
  # Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.
  result = api_instance.update_listing_custom(id, update_listing_custom_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_custom: #{e}"
end
```

#### Using the update_listing_custom_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateListingCustomResponse>, Integer, Hash)> update_listing_custom_with_http_info(id, update_listing_custom_request)

```ruby
begin
  # Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.
  data, status_code, headers = api_instance.update_listing_custom_with_http_info(id, update_listing_custom_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateListingCustomResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_custom_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_listing_custom_request** | **UpdateListingCustomRequest** |  |  |

### Return type

**UpdateListingCustomResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_listing_default

> <UpdateListingDefaultResponse> update_listing_default

Update the store's listing defaults.

Only the fields sent change. `ai` merges one level deep (`{ ai: { tone: \"friendly\" } }` keeps the rest); `ai.templates` (at most 10, each { id?, name, prompt }; a template without an id gets one), `marketplaceFooters`, `defaultMarketplaces` and `photoFit` (marketplace id → none | crop | pad_white | pad_black) replace the whole list or map. Unknown keys are a 400. Send `expectedVersion` to refuse a save over a newer one (409). Returns the listing defaults.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new

begin
  # Update the store's listing defaults.
  result = api_instance.update_listing_default
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_default: #{e}"
end
```

#### Using the update_listing_default_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateListingDefaultResponse>, Integer, Hash)> update_listing_default_with_http_info

```ruby
begin
  # Update the store's listing defaults.
  data, status_code, headers = api_instance.update_listing_default_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateListingDefaultResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_default_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**UpdateListingDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_listing_platform_listing

> <UpdateListingPlatformListingResponse> update_listing_platform_listing(id, pl_id, update_listing_platform_listing_request)

Set one marketplace copy's price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy's own currency.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
pl_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
update_listing_platform_listing_request = Crossly::UpdateListingPlatformListingRequest.new({price: 3.56}) # UpdateListingPlatformListingRequest | 

begin
  # Set one marketplace copy's price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy's own currency.
  result = api_instance.update_listing_platform_listing(id, pl_id, update_listing_platform_listing_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_platform_listing: #{e}"
end
```

#### Using the update_listing_platform_listing_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateListingPlatformListingResponse>, Integer, Hash)> update_listing_platform_listing_with_http_info(id, pl_id, update_listing_platform_listing_request)

```ruby
begin
  # Set one marketplace copy's price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy's own currency.
  data, status_code, headers = api_instance.update_listing_platform_listing_with_http_info(id, pl_id, update_listing_platform_listing_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateListingPlatformListingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_platform_listing_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **pl_id** | **String** |  |  |
| **update_listing_platform_listing_request** | **UpdateListingPlatformListingRequest** |  |  |

### Return type

**UpdateListingPlatformListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_listing_word_rule

> <CreateListingWordRuleResponse> update_listing_word_rule(id)

Change a word alert.

Only the fields sent change ({ platform? (a marketplace id or \"all\", default all), pattern (≤ 200 characters), match? (word: the whole word or phrase, any case | regex: your own pattern, any case), fields? (title, description, tags, brand; [] = all), severity? (warn | block: a block hit stops that marketplace's publish), note?, enabled? }). A built-in (`default:<key>`) takes only `enabled` and `severity`. Returns the rule.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 

begin
  # Change a word alert.
  result = api_instance.update_listing_word_rule(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_word_rule: #{e}"
end
```

#### Using the update_listing_word_rule_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateListingWordRuleResponse>, Integer, Hash)> update_listing_word_rule_with_http_info(id)

```ruby
begin
  # Change a word alert.
  data, status_code, headers = api_instance.update_listing_word_rule_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateListingWordRuleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_listing_word_rule_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_live_destination

> <LiveDestinationResponse> update_live_destination(id, opts)

Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  update_live_destination_request: Crossly::UpdateLiveDestinationRequest.new # UpdateLiveDestinationRequest | 
}

begin
  # Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).
  result = api_instance.update_live_destination(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_destination: #{e}"
end
```

#### Using the update_live_destination_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LiveDestinationResponse>, Integer, Hash)> update_live_destination_with_http_info(id, opts)

```ruby
begin
  # Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).
  data, status_code, headers = api_instance.update_live_destination_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LiveDestinationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_destination_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_live_destination_request** | **UpdateLiveDestinationRequest** |  | [optional] |

### Return type

**LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_live_setting

> <GetLiveSettingResponse> update_live_setting(opts)

Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  update_live_setting_request: Crossly::UpdateLiveSettingRequest.new # UpdateLiveSettingRequest | 
}

begin
  # Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.
  result = api_instance.update_live_setting(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_setting: #{e}"
end
```

#### Using the update_live_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveSettingResponse>, Integer, Hash)> update_live_setting_with_http_info(opts)

```ruby
begin
  # Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.
  data, status_code, headers = api_instance.update_live_setting_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_setting_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_live_setting_request** | **UpdateLiveSettingRequest** |  | [optional] |

### Return type

**GetLiveSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_live_stream

> <LiveStreamResponse> update_live_stream(id, opts)

Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  update_live_stream_request: Crossly::UpdateLiveStreamRequest.new # UpdateLiveStreamRequest | 
}

begin
  # Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).
  result = api_instance.update_live_stream(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_stream: #{e}"
end
```

#### Using the update_live_stream_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LiveStreamResponse>, Integer, Hash)> update_live_stream_with_http_info(id, opts)

```ruby
begin
  # Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).
  data, status_code, headers = api_instance.update_live_stream_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LiveStreamResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_stream_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_live_stream_request** | **UpdateLiveStreamRequest** |  | [optional] |

### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_live_stream_destination

> <GetLiveStreamDestinationResponse> update_live_stream_destination(id, opts)

Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  update_live_stream_destination_request: Crossly::UpdateLiveStreamDestinationRequest.new({destination_ids: ['destination_ids_example']}) # UpdateLiveStreamDestinationRequest | 
}

begin
  # Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.
  result = api_instance.update_live_stream_destination(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_stream_destination: #{e}"
end
```

#### Using the update_live_stream_destination_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveStreamDestinationResponse>, Integer, Hash)> update_live_stream_destination_with_http_info(id, opts)

```ruby
begin
  # Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.
  data, status_code, headers = api_instance.update_live_stream_destination_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveStreamDestinationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_stream_destination_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_live_stream_destination_request** | **UpdateLiveStreamDestinationRequest** |  | [optional] |

### Return type

**GetLiveStreamDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_live_stream_lineup

> <UpdateLiveStreamLineupResponse> update_live_stream_lineup(id, update_live_stream_lineup_request)

Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. `fromVault` names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted = every item keeps its source): when one sells the vault ships it, you never pack it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
update_live_stream_lineup_request = Crossly::UpdateLiveStreamLineupRequest.new({platform_listing_ids: ['platform_listing_ids_example']}) # UpdateLiveStreamLineupRequest | 

begin
  # Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. `fromVault` names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted = every item keeps its source): when one sells the vault ships it, you never pack it.
  result = api_instance.update_live_stream_lineup(id, update_live_stream_lineup_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_stream_lineup: #{e}"
end
```

#### Using the update_live_stream_lineup_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateLiveStreamLineupResponse>, Integer, Hash)> update_live_stream_lineup_with_http_info(id, update_live_stream_lineup_request)

```ruby
begin
  # Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. `fromVault` names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted = every item keeps its source): when one sells the vault ships it, you never pack it.
  data, status_code, headers = api_instance.update_live_stream_lineup_with_http_info(id, update_live_stream_lineup_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateLiveStreamLineupResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_stream_lineup_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_live_stream_lineup_request** | **UpdateLiveStreamLineupRequest** |  |  |

### Return type

**UpdateLiveStreamLineupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_live_stream_promote

> <GetLiveStreamPromoteResponse> update_live_stream_promote(id, opts)

Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  update_live_stream_promote_request: Crossly::UpdateLiveStreamPromoteRequest.new # UpdateLiveStreamPromoteRequest | 
}

begin
  # Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.
  result = api_instance.update_live_stream_promote(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_stream_promote: #{e}"
end
```

#### Using the update_live_stream_promote_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveStreamPromoteResponse>, Integer, Hash)> update_live_stream_promote_with_http_info(id, opts)

```ruby
begin
  # Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.
  data, status_code, headers = api_instance.update_live_stream_promote_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveStreamPromoteResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_stream_promote_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_live_stream_promote_request** | **UpdateLiveStreamPromoteRequest** |  | [optional] |

### Return type

**GetLiveStreamPromoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_live_stream_promote_setting

> <GetLiveStreamPromoteSettingResponse> update_live_stream_promote_setting(opts)

Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  update_live_stream_promote_setting_request: Crossly::UpdateLiveStreamPromoteSettingRequest.new # UpdateLiveStreamPromoteSettingRequest | 
}

begin
  # Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.
  result = api_instance.update_live_stream_promote_setting(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_stream_promote_setting: #{e}"
end
```

#### Using the update_live_stream_promote_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLiveStreamPromoteSettingResponse>, Integer, Hash)> update_live_stream_promote_setting_with_http_info(opts)

```ruby
begin
  # Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.
  data, status_code, headers = api_instance.update_live_stream_promote_setting_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLiveStreamPromoteSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_live_stream_promote_setting_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_live_stream_promote_setting_request** | **UpdateLiveStreamPromoteSettingRequest** |  | [optional] |

### Return type

**GetLiveStreamPromoteSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_passport

> <UpdatePassportResponse> update_passport(id, opts)

Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  update_passport_request: Crossly::UpdatePassportRequest.new # UpdatePassportRequest | 
}

begin
  # Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).
  result = api_instance.update_passport(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_passport: #{e}"
end
```

#### Using the update_passport_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdatePassportResponse>, Integer, Hash)> update_passport_with_http_info(id, opts)

```ruby
begin
  # Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).
  data, status_code, headers = api_instance.update_passport_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdatePassportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_passport_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_passport_request** | **UpdatePassportRequest** |  | [optional] |

### Return type

**UpdatePassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_passport_draft

> <PassportDraftResponse> update_passport_draft(id, opts)

Move a draft to a step, pick its label template, add items or remove draft passports.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  update_passport_draft_request: Crossly::UpdatePassportDraftRequest.new # UpdatePassportDraftRequest | 
}

begin
  # Move a draft to a step, pick its label template, add items or remove draft passports.
  result = api_instance.update_passport_draft(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_passport_draft: #{e}"
end
```

#### Using the update_passport_draft_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PassportDraftResponse>, Integer, Hash)> update_passport_draft_with_http_info(id, opts)

```ruby
begin
  # Move a draft to a step, pick its label template, add items or remove draft passports.
  data, status_code, headers = api_instance.update_passport_draft_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PassportDraftResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_passport_draft_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_passport_draft_request** | **UpdatePassportDraftRequest** |  | [optional] |

### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_pricing_setting

> <GetPricingSettingResponse> update_pricing_setting(update_pricing_setting_request)

Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
update_pricing_setting_request = Crossly::UpdatePricingSettingRequest.new # UpdatePricingSettingRequest | 

begin
  # Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.
  result = api_instance.update_pricing_setting(update_pricing_setting_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_pricing_setting: #{e}"
end
```

#### Using the update_pricing_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetPricingSettingResponse>, Integer, Hash)> update_pricing_setting_with_http_info(update_pricing_setting_request)

```ruby
begin
  # Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.
  data, status_code, headers = api_instance.update_pricing_setting_with_http_info(update_pricing_setting_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetPricingSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_pricing_setting_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_pricing_setting_request** | **UpdatePricingSettingRequest** |  |  |

### Return type

**GetPricingSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_rental_offer

> <UpdateRentalOfferResponse> update_rental_offer(platform_listing_id, update_rental_offer_request)

Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
platform_listing_id = 'platform_listing_id_example' # String | 
update_rental_offer_request = Crossly::UpdateRentalOfferRequest.new({daily_cents: 3.56, deposit_cents: 3.56, min_days: 3.56, max_days: 3.56, buffer_days: 3.56}) # UpdateRentalOfferRequest | 

begin
  # Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.
  result = api_instance.update_rental_offer(platform_listing_id, update_rental_offer_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_rental_offer: #{e}"
end
```

#### Using the update_rental_offer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateRentalOfferResponse>, Integer, Hash)> update_rental_offer_with_http_info(platform_listing_id, update_rental_offer_request)

```ruby
begin
  # Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.
  data, status_code, headers = api_instance.update_rental_offer_with_http_info(platform_listing_id, update_rental_offer_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateRentalOfferResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_rental_offer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **platform_listing_id** | **String** |  |  |
| **update_rental_offer_request** | **UpdateRentalOfferRequest** |  |  |

### Return type

**UpdateRentalOfferResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_rental_setting

> <GetRentalSettingResponse> update_rental_setting(opts)

Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
opts = {
  update_rental_setting_request: Crossly::UpdateRentalSettingRequest.new # UpdateRentalSettingRequest | 
}

begin
  # Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).
  result = api_instance.update_rental_setting(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_rental_setting: #{e}"
end
```

#### Using the update_rental_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetRentalSettingResponse>, Integer, Hash)> update_rental_setting_with_http_info(opts)

```ruby
begin
  # Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).
  data, status_code, headers = api_instance.update_rental_setting_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetRentalSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_rental_setting_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_rental_setting_request** | **UpdateRentalSettingRequest** |  | [optional] |

### Return type

**GetRentalSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_story_auto

> <UpdateStoryAutoResponse> update_story_auto(kind, enabled_request)

Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
kind = 'kind_example' # String | 
enabled_request = Crossly::EnabledRequest.new({enabled: false}) # EnabledRequest | 

begin
  # Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.
  result = api_instance.update_story_auto(kind, enabled_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_story_auto: #{e}"
end
```

#### Using the update_story_auto_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateStoryAutoResponse>, Integer, Hash)> update_story_auto_with_http_info(kind, enabled_request)

```ruby
begin
  # Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.
  data, status_code, headers = api_instance.update_story_auto_with_http_info(kind, enabled_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateStoryAutoResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_story_auto_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **kind** | **String** |  |  |
| **enabled_request** | **EnabledRequest** |  |  |

### Return type

**UpdateStoryAutoResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_variation_group

> <CreateVariationGroupResponse> update_variation_group(id, opts)

Retitle a group, rename its axis, or change a group's purchase rule (written into every member's description).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::ListingsApi.new
id = 'id_example' # String | 
opts = {
  update_variation_group_request: Crossly::UpdateVariationGroupRequest.new # UpdateVariationGroupRequest | 
}

begin
  # Retitle a group, rename its axis, or change a group's purchase rule (written into every member's description).
  result = api_instance.update_variation_group(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_variation_group: #{e}"
end
```

#### Using the update_variation_group_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateVariationGroupResponse>, Integer, Hash)> update_variation_group_with_http_info(id, opts)

```ruby
begin
  # Retitle a group, rename its axis, or change a group's purchase rule (written into every member's description).
  data, status_code, headers = api_instance.update_variation_group_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateVariationGroupResponse>
rescue Crossly::ApiError => e
  puts "Error when calling ListingsApi->update_variation_group_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_variation_group_request** | **UpdateVariationGroupRequest** |  | [optional] |

### Return type

**CreateVariationGroupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

