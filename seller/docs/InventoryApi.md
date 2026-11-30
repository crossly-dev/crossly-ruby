# Crossly::InventoryApi

All URIs are relative to *https://crossly.net/api*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_catalog_match_confirm**](InventoryApi.md#create_catalog_match_confirm) | **POST** /v1/catalog-matches/{id}/confirm | Confirm a catalog-match suggestion: links the item to the catalog product (sets its market_sku_id), so sold comps and market pricing apply to it. |
| [**create_catalog_match_dismiss**](InventoryApi.md#create_catalog_match_dismiss) | **POST** /v1/catalog-matches/{id}/dismiss | Dismiss a catalog-match suggestion. That product is never suggested for this item again. |
| [**create_inventory**](InventoryApi.md#create_inventory) | **POST** /v1/inventory | Create a new inventory item. |
| [**create_inventory_adjust**](InventoryApi.md#create_inventory_adjust) | **POST** /v1/inventory/{id}/adjust | Adjust stock with a reason. |
| [**create_inventory_bulk_archive**](InventoryApi.md#create_inventory_bulk_archive) | **POST** /v1/inventory/bulk-archive | Bulk archive inventory items (soft). |
| [**create_inventory_bulk_delete**](InventoryApi.md#create_inventory_bulk_delete) | **POST** /v1/inventory/bulk-delete | Bulk delete inventory items (delinks listings). |
| [**create_inventory_bulk_label**](InventoryApi.md#create_inventory_bulk_label) | **POST** /v1/inventory/bulk-labels | Bulk add/remove labels on inventory items. |
| [**create_inventory_bulk_quantity**](InventoryApi.md#create_inventory_bulk_quantity) | **POST** /v1/inventory/bulk-quantity | Set / add / subtract stock across many items, or set a stock per item; syncs live listings. |
| [**create_inventory_bulk_restore**](InventoryApi.md#create_inventory_bulk_restore) | **POST** /v1/inventory/bulk-restore | Restore archived inventory items (status returns to active, or sold_out when no stock). |
| [**create_inventory_catalog_match_refresh**](InventoryApi.md#create_inventory_catalog_match_refresh) | **POST** /v1/inventory/{id}/catalog-matches/refresh | Run catalog matching for one item now. An identifier (UPC, style code, catalogue number) that resolves to exactly one product links it; otherwise likely products are returned as suggestions to confirm. |
| [**create_inventory_csv_export**](InventoryApi.md#create_inventory_csv_export) | **POST** /v1/inventory/csv/export | Export inventory as CSV. Round-trips back through csv/import. |
| [**create_inventory_csv_import**](InventoryApi.md#create_inventory_csv_import) | **POST** /v1/inventory/csv/import | Import a CSV. Rows whose sku matches an existing item update it; others are added. Pass dryRun to preview. |
| [**create_inventory_hold_release**](InventoryApi.md#create_inventory_hold_release) | **POST** /v1/inventory/holds/{holdId}/release | Release an inventory hold. |
| [**create_inventory_label_print**](InventoryApi.md#create_inventory_label_print) | **POST** /v1/inventory/labels/print | Print inventory labels: SKU / QR labels for items, or bin labels for locations. |
| [**create_inventory_label_rename**](InventoryApi.md#create_inventory_label_rename) | **POST** /v1/inventory/labels/rename | Rename a label across every inventory item. |
| [**create_inventory_merge**](InventoryApi.md#create_inventory_merge) | **POST** /v1/inventory/merge | Merge inventory items that are the same physical item into one (stock is not summed). |
| [**create_inventory_move**](InventoryApi.md#create_inventory_move) | **POST** /v1/inventory/move | Move inventory items to a location. |
| [**create_inventory_stock_count_apply**](InventoryApi.md#create_inventory_stock_count_apply) | **POST** /v1/inventory/stock-counts/{id}/apply | Apply a stock count as a recount. |
| [**create_inventory_unit_identifier**](InventoryApi.md#create_inventory_unit_identifier) | **POST** /v1/inventory/{id}/units/identifiers | Record a serial, IMEI, or licence key against an inventory item. |
| [**create_inventory_unit_lookup**](InventoryApi.md#create_inventory_unit_lookup) | **POST** /v1/inventory/units/lookup | Find a unit by identifier, or by any scanned code. |
| [**create_location**](InventoryApi.md#create_location) | **POST** /v1/locations | Create an inventory location. |
| [**create_restock_order**](InventoryApi.md#create_restock_order) | **POST** /v1/restock-orders | Create a restock purchase order. |
| [**create_restock_order_pay_with_funding**](InventoryApi.md#create_restock_order_pay_with_funding) | **POST** /v1/restock-orders/{id}/pay-with-funding | Pay a restock purchase order with Crossly Funding. |
| [**create_restock_order_receive**](InventoryApi.md#create_restock_order_receive) | **POST** /v1/restock-orders/{id}/receive | Receive units of a restock purchase order into stock. |
| [**create_spatial_property_deed_lease**](InventoryApi.md#create_spatial_property_deed_lease) | **POST** /v1/spatial/property/deeds/{id}/lease | Offer your plot for lease. |
| [**create_spatial_property_deed_list**](InventoryApi.md#create_spatial_property_deed_list) | **POST** /v1/spatial/property/deeds/{id}/list | List your plot for resale. |
| [**create_spatial_property_deed_maintenance**](InventoryApi.md#create_spatial_property_deed_maintenance) | **POST** /v1/spatial/property/deeds/{id}/maintenance | Pay a plot&#39;s maintenance forward. |
| [**create_spatial_property_lease_accept**](InventoryApi.md#create_spatial_property_lease_accept) | **POST** /v1/spatial/property/leases/{id}/accept | Take a plot on lease. |
| [**create_spatial_property_lease_end**](InventoryApi.md#create_spatial_property_lease_end) | **POST** /v1/spatial/property/leases/{id}/end | End a lease (owner or tenant). |
| [**create_spatial_property_lease_rent**](InventoryApi.md#create_spatial_property_lease_rent) | **POST** /v1/spatial/property/leases/{id}/rent | Pay rent forward. |
| [**create_spatial_property_listing_buy**](InventoryApi.md#create_spatial_property_listing_buy) | **POST** /v1/spatial/property/listings/{id}/buy | Buy a plot on the resale market, in CBX. |
| [**create_spatial_property_listing_cancel**](InventoryApi.md#create_spatial_property_listing_cancel) | **POST** /v1/spatial/property/listings/{id}/cancel | Take your plot off the market. |
| [**create_spatial_shop_staff_pay**](InventoryApi.md#create_spatial_shop_staff_pay) | **POST** /v1/spatial/shop/staff/{grantId}/pay | Pay a staff member&#39;s wage forward. |
| [**create_spatial_street_claim**](InventoryApi.md#create_spatial_street_claim) | **POST** /v1/spatial/streets/{slug}/claim | Put your shop on a street. |
| [**create_spatial_street_owned_upkeep**](InventoryApi.md#create_spatial_street_owned_upkeep) | **POST** /v1/spatial/streets/owned/{id}/upkeep | Pay a street&#39;s upkeep forward. |
| [**create_spatial_street_plot_buy**](InventoryApi.md#create_spatial_street_plot_buy) | **POST** /v1/spatial/streets/{slug}/plots/{number}/buy | Buy a vacant plot from Crossly, in CBX. |
| [**create_spatial_street_request**](InventoryApi.md#create_spatial_street_request) | **POST** /v1/spatial/streets/requests | Ask to found a street. |
| [**create_spatial_street_request_found**](InventoryApi.md#create_spatial_street_request_found) | **POST** /v1/spatial/streets/requests/{id}/found | Found an approved street, in CBX. |
| [**delete_inventory**](InventoryApi.md#delete_inventory) | **DELETE** /v1/inventory/{id} | Soft-archive an inventory item. |
| [**delete_location**](InventoryApi.md#delete_location) | **DELETE** /v1/locations/{id} | Archive an inventory location. |
| [**delete_restock_order**](InventoryApi.md#delete_restock_order) | **DELETE** /v1/restock-orders/{id} | Delete a draft restock purchase order. |
| [**delete_spatial_street_plot**](InventoryApi.md#delete_spatial_street_plot) | **DELETE** /v1/spatial/streets/{slug}/plot | Take your shop off a street. |
| [**get_game_event_summary**](InventoryApi.md#get_game_event_summary) | **GET** /v1/games/events/{eventId}/summary | The results of one of your metaverse events (a Branding event of type scavenger_hunt or pack_break): for a hunt -- status, place, coins and clues, players, finishers, winners (place, masked name, when) and the rewards paid or failed per kind; for a pack break -- status, whether it is live on the stage, spots, spots sold and hits revealed. 404 for an event that is not a World event of yours. |
| [**get_game_hunt_build**](InventoryApi.md#get_game_hunt_build) | **GET** /v1/games/hunts/{id}/build | One of your scavenger hunts as the in-world builder sees it: place, rules (days, time limit, hints, winners, ordered), rewards, the build document (coins and clue signs with positions), what still blocks publishing, and buildLink -- the Worlds app link that opens the builder. Read-only: coins are placed in the World. |
| [**get_game_leaderboard**](InventoryApi.md#get_game_leaderboard) | **GET** /v1/games/leaderboards | Game leaderboards: for each of Price Guess (wins, then points), scavenger hunts (finished) and speed trades (won), the top ten this week (Monday 00:00 UTC on) under week and of all time under all -- rank, name, named, value and, for Price Guess, score. A name appears only for somebody who chose to be seen by name in Crossly World; everyone else is \&quot;A player\&quot; in their place. |
| [**get_home**](InventoryApi.md#get_home) | **GET** /v1/homes/{slug} | A home by its address, as you may see it: open homes to anybody, friends-only homes to mutual follows, locked homes to their owner. 404 when you may not enter. |
| [**get_home_mine**](InventoryApi.md#get_home_mine) | **GET** /v1/homes/mine | Your Crossly World home: its address, privacy (open / friends / locked), theme, the room, the layout (each piece with what it shows -- things you no longer own are left out at read time) and the guestbook. Made on first read. |
| [**get_inventory**](InventoryApi.md#get_inventory) | **GET** /v1/inventory/{id} | Get one inventory item with platform listings. |
| [**get_inventory_aging**](InventoryApi.md#get_inventory_aging) | **GET** /v1/inventory/aging | Unsold stock by days since first listed (unlisted, 0-7, 7-30, 30-90, 90+), each bucket with items, units, known cost (items without a cost counted separately) and listed value. |
| [**get_inventory_catalog_match**](InventoryApi.md#get_inventory_catalog_match) | **GET** /v1/inventory/{id}/catalog-matches | One inventory item&#39;s catalog binding (if confirmed) and its pending match suggestions. |
| [**get_inventory_facet**](InventoryApi.md#get_inventory_facet) | **GET** /v1/inventory/facets | Distinct brands + categories across this user&#39;s inventory. |
| [**get_inventory_kit**](InventoryApi.md#get_inventory_kit) | **GET** /v1/inventory/{id}/kit | Get an inventory kit&#39;s contents. |
| [**get_inventory_label**](InventoryApi.md#get_inventory_label) | **GET** /v1/inventory/labels | List every distinct label across this user&#39;s inventory. |
| [**get_inventory_label_print_setting**](InventoryApi.md#get_inventory_label_print_setting) | **GET** /v1/inventory/labels/print-settings | The store&#39;s default label template and fields, and every template. |
| [**get_inventory_label_stat**](InventoryApi.md#get_inventory_label_stat) | **GET** /v1/inventory/labels/stats | List distinct labels with usage counts + colors. |
| [**get_inventory_sell_through**](InventoryApi.md#get_inventory_sell_through) | **GET** /v1/inventory/sell-through | Cohort sell-through: of the items first listed in the window (default 30-60 days ago), the share sold within 30 days of listing, with n, immature items left out, and the change vs the previous window in percentage points (pp). |
| [**get_inventory_sku_exist**](InventoryApi.md#get_inventory_sku_exist) | **GET** /v1/inventory/sku-exists | Check whether a SKU is already in use on this user&#39;s inventory. |
| [**get_inventory_stale**](InventoryApi.md#get_inventory_stale) | **GET** /v1/inventory/stale | Stale listings: active listings live at least &#x60;days&#x60; (60, 90 default, or 180) since they first went live, oldest first, each with days listed, likes and known shelf cost in cents (null when unknown); the page carries the cost tied up in the whole set and how many have no known cost. |
| [**get_inventory_stock_count**](InventoryApi.md#get_inventory_stock_count) | **GET** /v1/inventory/stock-counts/{id} | Get a stock count with its lines. |
| [**get_inventory_stock_count_variance**](InventoryApi.md#get_inventory_stock_count_variance) | **GET** /v1/inventory/stock-counts/{id}/variance | Get what a stock count found against the books. |
| [**get_inventory_value_history**](InventoryApi.md#get_inventory_value_history) | **GET** /v1/inventory/value-history | Cost and listed value of unsold stock over time, oldest first (one point per nightly snapshot). |
| [**get_location_content**](InventoryApi.md#get_location_content) | **GET** /v1/locations/{id}/contents | Get what is stored in one inventory location. |
| [**get_main_stage**](InventoryApi.md#get_main_stage) | **GET** /v1/main-stage | The Crossly World Main Stage right now: the live show (title, kind, host lineup), the stream on its big screen while a lineup host is on air, how many people are there (it holds 64 per copy and opens copies as it fills) and what is on next. |
| [**get_pet_mine**](InventoryApi.md#get_pet_mine) | **GET** /v1/pets/mine | Your Crossly World pets: every kind (cat, dog, slab bot) with whether you own it, when it was earned and the ways to earn it (a quest or a reputation level -- pets are never sold), plus the pet walking beside you and the one greeting visitors at your shop door. |
| [**get_reputation**](InventoryApi.md#get_reputation) | **GET** /v1/reputation/{profile} | Somebody&#39;s public reputation levels by their storefront handle: the level on each track and their nameplate badge. 404 for an unknown handle. |
| [**get_reputation_mine**](InventoryApi.md#get_reputation_mine) | **GET** /v1/reputation/mine | Your Crossly World reputation: four tracks (trader, collector, seller, host) with points, level, what each level has unlocked and the next unlock, and how the points were earned (recency-weighted; a lost dispute or a failed authentication costs points). Earned from real activity only; nothing buys a level. |
| [**get_restock_order**](InventoryApi.md#get_restock_order) | **GET** /v1/restock-orders/{id} | Get a restock purchase order with its lines and receipts. |
| [**get_spatial_address**](InventoryApi.md#get_spatial_address) | **GET** /v1/spatial/address/{street}/{number} | The shop at an address. |
| [**get_spatial_auction_public**](InventoryApi.md#get_spatial_auction_public) | **GET** /v1/spatial/auction/public/{slug} | A shared saleroom, opened by its public share handle. |
| [**get_spatial_auction_room**](InventoryApi.md#get_spatial_auction_room) | **GET** /v1/spatial/auction/rooms/{sceneId} | What the rostrum says in this room, right now. |
| [**get_spatial_emote**](InventoryApi.md#get_spatial_emote) | **GET** /v1/spatial/emotes | Your Crossly World emotes: every emote pack (unlocked or not, with the quest that unlocks it), your 8-slot emote wheel as stored and as it shows (labels, locks, ready dots), and the moments earned and not yet played. |
| [**get_spatial_employee_config**](InventoryApi.md#get_spatial_employee_config) | **GET** /v1/spatial/employee/config | How the shop employee in one of your rooms is configured. |
| [**get_spatial_party**](InventoryApi.md#get_spatial_party) | **GET** /v1/spatial/party | Your Crossly World party: party is null when you are in none, else its id, leader and up to 8 members (each with the place and copy they are in right now, or null), plus the invites it has out. invites lists the invites waiting for you. |
| [**get_spatial_property**](InventoryApi.md#get_spatial_property) | **GET** /v1/spatial/property | Your plots and tenancies. |
| [**get_spatial_public**](InventoryApi.md#get_spatial_public) | **GET** /v1/spatial/public/{slug} | A shared room, as a visitor sees it. |
| [**get_spatial_scene**](InventoryApi.md#get_spatial_scene) | **GET** /v1/spatial/scenes/{id} | A solved room: every item, where it sits, and why. |
| [**get_spatial_scene_warehouse**](InventoryApi.md#get_spatial_scene_warehouse) | **GET** /v1/spatial/scenes/{id}/warehouse | A warehouse room: your racks, where they stand, and what is on each. |
| [**get_spatial_shop_staff**](InventoryApi.md#get_spatial_shop_staff) | **GET** /v1/spatial/shop/staff | Your shop&#39;s staff and their wages. |
| [**get_spatial_street**](InventoryApi.md#get_spatial_street) | **GET** /v1/spatial/streets/{slug} | A street: every plot and the shop open on each. |
| [**get_spatial_street_founding**](InventoryApi.md#get_spatial_street_founding) | **GET** /v1/spatial/streets/founding | What founding a street costs. |
| [**get_spatial_street_plot_quote**](InventoryApi.md#get_spatial_street_plot_quote) | **GET** /v1/spatial/streets/{slug}/plots/{number}/quote | What a plot costs. |
| [**get_world_pulse**](InventoryApi.md#get_world_pulse) | **GET** /v1/world/pulse | Crossly World&#39;s pulse, aggregated with no people in it: the public world shops that made a sale today (slugs only -- never counts, amounts or buyers), the times the world&#39;s shops passed each sales milestone today (each fires a fireworks show), and what Crossly Cares took in this month against the Commons fountain&#39;s mark. |
| [**get_world_room_funnel**](InventoryApi.md#get_world_room_funnel) | **GET** /v1/world/rooms/{sceneId}/funnel | Your room&#39;s funnel over the last &#x60;days&#x60; (1-35, default 30): visitors (people, once a day), looks, items opened, checkouts started from the room, paid sales and revenueCents. Sales count only lines the room itself put in a cart. |
| [**get_world_shelf**](InventoryApi.md#get_world_shelf) | **GET** /v1/world/shelf/{listingSlug} | Where a Crossly listing sits on a shelf in a public room right now (roomSlug, roomName, itemId), or data:null when it is in no room. |
| [**get_world_skus_cheapest**](InventoryApi.md#get_world_skus_cheapest) | **GET** /v1/world/skus/{skuId}/cheapest | The cheapest copy of a catalogue piece for sale on Crossly now, matched by the catalogue id (listingSlug, priceCents, and the room and item when it stands on a shelf), or data:null. |
| [**list_catalog_matches**](InventoryApi.md#list_catalog_matches) | **GET** /v1/catalog-matches | Pending catalog-match suggestions: inventory items that look like a catalog product, awaiting your confirm. |
| [**list_festivals**](InventoryApi.md#list_festivals) | **GET** /v1/festivals | Live and upcoming Crossly World festivals, soonest first: a weekend when every street wears one decor and the festival quest line (limited pins) counts. meta.live is the festival on now, if any. |
| [**list_game_break_upcoming**](InventoryApi.md#list_game_break_upcoming) | **GET** /v1/games/breaks/upcoming | Pack breaks staged on shop stages in Crossly World, live first then soonest: the break, its shop, start time, spots (taken or not, buyer masked), hits revealed so far, and buyUrl -- the break&#39;s page on crossly.net, the only place a spot is bought (null once every spot has sold). |
| [**list_game_hunt_mine**](InventoryApi.md#list_game_hunt_mine) | **GET** /v1/games/hunts/mine | Your scavenger hunts (spec WD6: made from Branding events, built in Crossly World), newest first: title, place slug, the event it belongs to (eventId), your discount code if it rewards one, whether it is a draft (not yet built and published), live or ended, its coins, and how many people finished. |
| [**list_game_hunts**](InventoryApi.md#list_game_hunts) | **GET** /v1/games/hunts | Scavenger hunts running now in Crossly World shops and pop-up stalls, ending soonest first: title, shop (name and slug -- for a hunt at a stall, the street slug, with stall.bookingId set), how many tokens, what finishing unlocks (\&quot;10% off\&quot; -- never the code), when it ends and how many people have finished. Optional place filters to one shop or street slug. |
| [**list_game_result_mine**](InventoryApi.md#list_game_result_mine) | **GET** /v1/games/results/mine | Your market-game results, newest first: game (price_guess, price_guess_solo, hunt, speed_trade, break_host), the round/hunt/trade/break id, score, whether you won, Bucks prize in cents (0 while prizes are pins only) and detail. meta.unlocks lists the hunt coupons you earned (with their codes); meta.hits the break hits pulled for spots you bought, with the order each ships with. |
| [**list_home_mine_builders**](InventoryApi.md#list_home_mine_builders) | **GET** /v1/homes/mine/builders | Your co-builders: friends you let rearrange your home in the world (move, turn, take out your things, add free furniture; never your bought pieces). Each: userId, name, friends (false once the friendship ended: listed but powerless). |
| [**list_home_of_the_week**](InventoryApi.md#list_home_of_the_week) | **GET** /v1/homes/of-the-week | Home of the week: open homes by how many different people signed their guestbook in the last 7 days, most first. |
| [**list_inventory**](InventoryApi.md#list_inventory) | **GET** /v1/inventory | List inventory items. |
| [**list_inventory_activity**](InventoryApi.md#list_inventory_activity) | **GET** /v1/inventory/{id}/activity | Activity log for an inventory item (created/sold/edited/etc.). |
| [**list_inventory_adjustments**](InventoryApi.md#list_inventory_adjustments) | **GET** /v1/inventory/adjustments | List stock adjustments (the adjustments ledger). |
| [**list_inventory_hold_issues**](InventoryApi.md#list_inventory_hold_issues) | **GET** /v1/inventory/holds/issues | List the stock problems the holds ledger finds. |
| [**list_inventory_holds**](InventoryApi.md#list_inventory_holds) | **GET** /v1/inventory/{id}/holds | List the holds on an inventory item. |
| [**list_inventory_ids**](InventoryApi.md#list_inventory_ids) | **GET** /v1/inventory/ids | Filter inventory → return matching id list. |
| [**list_inventory_reorder**](InventoryApi.md#list_inventory_reorder) | **GET** /v1/inventory/reorder | List items due a restock (at or below their reorder point). |
| [**list_inventory_stock_counts**](InventoryApi.md#list_inventory_stock_counts) | **GET** /v1/inventory/stock-counts | List stock counts. |
| [**list_inventory_units**](InventoryApi.md#list_inventory_units) | **GET** /v1/inventory/{id}/units | List the individually identified units of an inventory item. |
| [**list_job_appraisals**](InventoryApi.md#list_job_appraisals) | **GET** /v1/jobs/appraisals | Open price checks appraisers can answer (Collector level 3+ holding 3+ pieces in the category), newest first, optionally one market category. Each has its bounty; meta.payOn says whether bounties are paid yet. |
| [**list_job_shifts**](InventoryApi.md#list_job_shifts) | **GET** /v1/jobs/shifts | Open shifts on the Crossly World Jobs board, soonest first: shop staff shifts in boutiques and grading-desk helper shifts, each with its window, place and pay. meta.payOn says whether Crossly is paying jobs yet. |
| [**list_locations**](InventoryApi.md#list_locations) | **GET** /v1/locations | List the store&#39;s inventory locations (warehouses, zones, shelves, bins). |
| [**list_main_stage_events**](InventoryApi.md#list_main_stage_events) | **GET** /v1/main-stage/events | Live and upcoming Main Stage events, soonest first: brand launches, creator meetups, talks, live sales and festival shows, each with its window and host lineup. |
| [**list_restock_orders**](InventoryApi.md#list_restock_orders) | **GET** /v1/restock-orders | List restock purchase orders. |
| [**list_spatial_auction_room_lots**](InventoryApi.md#list_spatial_auction_room_lots) | **GET** /v1/spatial/auction/rooms/{sceneId}/lots | The catalogue: every lot in the session this room is hosting. |
| [**list_spatial_auction_rooms**](InventoryApi.md#list_spatial_auction_rooms) | **GET** /v1/spatial/auction/rooms | Rooms of yours that are hosting an auction. |
| [**list_spatial_deed_listings**](InventoryApi.md#list_spatial_deed_listings) | **GET** /v1/spatial/deeds/listings | Plots for resale. |
| [**list_spatial_employee_sessions**](InventoryApi.md#list_spatial_employee_sessions) | **GET** /v1/spatial/employee/sessions | The itemised bill: one row per customer-conversation. |
| [**list_spatial_employee_usage**](InventoryApi.md#list_spatial_employee_usage) | **GET** /v1/spatial/employee/usage | What your shop employees cost over a period, per room. |
| [**list_spatial_moments**](InventoryApi.md#list_spatial_moments) | **GET** /v1/spatial/moments | Your moment emotes, newest first: unbox (a Crossly purchase delivered), slab_flip (a card graded through Crossly Grading), handshake (a trade-table shake settled). Each plays once in a room; playedAt is null until then. ready&#x3D;true lists only the unplayed ones. |
| [**list_spatial_party_wishlist**](InventoryApi.md#list_spatial_party_wishlist) | **GET** /v1/spatial/party/wishlist | Your party&#39;s shared wishlist, newest first: each listing (title, price in cents, image, shop slug while it is live), who added it, and every member&#39;s thumb up or down with the totals. Empty when you are in no party. |
| [**list_spatial_public**](InventoryApi.md#list_spatial_public) | **GET** /v1/spatial/public | Public rooms anyone can walk into. |
| [**list_spatial_public_offers**](InventoryApi.md#list_spatial_public_offers) | **GET** /v1/spatial/public/{slug}/offers | What is for sale in a shared room. |
| [**list_spatial_scene_movements**](InventoryApi.md#list_spatial_scene_movements) | **GET** /v1/spatial/scenes/{id}/movements | Stock movements in a room over a time window. |
| [**list_spatial_scenes**](InventoryApi.md#list_spatial_scenes) | **GET** /v1/spatial/scenes | The rooms this account has. |
| [**list_spatial_shop_addresses**](InventoryApi.md#list_spatial_shop_addresses) | **GET** /v1/spatial/shop/addresses | Your shop&#39;s addresses. |
| [**list_spatial_staffing**](InventoryApi.md#list_spatial_staffing) | **GET** /v1/spatial/staffing | Shops you work in. |
| [**list_spatial_street_mine**](InventoryApi.md#list_spatial_street_mine) | **GET** /v1/spatial/streets/mine | Streets your store holds. |
| [**list_spatial_streets**](InventoryApi.md#list_spatial_streets) | **GET** /v1/spatial/streets | Every street in the world. |
| [**list_world_blocks**](InventoryApi.md#list_world_blocks) | **GET** /v1/world/blocks | The people you blocked in Crossly World, as you saw them (label, never the account behind a pseudonym), oldest first. Blocks are made in a room, on the person. |
| [**list_world_item_search**](InventoryApi.md#list_world_item_search) | **GET** /v1/world/items/search | Find an item on a shelf anywhere in Crossly World: what public rooms have for sale now, by title or catalogue name (q, 2+ characters). Each hit names the room (roomSlug) and the item (itemId); /c/&lt;roomSlug&gt;?item&#x3D;&lt;itemId&gt; opens it there. |
| [**list_world_room_wants**](InventoryApi.md#list_world_room_wants) | **GET** /v1/world/rooms/{sceneId}/wants | Items your room shows but does not sell that visitors said they would buy (\&quot;I&#39;d buy this\&quot;), most wanted first: itemId and how many people. |
| [**search_inventory_units**](InventoryApi.md#search_inventory_units) | **GET** /v1/inventory/units | Search the identified units of your store (serials, IMEIs) across every item. |
| [**update_inventory**](InventoryApi.md#update_inventory) | **PATCH** /v1/inventory/{id} | Update an inventory item (partial). |
| [**update_inventory_assignee**](InventoryApi.md#update_inventory_assignee) | **PATCH** /v1/inventory/assignee | Assign many inventory items to a teammate, round robin across several, or unassign them (null). |
| [**update_inventory_assignee_by_id**](InventoryApi.md#update_inventory_assignee_by_id) | **PATCH** /v1/inventory/{id}/assignee | Assign one inventory item to a teammate, or unassign it (null). |
| [**update_inventory_kit**](InventoryApi.md#update_inventory_kit) | **PUT** /v1/inventory/{id}/kit | Set an inventory kit&#39;s contents. |
| [**update_inventory_label_print_setting**](InventoryApi.md#update_inventory_label_print_setting) | **PUT** /v1/inventory/labels/print-settings | Set the store&#39;s default label template and fields. |
| [**update_location**](InventoryApi.md#update_location) | **PATCH** /v1/locations/{id} | Change an inventory location. |
| [**update_restock_order**](InventoryApi.md#update_restock_order) | **PATCH** /v1/restock-orders/{id} | Update a restock purchase order, send it or close it. |
| [**update_spatial_employee_config**](InventoryApi.md#update_spatial_employee_config) | **PUT** /v1/spatial/employee/config | Create or replace the shop employee in one of your rooms. |
| [**update_spatial_shop_staff_wage**](InventoryApi.md#update_spatial_shop_staff_wage) | **PUT** /v1/spatial/shop/staff/{grantId}/wage | Set a staff member&#39;s weekly wage. |


## create_catalog_match_confirm

> <CreateCatalogMatchConfirmResponse> create_catalog_match_confirm(id)

Confirm a catalog-match suggestion: links the item to the catalog product (sets its market_sku_id), so sold comps and market pricing apply to it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Confirm a catalog-match suggestion: links the item to the catalog product (sets its market_sku_id), so sold comps and market pricing apply to it.
  result = api_instance.create_catalog_match_confirm(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_catalog_match_confirm: #{e}"
end
```

#### Using the create_catalog_match_confirm_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateCatalogMatchConfirmResponse>, Integer, Hash)> create_catalog_match_confirm_with_http_info(id)

```ruby
begin
  # Confirm a catalog-match suggestion: links the item to the catalog product (sets its market_sku_id), so sold comps and market pricing apply to it.
  data, status_code, headers = api_instance.create_catalog_match_confirm_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateCatalogMatchConfirmResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_catalog_match_confirm_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateCatalogMatchConfirmResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_catalog_match_dismiss

> <CreateCatalogMatchConfirmResponse> create_catalog_match_dismiss(id)

Dismiss a catalog-match suggestion. That product is never suggested for this item again.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Dismiss a catalog-match suggestion. That product is never suggested for this item again.
  result = api_instance.create_catalog_match_dismiss(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_catalog_match_dismiss: #{e}"
end
```

#### Using the create_catalog_match_dismiss_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateCatalogMatchConfirmResponse>, Integer, Hash)> create_catalog_match_dismiss_with_http_info(id)

```ruby
begin
  # Dismiss a catalog-match suggestion. That product is never suggested for this item again.
  data, status_code, headers = api_instance.create_catalog_match_dismiss_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateCatalogMatchConfirmResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_catalog_match_dismiss_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateCatalogMatchConfirmResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_inventory

> <CreateInventoryResponse> create_inventory(create_inventory_request)

Create a new inventory item.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_inventory_request = Crossly::CreateInventoryRequest.new({default_title: 'default_title_example'}) # CreateInventoryRequest | 

begin
  # Create a new inventory item.
  result = api_instance.create_inventory(create_inventory_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory: #{e}"
end
```

#### Using the create_inventory_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryResponse>, Integer, Hash)> create_inventory_with_http_info(create_inventory_request)

```ruby
begin
  # Create a new inventory item.
  data, status_code, headers = api_instance.create_inventory_with_http_info(create_inventory_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_inventory_request** | **CreateInventoryRequest** |  |  |

### Return type

**CreateInventoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_adjust

> <CreateInventoryAdjustResponse> create_inventory_adjust(id, create_inventory_adjust_request)

Adjust stock with a reason.

Send `delta` (signed) or `setTo`, and a `reason`: received, recount, damaged, lost, found, written_off, returned, transfer or correction. `note` is kept on the ledger row. `unitIds` (damaged / lost / written_off only) marks those identified units written off; with no delta it removes one per unit. Returns the ledger row (`adjustment`), the new counters and, when the marketplaces were updated, `cascade`. 400 `stock_adjustment_direction` when the reason runs the other way, `stock_adjustment_insufficient` when removing more than is available, `stock_adjustment_noop` for no change, `stock_adjustment_units_invalid` for units that are not on the shelf for this item.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 
create_inventory_adjust_request = Crossly::CreateInventoryAdjustRequest.new({reason: 'lost'}) # CreateInventoryAdjustRequest | 

begin
  # Adjust stock with a reason.
  result = api_instance.create_inventory_adjust(id, create_inventory_adjust_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_adjust: #{e}"
end
```

#### Using the create_inventory_adjust_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryAdjustResponse>, Integer, Hash)> create_inventory_adjust_with_http_info(id, create_inventory_adjust_request)

```ruby
begin
  # Adjust stock with a reason.
  data, status_code, headers = api_instance.create_inventory_adjust_with_http_info(id, create_inventory_adjust_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryAdjustResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_adjust_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_inventory_adjust_request** | **CreateInventoryAdjustRequest** |  |  |

### Return type

**CreateInventoryAdjustResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_bulk_archive

> <CreateInventoryBulkArchiveResponse> create_inventory_bulk_archive(create_sale_bulk_delete_request)

Bulk archive inventory items (soft).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_sale_bulk_delete_request = Crossly::CreateSaleBulkDeleteRequest.new({ids: ['ids_example']}) # CreateSaleBulkDeleteRequest | 

begin
  # Bulk archive inventory items (soft).
  result = api_instance.create_inventory_bulk_archive(create_sale_bulk_delete_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_bulk_archive: #{e}"
end
```

#### Using the create_inventory_bulk_archive_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryBulkArchiveResponse>, Integer, Hash)> create_inventory_bulk_archive_with_http_info(create_sale_bulk_delete_request)

```ruby
begin
  # Bulk archive inventory items (soft).
  data, status_code, headers = api_instance.create_inventory_bulk_archive_with_http_info(create_sale_bulk_delete_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryBulkArchiveResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_bulk_archive_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_sale_bulk_delete_request** | **CreateSaleBulkDeleteRequest** |  |  |

### Return type

**CreateInventoryBulkArchiveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_bulk_delete

> <CreateInventoryBulkDeleteResponse> create_inventory_bulk_delete(create_inventory_bulk_delete_request)

Bulk delete inventory items (delinks listings).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_inventory_bulk_delete_request = Crossly::CreateInventoryBulkDeleteRequest.new({ids: ['ids_example']}) # CreateInventoryBulkDeleteRequest | 

begin
  # Bulk delete inventory items (delinks listings).
  result = api_instance.create_inventory_bulk_delete(create_inventory_bulk_delete_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_bulk_delete: #{e}"
end
```

#### Using the create_inventory_bulk_delete_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryBulkDeleteResponse>, Integer, Hash)> create_inventory_bulk_delete_with_http_info(create_inventory_bulk_delete_request)

```ruby
begin
  # Bulk delete inventory items (delinks listings).
  data, status_code, headers = api_instance.create_inventory_bulk_delete_with_http_info(create_inventory_bulk_delete_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryBulkDeleteResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_bulk_delete_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_inventory_bulk_delete_request** | **CreateInventoryBulkDeleteRequest** |  |  |

### Return type

**CreateInventoryBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_bulk_label

> <CreateInventoryBulkLabelResponse> create_inventory_bulk_label(create_inventory_bulk_label_request)

Bulk add/remove labels on inventory items.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_inventory_bulk_label_request = Crossly::CreateInventoryBulkLabelRequest.new({ids: ['ids_example']}) # CreateInventoryBulkLabelRequest | 

begin
  # Bulk add/remove labels on inventory items.
  result = api_instance.create_inventory_bulk_label(create_inventory_bulk_label_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_bulk_label: #{e}"
end
```

#### Using the create_inventory_bulk_label_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryBulkLabelResponse>, Integer, Hash)> create_inventory_bulk_label_with_http_info(create_inventory_bulk_label_request)

```ruby
begin
  # Bulk add/remove labels on inventory items.
  data, status_code, headers = api_instance.create_inventory_bulk_label_with_http_info(create_inventory_bulk_label_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryBulkLabelResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_bulk_label_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_inventory_bulk_label_request** | **CreateInventoryBulkLabelRequest** |  |  |

### Return type

**CreateInventoryBulkLabelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_bulk_quantity

> <CreateInventoryBulkQuantityResponse> create_inventory_bulk_quantity

Set / add / subtract stock across many items, or set a stock per item; syncs live listings.

Two bodies. {ids, mode: \"set\"|\"increase\"|\"decrease\", value, syncMarketplaces?} applies one value to every id. {mode: \"set\", items: [{id, quantity}], syncMarketplaces?} sets each item to its own quantity (1-5000 items, each id once; a repeated id, more than 5000 items, or a body mixing items with ids/value is a 400 naming both shapes). The value is the AVAILABLE stock (reserved units of open orders are kept). Stock changes at once; live listings are pushed in the background against the returned bulkJobId (anything dropping to 0 is delisted). Response: {affected, skipped, bulkJobId?}: skipped = ids that did not move (already at that number, or not yours). Send an Idempotency-Key to retry safely.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Set / add / subtract stock across many items, or set a stock per item; syncs live listings.
  result = api_instance.create_inventory_bulk_quantity
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_bulk_quantity: #{e}"
end
```

#### Using the create_inventory_bulk_quantity_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryBulkQuantityResponse>, Integer, Hash)> create_inventory_bulk_quantity_with_http_info

```ruby
begin
  # Set / add / subtract stock across many items, or set a stock per item; syncs live listings.
  data, status_code, headers = api_instance.create_inventory_bulk_quantity_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryBulkQuantityResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_bulk_quantity_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateInventoryBulkQuantityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_inventory_bulk_restore

> <CreateInventoryBulkRestoreResponse> create_inventory_bulk_restore(create_sale_bulk_delete_request)

Restore archived inventory items (status returns to active, or sold_out when no stock).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_sale_bulk_delete_request = Crossly::CreateSaleBulkDeleteRequest.new({ids: ['ids_example']}) # CreateSaleBulkDeleteRequest | 

begin
  # Restore archived inventory items (status returns to active, or sold_out when no stock).
  result = api_instance.create_inventory_bulk_restore(create_sale_bulk_delete_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_bulk_restore: #{e}"
end
```

#### Using the create_inventory_bulk_restore_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryBulkRestoreResponse>, Integer, Hash)> create_inventory_bulk_restore_with_http_info(create_sale_bulk_delete_request)

```ruby
begin
  # Restore archived inventory items (status returns to active, or sold_out when no stock).
  data, status_code, headers = api_instance.create_inventory_bulk_restore_with_http_info(create_sale_bulk_delete_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryBulkRestoreResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_bulk_restore_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_sale_bulk_delete_request** | **CreateSaleBulkDeleteRequest** |  |  |

### Return type

**CreateInventoryBulkRestoreResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_catalog_match_refresh

> <CreateInventoryCatalogMatchRefreshResponse> create_inventory_catalog_match_refresh(id)

Run catalog matching for one item now. An identifier (UPC, style code, catalogue number) that resolves to exactly one product links it; otherwise likely products are returned as suggestions to confirm.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Run catalog matching for one item now. An identifier (UPC, style code, catalogue number) that resolves to exactly one product links it; otherwise likely products are returned as suggestions to confirm.
  result = api_instance.create_inventory_catalog_match_refresh(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_catalog_match_refresh: #{e}"
end
```

#### Using the create_inventory_catalog_match_refresh_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryCatalogMatchRefreshResponse>, Integer, Hash)> create_inventory_catalog_match_refresh_with_http_info(id)

```ruby
begin
  # Run catalog matching for one item now. An identifier (UPC, style code, catalogue number) that resolves to exactly one product links it; otherwise likely products are returned as suggestions to confirm.
  data, status_code, headers = api_instance.create_inventory_catalog_match_refresh_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryCatalogMatchRefreshResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_catalog_match_refresh_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateInventoryCatalogMatchRefreshResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_inventory_csv_export

> String create_inventory_csv_export(opts)

Export inventory as CSV. Round-trips back through csv/import.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  create_inventory_csv_export_request: Crossly::CreateInventoryCsvExportRequest.new # CreateInventoryCsvExportRequest | 
}

begin
  # Export inventory as CSV. Round-trips back through csv/import.
  result = api_instance.create_inventory_csv_export(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_csv_export: #{e}"
end
```

#### Using the create_inventory_csv_export_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> create_inventory_csv_export_with_http_info(opts)

```ruby
begin
  # Export inventory as CSV. Round-trips back through csv/import.
  data, status_code, headers = api_instance.create_inventory_csv_export_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_csv_export_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_inventory_csv_export_request** | **CreateInventoryCsvExportRequest** |  | [optional] |

### Return type

**String**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: text/csv, application/json


## create_inventory_csv_import

> <CreateInventoryCsvImportResponse> create_inventory_csv_import(create_inventory_csv_import_request)

Import a CSV. Rows whose sku matches an existing item update it; others are added. Pass dryRun to preview.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_inventory_csv_import_request = Crossly::CreateInventoryCsvImportRequest.new({csv: 'csv_example'}) # CreateInventoryCsvImportRequest | 

begin
  # Import a CSV. Rows whose sku matches an existing item update it; others are added. Pass dryRun to preview.
  result = api_instance.create_inventory_csv_import(create_inventory_csv_import_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_csv_import: #{e}"
end
```

#### Using the create_inventory_csv_import_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryCsvImportResponse>, Integer, Hash)> create_inventory_csv_import_with_http_info(create_inventory_csv_import_request)

```ruby
begin
  # Import a CSV. Rows whose sku matches an existing item update it; others are added. Pass dryRun to preview.
  data, status_code, headers = api_instance.create_inventory_csv_import_with_http_info(create_inventory_csv_import_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryCsvImportResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_csv_import_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_inventory_csv_import_request** | **CreateInventoryCsvImportRequest** |  |  |

### Return type

**CreateInventoryCsvImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_hold_release

> <CreateInventoryHoldReleaseResponse> create_inventory_hold_release(hold_id, opts)

Release an inventory hold.

Ends a hold now and puts its units back on sale. 404 for a hold that is not yours; 409 `hold_already_released` for one that already ended (released, converted to an order or expired).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
hold_id = 'hold_id_example' # String | 
opts = {
  create_inventory_hold_release_request: Crossly::CreateInventoryHoldReleaseRequest.new # CreateInventoryHoldReleaseRequest | 
}

begin
  # Release an inventory hold.
  result = api_instance.create_inventory_hold_release(hold_id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_hold_release: #{e}"
end
```

#### Using the create_inventory_hold_release_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryHoldReleaseResponse>, Integer, Hash)> create_inventory_hold_release_with_http_info(hold_id, opts)

```ruby
begin
  # Release an inventory hold.
  data, status_code, headers = api_instance.create_inventory_hold_release_with_http_info(hold_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryHoldReleaseResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_hold_release_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **hold_id** | **String** |  |  |
| **create_inventory_hold_release_request** | **CreateInventoryHoldReleaseRequest** |  | [optional] |

### Return type

**CreateInventoryHoldReleaseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_label_print

> <CreateInventoryLabelPrintResponse> create_inventory_label_print(opts)

Print inventory labels: SKU / QR labels for items, or bin labels for locations.

Send `itemIds` OR `locationIds` (up to 500), optionally `template`, `fields` and `copies` (1-10); a missing template or field list is the store's default. Every label carries a QR of the item's (or location's) Crossly page, and a Code 128 barcode of its SKU (location code) where the template has one. Sent to your print station (the Crossly desktop app includes one) when it is online and prints the size: `{ mode: \"agent\", jobId, pdfUrl }`; otherwise, or with `pdfOnly`, `{ mode: \"pdf\", url, reason }`, a signed PDF link valid 10 minutes. Templates: `sku_qr_2x1` (2 × 1 in roll, QR + text), `sku_barcode_2x1` (2 × 1 in roll, Code 128 of the SKU), `bin_4x6` (4 × 6 in: code large, QR, barcode), `avery_5160` (Letter sheet of 30). Fields: `title`, `sku`, `price`, `location`, `size`. 404 when an id is not yours.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  create_inventory_label_print_request: Crossly::CreateInventoryLabelPrintRequest.new # CreateInventoryLabelPrintRequest | 
}

begin
  # Print inventory labels: SKU / QR labels for items, or bin labels for locations.
  result = api_instance.create_inventory_label_print(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_label_print: #{e}"
end
```

#### Using the create_inventory_label_print_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryLabelPrintResponse>, Integer, Hash)> create_inventory_label_print_with_http_info(opts)

```ruby
begin
  # Print inventory labels: SKU / QR labels for items, or bin labels for locations.
  data, status_code, headers = api_instance.create_inventory_label_print_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryLabelPrintResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_label_print_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_inventory_label_print_request** | **CreateInventoryLabelPrintRequest** |  | [optional] |

### Return type

**CreateInventoryLabelPrintResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_label_rename

> <UpdatedResponse> create_inventory_label_rename(create_listing_tag_rename_request)

Rename a label across every inventory item.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_listing_tag_rename_request = Crossly::CreateListingTagRenameRequest.new({from: 'from_example', to: 'to_example'}) # CreateListingTagRenameRequest | 

begin
  # Rename a label across every inventory item.
  result = api_instance.create_inventory_label_rename(create_listing_tag_rename_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_label_rename: #{e}"
end
```

#### Using the create_inventory_label_rename_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdatedResponse>, Integer, Hash)> create_inventory_label_rename_with_http_info(create_listing_tag_rename_request)

```ruby
begin
  # Rename a label across every inventory item.
  data, status_code, headers = api_instance.create_inventory_label_rename_with_http_info(create_listing_tag_rename_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdatedResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_label_rename_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_listing_tag_rename_request** | **CreateListingTagRenameRequest** |  |  |

### Return type

**UpdatedResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_merge

> <CreateInventoryMergeResponse> create_inventory_merge(create_inventory_merge_request)

Merge inventory items that are the same physical item into one (stock is not summed).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_inventory_merge_request = Crossly::CreateInventoryMergeRequest.new({keep_item_id: 'keep_item_id_example', merge_item_ids: ['merge_item_ids_example']}) # CreateInventoryMergeRequest | 

begin
  # Merge inventory items that are the same physical item into one (stock is not summed).
  result = api_instance.create_inventory_merge(create_inventory_merge_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_merge: #{e}"
end
```

#### Using the create_inventory_merge_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryMergeResponse>, Integer, Hash)> create_inventory_merge_with_http_info(create_inventory_merge_request)

```ruby
begin
  # Merge inventory items that are the same physical item into one (stock is not summed).
  data, status_code, headers = api_instance.create_inventory_merge_with_http_info(create_inventory_merge_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryMergeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_merge_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_inventory_merge_request** | **CreateInventoryMergeRequest** |  |  |

### Return type

**CreateInventoryMergeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_move

> <CreateInventoryMoveResponse> create_inventory_move(create_inventory_move_request)

Move inventory items to a location.

Sets each item's location and its storage bin to the location's code; identified units that sat with the item move too. `unitIds` places single units (copies kept in another bin). `locationId: null` clears the location. Ids that are not yours come back in `skipped`. At most 500 of each.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_inventory_move_request = Crossly::CreateInventoryMoveRequest.new({location_id: 'location_id_example'}) # CreateInventoryMoveRequest | 

begin
  # Move inventory items to a location.
  result = api_instance.create_inventory_move(create_inventory_move_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_move: #{e}"
end
```

#### Using the create_inventory_move_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryMoveResponse>, Integer, Hash)> create_inventory_move_with_http_info(create_inventory_move_request)

```ruby
begin
  # Move inventory items to a location.
  data, status_code, headers = api_instance.create_inventory_move_with_http_info(create_inventory_move_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryMoveResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_move_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_inventory_move_request** | **CreateInventoryMoveRequest** |  |  |

### Return type

**CreateInventoryMoveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_stock_count_apply

> <CreateInventoryStockCountApplyResponse> create_inventory_stock_count_apply(id, opts)

Apply a stock count as a recount.

Moves each counted item by counted minus expected and closes the count (`applied`). `summary` says how many items moved, units added and removed, and units marked lost. 404 for a count that is not yours; 409 `stock_count_closed` for one already applied or cancelled.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 
opts = {
  create_inventory_stock_count_apply_request: Crossly::CreateInventoryStockCountApplyRequest.new # CreateInventoryStockCountApplyRequest | 
}

begin
  # Apply a stock count as a recount.
  result = api_instance.create_inventory_stock_count_apply(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_stock_count_apply: #{e}"
end
```

#### Using the create_inventory_stock_count_apply_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryStockCountApplyResponse>, Integer, Hash)> create_inventory_stock_count_apply_with_http_info(id, opts)

```ruby
begin
  # Apply a stock count as a recount.
  data, status_code, headers = api_instance.create_inventory_stock_count_apply_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryStockCountApplyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_stock_count_apply_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_inventory_stock_count_apply_request** | **CreateInventoryStockCountApplyRequest** |  | [optional] |

### Return type

**CreateInventoryStockCountApplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_unit_identifier

> <CreateInventoryUnitIdentifierResponse> create_inventory_unit_identifier(id, create_inventory_unit_identifier_request)

Record a serial, IMEI, or licence key against an inventory item.

Creates the unit lazily if no `unitId` is given. Recording BEFORE the item sells is what makes the identifier usable as evidence on a return — one first recorded after a dispute opens is graded `weak` and says so.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 
create_inventory_unit_identifier_request = Crossly::CreateInventoryUnitIdentifierRequest.new({value: 'value_example'}) # CreateInventoryUnitIdentifierRequest | 

begin
  # Record a serial, IMEI, or licence key against an inventory item.
  result = api_instance.create_inventory_unit_identifier(id, create_inventory_unit_identifier_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_unit_identifier: #{e}"
end
```

#### Using the create_inventory_unit_identifier_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryUnitIdentifierResponse>, Integer, Hash)> create_inventory_unit_identifier_with_http_info(id, create_inventory_unit_identifier_request)

```ruby
begin
  # Record a serial, IMEI, or licence key against an inventory item.
  data, status_code, headers = api_instance.create_inventory_unit_identifier_with_http_info(id, create_inventory_unit_identifier_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryUnitIdentifierResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_unit_identifier_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_inventory_unit_identifier_request** | **CreateInventoryUnitIdentifierRequest** |  |  |

### Return type

**CreateInventoryUnitIdentifierResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_inventory_unit_lookup

> <CreateInventoryUnitLookupResponse> create_inventory_unit_lookup(create_inventory_unit_lookup_request)

Find a unit by identifier, or by any scanned code.

\"Have I ever seen this serial?\" — for when something arrives back and nobody knows which order it belongs to. Scoped to the caller, so it can never be used to probe another seller's stock. Send { namespace, value } for one namespace, or { code } with whatever a scanner read: a product passport code or passport URL, else an identifier in any namespace; the code form answers with the unit's status, order, serial and passport code.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_inventory_unit_lookup_request = Crossly::CreateInventoryUnitLookupRequest.new # CreateInventoryUnitLookupRequest | 

begin
  # Find a unit by identifier, or by any scanned code.
  result = api_instance.create_inventory_unit_lookup(create_inventory_unit_lookup_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_unit_lookup: #{e}"
end
```

#### Using the create_inventory_unit_lookup_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryUnitLookupResponse>, Integer, Hash)> create_inventory_unit_lookup_with_http_info(create_inventory_unit_lookup_request)

```ruby
begin
  # Find a unit by identifier, or by any scanned code.
  data, status_code, headers = api_instance.create_inventory_unit_lookup_with_http_info(create_inventory_unit_lookup_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryUnitLookupResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_inventory_unit_lookup_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_inventory_unit_lookup_request** | **CreateInventoryUnitLookupRequest** |  |  |

### Return type

**CreateInventoryUnitLookupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_location

> <LocationResponse> create_location(create_location_request)

Create an inventory location.

`code` is what is printed on the shelf (A-3), unique among its live siblings (409 `location_code_taken`). `parentId` nests it (null = a root); `kind` defaults to one level below its parent (warehouse › zone › shelf › bin). `capacity` = units it holds at most. Trees nest at most 6 deep.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_location_request = Crossly::CreateLocationRequest.new({code: 'code_example'}) # CreateLocationRequest | 

begin
  # Create an inventory location.
  result = api_instance.create_location(create_location_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_location: #{e}"
end
```

#### Using the create_location_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LocationResponse>, Integer, Hash)> create_location_with_http_info(create_location_request)

```ruby
begin
  # Create an inventory location.
  data, status_code, headers = api_instance.create_location_with_http_info(create_location_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LocationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_location_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_location_request** | **CreateLocationRequest** |  |  |

### Return type

**LocationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_restock_order

> <CreateRestockOrderResponse> create_restock_order(create_restock_order_request)

Create a restock purchase order.

A supplier, `lines` (each an existing `inventoryItemId` or a `newItem` { title, sku }, with `qty` and `unitCostCents`), optional `shippingCents` (split over the lines by value into the landed cost), `reference`, `expectedAt` and `note`. `status: ordered` creates it already sent; default `draft`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
create_restock_order_request = Crossly::CreateRestockOrderRequest.new({lines: [Crossly::CreateRestockOrderRequestLines.new({qty: 3.56, unit_cost_cents: 3.56})], supplier_name: 'supplier_name_example'}) # CreateRestockOrderRequest | 

begin
  # Create a restock purchase order.
  result = api_instance.create_restock_order(create_restock_order_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_restock_order: #{e}"
end
```

#### Using the create_restock_order_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateRestockOrderResponse>, Integer, Hash)> create_restock_order_with_http_info(create_restock_order_request)

```ruby
begin
  # Create a restock purchase order.
  data, status_code, headers = api_instance.create_restock_order_with_http_info(create_restock_order_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateRestockOrderResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_restock_order_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_restock_order_request** | **CreateRestockOrderRequest** |  |  |

### Return type

**CreateRestockOrderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_restock_order_pay_with_funding

> <CreateRestockOrderPayWithFundingResponse> create_restock_order_pay_with_funding(id, create_restock_order_pay_with_funding_request)

Pay a restock purchase order with Crossly Funding.

Draws the order total on the Crossly Funding line at `acceptedAprBps` (the APR from POST /v1/funding/draws/quote; a rate that moved is a 409). A supplier with a Crossly account is paid through the spend controls as an approved supplier (the draw may wait for approval: see `draw.stage`); any other supplier needs `invoiceRef` or `invoiceUrl`. One draw per order (409 `restock_order_already_paid`).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 
create_restock_order_pay_with_funding_request = Crossly::CreateRestockOrderPayWithFundingRequest.new({accepted_apr_bps: 3.56}) # CreateRestockOrderPayWithFundingRequest | 

begin
  # Pay a restock purchase order with Crossly Funding.
  result = api_instance.create_restock_order_pay_with_funding(id, create_restock_order_pay_with_funding_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_restock_order_pay_with_funding: #{e}"
end
```

#### Using the create_restock_order_pay_with_funding_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateRestockOrderPayWithFundingResponse>, Integer, Hash)> create_restock_order_pay_with_funding_with_http_info(id, create_restock_order_pay_with_funding_request)

```ruby
begin
  # Pay a restock purchase order with Crossly Funding.
  data, status_code, headers = api_instance.create_restock_order_pay_with_funding_with_http_info(id, create_restock_order_pay_with_funding_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateRestockOrderPayWithFundingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_restock_order_pay_with_funding_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_restock_order_pay_with_funding_request** | **CreateRestockOrderPayWithFundingRequest** |  |  |

### Return type

**CreateRestockOrderPayWithFundingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_restock_order_receive

> <CreateRestockOrderReceiveResponse> create_restock_order_receive(id, create_restock_order_receive_request)

Receive units of a restock purchase order into stock.

`lines: [{ lineId, qty }]`, never more than a line still has due (400 `restock_order_receive_invalid`). Units come into Available, a new-item line creates its item, each item's cost moves to the weighted average with the landed unit cost, and the receipt posts to Books as an Inventory purchases expense (`booksPosted`). The order is `received` once nothing is due.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 
create_restock_order_receive_request = Crossly::CreateRestockOrderReceiveRequest.new({lines: [Crossly::CreateRestockOrderReceiveRequestLines.new({line_id: 'line_id_example', qty: 3.56})]}) # CreateRestockOrderReceiveRequest | 

begin
  # Receive units of a restock purchase order into stock.
  result = api_instance.create_restock_order_receive(id, create_restock_order_receive_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_restock_order_receive: #{e}"
end
```

#### Using the create_restock_order_receive_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateRestockOrderReceiveResponse>, Integer, Hash)> create_restock_order_receive_with_http_info(id, create_restock_order_receive_request)

```ruby
begin
  # Receive units of a restock purchase order into stock.
  data, status_code, headers = api_instance.create_restock_order_receive_with_http_info(id, create_restock_order_receive_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateRestockOrderReceiveResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_restock_order_receive_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **create_restock_order_receive_request** | **CreateRestockOrderReceiveRequest** |  |  |

### Return type

**CreateRestockOrderReceiveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_spatial_property_deed_lease

> <CreateSpatialPropertyDeedLeaseResponse> create_spatial_property_deed_lease(id)

Offer your plot for lease.

Body `{ rentWeeklyCents }` ($1-$5,000). The plot must be vacant and its maintenance current. Terms freeze when a tenant accepts.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Offer your plot for lease.
  result = api_instance.create_spatial_property_deed_lease(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_deed_lease: #{e}"
end
```

#### Using the create_spatial_property_deed_lease_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSpatialPropertyDeedLeaseResponse>, Integer, Hash)> create_spatial_property_deed_lease_with_http_info(id)

```ruby
begin
  # Offer your plot for lease.
  data, status_code, headers = api_instance.create_spatial_property_deed_lease_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSpatialPropertyDeedLeaseResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_deed_lease_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateSpatialPropertyDeedLeaseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_property_deed_list

> <CreateSpatialPropertyDeedListResponse> create_spatial_property_deed_list(id)

List your plot for resale.

Body `{ priceCents }` ($1-$100,000). The deed's maintenance must be current. A lease on it carries on with the buyer.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # List your plot for resale.
  result = api_instance.create_spatial_property_deed_list(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_deed_list: #{e}"
end
```

#### Using the create_spatial_property_deed_list_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSpatialPropertyDeedListResponse>, Integer, Hash)> create_spatial_property_deed_list_with_http_info(id)

```ruby
begin
  # List your plot for resale.
  data, status_code, headers = api_instance.create_spatial_property_deed_list_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSpatialPropertyDeedListResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_deed_list_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateSpatialPropertyDeedListResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_property_deed_maintenance

> <CreateSpatialPropertyDeedMaintenanceResponse> create_spatial_property_deed_maintenance(id)

Pay a plot's maintenance forward.

Body `{ weeks }` (1-12). Extends `paidThrough` from the later of now and the current date.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Pay a plot's maintenance forward.
  result = api_instance.create_spatial_property_deed_maintenance(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_deed_maintenance: #{e}"
end
```

#### Using the create_spatial_property_deed_maintenance_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSpatialPropertyDeedMaintenanceResponse>, Integer, Hash)> create_spatial_property_deed_maintenance_with_http_info(id)

```ruby
begin
  # Pay a plot's maintenance forward.
  data, status_code, headers = api_instance.create_spatial_property_deed_maintenance_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSpatialPropertyDeedMaintenanceResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_deed_maintenance_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateSpatialPropertyDeedMaintenanceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_property_lease_accept

> <CreateWorldMarketPlotRentResponse> create_spatial_property_lease_accept(id)

Take a plot on lease.

Pays the first week to the owner from your EARNED CBX and moves your (public) shop onto the plot.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Take a plot on lease.
  result = api_instance.create_spatial_property_lease_accept(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_lease_accept: #{e}"
end
```

#### Using the create_spatial_property_lease_accept_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateWorldMarketPlotRentResponse>, Integer, Hash)> create_spatial_property_lease_accept_with_http_info(id)

```ruby
begin
  # Take a plot on lease.
  data, status_code, headers = api_instance.create_spatial_property_lease_accept_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateWorldMarketPlotRentResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_lease_accept_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateWorldMarketPlotRentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_property_lease_end

> <CreateSpatialPropertyLeaseEndResponse> create_spatial_property_lease_end(id)

End a lease (owner or tenant).

The tenant's showroom leaves the plot.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # End a lease (owner or tenant).
  result = api_instance.create_spatial_property_lease_end(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_lease_end: #{e}"
end
```

#### Using the create_spatial_property_lease_end_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSpatialPropertyLeaseEndResponse>, Integer, Hash)> create_spatial_property_lease_end_with_http_info(id)

```ruby
begin
  # End a lease (owner or tenant).
  data, status_code, headers = api_instance.create_spatial_property_lease_end_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSpatialPropertyLeaseEndResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_lease_end_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateSpatialPropertyLeaseEndResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_property_lease_rent

> <CreateSpatialPropertyLeaseRentResponse> create_spatial_property_lease_rent(id)

Pay rent forward.

Body `{ weeks }` (1-12). While the owner's deed is delinquent rent is WAIVED (`waived: true`), never collected.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Pay rent forward.
  result = api_instance.create_spatial_property_lease_rent(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_lease_rent: #{e}"
end
```

#### Using the create_spatial_property_lease_rent_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSpatialPropertyLeaseRentResponse>, Integer, Hash)> create_spatial_property_lease_rent_with_http_info(id)

```ruby
begin
  # Pay rent forward.
  data, status_code, headers = api_instance.create_spatial_property_lease_rent_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSpatialPropertyLeaseRentResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_lease_rent_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateSpatialPropertyLeaseRentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_property_listing_buy

> <CreateSpatialPropertyListingBuyResponse> create_spatial_property_listing_buy(id)

Buy a plot on the resale market, in CBX.

Pays the asking price from your EARNED CBX to the seller (Crossly takes the 2% skim). The deed, its maintenance clock and any lease pass to you; your shop moves onto the plot if it is vacant. 409 if it has just sold.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Buy a plot on the resale market, in CBX.
  result = api_instance.create_spatial_property_listing_buy(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_listing_buy: #{e}"
end
```

#### Using the create_spatial_property_listing_buy_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSpatialPropertyListingBuyResponse>, Integer, Hash)> create_spatial_property_listing_buy_with_http_info(id)

```ruby
begin
  # Buy a plot on the resale market, in CBX.
  data, status_code, headers = api_instance.create_spatial_property_listing_buy_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSpatialPropertyListingBuyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_listing_buy_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateSpatialPropertyListingBuyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_property_listing_cancel

> <DeleteWorldJobShiftResponse> create_spatial_property_listing_cancel(id)

Take your plot off the market.

Only a listing nobody is buying right now.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Take your plot off the market.
  result = api_instance.create_spatial_property_listing_cancel(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_listing_cancel: #{e}"
end
```

#### Using the create_spatial_property_listing_cancel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteWorldJobShiftResponse>, Integer, Hash)> create_spatial_property_listing_cancel_with_http_info(id)

```ruby
begin
  # Take your plot off the market.
  data, status_code, headers = api_instance.create_spatial_property_listing_cancel_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteWorldJobShiftResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_property_listing_cancel_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DeleteWorldJobShiftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_shop_staff_pay

> <CreateSpatialShopStaffPayResponse> create_spatial_shop_staff_pay(grant_id)

Pay a staff member's wage forward.

Body `{ weeks }` (1-4). Paid from your EARNED CBX to theirs. 403 while paying staff is not open.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
grant_id = 'grant_id_example' # String | 

begin
  # Pay a staff member's wage forward.
  result = api_instance.create_spatial_shop_staff_pay(grant_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_shop_staff_pay: #{e}"
end
```

#### Using the create_spatial_shop_staff_pay_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSpatialShopStaffPayResponse>, Integer, Hash)> create_spatial_shop_staff_pay_with_http_info(grant_id)

```ruby
begin
  # Pay a staff member's wage forward.
  data, status_code, headers = api_instance.create_spatial_shop_staff_pay_with_http_info(grant_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSpatialShopStaffPayResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_shop_staff_pay_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **grant_id** | **String** |  |  |

### Return type

**CreateSpatialShopStaffPayResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_street_claim

> <CreateSpatialStreetClaimResponse> create_spatial_street_claim(slug)

Put your shop on a street.

Seats your shop on the lowest vacant plot of an OPEN street and returns its `index` and `address`; calling it again returns the plot you already have. Your shop must be public (400 otherwise). A street that takes shops by application or invitation answers 400; a full street you do not own answers 409. Main Street grows instead of filling.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
slug = 'slug_example' # String | 

begin
  # Put your shop on a street.
  result = api_instance.create_spatial_street_claim(slug)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_street_claim: #{e}"
end
```

#### Using the create_spatial_street_claim_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSpatialStreetClaimResponse>, Integer, Hash)> create_spatial_street_claim_with_http_info(slug)

```ruby
begin
  # Put your shop on a street.
  data, status_code, headers = api_instance.create_spatial_street_claim_with_http_info(slug)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSpatialStreetClaimResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_street_claim_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **slug** | **String** |  |  |

### Return type

**CreateSpatialStreetClaimResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_street_owned_upkeep

> <CreateSpatialStreetOwnedUpkeepResponse> create_spatial_street_owned_upkeep(id)

Pay a street's upkeep forward.

Body `{ weeks }` (1-12). Extends `paidThrough` from the later of now and the current date.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Pay a street's upkeep forward.
  result = api_instance.create_spatial_street_owned_upkeep(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_street_owned_upkeep: #{e}"
end
```

#### Using the create_spatial_street_owned_upkeep_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSpatialStreetOwnedUpkeepResponse>, Integer, Hash)> create_spatial_street_owned_upkeep_with_http_info(id)

```ruby
begin
  # Pay a street's upkeep forward.
  data, status_code, headers = api_instance.create_spatial_street_owned_upkeep_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSpatialStreetOwnedUpkeepResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_street_owned_upkeep_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**CreateSpatialStreetOwnedUpkeepResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_street_plot_buy

> <CreateSpatialStreetPlotBuyResponse> create_spatial_street_plot_buy(slug, number)

Buy a vacant plot from Crossly, in CBX.

Pays the quoted price from your EARNED CBX at spot and moves your shop onto the plot. Includes the first weeks of maintenance. 409 if the plot is taken or was just bought; 403 while property is not open.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
slug = 'slug_example' # String | 
number = 'number_example' # String | 

begin
  # Buy a vacant plot from Crossly, in CBX.
  result = api_instance.create_spatial_street_plot_buy(slug, number)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_street_plot_buy: #{e}"
end
```

#### Using the create_spatial_street_plot_buy_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSpatialStreetPlotBuyResponse>, Integer, Hash)> create_spatial_street_plot_buy_with_http_info(slug, number)

```ruby
begin
  # Buy a vacant plot from Crossly, in CBX.
  data, status_code, headers = api_instance.create_spatial_street_plot_buy_with_http_info(slug, number)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSpatialStreetPlotBuyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_street_plot_buy_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **slug** | **String** |  |  |
| **number** | **String** |  |  |

### Return type

**CreateSpatialStreetPlotBuyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_street_request

> <SpatialStreetResponse> create_spatial_street_request

Ask to found a street.

Body `{ name, slug?, admission? }`. Free: the name (3-32 letters, numbers, spaces and ' & . -) and its web address (derived from the name when omitted) are held for Crossly's review. Crossly's own streets and room addresses are never available. You need a public shop, and hold one street at most. 409 when the address is taken or you already hold one.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Ask to found a street.
  result = api_instance.create_spatial_street_request
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_street_request: #{e}"
end
```

#### Using the create_spatial_street_request_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SpatialStreetResponse>, Integer, Hash)> create_spatial_street_request_with_http_info

```ruby
begin
  # Ask to found a street.
  data, status_code, headers = api_instance.create_spatial_street_request_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SpatialStreetResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_street_request_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**SpatialStreetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_spatial_street_request_found

> <SpatialStreetResponse> create_spatial_street_request_found(id)

Found an approved street, in CBX.

Pays the founding premium from your EARNED CBX at spot and opens the street: its plots exist, the first weeks of upkeep are included, and your shop stands on it. 403 \"CBX opens at mint\" until the token is live; 409 before approval.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Found an approved street, in CBX.
  result = api_instance.create_spatial_street_request_found(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_street_request_found: #{e}"
end
```

#### Using the create_spatial_street_request_found_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SpatialStreetResponse>, Integer, Hash)> create_spatial_street_request_found_with_http_info(id)

```ruby
begin
  # Found an approved street, in CBX.
  data, status_code, headers = api_instance.create_spatial_street_request_found_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SpatialStreetResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->create_spatial_street_request_found_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**SpatialStreetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_inventory

> <OkResponse> delete_inventory(id)

Soft-archive an inventory item.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Soft-archive an inventory item.
  result = api_instance.delete_inventory(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->delete_inventory: #{e}"
end
```

#### Using the delete_inventory_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OkResponse>, Integer, Hash)> delete_inventory_with_http_info(id)

```ruby
begin
  # Soft-archive an inventory item.
  data, status_code, headers = api_instance.delete_inventory_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OkResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->delete_inventory_with_http_info: #{e}"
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


## delete_location

> <LocationResponse> delete_location(id)

Archive an inventory location.

Hides it from pickers; its history stays. 409 `location_not_empty` while items, units or live child locations are in it: move them first.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Archive an inventory location.
  result = api_instance.delete_location(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->delete_location: #{e}"
end
```

#### Using the delete_location_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LocationResponse>, Integer, Hash)> delete_location_with_http_info(id)

```ruby
begin
  # Archive an inventory location.
  data, status_code, headers = api_instance.delete_location_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LocationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->delete_location_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**LocationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_restock_order

> <DeleteWorldOutfitResponse> delete_restock_order(id)

Delete a draft restock purchase order.

A sent order is closed instead (409 `restock_order_locked`).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Delete a draft restock purchase order.
  result = api_instance.delete_restock_order(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->delete_restock_order: #{e}"
end
```

#### Using the delete_restock_order_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeleteWorldOutfitResponse>, Integer, Hash)> delete_restock_order_with_http_info(id)

```ruby
begin
  # Delete a draft restock purchase order.
  data, status_code, headers = api_instance.delete_restock_order_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeleteWorldOutfitResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->delete_restock_order_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**DeleteWorldOutfitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_spatial_street_plot

> <CreateWorldCrewLeaveResponse> delete_spatial_street_plot(slug)

Take your shop off a street.

The plot goes vacant and its address may be taken by another shop. `left: false` when your shop was not on it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
slug = 'slug_example' # String | 

begin
  # Take your shop off a street.
  result = api_instance.delete_spatial_street_plot(slug)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->delete_spatial_street_plot: #{e}"
end
```

#### Using the delete_spatial_street_plot_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateWorldCrewLeaveResponse>, Integer, Hash)> delete_spatial_street_plot_with_http_info(slug)

```ruby
begin
  # Take your shop off a street.
  data, status_code, headers = api_instance.delete_spatial_street_plot_with_http_info(slug)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateWorldCrewLeaveResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->delete_spatial_street_plot_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **slug** | **String** |  |  |

### Return type

**CreateWorldCrewLeaveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_game_event_summary

> <GetGameEventSummaryResponse> get_game_event_summary(event_id)

The results of one of your metaverse events (a Branding event of type scavenger_hunt or pack_break): for a hunt -- status, place, coins and clues, players, finishers, winners (place, masked name, when) and the rewards paid or failed per kind; for a pack break -- status, whether it is live on the stage, spots, spots sold and hits revealed. 404 for an event that is not a World event of yours.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
event_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # The results of one of your metaverse events (a Branding event of type scavenger_hunt or pack_break): for a hunt -- status, place, coins and clues, players, finishers, winners (place, masked name, when) and the rewards paid or failed per kind; for a pack break -- status, whether it is live on the stage, spots, spots sold and hits revealed. 404 for an event that is not a World event of yours.
  result = api_instance.get_game_event_summary(event_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_game_event_summary: #{e}"
end
```

#### Using the get_game_event_summary_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetGameEventSummaryResponse>, Integer, Hash)> get_game_event_summary_with_http_info(event_id)

```ruby
begin
  # The results of one of your metaverse events (a Branding event of type scavenger_hunt or pack_break): for a hunt -- status, place, coins and clues, players, finishers, winners (place, masked name, when) and the rewards paid or failed per kind; for a pack break -- status, whether it is live on the stage, spots, spots sold and hits revealed. 404 for an event that is not a World event of yours.
  data, status_code, headers = api_instance.get_game_event_summary_with_http_info(event_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetGameEventSummaryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_game_event_summary_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **event_id** | **String** |  |  |

### Return type

**GetGameEventSummaryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_game_hunt_build

> <GetGameHuntBuildResponse> get_game_hunt_build(id)

One of your scavenger hunts as the in-world builder sees it: place, rules (days, time limit, hints, winners, ordered), rewards, the build document (coins and clue signs with positions), what still blocks publishing, and buildLink -- the Worlds app link that opens the builder. Read-only: coins are placed in the World.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # One of your scavenger hunts as the in-world builder sees it: place, rules (days, time limit, hints, winners, ordered), rewards, the build document (coins and clue signs with positions), what still blocks publishing, and buildLink -- the Worlds app link that opens the builder. Read-only: coins are placed in the World.
  result = api_instance.get_game_hunt_build(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_game_hunt_build: #{e}"
end
```

#### Using the get_game_hunt_build_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetGameHuntBuildResponse>, Integer, Hash)> get_game_hunt_build_with_http_info(id)

```ruby
begin
  # One of your scavenger hunts as the in-world builder sees it: place, rules (days, time limit, hints, winners, ordered), rewards, the build document (coins and clue signs with positions), what still blocks publishing, and buildLink -- the Worlds app link that opens the builder. Read-only: coins are placed in the World.
  data, status_code, headers = api_instance.get_game_hunt_build_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetGameHuntBuildResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_game_hunt_build_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetGameHuntBuildResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_game_leaderboard

> <GetGameLeaderboardResponse> get_game_leaderboard

Game leaderboards: for each of Price Guess (wins, then points), scavenger hunts (finished) and speed trades (won), the top ten this week (Monday 00:00 UTC on) under week and of all time under all -- rank, name, named, value and, for Price Guess, score. A name appears only for somebody who chose to be seen by name in Crossly World; everyone else is \"A player\" in their place.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Game leaderboards: for each of Price Guess (wins, then points), scavenger hunts (finished) and speed trades (won), the top ten this week (Monday 00:00 UTC on) under week and of all time under all -- rank, name, named, value and, for Price Guess, score. A name appears only for somebody who chose to be seen by name in Crossly World; everyone else is \"A player\" in their place.
  result = api_instance.get_game_leaderboard
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_game_leaderboard: #{e}"
end
```

#### Using the get_game_leaderboard_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetGameLeaderboardResponse>, Integer, Hash)> get_game_leaderboard_with_http_info

```ruby
begin
  # Game leaderboards: for each of Price Guess (wins, then points), scavenger hunts (finished) and speed trades (won), the top ten this week (Monday 00:00 UTC on) under week and of all time under all -- rank, name, named, value and, for Price Guess, score. A name appears only for somebody who chose to be seen by name in Crossly World; everyone else is \"A player\" in their place.
  data, status_code, headers = api_instance.get_game_leaderboard_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetGameLeaderboardResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_game_leaderboard_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetGameLeaderboardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_home

> <GetHomeResponse> get_home(slug)

A home by its address, as you may see it: open homes to anybody, friends-only homes to mutual follows, locked homes to their owner. 404 when you may not enter.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
slug = 'slug_example' # String | 

begin
  # A home by its address, as you may see it: open homes to anybody, friends-only homes to mutual follows, locked homes to their owner. 404 when you may not enter.
  result = api_instance.get_home(slug)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_home: #{e}"
end
```

#### Using the get_home_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetHomeResponse>, Integer, Hash)> get_home_with_http_info(slug)

```ruby
begin
  # A home by its address, as you may see it: open homes to anybody, friends-only homes to mutual follows, locked homes to their owner. 404 when you may not enter.
  data, status_code, headers = api_instance.get_home_with_http_info(slug)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetHomeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_home_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **slug** | **String** |  |  |

### Return type

**GetHomeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_home_mine

> <GetHomeResponse> get_home_mine

Your Crossly World home: its address, privacy (open / friends / locked), theme, the room, the layout (each piece with what it shows -- things you no longer own are left out at read time) and the guestbook. Made on first read.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your Crossly World home: its address, privacy (open / friends / locked), theme, the room, the layout (each piece with what it shows -- things you no longer own are left out at read time) and the guestbook. Made on first read.
  result = api_instance.get_home_mine
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_home_mine: #{e}"
end
```

#### Using the get_home_mine_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetHomeResponse>, Integer, Hash)> get_home_mine_with_http_info

```ruby
begin
  # Your Crossly World home: its address, privacy (open / friends / locked), theme, the room, the layout (each piece with what it shows -- things you no longer own are left out at read time) and the guestbook. Made on first read.
  data, status_code, headers = api_instance.get_home_mine_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetHomeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_home_mine_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetHomeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory

> <GetInventoryResponse> get_inventory(id)

Get one inventory item with platform listings.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Get one inventory item with platform listings.
  result = api_instance.get_inventory(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory: #{e}"
end
```

#### Using the get_inventory_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryResponse>, Integer, Hash)> get_inventory_with_http_info(id)

```ruby
begin
  # Get one inventory item with platform listings.
  data, status_code, headers = api_instance.get_inventory_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetInventoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_aging

> <GetInventoryAgingResponse> get_inventory_aging

Unsold stock by days since first listed (unlisted, 0-7, 7-30, 30-90, 90+), each bucket with items, units, known cost (items without a cost counted separately) and listed value.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Unsold stock by days since first listed (unlisted, 0-7, 7-30, 30-90, 90+), each bucket with items, units, known cost (items without a cost counted separately) and listed value.
  result = api_instance.get_inventory_aging
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_aging: #{e}"
end
```

#### Using the get_inventory_aging_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryAgingResponse>, Integer, Hash)> get_inventory_aging_with_http_info

```ruby
begin
  # Unsold stock by days since first listed (unlisted, 0-7, 7-30, 30-90, 90+), each bucket with items, units, known cost (items without a cost counted separately) and listed value.
  data, status_code, headers = api_instance.get_inventory_aging_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryAgingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_aging_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetInventoryAgingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_catalog_match

> <GetInventoryCatalogMatchResponse> get_inventory_catalog_match(id)

One inventory item's catalog binding (if confirmed) and its pending match suggestions.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # One inventory item's catalog binding (if confirmed) and its pending match suggestions.
  result = api_instance.get_inventory_catalog_match(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_catalog_match: #{e}"
end
```

#### Using the get_inventory_catalog_match_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryCatalogMatchResponse>, Integer, Hash)> get_inventory_catalog_match_with_http_info(id)

```ruby
begin
  # One inventory item's catalog binding (if confirmed) and its pending match suggestions.
  data, status_code, headers = api_instance.get_inventory_catalog_match_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryCatalogMatchResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_catalog_match_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetInventoryCatalogMatchResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_facet

> <GetListingFacetResponse> get_inventory_facet

Distinct brands + categories across this user's inventory.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Distinct brands + categories across this user's inventory.
  result = api_instance.get_inventory_facet
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_facet: #{e}"
end
```

#### Using the get_inventory_facet_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingFacetResponse>, Integer, Hash)> get_inventory_facet_with_http_info

```ruby
begin
  # Distinct brands + categories across this user's inventory.
  data, status_code, headers = api_instance.get_inventory_facet_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingFacetResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_facet_with_http_info: #{e}"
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


## get_inventory_kit

> <GetInventoryKitResponse> get_inventory_kit(id)

Get an inventory kit's contents.

A kit is an inventory item made of other items (a card lot, a gift set, a multi-pack). `isKit` says whether this item is one; `components` lists each item with its `qty` per kit, its `available` stock, the `kitsPossible` it alone allows and whether it is the `limiting` one. `available` is the number of complete kits the components make: what every marketplace the kit is listed on advertises. A plain item returns `isKit: false` and no components. 404 when the item is not yours.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Get an inventory kit's contents.
  result = api_instance.get_inventory_kit(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_kit: #{e}"
end
```

#### Using the get_inventory_kit_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryKitResponse>, Integer, Hash)> get_inventory_kit_with_http_info(id)

```ruby
begin
  # Get an inventory kit's contents.
  data, status_code, headers = api_instance.get_inventory_kit_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryKitResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_kit_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetInventoryKitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_label

> <GetInventoryLabelResponse> get_inventory_label

List every distinct label across this user's inventory.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # List every distinct label across this user's inventory.
  result = api_instance.get_inventory_label
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_label: #{e}"
end
```

#### Using the get_inventory_label_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryLabelResponse>, Integer, Hash)> get_inventory_label_with_http_info

```ruby
begin
  # List every distinct label across this user's inventory.
  data, status_code, headers = api_instance.get_inventory_label_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryLabelResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_label_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetInventoryLabelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_label_print_setting

> <GetInventoryLabelPrintSettingResponse> get_inventory_label_print_setting

The store's default label template and fields, and every template.

What Print labels starts with when a print names no template or fields. Templates: `sku_qr_2x1` (2 × 1 in roll, QR + text), `sku_barcode_2x1` (2 × 1 in roll, Code 128 of the SKU), `bin_4x6` (4 × 6 in: code large, QR, barcode), `avery_5160` (Letter sheet of 30). Fields: `title`, `sku`, `price`, `location`, `size`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # The store's default label template and fields, and every template.
  result = api_instance.get_inventory_label_print_setting
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_label_print_setting: #{e}"
end
```

#### Using the get_inventory_label_print_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryLabelPrintSettingResponse>, Integer, Hash)> get_inventory_label_print_setting_with_http_info

```ruby
begin
  # The store's default label template and fields, and every template.
  data, status_code, headers = api_instance.get_inventory_label_print_setting_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryLabelPrintSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_label_print_setting_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetInventoryLabelPrintSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_label_stat

> <GetInventoryLabelStatResponse> get_inventory_label_stat

List distinct labels with usage counts + colors.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # List distinct labels with usage counts + colors.
  result = api_instance.get_inventory_label_stat
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_label_stat: #{e}"
end
```

#### Using the get_inventory_label_stat_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryLabelStatResponse>, Integer, Hash)> get_inventory_label_stat_with_http_info

```ruby
begin
  # List distinct labels with usage counts + colors.
  data, status_code, headers = api_instance.get_inventory_label_stat_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryLabelStatResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_label_stat_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetInventoryLabelStatResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_sell_through

> <GetInventorySellThroughResponse> get_inventory_sell_through(opts)

Cohort sell-through: of the items first listed in the window (default 30-60 days ago), the share sold within 30 days of listing, with n, immature items left out, and the change vs the previous window in percentage points (pp).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  start: 'start_example', # String | 
  _end: '_end_example' # String | 
}

begin
  # Cohort sell-through: of the items first listed in the window (default 30-60 days ago), the share sold within 30 days of listing, with n, immature items left out, and the change vs the previous window in percentage points (pp).
  result = api_instance.get_inventory_sell_through(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_sell_through: #{e}"
end
```

#### Using the get_inventory_sell_through_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventorySellThroughResponse>, Integer, Hash)> get_inventory_sell_through_with_http_info(opts)

```ruby
begin
  # Cohort sell-through: of the items first listed in the window (default 30-60 days ago), the share sold within 30 days of listing, with n, immature items left out, and the change vs the previous window in percentage points (pp).
  data, status_code, headers = api_instance.get_inventory_sell_through_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventorySellThroughResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_sell_through_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **start** | **String** |  | [optional] |
| **_end** | **String** |  | [optional] |

### Return type

**GetInventorySellThroughResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_sku_exist

> <GetListingSkuExistResponse> get_inventory_sku_exist(sku)

Check whether a SKU is already in use on this user's inventory.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
sku = 'sku_example' # String | 

begin
  # Check whether a SKU is already in use on this user's inventory.
  result = api_instance.get_inventory_sku_exist(sku)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_sku_exist: #{e}"
end
```

#### Using the get_inventory_sku_exist_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetListingSkuExistResponse>, Integer, Hash)> get_inventory_sku_exist_with_http_info(sku)

```ruby
begin
  # Check whether a SKU is already in use on this user's inventory.
  data, status_code, headers = api_instance.get_inventory_sku_exist_with_http_info(sku)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetListingSkuExistResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_sku_exist_with_http_info: #{e}"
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


## get_inventory_stale

> <GetInventoryStaleResponse> get_inventory_stale(opts)

Stale listings: active listings live at least `days` (60, 90 default, or 180) since they first went live, oldest first, each with days listed, likes and known shelf cost in cents (null when unknown); the page carries the cost tied up in the whole set and how many have no known cost.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  days: 8.14, # Float | 
  page: 8.14, # Float | 
  page_size: 8.14 # Float | 
}

begin
  # Stale listings: active listings live at least `days` (60, 90 default, or 180) since they first went live, oldest first, each with days listed, likes and known shelf cost in cents (null when unknown); the page carries the cost tied up in the whole set and how many have no known cost.
  result = api_instance.get_inventory_stale(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_stale: #{e}"
end
```

#### Using the get_inventory_stale_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryStaleResponse>, Integer, Hash)> get_inventory_stale_with_http_info(opts)

```ruby
begin
  # Stale listings: active listings live at least `days` (60, 90 default, or 180) since they first went live, oldest first, each with days listed, likes and known shelf cost in cents (null when unknown); the page carries the cost tied up in the whole set and how many have no known cost.
  data, status_code, headers = api_instance.get_inventory_stale_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryStaleResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_stale_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **days** | **Float** |  | [optional] |
| **page** | **Float** |  | [optional] |
| **page_size** | **Float** |  | [optional] |

### Return type

**GetInventoryStaleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_stock_count

> <GetInventoryStockCountResponse> get_inventory_stock_count(id)

Get a stock count with its lines.

One line per item (`unitId` null) with `expectedQty` (units the books expected in the scope when the count opened) and `countedQty`, plus one line per identified unit (`unitId` set, expected 1). `unexpected` lines were scanned here but are outside the scope: reported, never applied.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Get a stock count with its lines.
  result = api_instance.get_inventory_stock_count(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_stock_count: #{e}"
end
```

#### Using the get_inventory_stock_count_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryStockCountResponse>, Integer, Hash)> get_inventory_stock_count_with_http_info(id)

```ruby
begin
  # Get a stock count with its lines.
  data, status_code, headers = api_instance.get_inventory_stock_count_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryStockCountResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_stock_count_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetInventoryStockCountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_stock_count_variance

> <GetInventoryStockCountVarianceResponse> get_inventory_stock_count_variance(id)

Get what a stock count found against the books.

Item lines worst first with `variance` (counted minus expected) and `kind`: missing, short, over, unexpected, uncounted or match; `missingUnits` lists identified units expected and not scanned; `totals` sums them. Applying the count moves each item by its variance.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Get what a stock count found against the books.
  result = api_instance.get_inventory_stock_count_variance(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_stock_count_variance: #{e}"
end
```

#### Using the get_inventory_stock_count_variance_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryStockCountVarianceResponse>, Integer, Hash)> get_inventory_stock_count_variance_with_http_info(id)

```ruby
begin
  # Get what a stock count found against the books.
  data, status_code, headers = api_instance.get_inventory_stock_count_variance_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryStockCountVarianceResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_stock_count_variance_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetInventoryStockCountVarianceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_inventory_value_history

> <GetInventoryValueHistoryResponse> get_inventory_value_history(opts)

Cost and listed value of unsold stock over time, oldest first (one point per nightly snapshot).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  days: 8.14 # Float | 
}

begin
  # Cost and listed value of unsold stock over time, oldest first (one point per nightly snapshot).
  result = api_instance.get_inventory_value_history(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_value_history: #{e}"
end
```

#### Using the get_inventory_value_history_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryValueHistoryResponse>, Integer, Hash)> get_inventory_value_history_with_http_info(opts)

```ruby
begin
  # Cost and listed value of unsold stock over time, oldest first (one point per nightly snapshot).
  data, status_code, headers = api_instance.get_inventory_value_history_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryValueHistoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_inventory_value_history_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **days** | **Float** |  | [optional] |

### Return type

**GetInventoryValueHistoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_location_content

> <GetLocationContentResponse> get_location_content(id)

Get what is stored in one inventory location.

The location, its `path` of codes from the root, its live `children`, the `items` whose location it is (with `quantity` and how many of their identified units sit elsewhere), the identified `units` placed there whose item lives elsewhere, and `fill` (used of capacity, null without a capacity). 404 for a location that is not yours.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Get what is stored in one inventory location.
  result = api_instance.get_location_content(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_location_content: #{e}"
end
```

#### Using the get_location_content_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetLocationContentResponse>, Integer, Hash)> get_location_content_with_http_info(id)

```ruby
begin
  # Get what is stored in one inventory location.
  data, status_code, headers = api_instance.get_location_content_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetLocationContentResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_location_content_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetLocationContentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_main_stage

> <GetMainStageResponse> get_main_stage

The Crossly World Main Stage right now: the live show (title, kind, host lineup), the stream on its big screen while a lineup host is on air, how many people are there (it holds 64 per copy and opens copies as it fills) and what is on next.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # The Crossly World Main Stage right now: the live show (title, kind, host lineup), the stream on its big screen while a lineup host is on air, how many people are there (it holds 64 per copy and opens copies as it fills) and what is on next.
  result = api_instance.get_main_stage
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_main_stage: #{e}"
end
```

#### Using the get_main_stage_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetMainStageResponse>, Integer, Hash)> get_main_stage_with_http_info

```ruby
begin
  # The Crossly World Main Stage right now: the live show (title, kind, host lineup), the stream on its big screen while a lineup host is on air, how many people are there (it holds 64 per copy and opens copies as it fills) and what is on next.
  data, status_code, headers = api_instance.get_main_stage_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetMainStageResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_main_stage_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetMainStageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_pet_mine

> <GetPetMineResponse> get_pet_mine

Your Crossly World pets: every kind (cat, dog, slab bot) with whether you own it, when it was earned and the ways to earn it (a quest or a reputation level -- pets are never sold), plus the pet walking beside you and the one greeting visitors at your shop door.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your Crossly World pets: every kind (cat, dog, slab bot) with whether you own it, when it was earned and the ways to earn it (a quest or a reputation level -- pets are never sold), plus the pet walking beside you and the one greeting visitors at your shop door.
  result = api_instance.get_pet_mine
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_pet_mine: #{e}"
end
```

#### Using the get_pet_mine_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetPetMineResponse>, Integer, Hash)> get_pet_mine_with_http_info

```ruby
begin
  # Your Crossly World pets: every kind (cat, dog, slab bot) with whether you own it, when it was earned and the ways to earn it (a quest or a reputation level -- pets are never sold), plus the pet walking beside you and the one greeting visitors at your shop door.
  data, status_code, headers = api_instance.get_pet_mine_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetPetMineResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_pet_mine_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetPetMineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_reputation

> <GetReputationResponse> get_reputation(profile)

Somebody's public reputation levels by their storefront handle: the level on each track and their nameplate badge. 404 for an unknown handle.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
profile = 'profile_example' # String | 

begin
  # Somebody's public reputation levels by their storefront handle: the level on each track and their nameplate badge. 404 for an unknown handle.
  result = api_instance.get_reputation(profile)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_reputation: #{e}"
end
```

#### Using the get_reputation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetReputationResponse>, Integer, Hash)> get_reputation_with_http_info(profile)

```ruby
begin
  # Somebody's public reputation levels by their storefront handle: the level on each track and their nameplate badge. 404 for an unknown handle.
  data, status_code, headers = api_instance.get_reputation_with_http_info(profile)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetReputationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_reputation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **profile** | **String** |  |  |

### Return type

**GetReputationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_reputation_mine

> <GetReputationMineResponse> get_reputation_mine

Your Crossly World reputation: four tracks (trader, collector, seller, host) with points, level, what each level has unlocked and the next unlock, and how the points were earned (recency-weighted; a lost dispute or a failed authentication costs points). Earned from real activity only; nothing buys a level.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your Crossly World reputation: four tracks (trader, collector, seller, host) with points, level, what each level has unlocked and the next unlock, and how the points were earned (recency-weighted; a lost dispute or a failed authentication costs points). Earned from real activity only; nothing buys a level.
  result = api_instance.get_reputation_mine
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_reputation_mine: #{e}"
end
```

#### Using the get_reputation_mine_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetReputationMineResponse>, Integer, Hash)> get_reputation_mine_with_http_info

```ruby
begin
  # Your Crossly World reputation: four tracks (trader, collector, seller, host) with points, level, what each level has unlocked and the next unlock, and how the points were earned (recency-weighted; a lost dispute or a failed authentication costs points). Earned from real activity only; nothing buys a level.
  data, status_code, headers = api_instance.get_reputation_mine_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetReputationMineResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_reputation_mine_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetReputationMineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_restock_order

> <GetRestockOrderResponse> get_restock_order(id)

Get a restock purchase order with its lines and receipts.

Each line is an existing item (`inventoryItemId`) or a new one (`newItem`, created on its first receipt), with `qty`, `unitCostCents`, `receivedQty`, its share of the shipping and `landedUnitCostCents`, the cost each unit is received at. `receipts` lists what came in, newest first.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Get a restock purchase order with its lines and receipts.
  result = api_instance.get_restock_order(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_restock_order: #{e}"
end
```

#### Using the get_restock_order_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetRestockOrderResponse>, Integer, Hash)> get_restock_order_with_http_info(id)

```ruby
begin
  # Get a restock purchase order with its lines and receipts.
  data, status_code, headers = api_instance.get_restock_order_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetRestockOrderResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_restock_order_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetRestockOrderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_address

> <GetSpatialAddressResponse> get_spatial_address(street, number)

The shop at an address.

Resolves `<street>/<number>` to the shop's `publicSlug` and `name`. 404 when the plot is vacant or its shop is not public.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
street = 'street_example' # String | 
number = 'number_example' # String | 

begin
  # The shop at an address.
  result = api_instance.get_spatial_address(street, number)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_address: #{e}"
end
```

#### Using the get_spatial_address_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialAddressResponse>, Integer, Hash)> get_spatial_address_with_http_info(street, number)

```ruby
begin
  # The shop at an address.
  data, status_code, headers = api_instance.get_spatial_address_with_http_info(street, number)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialAddressResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_address_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **street** | **String** |  |  |
| **number** | **String** |  |  |

### Return type

**GetSpatialAddressResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_auction_public

> <GetSpatialAuctionPublicResponse> get_spatial_auction_public(slug)

A shared saleroom, opened by its public share handle.

The bridge between the public room directory and this auction surface: /api/v1/spatial/public hands out SLUGS, while everything else here is keyed by scene id, and the two are deliberately not interchangeable. Resolves `public` rooms ONLY — an `unlisted` room is a bearer link, and crowd-shaped features stay off in those — so a slug that works on /api/v1/spatial/public/{slug} may still answer 404 here. The reply carries the `sceneId` you then pass to the room state, lots and bid endpoints. Same reading rules as the room state: amounts in CENTS, `minimumNextBidCents` rather than your own arithmetic, no reserve amount.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
slug = 'slug_example' # String | 

begin
  # A shared saleroom, opened by its public share handle.
  result = api_instance.get_spatial_auction_public(slug)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_auction_public: #{e}"
end
```

#### Using the get_spatial_auction_public_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialAuctionPublicResponse>, Integer, Hash)> get_spatial_auction_public_with_http_info(slug)

```ruby
begin
  # A shared saleroom, opened by its public share handle.
  data, status_code, headers = api_instance.get_spatial_auction_public_with_http_info(slug)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialAuctionPublicResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_auction_public_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **slug** | **String** |  |  |

### Return type

**GetSpatialAuctionPublicResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_auction_room

> <GetSpatialAuctionRoomResponse> get_spatial_auction_room(scene_id)

What the rostrum says in this room, right now.

Serves whoever may ENTER the room, not only its owner — a saleroom restricted to the host would leave every visitor polling a 404 while standing in it. `hosting: false` with a null `auction` is a described empty answer, not an error. READ `currentLot.minimumNextBidCents`, never `currentBidCents + bidIncrementCents`: the first bid on a lot is floored at the START price rather than start + step, so deriving it locally raises the entry price on any lot with a real increment. All amounts are CENTS. `reserveMet` says whether the seller's floor has been cleared; the floor ITSELF is never published, because a crowd that can read it bids to it and stops. `serverTime` is this server's clock, handed over so you can age the session without trusting your own — there is no per-lot deadline to report, because a lot closes when a human drops the hammer and not when a timer expires. A room you may not enter answers 404, the same as one that does not exist.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
scene_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # What the rostrum says in this room, right now.
  result = api_instance.get_spatial_auction_room(scene_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_auction_room: #{e}"
end
```

#### Using the get_spatial_auction_room_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialAuctionRoomResponse>, Integer, Hash)> get_spatial_auction_room_with_http_info(scene_id)

```ruby
begin
  # What the rostrum says in this room, right now.
  data, status_code, headers = api_instance.get_spatial_auction_room_with_http_info(scene_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialAuctionRoomResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_auction_room_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **scene_id** | **String** |  |  |

### Return type

**GetSpatialAuctionRoomResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_emote

> <GetSpatialEmoteResponse> get_spatial_emote

Your Crossly World emotes: every emote pack (unlocked or not, with the quest that unlocks it), your 8-slot emote wheel as stored and as it shows (labels, locks, ready dots), and the moments earned and not yet played.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your Crossly World emotes: every emote pack (unlocked or not, with the quest that unlocks it), your 8-slot emote wheel as stored and as it shows (labels, locks, ready dots), and the moments earned and not yet played.
  result = api_instance.get_spatial_emote
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_emote: #{e}"
end
```

#### Using the get_spatial_emote_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialEmoteResponse>, Integer, Hash)> get_spatial_emote_with_http_info

```ruby
begin
  # Your Crossly World emotes: every emote pack (unlocked or not, with the quest that unlocks it), your 8-slot emote wheel as stored and as it shows (labels, locks, ready dots), and the moments earned and not yet played.
  data, status_code, headers = api_instance.get_spatial_emote_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialEmoteResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_emote_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetSpatialEmoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_employee_config

> <GetSpatialEmployeeConfigResponse> get_spatial_employee_config(scene_id)

How the shop employee in one of your rooms is configured.

Owner-only, and 404 for a room this account does not own — the same answer a room that does not exist gives, so this cannot be used to discover scene ids. `config: null` means the room has never had an employee configured, which is different from one that exists and is switched off (`enabled: false`). THE SIGNING SECRET IS NEVER RETURNED, here or anywhere else. It is encrypted at rest and handed back in plaintext exactly once, in the response to the PUT that minted it; `hasAgentSecret` is the only thing any read path will say about it, and re-reading it is impossible by construction rather than by omission. `suspendedAt` non-null means the employee is off the floor because a charge was refused — `suspendedReason` says which — and saving the config again clears it. `brainKind` is idle (stands there), rules (the list in `rules`, evaluated in order, first match wins) or agent (your own endpoint decides).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
scene_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # How the shop employee in one of your rooms is configured.
  result = api_instance.get_spatial_employee_config(scene_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_employee_config: #{e}"
end
```

#### Using the get_spatial_employee_config_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialEmployeeConfigResponse>, Integer, Hash)> get_spatial_employee_config_with_http_info(scene_id)

```ruby
begin
  # How the shop employee in one of your rooms is configured.
  data, status_code, headers = api_instance.get_spatial_employee_config_with_http_info(scene_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialEmployeeConfigResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_employee_config_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **scene_id** | **String** |  |  |

### Return type

**GetSpatialEmployeeConfigResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_party

> <GetSpatialPartyResponse> get_spatial_party

Your Crossly World party: party is null when you are in none, else its id, leader and up to 8 members (each with the place and copy they are in right now, or null), plus the invites it has out. invites lists the invites waiting for you.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your Crossly World party: party is null when you are in none, else its id, leader and up to 8 members (each with the place and copy they are in right now, or null), plus the invites it has out. invites lists the invites waiting for you.
  result = api_instance.get_spatial_party
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_party: #{e}"
end
```

#### Using the get_spatial_party_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialPartyResponse>, Integer, Hash)> get_spatial_party_with_http_info

```ruby
begin
  # Your Crossly World party: party is null when you are in none, else its id, leader and up to 8 members (each with the place and copy they are in right now, or null), plus the invites it has out. invites lists the invites waiting for you.
  data, status_code, headers = api_instance.get_spatial_party_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialPartyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_party_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetSpatialPartyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_property

> <GetSpatialPropertyResponse> get_spatial_property

Your plots and tenancies.

Each deed with its address, price, weekly maintenance, `paidThrough`, `status` (active, grace, delinquent — a delinquent owner cannot collect rent; past three weeks late a deed is foreclosed) and any lease; plus the leases you rent as a tenant.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your plots and tenancies.
  result = api_instance.get_spatial_property
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_property: #{e}"
end
```

#### Using the get_spatial_property_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialPropertyResponse>, Integer, Hash)> get_spatial_property_with_http_info

```ruby
begin
  # Your plots and tenancies.
  data, status_code, headers = api_instance.get_spatial_property_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialPropertyResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_property_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetSpatialPropertyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_public

> <GetSpatialPublicResponse> get_spatial_public(slug)

A shared room, as a visitor sees it.

The room behind a share link: container geometry in METRES matching the real physical object, the solved arrangement, and one row per object on the shelves. REDACTED relative to the owner's view — no cost, no storage location, no listing status — so do not expect the fields /v1/spatial/scenes/{id} returns. Each placement carries `pinned`: true means a HUMAN put it there and it will not move; false means a layout SOLVER chose, and it may choose differently once the stock changes, so an unpinned placement is never a statement about where something physically is. `solved.overflow` lists what did not fit — a non-empty array means the room is INCOMPLETE and `stats.itemCount` exceeds what is on screen. Resolves rooms shared as `unlisted` as well as `public`: holding the link is the permission.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
slug = 'slug_example' # String | 

begin
  # A shared room, as a visitor sees it.
  result = api_instance.get_spatial_public(slug)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_public: #{e}"
end
```

#### Using the get_spatial_public_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialPublicResponse>, Integer, Hash)> get_spatial_public_with_http_info(slug)

```ruby
begin
  # A shared room, as a visitor sees it.
  data, status_code, headers = api_instance.get_spatial_public_with_http_info(slug)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialPublicResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_public_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **slug** | **String** |  |  |

### Return type

**GetSpatialPublicResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_scene

> <GetSpatialSceneResponse> get_spatial_scene(id)

A solved room: every item, where it sits, and why.

Returns the space profile (container geometry in METRES, matching the real physical object), the solved placements, and the items. Placements carry a `pinned` flag: true means a human put it there and the layout solver will not move it; false means the solver chose, and it may choose differently once the stock changes. `overflow` lists anything that did not fit — it is reported, never silently dropped.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # A solved room: every item, where it sits, and why.
  result = api_instance.get_spatial_scene(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_scene: #{e}"
end
```

#### Using the get_spatial_scene_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialSceneResponse>, Integer, Hash)> get_spatial_scene_with_http_info(id)

```ruby
begin
  # A solved room: every item, where it sits, and why.
  data, status_code, headers = api_instance.get_spatial_scene_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialSceneResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_scene_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetSpatialSceneResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_scene_warehouse

> <GetSpatialSceneWarehouseResponse> get_spatial_scene_warehouse(id)

A warehouse room: your racks, where they stand, and what is on each.

For a room of kind `warehouse`. Racks are your own storage units (pallet racks, shelving, garment rails, floor totes) with their location `code` (the one written to each item's storage location when stock is placed), a floor position in METRES, and `capacity` / `stocked` / `fill`. `positioned: false` means you never stood the rack anywhere and it was laid out for you. Each rack lists the items on it with the full code of the level or bin they sit in. A non-warehouse room is a 400.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # A warehouse room: your racks, where they stand, and what is on each.
  result = api_instance.get_spatial_scene_warehouse(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_scene_warehouse: #{e}"
end
```

#### Using the get_spatial_scene_warehouse_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialSceneWarehouseResponse>, Integer, Hash)> get_spatial_scene_warehouse_with_http_info(id)

```ruby
begin
  # A warehouse room: your racks, where they stand, and what is on each.
  data, status_code, headers = api_instance.get_spatial_scene_warehouse_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialSceneWarehouseResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_scene_warehouse_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**GetSpatialSceneWarehouseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_shop_staff

> <GetSpatialShopStaffResponse> get_spatial_shop_staff

Your shop's staff and their wages.

Staff are people holding a `staff` grant on your shop (invite them through the room-sharing flow). They may arrange the shop and move its stock, nothing else. `wageWeeklyCents` is paid by you in CBX; `pending` is an invite not yet accepted.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your shop's staff and their wages.
  result = api_instance.get_spatial_shop_staff
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_shop_staff: #{e}"
end
```

#### Using the get_spatial_shop_staff_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialShopStaffResponse>, Integer, Hash)> get_spatial_shop_staff_with_http_info

```ruby
begin
  # Your shop's staff and their wages.
  data, status_code, headers = api_instance.get_spatial_shop_staff_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialShopStaffResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_shop_staff_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetSpatialShopStaffResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_street

> <GetSpatialStreetResponse> get_spatial_street(slug)

A street: every plot and the shop open on each.

Plots in order from the entrance. Each has its `index` (0-based), house `number` (1-based), `address` (`<street>/<number>`, stable for as long as the shop stands there) and `label` (\"12 Main Street\"). `shop` is the open shop's directory entry, or null for a vacant plot; `shuttered: true` is a plot whose shop is not public right now — it keeps its address. `reserved` plots are newcomer plots: occupiable, never sold or leased. Each open shop's plot carries `life`: `soldToday` (the seller's sales today, America/New_York) and `window` (up to three live listings: listingId, slug, title, priceCents, imageUrl). The street carries `life.billboards` (promoted listings, paid per sale, then Crossly house ads) and `life.buskers` (shop owners on it who are live now).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
slug = 'slug_example' # String | 

begin
  # A street: every plot and the shop open on each.
  result = api_instance.get_spatial_street(slug)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_street: #{e}"
end
```

#### Using the get_spatial_street_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialStreetResponse>, Integer, Hash)> get_spatial_street_with_http_info(slug)

```ruby
begin
  # A street: every plot and the shop open on each.
  data, status_code, headers = api_instance.get_spatial_street_with_http_info(slug)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialStreetResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_street_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **slug** | **String** |  |  |

### Return type

**GetSpatialStreetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_street_founding

> <GetSpatialStreetFoundingResponse> get_spatial_street_founding

What founding a street costs.

The founding premium `priceCents` (paid in CBX at spot, from EARNED balance), weekly upkeep `maintenanceWeeklyCents`, `includedWeeks` of upkeep included, `plots` on a founded street, `maxPerOwner`, the `admissions` an owner may pick (open | apply | invite), `cbx` {open, reason} -- closed until mint -- and, for the token owner, `refusal`: why they cannot ask yet (no public shop, already holding a street), or null.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # What founding a street costs.
  result = api_instance.get_spatial_street_founding
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_street_founding: #{e}"
end
```

#### Using the get_spatial_street_founding_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialStreetFoundingResponse>, Integer, Hash)> get_spatial_street_founding_with_http_info

```ruby
begin
  # What founding a street costs.
  data, status_code, headers = api_instance.get_spatial_street_founding_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialStreetFoundingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_street_founding_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetSpatialStreetFoundingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_spatial_street_plot_quote

> <GetSpatialStreetPlotQuoteResponse> get_spatial_street_plot_quote(slug, number)

What a plot costs.

Price in CENTS (paid in CBX at spot), weekly maintenance in cents, weeks included with a purchase, and whether it can be bought now. Newcomer plots (1-2) are never sold.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
slug = 'slug_example' # String | 
number = 'number_example' # String | 

begin
  # What a plot costs.
  result = api_instance.get_spatial_street_plot_quote(slug, number)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_street_plot_quote: #{e}"
end
```

#### Using the get_spatial_street_plot_quote_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSpatialStreetPlotQuoteResponse>, Integer, Hash)> get_spatial_street_plot_quote_with_http_info(slug, number)

```ruby
begin
  # What a plot costs.
  data, status_code, headers = api_instance.get_spatial_street_plot_quote_with_http_info(slug, number)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSpatialStreetPlotQuoteResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_spatial_street_plot_quote_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **slug** | **String** |  |  |
| **number** | **String** |  |  |

### Return type

**GetSpatialStreetPlotQuoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_world_pulse

> <GetWorldPulseResponse> get_world_pulse

Crossly World's pulse, aggregated with no people in it: the public world shops that made a sale today (slugs only -- never counts, amounts or buyers), the times the world's shops passed each sales milestone today (each fires a fireworks show), and what Crossly Cares took in this month against the Commons fountain's mark.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Crossly World's pulse, aggregated with no people in it: the public world shops that made a sale today (slugs only -- never counts, amounts or buyers), the times the world's shops passed each sales milestone today (each fires a fireworks show), and what Crossly Cares took in this month against the Commons fountain's mark.
  result = api_instance.get_world_pulse
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_world_pulse: #{e}"
end
```

#### Using the get_world_pulse_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetWorldPulseResponse>, Integer, Hash)> get_world_pulse_with_http_info

```ruby
begin
  # Crossly World's pulse, aggregated with no people in it: the public world shops that made a sale today (slugs only -- never counts, amounts or buyers), the times the world's shops passed each sales milestone today (each fires a fireworks show), and what Crossly Cares took in this month against the Commons fountain's mark.
  data, status_code, headers = api_instance.get_world_pulse_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetWorldPulseResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_world_pulse_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetWorldPulseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_world_room_funnel

> <GetWorldRoomFunnelResponse> get_world_room_funnel(scene_id, opts)

Your room's funnel over the last `days` (1-35, default 30): visitors (people, once a day), looks, items opened, checkouts started from the room, paid sales and revenueCents. Sales count only lines the room itself put in a cart.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
scene_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
opts = {
  days: 56 # Integer | 
}

begin
  # Your room's funnel over the last `days` (1-35, default 30): visitors (people, once a day), looks, items opened, checkouts started from the room, paid sales and revenueCents. Sales count only lines the room itself put in a cart.
  result = api_instance.get_world_room_funnel(scene_id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_world_room_funnel: #{e}"
end
```

#### Using the get_world_room_funnel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetWorldRoomFunnelResponse>, Integer, Hash)> get_world_room_funnel_with_http_info(scene_id, opts)

```ruby
begin
  # Your room's funnel over the last `days` (1-35, default 30): visitors (people, once a day), looks, items opened, checkouts started from the room, paid sales and revenueCents. Sales count only lines the room itself put in a cart.
  data, status_code, headers = api_instance.get_world_room_funnel_with_http_info(scene_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetWorldRoomFunnelResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_world_room_funnel_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **scene_id** | **String** |  |  |
| **days** | **Integer** |  | [optional] |

### Return type

**GetWorldRoomFunnelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_world_shelf

> <GetWorldShelfResponse> get_world_shelf(listing_slug)

Where a Crossly listing sits on a shelf in a public room right now (roomSlug, roomName, itemId), or data:null when it is in no room.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
listing_slug = 'listing_slug_example' # String | 

begin
  # Where a Crossly listing sits on a shelf in a public room right now (roomSlug, roomName, itemId), or data:null when it is in no room.
  result = api_instance.get_world_shelf(listing_slug)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_world_shelf: #{e}"
end
```

#### Using the get_world_shelf_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetWorldShelfResponse>, Integer, Hash)> get_world_shelf_with_http_info(listing_slug)

```ruby
begin
  # Where a Crossly listing sits on a shelf in a public room right now (roomSlug, roomName, itemId), or data:null when it is in no room.
  data, status_code, headers = api_instance.get_world_shelf_with_http_info(listing_slug)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetWorldShelfResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_world_shelf_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **listing_slug** | **String** |  |  |

### Return type

**GetWorldShelfResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_world_skus_cheapest

> <GetWorldSkusCheapestResponse> get_world_skus_cheapest(sku_id)

The cheapest copy of a catalogue piece for sale on Crossly now, matched by the catalogue id (listingSlug, priceCents, and the room and item when it stands on a shelf), or data:null.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
sku_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # The cheapest copy of a catalogue piece for sale on Crossly now, matched by the catalogue id (listingSlug, priceCents, and the room and item when it stands on a shelf), or data:null.
  result = api_instance.get_world_skus_cheapest(sku_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_world_skus_cheapest: #{e}"
end
```

#### Using the get_world_skus_cheapest_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetWorldSkusCheapestResponse>, Integer, Hash)> get_world_skus_cheapest_with_http_info(sku_id)

```ruby
begin
  # The cheapest copy of a catalogue piece for sale on Crossly now, matched by the catalogue id (listingSlug, priceCents, and the room and item when it stands on a shelf), or data:null.
  data, status_code, headers = api_instance.get_world_skus_cheapest_with_http_info(sku_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetWorldSkusCheapestResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->get_world_skus_cheapest_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **sku_id** | **String** |  |  |

### Return type

**GetWorldSkusCheapestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_catalog_matches

> <ListCatalogMatchesResponse> list_catalog_matches(opts)

Pending catalog-match suggestions: inventory items that look like a catalog product, awaiting your confirm.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  limit: 56, # Integer | 
  before: Time.parse('2013-10-20T19:20:30+01:00') # Time | Keyset cursor: createdAt of the last row seen.
}

begin
  # Pending catalog-match suggestions: inventory items that look like a catalog product, awaiting your confirm.
  result = api_instance.list_catalog_matches(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_catalog_matches: #{e}"
end
```

#### Using the list_catalog_matches_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListCatalogMatchesResponse>, Integer, Hash)> list_catalog_matches_with_http_info(opts)

```ruby
begin
  # Pending catalog-match suggestions: inventory items that look like a catalog product, awaiting your confirm.
  data, status_code, headers = api_instance.list_catalog_matches_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListCatalogMatchesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_catalog_matches_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** |  | [optional] |
| **before** | **Time** | Keyset cursor: createdAt of the last row seen. | [optional] |

### Return type

**ListCatalogMatchesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_festivals

> <ListFestivalsResponse> list_festivals

Live and upcoming Crossly World festivals, soonest first: a weekend when every street wears one decor and the festival quest line (limited pins) counts. meta.live is the festival on now, if any.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Live and upcoming Crossly World festivals, soonest first: a weekend when every street wears one decor and the festival quest line (limited pins) counts. meta.live is the festival on now, if any.
  result = api_instance.list_festivals
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_festivals: #{e}"
end
```

#### Using the list_festivals_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListFestivalsResponse>, Integer, Hash)> list_festivals_with_http_info

```ruby
begin
  # Live and upcoming Crossly World festivals, soonest first: a weekend when every street wears one decor and the festival quest line (limited pins) counts. meta.live is the festival on now, if any.
  data, status_code, headers = api_instance.list_festivals_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListFestivalsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_festivals_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListFestivalsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_game_break_upcoming

> <ListGameBreakUpcomingResponse> list_game_break_upcoming

Pack breaks staged on shop stages in Crossly World, live first then soonest: the break, its shop, start time, spots (taken or not, buyer masked), hits revealed so far, and buyUrl -- the break's page on crossly.net, the only place a spot is bought (null once every spot has sold).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Pack breaks staged on shop stages in Crossly World, live first then soonest: the break, its shop, start time, spots (taken or not, buyer masked), hits revealed so far, and buyUrl -- the break's page on crossly.net, the only place a spot is bought (null once every spot has sold).
  result = api_instance.list_game_break_upcoming
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_game_break_upcoming: #{e}"
end
```

#### Using the list_game_break_upcoming_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListGameBreakUpcomingResponse>, Integer, Hash)> list_game_break_upcoming_with_http_info

```ruby
begin
  # Pack breaks staged on shop stages in Crossly World, live first then soonest: the break, its shop, start time, spots (taken or not, buyer masked), hits revealed so far, and buyUrl -- the break's page on crossly.net, the only place a spot is bought (null once every spot has sold).
  data, status_code, headers = api_instance.list_game_break_upcoming_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListGameBreakUpcomingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_game_break_upcoming_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListGameBreakUpcomingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_game_hunt_mine

> <ListGameHuntMineResponse> list_game_hunt_mine

Your scavenger hunts (spec WD6: made from Branding events, built in Crossly World), newest first: title, place slug, the event it belongs to (eventId), your discount code if it rewards one, whether it is a draft (not yet built and published), live or ended, its coins, and how many people finished.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your scavenger hunts (spec WD6: made from Branding events, built in Crossly World), newest first: title, place slug, the event it belongs to (eventId), your discount code if it rewards one, whether it is a draft (not yet built and published), live or ended, its coins, and how many people finished.
  result = api_instance.list_game_hunt_mine
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_game_hunt_mine: #{e}"
end
```

#### Using the list_game_hunt_mine_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListGameHuntMineResponse>, Integer, Hash)> list_game_hunt_mine_with_http_info

```ruby
begin
  # Your scavenger hunts (spec WD6: made from Branding events, built in Crossly World), newest first: title, place slug, the event it belongs to (eventId), your discount code if it rewards one, whether it is a draft (not yet built and published), live or ended, its coins, and how many people finished.
  data, status_code, headers = api_instance.list_game_hunt_mine_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListGameHuntMineResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_game_hunt_mine_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListGameHuntMineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_game_hunts

> <ListGameHuntsResponse> list_game_hunts(opts)

Scavenger hunts running now in Crossly World shops and pop-up stalls, ending soonest first: title, shop (name and slug -- for a hunt at a stall, the street slug, with stall.bookingId set), how many tokens, what finishing unlocks (\"10% off\" -- never the code), when it ends and how many people have finished. Optional place filters to one shop or street slug.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  place: 'place_example' # String | 
}

begin
  # Scavenger hunts running now in Crossly World shops and pop-up stalls, ending soonest first: title, shop (name and slug -- for a hunt at a stall, the street slug, with stall.bookingId set), how many tokens, what finishing unlocks (\"10% off\" -- never the code), when it ends and how many people have finished. Optional place filters to one shop or street slug.
  result = api_instance.list_game_hunts(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_game_hunts: #{e}"
end
```

#### Using the list_game_hunts_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListGameHuntsResponse>, Integer, Hash)> list_game_hunts_with_http_info(opts)

```ruby
begin
  # Scavenger hunts running now in Crossly World shops and pop-up stalls, ending soonest first: title, shop (name and slug -- for a hunt at a stall, the street slug, with stall.bookingId set), how many tokens, what finishing unlocks (\"10% off\" -- never the code), when it ends and how many people have finished. Optional place filters to one shop or street slug.
  data, status_code, headers = api_instance.list_game_hunts_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListGameHuntsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_game_hunts_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **place** | **String** |  | [optional] |

### Return type

**ListGameHuntsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_game_result_mine

> <ListGameResultMineResponse> list_game_result_mine

Your market-game results, newest first: game (price_guess, price_guess_solo, hunt, speed_trade, break_host), the round/hunt/trade/break id, score, whether you won, Bucks prize in cents (0 while prizes are pins only) and detail. meta.unlocks lists the hunt coupons you earned (with their codes); meta.hits the break hits pulled for spots you bought, with the order each ships with.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your market-game results, newest first: game (price_guess, price_guess_solo, hunt, speed_trade, break_host), the round/hunt/trade/break id, score, whether you won, Bucks prize in cents (0 while prizes are pins only) and detail. meta.unlocks lists the hunt coupons you earned (with their codes); meta.hits the break hits pulled for spots you bought, with the order each ships with.
  result = api_instance.list_game_result_mine
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_game_result_mine: #{e}"
end
```

#### Using the list_game_result_mine_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListGameResultMineResponse>, Integer, Hash)> list_game_result_mine_with_http_info

```ruby
begin
  # Your market-game results, newest first: game (price_guess, price_guess_solo, hunt, speed_trade, break_host), the round/hunt/trade/break id, score, whether you won, Bucks prize in cents (0 while prizes are pins only) and detail. meta.unlocks lists the hunt coupons you earned (with their codes); meta.hits the break hits pulled for spots you bought, with the order each ships with.
  data, status_code, headers = api_instance.list_game_result_mine_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListGameResultMineResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_game_result_mine_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListGameResultMineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_home_mine_builders

> <ListHomeMineBuildersResponse> list_home_mine_builders

Your co-builders: friends you let rearrange your home in the world (move, turn, take out your things, add free furniture; never your bought pieces). Each: userId, name, friends (false once the friendship ended: listed but powerless).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your co-builders: friends you let rearrange your home in the world (move, turn, take out your things, add free furniture; never your bought pieces). Each: userId, name, friends (false once the friendship ended: listed but powerless).
  result = api_instance.list_home_mine_builders
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_home_mine_builders: #{e}"
end
```

#### Using the list_home_mine_builders_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListHomeMineBuildersResponse>, Integer, Hash)> list_home_mine_builders_with_http_info

```ruby
begin
  # Your co-builders: friends you let rearrange your home in the world (move, turn, take out your things, add free furniture; never your bought pieces). Each: userId, name, friends (false once the friendship ended: listed but powerless).
  data, status_code, headers = api_instance.list_home_mine_builders_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListHomeMineBuildersResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_home_mine_builders_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListHomeMineBuildersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_home_of_the_week

> <ListHomeOfTheWeekResponse> list_home_of_the_week

Home of the week: open homes by how many different people signed their guestbook in the last 7 days, most first.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Home of the week: open homes by how many different people signed their guestbook in the last 7 days, most first.
  result = api_instance.list_home_of_the_week
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_home_of_the_week: #{e}"
end
```

#### Using the list_home_of_the_week_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListHomeOfTheWeekResponse>, Integer, Hash)> list_home_of_the_week_with_http_info

```ruby
begin
  # Home of the week: open homes by how many different people signed their guestbook in the last 7 days, most first.
  data, status_code, headers = api_instance.list_home_of_the_week_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListHomeOfTheWeekResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_home_of_the_week_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListHomeOfTheWeekResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_inventory

> <ListInventoryResponse> list_inventory(opts)

List inventory items.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  page: 56, # Integer | 
  limit: 56, # Integer | 
  search: 'search_example', # String | 
  status: 'status_example', # String | 
  kind: 'physical', # String | Physical goods or Web3 assets (NFTs). Omit for both.
  platforms: 'platforms_example', # String | Comma-separated marketplaces, e.g. \"ebay,vinted\". Items live (an active listing) on any of them.
  platform_mode: 'listed', # String | \"not_listed\" inverts `platforms`: items live on none of them. Default \"listed\".
  kits: 'true', # String | \"true\" = only kits (items made of other items), \"false\" = only plain items. Omit for both.
  assignee: 'assignee_example', # String | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id.
  sku: 'sku_example', # String | Exact SKU match: look up the row a supplier product maps to.
  updated_since: Time.parse('2013-10-20T19:20:30+01:00') # Time | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw.
}

begin
  # List inventory items.
  result = api_instance.list_inventory(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory: #{e}"
end
```

#### Using the list_inventory_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListInventoryResponse>, Integer, Hash)> list_inventory_with_http_info(opts)

```ruby
begin
  # List inventory items.
  data, status_code, headers = api_instance.list_inventory_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListInventoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** |  | [optional][default to 1] |
| **limit** | **Integer** |  | [optional][default to 25] |
| **search** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **kind** | **String** | Physical goods or Web3 assets (NFTs). Omit for both. | [optional] |
| **platforms** | **String** | Comma-separated marketplaces, e.g. \&quot;ebay,vinted\&quot;. Items live (an active listing) on any of them. | [optional] |
| **platform_mode** | **String** | \&quot;not_listed\&quot; inverts &#x60;platforms&#x60;: items live on none of them. Default \&quot;listed\&quot;. | [optional] |
| **kits** | **String** | \&quot;true\&quot; &#x3D; only kits (items made of other items), \&quot;false\&quot; &#x3D; only plain items. Omit for both. | [optional] |
| **assignee** | **String** | Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | [optional] |
| **sku** | **String** | Exact SKU match: look up the row a supplier product maps to. | [optional] |
| **updated_since** | **Time** | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw. | [optional] |

### Return type

**ListInventoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_inventory_activity

> <ListInventoryActivityResponse> list_inventory_activity(id, opts)

Activity log for an inventory item (created/sold/edited/etc.).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
opts = {
  limit: 56 # Integer | 
}

begin
  # Activity log for an inventory item (created/sold/edited/etc.).
  result = api_instance.list_inventory_activity(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_activity: #{e}"
end
```

#### Using the list_inventory_activity_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListInventoryActivityResponse>, Integer, Hash)> list_inventory_activity_with_http_info(id, opts)

```ruby
begin
  # Activity log for an inventory item (created/sold/edited/etc.).
  data, status_code, headers = api_instance.list_inventory_activity_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListInventoryActivityResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_activity_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **limit** | **Integer** |  | [optional][default to 50] |

### Return type

**ListInventoryActivityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_inventory_adjustments

> <ListInventoryAdjustmentsResponse> list_inventory_adjustments(opts)

List stock adjustments (the adjustments ledger).

Every stock move newest first: `delta` with `quantityBefore` / `quantityAfter`, `reason` (received, recount, damaged, lost, found, written_off, returned, sold, reserved, released, transfer, correction; null when the move predates reasons and none can be derived), `note`, `actorUserId` and `writeOffCents` (lost / written off at cost, the amount Books posts). Filter with `reason`, `from` / `to` (UTC days, YYYY-MM-DD, inclusive) and `itemId`. Pages by keyset: pass `meta.nextBefore` as `before`; absent on the last page.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  reason: 'sold', # String | 
  from: 'from_example', # String | 
  to: 'to_example', # String | 
  item_id: 'item_id_example', # String | 
  limit: 8.14, # Float | 
  before: 'before_example' # String | 
}

begin
  # List stock adjustments (the adjustments ledger).
  result = api_instance.list_inventory_adjustments(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_adjustments: #{e}"
end
```

#### Using the list_inventory_adjustments_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListInventoryAdjustmentsResponse>, Integer, Hash)> list_inventory_adjustments_with_http_info(opts)

```ruby
begin
  # List stock adjustments (the adjustments ledger).
  data, status_code, headers = api_instance.list_inventory_adjustments_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListInventoryAdjustmentsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_adjustments_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **reason** | **String** |  | [optional] |
| **from** | **String** |  | [optional] |
| **to** | **String** |  | [optional] |
| **item_id** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |
| **before** | **String** |  | [optional] |

### Return type

**ListInventoryAdjustmentsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_inventory_hold_issues

> <ListInventoryHoldIssuesResponse> list_inventory_hold_issues

List the stock problems the holds ledger finds.

`held_but_listed`: every unit of an item is held for a program while a marketplace listing is still live. `expired_hold_unreleased`: a hold ran past its expiry and still keeps its units off sale.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # List the stock problems the holds ledger finds.
  result = api_instance.list_inventory_hold_issues
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_hold_issues: #{e}"
end
```

#### Using the list_inventory_hold_issues_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListInventoryHoldIssuesResponse>, Integer, Hash)> list_inventory_hold_issues_with_http_info

```ruby
begin
  # List the stock problems the holds ledger finds.
  data, status_code, headers = api_instance.list_inventory_hold_issues_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListInventoryHoldIssuesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_hold_issues_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListInventoryHoldIssuesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_inventory_holds

> <ListInventoryHoldsResponse> list_inventory_holds(id, opts)

List the holds on an inventory item.

Each hold names the program that set units aside (`sourceKind`: wholesale_quote, rental_booking, live_lineup, cart, vault_submission, consignment, manual), its record (`sourceId`), how many units and until when. `state` is `active`, `lapsed` (past its expiry, not released yet) or `released`. Holds in force by default; `history=true` adds released ones.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 
opts = {
  history: true # Boolean | 
}

begin
  # List the holds on an inventory item.
  result = api_instance.list_inventory_holds(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_holds: #{e}"
end
```

#### Using the list_inventory_holds_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListInventoryHoldsResponse>, Integer, Hash)> list_inventory_holds_with_http_info(id, opts)

```ruby
begin
  # List the holds on an inventory item.
  data, status_code, headers = api_instance.list_inventory_holds_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListInventoryHoldsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_holds_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **history** | **Boolean** |  | [optional] |

### Return type

**ListInventoryHoldsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_inventory_ids

> <ListListingIdsResponse> list_inventory_ids(opts)

Filter inventory → return matching id list.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  status: 'status_example', # String | Exact inventory status (e.g. active, archived).
  search: 'search_example', # String | Matches the title or brand (case-insensitive substring).
  category: 'category_example', # String | Top-level category of a listing the item is on (category.main).
  platform: 'platform_example', # String | Only items with a platform listing on this platform.
  labels: 'labels_example', # String | Comma-separated labels; an item needs at least one of them.
  kind: 'kind_example', # String | 'physical' or 'web3' (NFTs). Omit, or any other value, for both.
  assignee: 'assignee_example' # String | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id.
}

begin
  # Filter inventory → return matching id list.
  result = api_instance.list_inventory_ids(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_ids: #{e}"
end
```

#### Using the list_inventory_ids_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListListingIdsResponse>, Integer, Hash)> list_inventory_ids_with_http_info(opts)

```ruby
begin
  # Filter inventory → return matching id list.
  data, status_code, headers = api_instance.list_inventory_ids_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListListingIdsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_ids_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | Exact inventory status (e.g. active, archived). | [optional] |
| **search** | **String** | Matches the title or brand (case-insensitive substring). | [optional] |
| **category** | **String** | Top-level category of a listing the item is on (category.main). | [optional] |
| **platform** | **String** | Only items with a platform listing on this platform. | [optional] |
| **labels** | **String** | Comma-separated labels; an item needs at least one of them. | [optional] |
| **kind** | **String** | &#39;physical&#39; or &#39;web3&#39; (NFTs). Omit, or any other value, for both. | [optional] |
| **assignee** | **String** | Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | [optional] |

### Return type

**ListListingIdsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_inventory_reorder

> <ListInventoryReorderResponse> list_inventory_reorder(opts)

List items due a restock (at or below their reorder point).

Items whose `available` stock is at or below their `reorderPoint`, most urgent first (fewest `daysOfCover`, then furthest below the point). `suggestedQty` is `parLevel` minus available (null without a par level), `sold30d` / `dailyVelocity` count live sales of the last 30 days, `lastCostCents` is the unit cost of goods and `preferredSupplier` who the seller reorders from. `meta.total` is every due item; `limit` (1-500, default 100) caps the page.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  limit: 8.14 # Float | 
}

begin
  # List items due a restock (at or below their reorder point).
  result = api_instance.list_inventory_reorder(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_reorder: #{e}"
end
```

#### Using the list_inventory_reorder_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListInventoryReorderResponse>, Integer, Hash)> list_inventory_reorder_with_http_info(opts)

```ruby
begin
  # List items due a restock (at or below their reorder point).
  data, status_code, headers = api_instance.list_inventory_reorder_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListInventoryReorderResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_reorder_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Float** |  | [optional] |

### Return type

**ListInventoryReorderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_inventory_stock_counts

> <ListInventoryStockCountsResponse> list_inventory_stock_counts(opts)

List stock counts.

Cycle counts of one location, one label or the whole store, newest first. `status` is `open` (scanning), `reviewing`, `applied` or `cancelled`. `itemLines` is how many items the count covers and `countedLines` how many of them were scanned or typed so far.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  status: 'cancelled', # String | 
  limit: 8.14 # Float | 
}

begin
  # List stock counts.
  result = api_instance.list_inventory_stock_counts(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_stock_counts: #{e}"
end
```

#### Using the list_inventory_stock_counts_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListInventoryStockCountsResponse>, Integer, Hash)> list_inventory_stock_counts_with_http_info(opts)

```ruby
begin
  # List stock counts.
  data, status_code, headers = api_instance.list_inventory_stock_counts_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListInventoryStockCountsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_stock_counts_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |

### Return type

**ListInventoryStockCountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_inventory_units

> <ListInventoryUnitsResponse> list_inventory_units(id)

List the individually identified units of an inventory item.

Each identifier carries a `strength` describing what it proves: `strong` was recorded before the item sold, `good` at packing, `weak` only after it shipped. The grade is derived from when it was recorded, never from the value itself.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # List the individually identified units of an inventory item.
  result = api_instance.list_inventory_units(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_units: #{e}"
end
```

#### Using the list_inventory_units_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListInventoryUnitsResponse>, Integer, Hash)> list_inventory_units_with_http_info(id)

```ruby
begin
  # List the individually identified units of an inventory item.
  data, status_code, headers = api_instance.list_inventory_units_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListInventoryUnitsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_inventory_units_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**ListInventoryUnitsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_job_appraisals

> <ListJobAppraisalsResponse> list_job_appraisals(opts)

Open price checks appraisers can answer (Collector level 3+ holding 3+ pieces in the category), newest first, optionally one market category. Each has its bounty; meta.payOn says whether bounties are paid yet.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  category: 'category_example', # String | 
  limit: 56 # Integer | 
}

begin
  # Open price checks appraisers can answer (Collector level 3+ holding 3+ pieces in the category), newest first, optionally one market category. Each has its bounty; meta.payOn says whether bounties are paid yet.
  result = api_instance.list_job_appraisals(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_job_appraisals: #{e}"
end
```

#### Using the list_job_appraisals_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListJobAppraisalsResponse>, Integer, Hash)> list_job_appraisals_with_http_info(opts)

```ruby
begin
  # Open price checks appraisers can answer (Collector level 3+ holding 3+ pieces in the category), newest first, optionally one market category. Each has its bounty; meta.payOn says whether bounties are paid yet.
  data, status_code, headers = api_instance.list_job_appraisals_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListJobAppraisalsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_job_appraisals_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **category** | **String** |  | [optional] |
| **limit** | **Integer** |  | [optional] |

### Return type

**ListJobAppraisalsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_job_shifts

> <ListJobShiftsResponse> list_job_shifts(opts)

Open shifts on the Crossly World Jobs board, soonest first: shop staff shifts in boutiques and grading-desk helper shifts, each with its window, place and pay. meta.payOn says whether Crossly is paying jobs yet.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  limit: 56 # Integer | 
}

begin
  # Open shifts on the Crossly World Jobs board, soonest first: shop staff shifts in boutiques and grading-desk helper shifts, each with its window, place and pay. meta.payOn says whether Crossly is paying jobs yet.
  result = api_instance.list_job_shifts(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_job_shifts: #{e}"
end
```

#### Using the list_job_shifts_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListJobShiftsResponse>, Integer, Hash)> list_job_shifts_with_http_info(opts)

```ruby
begin
  # Open shifts on the Crossly World Jobs board, soonest first: shop staff shifts in boutiques and grading-desk helper shifts, each with its window, place and pay. meta.payOn says whether Crossly is paying jobs yet.
  data, status_code, headers = api_instance.list_job_shifts_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListJobShiftsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_job_shifts_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** |  | [optional] |

### Return type

**ListJobShiftsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_locations

> <ListLocationsResponse> list_locations(opts)

List the store's inventory locations (warehouses, zones, shelves, bins).

Flat, each with `parentId` (null = a root), `kind` (warehouse, zone, shelf, bin), `code` (what is printed on the shelf), `capacity` (units it holds at most, or null) and what is there now: `itemCount`, `unitCount` (identified units placed there) and `used` (units). Siblings come in pick-path order (`sortOrder`, then code). `archived=true` adds archived locations.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  archived: true # Boolean | true = archived locations too.
}

begin
  # List the store's inventory locations (warehouses, zones, shelves, bins).
  result = api_instance.list_locations(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_locations: #{e}"
end
```

#### Using the list_locations_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListLocationsResponse>, Integer, Hash)> list_locations_with_http_info(opts)

```ruby
begin
  # List the store's inventory locations (warehouses, zones, shelves, bins).
  data, status_code, headers = api_instance.list_locations_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListLocationsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_locations_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **archived** | **Boolean** | true &#x3D; archived locations too. | [optional] |

### Return type

**ListLocationsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_main_stage_events

> <ListMainStageEventsResponse> list_main_stage_events

Live and upcoming Main Stage events, soonest first: brand launches, creator meetups, talks, live sales and festival shows, each with its window and host lineup.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Live and upcoming Main Stage events, soonest first: brand launches, creator meetups, talks, live sales and festival shows, each with its window and host lineup.
  result = api_instance.list_main_stage_events
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_main_stage_events: #{e}"
end
```

#### Using the list_main_stage_events_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListMainStageEventsResponse>, Integer, Hash)> list_main_stage_events_with_http_info

```ruby
begin
  # Live and upcoming Main Stage events, soonest first: brand launches, creator meetups, talks, live sales and festival shows, each with its window and host lineup.
  data, status_code, headers = api_instance.list_main_stage_events_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListMainStageEventsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_main_stage_events_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListMainStageEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_restock_orders

> <ListRestockOrdersResponse> list_restock_orders(opts)

List restock purchase orders.

Purchase orders to restock from a supplier, newest first. `status` is `draft`, `ordered`, `received` or `closed`. `totalCents` is the lines plus `shippingCents`; `unitsReceived` of `unitsOrdered` have come in; `fundingDrawId` is set once it was paid with Crossly Funding.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  status: 'draft', # String | 
  limit: 8.14 # Float | 
}

begin
  # List restock purchase orders.
  result = api_instance.list_restock_orders(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_restock_orders: #{e}"
end
```

#### Using the list_restock_orders_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListRestockOrdersResponse>, Integer, Hash)> list_restock_orders_with_http_info(opts)

```ruby
begin
  # List restock purchase orders.
  data, status_code, headers = api_instance.list_restock_orders_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListRestockOrdersResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_restock_orders_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |

### Return type

**ListRestockOrdersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_auction_room_lots

> <ListSpatialAuctionRoomLotsResponse> list_spatial_auction_room_lots(scene_id)

The catalogue: every lot in the session this room is hosting.

In lot-number order, which is the order the auctioneer reaches them. Each row carries the same fields as the current lot — `minimumNextBidCents` is the figure the bid transaction evaluates against, and every amount is CENTS. A lot with a `hammerAt` has been sold and one with `skipped: true` failed its reserve; neither takes further bids. The reserve AMOUNT is absent by design and `reserveMet` is the only thing said about it. Which lot is UP is not derivable from this list — the auctioneer is the authority and may skip ahead — so take that from the room state endpoint rather than from the lowest open lot number. A room hosting nothing answers an empty list, not a 404: 404 here means the room does not exist or you may not enter it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
scene_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # The catalogue: every lot in the session this room is hosting.
  result = api_instance.list_spatial_auction_room_lots(scene_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_auction_room_lots: #{e}"
end
```

#### Using the list_spatial_auction_room_lots_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialAuctionRoomLotsResponse>, Integer, Hash)> list_spatial_auction_room_lots_with_http_info(scene_id)

```ruby
begin
  # The catalogue: every lot in the session this room is hosting.
  data, status_code, headers = api_instance.list_spatial_auction_room_lots_with_http_info(scene_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialAuctionRoomLotsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_auction_room_lots_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **scene_id** | **String** |  |  |

### Return type

**ListSpatialAuctionRoomLotsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_auction_rooms

> <ListSpatialAuctionRoomsResponse> list_spatial_auction_rooms

Rooms of yours that are hosting an auction.

One row per room you OWN that currently has a live-auction session bound into it, with that session's title, status and schedule joined in so you do not have to fetch each one to find out whether anything is running. Empty is the ordinary answer: hosting nothing is the normal state of every room on the platform. This is deliberately not \"rooms I could bid in\" — that is the public directory at /api/v1/spatial/public, and enumerating every stranger's saleroom here would be a different endpoint wearing this one's name. `topics.auction` is the WebSocket topic the price moves on; `topics.room` is null until the room has been shared.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Rooms of yours that are hosting an auction.
  result = api_instance.list_spatial_auction_rooms
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_auction_rooms: #{e}"
end
```

#### Using the list_spatial_auction_rooms_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialAuctionRoomsResponse>, Integer, Hash)> list_spatial_auction_rooms_with_http_info

```ruby
begin
  # Rooms of yours that are hosting an auction.
  data, status_code, headers = api_instance.list_spatial_auction_rooms_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialAuctionRoomsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_auction_rooms_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListSpatialAuctionRoomsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_deed_listings

> <ListSpatialDeedListingsResponse> list_spatial_deed_listings

Plots for resale.

Live resale listings, cheapest first: address, `priceCents` (paid in CBX at spot), Crossly's `feeCents` (the 2% CBX skim), weekly maintenance, and the deed's `status` and `paidThrough` — a buyer inherits the maintenance clock. `?street=` narrows to one street.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Plots for resale.
  result = api_instance.list_spatial_deed_listings
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_deed_listings: #{e}"
end
```

#### Using the list_spatial_deed_listings_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialDeedListingsResponse>, Integer, Hash)> list_spatial_deed_listings_with_http_info

```ruby
begin
  # Plots for resale.
  data, status_code, headers = api_instance.list_spatial_deed_listings_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialDeedListingsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_deed_listings_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListSpatialDeedListingsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_employee_sessions

> <ListSpatialEmployeeSessionsResponse> list_spatial_employee_sessions(opts)

The itemised bill: one row per customer-conversation.

Newest first, filtered by `since`/`until` (ISO 8601, default 30 days, max 366) and optionally by `sceneId`. `unpaidOnly` narrows to the conversations that settled without payment. This is what makes a usage total checkable by hand: each row carries the interval it was priced from. `engagedMs` is SERVER-measured, from two timestamps this server wrote — no client reports its own duration anywhere in this feature — and it is null, not zero, while the conversation is still running. `settledAt` null with an `endedAt` set means billing has not yet run; `unpaidReason` set means it ran and moved nothing. Base units are STRINGS (64-bit integers). THE CUSTOMER IS NOT NAMED. Billing is per customer, but no row here carries a visitor identity — a bill is an account of what was spent, not a list of who walked in, and publishing the user ids of strangers through a seller API key is a different feature with a different consent question.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  since: 'since_example', # String | 
  _until: '_until_example', # String | 
  scene_id: '38400000-8cf0-11bd-b23e-10b96e4ef00d', # String | 
  unpaid_only: true, # Boolean | 
  page: 56, # Integer | 
  limit: 56 # Integer | 
}

begin
  # The itemised bill: one row per customer-conversation.
  result = api_instance.list_spatial_employee_sessions(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_employee_sessions: #{e}"
end
```

#### Using the list_spatial_employee_sessions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialEmployeeSessionsResponse>, Integer, Hash)> list_spatial_employee_sessions_with_http_info(opts)

```ruby
begin
  # The itemised bill: one row per customer-conversation.
  data, status_code, headers = api_instance.list_spatial_employee_sessions_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialEmployeeSessionsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_employee_sessions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **since** | **String** |  | [optional] |
| **_until** | **String** |  | [optional] |
| **scene_id** | **String** |  | [optional] |
| **unpaid_only** | **Boolean** |  | [optional][default to false] |
| **page** | **Integer** |  | [optional][default to 1] |
| **limit** | **Integer** |  | [optional][default to 25] |

### Return type

**ListSpatialEmployeeSessionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_employee_usage

> <ListSpatialEmployeeUsageResponse> list_spatial_employee_usage(opts)

What your shop employees cost over a period, per room.

One row per room that had at least one conversation in the window; rooms with none are ABSENT rather than reported as zero. `since`/`until` are ISO 8601 and default to the last 30 days, and a window may span at most 366 days — longer is a 400, not a silently shortened period. Money: `billedCents` is COSM cents that were actually charged, and it is the figure to report. `burnBaseUnits` and `poolBaseUnits` are COSM base units as STRINGS because they are 64-bit integers — half the fee is destroyed and half moves to the employee-tax pool. `openConversations` are running right now: measured, not yet billed, and contributing 0 to every money field until they settle, so a total read mid-conversation is a floor rather than a final figure. `unpaidConversations` were settled WITHOUT payment — the seller was short of COSM or COSM is not live on this deployment — and each of those also suspended the employee in that room; they are not a debt and will never be retried. `meta.totals` is the same window summed in the database, not the sum of the rows. `meta.rate` restates the price so a figure can be checked by hand: billing is per STARTED minute, per CUSTOMER, only while somebody is engaged. An employee standing in an empty shop costs nothing.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  since: 'since_example', # String | 
  _until: '_until_example', # String | 
  scene_id: '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
}

begin
  # What your shop employees cost over a period, per room.
  result = api_instance.list_spatial_employee_usage(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_employee_usage: #{e}"
end
```

#### Using the list_spatial_employee_usage_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialEmployeeUsageResponse>, Integer, Hash)> list_spatial_employee_usage_with_http_info(opts)

```ruby
begin
  # What your shop employees cost over a period, per room.
  data, status_code, headers = api_instance.list_spatial_employee_usage_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialEmployeeUsageResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_employee_usage_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **since** | **String** |  | [optional] |
| **_until** | **String** |  | [optional] |
| **scene_id** | **String** |  | [optional] |

### Return type

**ListSpatialEmployeeUsageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_moments

> <ListSpatialMomentsResponse> list_spatial_moments(opts)

Your moment emotes, newest first: unbox (a Crossly purchase delivered), slab_flip (a card graded through Crossly Grading), handshake (a trade-table shake settled). Each plays once in a room; playedAt is null until then. ready=true lists only the unplayed ones.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  limit: 56, # Integer | 
  ready: 'true' # String | 
}

begin
  # Your moment emotes, newest first: unbox (a Crossly purchase delivered), slab_flip (a card graded through Crossly Grading), handshake (a trade-table shake settled). Each plays once in a room; playedAt is null until then. ready=true lists only the unplayed ones.
  result = api_instance.list_spatial_moments(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_moments: #{e}"
end
```

#### Using the list_spatial_moments_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialMomentsResponse>, Integer, Hash)> list_spatial_moments_with_http_info(opts)

```ruby
begin
  # Your moment emotes, newest first: unbox (a Crossly purchase delivered), slab_flip (a card graded through Crossly Grading), handshake (a trade-table shake settled). Each plays once in a room; playedAt is null until then. ready=true lists only the unplayed ones.
  data, status_code, headers = api_instance.list_spatial_moments_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialMomentsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_moments_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** |  | [optional] |
| **ready** | **String** |  | [optional] |

### Return type

**ListSpatialMomentsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_party_wishlist

> <CreateWorldPartyWishlistResponse> list_spatial_party_wishlist

Your party's shared wishlist, newest first: each listing (title, price in cents, image, shop slug while it is live), who added it, and every member's thumb up or down with the totals. Empty when you are in no party.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your party's shared wishlist, newest first: each listing (title, price in cents, image, shop slug while it is live), who added it, and every member's thumb up or down with the totals. Empty when you are in no party.
  result = api_instance.list_spatial_party_wishlist
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_party_wishlist: #{e}"
end
```

#### Using the list_spatial_party_wishlist_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateWorldPartyWishlistResponse>, Integer, Hash)> list_spatial_party_wishlist_with_http_info

```ruby
begin
  # Your party's shared wishlist, newest first: each listing (title, price in cents, image, shop slug while it is live), who added it, and every member's thumb up or down with the totals. Empty when you are in no party.
  data, status_code, headers = api_instance.list_spatial_party_wishlist_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateWorldPartyWishlistResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_party_wishlist_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**CreateWorldPartyWishlistResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_public

> <ListSpatialPublicResponse> list_spatial_public

Public rooms anyone can walk into.

The directory behind world-hopping. A room becomes public when its owner shares it; this lists those, newest first, with enough to draw a doorway AND enough to choose one — name, slug, category, itemCount, up to four previewImages, forSaleCount, a priceFromCents/priceToCents band and updatedAt. The band is the cheapest and dearest thing for sale in the room, never a quote for one object: /api/public/spatial/{slug}/offers is the authority on that. Fetch the room itself from /api/public/spatial/{slug}. Rooms with no items are omitted: an empty room is not a destination.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Public rooms anyone can walk into.
  result = api_instance.list_spatial_public
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_public: #{e}"
end
```

#### Using the list_spatial_public_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialPublicResponse>, Integer, Hash)> list_spatial_public_with_http_info

```ruby
begin
  # Public rooms anyone can walk into.
  data, status_code, headers = api_instance.list_spatial_public_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialPublicResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_public_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListSpatialPublicResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_public_offers

> <ListSpatialPublicOffersResponse> list_spatial_public_offers(slug)

What is for sale in a shared room.

Price, stock, condition and grade for everything in the room its owner is actually selling. Correlate to the room by `itemId`, which is the SAME id the scene payload publishes per item — never by title. An item in the room with no row here is not for sale; an empty array means the owner is showing the collection rather than selling it, which is a different answer from a 404 (no such shared room). SEPARATE CALL ON PURPOSE: the room's geometry is stable for minutes, a price is not — it changes whenever the seller edits a listing. Re-read this before quoting, and do not cache a price alongside a cached room. `priceCents` is CENTS. `available` is remaining stock, or null when the listing declares none; null is unknown, not zero. Where an item sits inside more than one active listing, the offer quoted is the one for that item alone rather than a bundle it belongs to.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
slug = 'slug_example' # String | 

begin
  # What is for sale in a shared room.
  result = api_instance.list_spatial_public_offers(slug)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_public_offers: #{e}"
end
```

#### Using the list_spatial_public_offers_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialPublicOffersResponse>, Integer, Hash)> list_spatial_public_offers_with_http_info(slug)

```ruby
begin
  # What is for sale in a shared room.
  data, status_code, headers = api_instance.list_spatial_public_offers_with_http_info(slug)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialPublicOffersResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_public_offers_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **slug** | **String** |  |  |

### Return type

**ListSpatialPublicOffersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_scene_movements

> <ListSpatialSceneMovementsResponse> list_spatial_scene_movements(id)

Stock movements in a room over a time window.

One row per physical transition: which item, from which node, to which node, when, and of what kind (placed/moved/picked/shipped/received/removed). Nodes are referenced by id; the `fromCode`/`toCode` strings are display snapshots of the location code AT THE TIME and are not stable identifiers — correlate on the node ids. `since`/`until` are ISO timestamps, defaulting to the last seven days and clamped to 90. Movements are NOT attributed to individual team members on this surface: a token has no team role, so there is no honest way to decide whether its holder may see who did the work.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Stock movements in a room over a time window.
  result = api_instance.list_spatial_scene_movements(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_scene_movements: #{e}"
end
```

#### Using the list_spatial_scene_movements_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialSceneMovementsResponse>, Integer, Hash)> list_spatial_scene_movements_with_http_info(id)

```ruby
begin
  # Stock movements in a room over a time window.
  data, status_code, headers = api_instance.list_spatial_scene_movements_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialSceneMovementsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_scene_movements_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

**ListSpatialSceneMovementsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_scenes

> <ListSpatialScenesResponse> list_spatial_scenes

The rooms this account has.

The seller's ONE shop (kind `shop`, every display in one boutique) and their warehouse. Both are created on first read rather than requiring setup, so this call is safe to treat as the entry point. Older per-category rooms may also be listed as kind `collection`; they are no longer created or shown to visitors.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # The rooms this account has.
  result = api_instance.list_spatial_scenes
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_scenes: #{e}"
end
```

#### Using the list_spatial_scenes_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialScenesResponse>, Integer, Hash)> list_spatial_scenes_with_http_info

```ruby
begin
  # The rooms this account has.
  data, status_code, headers = api_instance.list_spatial_scenes_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialScenesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_scenes_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListSpatialScenesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_shop_addresses

> <ListSpatialShopAddressesResponse> list_spatial_shop_addresses

Your shop's addresses.

One per street your shop stands on, Main Street first.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Your shop's addresses.
  result = api_instance.list_spatial_shop_addresses
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_shop_addresses: #{e}"
end
```

#### Using the list_spatial_shop_addresses_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialShopAddressesResponse>, Integer, Hash)> list_spatial_shop_addresses_with_http_info

```ruby
begin
  # Your shop's addresses.
  data, status_code, headers = api_instance.list_spatial_shop_addresses_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialShopAddressesResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_shop_addresses_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListSpatialShopAddressesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_staffing

> <ListSpatialStaffingResponse> list_spatial_staffing

Shops you work in.

Each shop you hold a live staff grant on, with your wage.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Shops you work in.
  result = api_instance.list_spatial_staffing
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_staffing: #{e}"
end
```

#### Using the list_spatial_staffing_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialStaffingResponse>, Integer, Hash)> list_spatial_staffing_with_http_info

```ruby
begin
  # Shops you work in.
  data, status_code, headers = api_instance.list_spatial_staffing_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialStaffingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_staffing_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListSpatialStaffingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_street_mine

> <ListSpatialStreetMineResponse> list_spatial_street_mine

Streets your store holds.

Streets the store (`X-Storefront-Id`, else your default store) holds or asked to found, newest first: `status` (pending review, approved, founding, active, dormant, rejected, released), `upkeep` (active, grace, delinquent -- a delinquent owner collects no stall rent; three weeks late the street is foreclosed and closed), `paidThrough`, `admission`, `occupied` of `plotCount`, `pendingApplications`, and Crossly's `reviewNote`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Streets your store holds.
  result = api_instance.list_spatial_street_mine
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_street_mine: #{e}"
end
```

#### Using the list_spatial_street_mine_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialStreetMineResponse>, Integer, Hash)> list_spatial_street_mine_with_http_info

```ruby
begin
  # Streets your store holds.
  data, status_code, headers = api_instance.list_spatial_street_mine_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialStreetMineResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_street_mine_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListSpatialStreetMineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_spatial_streets

> <ListSpatialStreetsResponse> list_spatial_streets

Every street in the world.

Active streets with `plotCount` and how many plots are `occupied`. `platform: true` is Crossly's own street (Main Street), where every public shop has a plot.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Every street in the world.
  result = api_instance.list_spatial_streets
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_streets: #{e}"
end
```

#### Using the list_spatial_streets_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListSpatialStreetsResponse>, Integer, Hash)> list_spatial_streets_with_http_info

```ruby
begin
  # Every street in the world.
  data, status_code, headers = api_instance.list_spatial_streets_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListSpatialStreetsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_spatial_streets_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListSpatialStreetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_world_blocks

> <ListWorldBlocksResponse> list_world_blocks

The people you blocked in Crossly World, as you saw them (label, never the account behind a pseudonym), oldest first. Blocks are made in a room, on the person.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # The people you blocked in Crossly World, as you saw them (label, never the account behind a pseudonym), oldest first. Blocks are made in a room, on the person.
  result = api_instance.list_world_blocks
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_world_blocks: #{e}"
end
```

#### Using the list_world_blocks_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListWorldBlocksResponse>, Integer, Hash)> list_world_blocks_with_http_info

```ruby
begin
  # The people you blocked in Crossly World, as you saw them (label, never the account behind a pseudonym), oldest first. Blocks are made in a room, on the person.
  data, status_code, headers = api_instance.list_world_blocks_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListWorldBlocksResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_world_blocks_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**ListWorldBlocksResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_world_item_search

> <ListWorldItemSearchResponse> list_world_item_search(opts)

Find an item on a shelf anywhere in Crossly World: what public rooms have for sale now, by title or catalogue name (q, 2+ characters). Each hit names the room (roomSlug) and the item (itemId); /c/<roomSlug>?item=<itemId> opens it there.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  q: 'q_example' # String | 
}

begin
  # Find an item on a shelf anywhere in Crossly World: what public rooms have for sale now, by title or catalogue name (q, 2+ characters). Each hit names the room (roomSlug) and the item (itemId); /c/<roomSlug>?item=<itemId> opens it there.
  result = api_instance.list_world_item_search(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_world_item_search: #{e}"
end
```

#### Using the list_world_item_search_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListWorldItemSearchResponse>, Integer, Hash)> list_world_item_search_with_http_info(opts)

```ruby
begin
  # Find an item on a shelf anywhere in Crossly World: what public rooms have for sale now, by title or catalogue name (q, 2+ characters). Each hit names the room (roomSlug) and the item (itemId); /c/<roomSlug>?item=<itemId> opens it there.
  data, status_code, headers = api_instance.list_world_item_search_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListWorldItemSearchResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_world_item_search_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **q** | **String** |  | [optional] |

### Return type

**ListWorldItemSearchResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_world_room_wants

> <ListWorldRoomWantsResponse> list_world_room_wants(scene_id)

Items your room shows but does not sell that visitors said they would buy (\"I'd buy this\"), most wanted first: itemId and how many people.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
scene_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 

begin
  # Items your room shows but does not sell that visitors said they would buy (\"I'd buy this\"), most wanted first: itemId and how many people.
  result = api_instance.list_world_room_wants(scene_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_world_room_wants: #{e}"
end
```

#### Using the list_world_room_wants_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListWorldRoomWantsResponse>, Integer, Hash)> list_world_room_wants_with_http_info(scene_id)

```ruby
begin
  # Items your room shows but does not sell that visitors said they would buy (\"I'd buy this\"), most wanted first: itemId and how many people.
  data, status_code, headers = api_instance.list_world_room_wants_with_http_info(scene_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListWorldRoomWantsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->list_world_room_wants_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **scene_id** | **String** |  |  |

### Return type

**ListWorldRoomWantsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## search_inventory_units

> <SearchInventoryUnitsResponse> search_inventory_units(opts)

Search the identified units of your store (serials, IMEIs) across every item.

`q` matches a serial / IMEI anywhere in an identifier after normalisation (uppercase, spaces and dashes ignored), or the item title / SKU. Filter with `status` (available, reserved, sold, returned, written_off), `locationId` (units placed there) and `itemId`. Newest change first; `limit` 1-100 (default 50) and `offset`. `meta.total` is the match count, `meta.nextOffset` the next page (absent on the last). Each identifier carries its `strength` (strong / good / weak), graded from when it was recorded relative to the sale. The store is the one the `X-Storefront-Id` header names (the default store without one).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  q: 'q_example', # String | 
  status: 'available', # String | 
  location_id: 'location_id_example', # String | 
  item_id: 'item_id_example', # String | 
  limit: 8.14, # Float | 
  offset: 8.14 # Float | 
}

begin
  # Search the identified units of your store (serials, IMEIs) across every item.
  result = api_instance.search_inventory_units(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->search_inventory_units: #{e}"
end
```

#### Using the search_inventory_units_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SearchInventoryUnitsResponse>, Integer, Hash)> search_inventory_units_with_http_info(opts)

```ruby
begin
  # Search the identified units of your store (serials, IMEIs) across every item.
  data, status_code, headers = api_instance.search_inventory_units_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SearchInventoryUnitsResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->search_inventory_units_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **q** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **location_id** | **String** |  | [optional] |
| **item_id** | **String** |  | [optional] |
| **limit** | **Float** |  | [optional] |
| **offset** | **Float** |  | [optional] |

### Return type

**SearchInventoryUnitsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_inventory

> <CreateInventoryResponse> update_inventory(id, update_inventory_request)

Update an inventory item (partial).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
update_inventory_request = Crossly::UpdateInventoryRequest.new # UpdateInventoryRequest | 

begin
  # Update an inventory item (partial).
  result = api_instance.update_inventory(id, update_inventory_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_inventory: #{e}"
end
```

#### Using the update_inventory_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateInventoryResponse>, Integer, Hash)> update_inventory_with_http_info(id, update_inventory_request)

```ruby
begin
  # Update an inventory item (partial).
  data, status_code, headers = api_instance.update_inventory_with_http_info(id, update_inventory_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateInventoryResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_inventory_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_inventory_request** | **UpdateInventoryRequest** |  |  |

### Return type

**CreateInventoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_inventory_assignee

> <UpdateOrderAssigneeResponse> update_inventory_assignee

Assign many inventory items to a teammate, round robin across several, or unassign them (null).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Assign many inventory items to a teammate, round robin across several, or unassign them (null).
  result = api_instance.update_inventory_assignee
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_inventory_assignee: #{e}"
end
```

#### Using the update_inventory_assignee_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateOrderAssigneeResponse>, Integer, Hash)> update_inventory_assignee_with_http_info

```ruby
begin
  # Assign many inventory items to a teammate, round robin across several, or unassign them (null).
  data, status_code, headers = api_instance.update_inventory_assignee_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateOrderAssigneeResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_inventory_assignee_with_http_info: #{e}"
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


## update_inventory_assignee_by_id

> <UpdateOrderAssigneeByIdResponse> update_inventory_assignee_by_id(id)

Assign one inventory item to a teammate, or unassign it (null).

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 

begin
  # Assign one inventory item to a teammate, or unassign it (null).
  result = api_instance.update_inventory_assignee_by_id(id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_inventory_assignee_by_id: #{e}"
end
```

#### Using the update_inventory_assignee_by_id_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateOrderAssigneeByIdResponse>, Integer, Hash)> update_inventory_assignee_by_id_with_http_info(id)

```ruby
begin
  # Assign one inventory item to a teammate, or unassign it (null).
  data, status_code, headers = api_instance.update_inventory_assignee_by_id_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateOrderAssigneeByIdResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_inventory_assignee_by_id_with_http_info: #{e}"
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


## update_inventory_kit

> <UpdateInventoryKitResponse> update_inventory_kit(id, update_inventory_kit_request)

Set an inventory kit's contents.

Send `components`: `[{ componentItemId, qty }]`, the full contents (qty = units of that item one kit uses). The item becomes a kit; an empty list makes it a plain item again. Returns the kit (`kit`, as GET /v1/inventory/:id/kit) and, when its count changed and was pushed to its marketplaces, `cascade`. 400 `inventory_kit_self` (a kit cannot contain itself), `inventory_kit_duplicate`, `inventory_kit_qty`, `inventory_kit_too_many`, `inventory_kit_nested` (a kit inside a kit, or this item is already in a kit), `inventory_kit_component_not_found`. A kit's stock cannot be adjusted directly: `inventory_kit_stock_derived`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 
update_inventory_kit_request = Crossly::UpdateInventoryKitRequest.new({components: [Crossly::UpdateInventoryKitRequestComponents.new({component_item_id: 'component_item_id_example', qty: 3.56})]}) # UpdateInventoryKitRequest | 

begin
  # Set an inventory kit's contents.
  result = api_instance.update_inventory_kit(id, update_inventory_kit_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_inventory_kit: #{e}"
end
```

#### Using the update_inventory_kit_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateInventoryKitResponse>, Integer, Hash)> update_inventory_kit_with_http_info(id, update_inventory_kit_request)

```ruby
begin
  # Set an inventory kit's contents.
  data, status_code, headers = api_instance.update_inventory_kit_with_http_info(id, update_inventory_kit_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateInventoryKitResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_inventory_kit_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_inventory_kit_request** | **UpdateInventoryKitRequest** |  |  |

### Return type

**UpdateInventoryKitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_inventory_label_print_setting

> <GetInventoryLabelPrintSettingResponse> update_inventory_label_print_setting

Set the store's default label template and fields.

Send `template` and/or `fields` (the full list); unknown keys are a 400. Templates: `sku_qr_2x1` (2 × 1 in roll, QR + text), `sku_barcode_2x1` (2 × 1 in roll, Code 128 of the SKU), `bin_4x6` (4 × 6 in: code large, QR, barcode), `avery_5160` (Letter sheet of 30). Fields: `title`, `sku`, `price`, `location`, `size`.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new

begin
  # Set the store's default label template and fields.
  result = api_instance.update_inventory_label_print_setting
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_inventory_label_print_setting: #{e}"
end
```

#### Using the update_inventory_label_print_setting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetInventoryLabelPrintSettingResponse>, Integer, Hash)> update_inventory_label_print_setting_with_http_info

```ruby
begin
  # Set the store's default label template and fields.
  data, status_code, headers = api_instance.update_inventory_label_print_setting_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetInventoryLabelPrintSettingResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_inventory_label_print_setting_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**GetInventoryLabelPrintSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_location

> <LocationResponse> update_location(id, update_location_request)

Change an inventory location.

Any of `code`, `name`, `kind`, `capacity` (null = no limit), `parentId` (null = top level; never inside itself or another store) and `sortOrder`. A new code is written onto every item there (their storage bin) at once.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
update_location_request = Crossly::UpdateLocationRequest.new # UpdateLocationRequest | 

begin
  # Change an inventory location.
  result = api_instance.update_location(id, update_location_request)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_location: #{e}"
end
```

#### Using the update_location_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LocationResponse>, Integer, Hash)> update_location_with_http_info(id, update_location_request)

```ruby
begin
  # Change an inventory location.
  data, status_code, headers = api_instance.update_location_with_http_info(id, update_location_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LocationResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_location_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_location_request** | **UpdateLocationRequest** |  |  |

### Return type

**LocationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_restock_order

> <CreateRestockOrderResponse> update_restock_order(id, opts)

Update a restock purchase order, send it or close it.

Lines and the supplier change only on a `draft` (409 `restock_order_locked` after); shipping until the first receipt. `status: ordered` sends a draft; `status: closed` finishes any open order, received in part or not at all. 409 `restock_order_closed` once closed.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
id = 'id_example' # String | 
opts = {
  update_restock_order_request: Crossly::UpdateRestockOrderRequest.new # UpdateRestockOrderRequest | 
}

begin
  # Update a restock purchase order, send it or close it.
  result = api_instance.update_restock_order(id, opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_restock_order: #{e}"
end
```

#### Using the update_restock_order_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateRestockOrderResponse>, Integer, Hash)> update_restock_order_with_http_info(id, opts)

```ruby
begin
  # Update a restock purchase order, send it or close it.
  data, status_code, headers = api_instance.update_restock_order_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateRestockOrderResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_restock_order_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_restock_order_request** | **UpdateRestockOrderRequest** |  | [optional] |

### Return type

**CreateRestockOrderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_spatial_employee_config

> <UpdateSpatialEmployeeConfigResponse> update_spatial_employee_config(opts)

Create or replace the shop employee in one of your rooms.

A full replace, not a patch: every field is written from this body, so read GET /api/v1/spatial/employee/config first and send it back changed. Owner-only — a room this account does not own answers 404, the same as one that does not exist. `brainKind` is idle (stands there), rules (`rules` evaluated in order, first match wins, max 12) or agent (your endpoint decides, and an endpoint URL is then required). A rule is `{ when, afterSeconds?, do: { act, line?, offerId?, itemId? } }`; `when` and `do.act` must come from the published vocabularies and anything else is a 400. NOTHING IN A RULE CARRIES A PRICE — `do.offerId` is a key into your own offers and the server prices it, so an employee can propose a discount it cannot grant. `displayName` and `do.line` must be printable ASCII: they are drawn in the room from a fixed glyph atlas and anything else renders as a floating box, so they are refused rather than silently rewritten. `agentEndpointUrl` is resolved and validated before it is stored — a public-looking hostname that answers with a private address is refused here rather than accepted and then never called. THE SIGNING SECRET IS RETURNED AT MOST ONCE, in the response that MINTS it: when you pass `rotateSecret: true`, or when you set an agent endpoint on a room that had no secret. Store it then — there is no read path that will ever return it again, and `hasAgentSecret` is all any GET will say. Send an Idempotency-Key if you might retry a rotation: without one, a retried rotate mints a SECOND secret and invalidates the one you just received. Saving anything also CLEARS a suspension — if the employee was paused for want of COSM it is back on the floor, and will be paused again by the next refused charge. Note what this endpoint cannot do: it cannot start a conversation. Engagements are emitted by the room as it is drawn, and they are what costs money.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
opts = {
  update_spatial_employee_config_request: Crossly::UpdateSpatialEmployeeConfigRequest.new({scene_id: 'scene_id_example', enabled: false, display_name: 'display_name_example', brain_kind: 'rules'}) # UpdateSpatialEmployeeConfigRequest | 
}

begin
  # Create or replace the shop employee in one of your rooms.
  result = api_instance.update_spatial_employee_config(opts)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_spatial_employee_config: #{e}"
end
```

#### Using the update_spatial_employee_config_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateSpatialEmployeeConfigResponse>, Integer, Hash)> update_spatial_employee_config_with_http_info(opts)

```ruby
begin
  # Create or replace the shop employee in one of your rooms.
  data, status_code, headers = api_instance.update_spatial_employee_config_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateSpatialEmployeeConfigResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_spatial_employee_config_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_spatial_employee_config_request** | **UpdateSpatialEmployeeConfigRequest** |  | [optional] |

### Return type

**UpdateSpatialEmployeeConfigResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_spatial_shop_staff_wage

> <UpdateSpatialShopStaffWageResponse> update_spatial_shop_staff_wage(grant_id)

Set a staff member's weekly wage.

Body `{ wageWeeklyCents }` ($1-$2,000), or null to clear it.

### Examples

```ruby
require 'time'
require 'crossly'
# setup authorization
Crossly.configure do |config|
  # Configure Bearer authorization: PersonalAccessToken
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Crossly::InventoryApi.new
grant_id = 'grant_id_example' # String | 

begin
  # Set a staff member's weekly wage.
  result = api_instance.update_spatial_shop_staff_wage(grant_id)
  p result
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_spatial_shop_staff_wage: #{e}"
end
```

#### Using the update_spatial_shop_staff_wage_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateSpatialShopStaffWageResponse>, Integer, Hash)> update_spatial_shop_staff_wage_with_http_info(grant_id)

```ruby
begin
  # Set a staff member's weekly wage.
  data, status_code, headers = api_instance.update_spatial_shop_staff_wage_with_http_info(grant_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateSpatialShopStaffWageResponse>
rescue Crossly::ApiError => e
  puts "Error when calling InventoryApi->update_spatial_shop_staff_wage_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **grant_id** | **String** |  |  |

### Return type

**UpdateSpatialShopStaffWageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

