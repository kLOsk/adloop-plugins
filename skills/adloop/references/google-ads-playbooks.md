<!-- Generated from the AdLoop rules. Do not edit by hand. -->

# AdLoop: Google Ads step-by-step patterns

Part of the AdLoop skill. The write workflow and the safety rules in SKILL.md apply to everything here.

### When user asks about performance or "how are my ads doing"

1. Call `get_campaign_performance` for the relevant date range
2. If results include Performance Max campaigns (`campaign.advertising_channel_type = PERFORMANCE_MAX`), also call `get_pmax_performance` for asset group ad strength and network breakdown — PMax campaigns need different analysis than Search campaigns
3. If they mention conversions, CPA, or "is it worth it", call `analyze_campaign_conversions` instead — it gives Ads + GA4 data in one call with GDPR-aware cost-per-conversion
4. If they mention specific keywords or search terms, also call `get_keyword_performance` or `get_search_terms`
5. Present a summary with the key metrics: spend (`cost`), clicks, conversions, CPA (`cpa`), CTR
6. Highlight anything concerning: zero conversions, high CPA, low quality scores, wasteful search terms, converting campaigns that lose impression share to budget
7. If performance moved (spend, clicks or conversions up or down sharply), call `get_change_history` for the days before the shift to see who changed budgets, bids, keywords or ads, including auto-applied recommendations. Also check `get_ad_performance` for `DISAPPROVED` or `APPROVED_LIMITED` ads: a disapproval silently stops ads from serving
8. Compare against best practices (see Marketing Best Practices section)
9. If the account has active Google recommendations, mention that `get_recommendations` can surface Google's suggestions for improvement

### When user asks about conversions or conversion drops

1. Call `attribution_check` with relevant date range and `conversion_events` if the user mentions specific events (e.g. sign_up, purchase) — this does the Ads vs GA4 comparison in one call and auto-generates insights
2. If the discrepancy needs page-level drill-down, call `landing_page_analysis` to see which pages get paid traffic but don't convert
3. Call `get_search_terms` to see if search intent shifted
4. Call `get_change_history` covering the days before the drop: budget cuts, bid strategy or target changes, paused keywords or ads, and auto-applied recommendations explain most sudden drops. Check `get_ad_performance` for newly `DISAPPROVED` or `APPROVED_LIMITED` ads in the affected campaigns
5. **Before concluding tracking is broken:** Check the `insights` from `attribution_check` — it already factors in GDPR consent gaps. Only diagnose a tracking issue if the tool's insights suggest it.
6. If the user's codebase is accessible (for example in Cursor or Claude Code), search for recent changes to the affected pages
7. Present a unified diagnosis combining the cross-reference tool insights with code analysis

### When user wants to create an ad

1. Call `get_campaign_performance` to understand existing campaign structure and find the right campaign ID
2. **Pre-write checks (CRITICAL):**
   - Is the target campaign's bidding strategy appropriate? MANUAL_CPC campaigns should NOT get more ads before fixing bidding.
   - Does the campaign have any conversions? If it has significant spend and zero conversions, WARN the user that adding ads won't help — conversion tracking and campaign setup need fixing first.
   - What are the quality scores? If all keywords are below 5, improving ad relevance and landing pages matters more than new ads.
3. Use `run_gaql` to find ad group IDs (the query for a campaign's ad groups is in `get_gaql_reference`)
4. Call `get_tracking_events` to verify conversion tracking exists
5. If codebase is accessible, read the landing page code to extract value propositions and determine the language. **Verify the final_url page actually exists** — check route definitions or confirm the URL is live. NEVER use a URL you haven't verified.
6. Call `draft_responsive_search_ad` with at least 8-10 diverse headlines and 3-4 descriptions. Write copy in the correct language — if the landing page is multilingual or the language is unclear, ask the user before writing. Follow the "Ad Copy Character Limits" section — count characters for every headline before generating
7. **Pinning (use sparingly).** By default, give headlines and descriptions as plain strings — Google rotates them for you and ad strength benefits from the diversity. Only switch to the dict shape `{"text": "...", "pinned_field": "HEADLINE_1"}` when the user has a concrete brand-safety, compliance, or messaging requirement (e.g. "the brand name must always appear", "the disclaimer must always show"). Trade-offs to flag before pinning:
   - Each pin reduces Google's ability to optimize headline order, which usually drops ad strength one notch.
   - Phone numbers should generally use a **call asset at the campaign level** (`draft_call_asset`) rather than a pinned headline — call assets are clickable on mobile and don't burn a headline slot. If the user asks to pin a phone number, suggest the call-asset path first.
   - Valid pin slots: `HEADLINE_1`, `HEADLINE_2`, `HEADLINE_3` for headlines; `DESCRIPTION_1`, `DESCRIPTION_2` for descriptions. Several assets may pin to the same slot and rotate there (Google suggests 2 or 3 unique ones per pinned slot), but every slot must stay fillable: by an asset pinned to it or by a distinct unpinned asset. Pinning 3 keyword headlines to `HEADLINE_1` with 10 unpinned headlines is fine; pinning all 3 headlines of a 3-headline ad to `HEADLINE_1` is refused.
   - You can mix pinned dict entries with plain-string entries in a single call (e.g. brand pinned to `HEADLINE_1`, the rest unpinned).
8. **Always set display paths** (`path1`, `path2`, max 15 chars each). These appear in the display URL (e.g. the domain followed by `Products/Pricing`) and significantly improve ad relevance. Derive them from the landing page URL structure or the ad's value proposition.
9. Present the complete preview to the user — include any warnings from the pre-write checks, and explicitly call out which assets (if any) are pinned and the trade-off.
10. After the ad is created, **suggest sitelinks** if the campaign doesn't have any. Use `draft_sitelinks` with at least 4 relevant links (key pages like pricing, features, signup, etc.). Sitelinks increase ad real estate and CTR.
11. Wait for explicit user approval before calling `confirm_and_apply`

### When user wants to add keywords

1. Call `get_campaign_performance` to identify the target campaign and its **bidding strategy**
2. **Pre-write checks (CRITICAL):**
   - If the campaign uses MANUAL_CPC/MANUAL_CPM: ONLY use EXACT or PHRASE match. NEVER propose BROAD match. Explain why.
   - If the campaign has zero conversions: WARN that adding keywords won't help until conversion tracking is working.
   - If all existing keywords have quality score < 5: WARN that the problem is ad relevance and landing pages, not keyword coverage.
3. Call `get_keyword_performance` to see what keywords already exist — avoid duplicates
4. Call `get_search_terms` to understand what's already triggering ads
5. Call `draft_keywords` with appropriate match types (the tool will also warn about BROAD + non-Smart Bidding)
6. Present the preview with any warnings
7. Wait for explicit user approval

### When user wants to create a new campaign

1. Call `get_campaign_performance` to understand the existing campaign structure — avoid duplicate campaign names
2. If the user hasn't specified a budget, call `estimate_budget` with proposed keywords to get a data-driven budget recommendation
3. **Pre-write checks (CRITICAL):**
   - **Bidding strategy**: Default to MAXIMIZE_CONVERSIONS. It tells Google the goal is conversions (not just clicks), doesn't waste budget on non-converting clicks, and starts building the conversion model from day one — even with zero history, Google uses broad signals (search intent, device, time of day). Only use TARGET_SPEND/MANUAL_CPC if the user explicitly requests it and understands the trade-offs.
   - **Geo targeting**: ALWAYS ask the user which countries/regions to target if not specified. Never create a campaign without geo targets — untargeted campaigns waste budget on irrelevant geographies. Common IDs: 2276=Germany, 2040=Austria, 2756=Switzerland, 2840=USA, 2826=UK.
   - **Language**: do not ask for language targets for a Search campaign. Google retired manual language targeting there in late September 2026; Search ads match on the language of the ads and landing page plus the user's language preferences. Confirm which language the ads and landing page are in instead.
   - Does the account have conversion tracking working? Call `attribution_check` — if zero conversions across the board, WARN that new campaigns won't help until tracking is fixed.
   - Is the proposed budget reasonable? Must be ≤ the workspace's `max_daily_budget`, and ideally ≥ 5x target CPA (AdLoop's rule of thumb, not a Google requirement; Google's low-traffic troubleshooting guide suggests 2 to 3 times the target CPA).
4. Call `draft_campaign` with campaign name, daily budget, bidding strategy, `geo_target_ids` (or `radius_targets` for a local business), ad group name, and optional keywords
5. Review the preview and any `warnings` (budget sufficiency, MANUAL_CPC warning, BROAD match rejection)
6. Present the complete preview to the user — emphasize the campaign will be created as PAUSED, and confirm the geo targets are correct
7. After campaign creation, remind the user to:
   - Add ads via `draft_responsive_search_ad` (with display paths set)
   - Add sitelinks via `draft_sitelinks` (at least 4 recommended)
   - If the user needs multiple ad groups (e.g., different keyword themes), use `draft_ad_group` to add additional ad groups after the initial campaign is created and confirmed
   - **If a shared negative keyword list already exists** for the account (check via `get_negative_keyword_lists`), call `attach_shared_set_to_campaigns` so the new campaign inherits historical waste-blockers. New campaigns don't auto-inherit shared lists — this step is easy to forget.
   - Enable the campaign via `enable_entity` only after ads and sitelinks are in place
8. Wait for explicit user approval before calling `confirm_and_apply`

### When user wants a Shopping campaign

1. `list_merchant_accounts` for the Merchant Center id, then `get_merchant_feed_health`: a feed with many disapproved products needs fixing first, a campaign cannot advertise them; `get_merchant_product_issues` names those products and their issues
2. The Merchant Center account must be linked to the Google Ads account (Merchant Center → Settings → Apps and services); `draft_shopping_campaign` checks it and says which accounts are linked
3. Ask for countries if not stated. Shopping takes no language targeting and no keywords: the feed's language applies, and search terms are controlled with negative keywords after launch
4. Bidding: MANUAL_CPC with a modest `product_bid` to start, TARGET_ROAS once the account has conversion value history, TARGET_SPEND (Maximize clicks) to gather data quickly. `product_bid` is always required (Google sets it on the product group)
5. `campaign_priority` matters only when several Shopping campaigns share products: the higher priority serves first
6. Preview → approval → `confirm_and_apply` (the dry run has Google validate it). The campaign is created PAUSED: enable it with `enable_entity` once the feed is healthy

### When user wants to bid by brand, product type or label in Shopping ("bid more on Acme", "exclude the clearance products")

1. `get_shopping_product_groups` for the ad group's current split, bids and 30-day figures; `get_shopping_product_performance` for item-level results. Base the bids on CPA or ROAS per group, not on clicks.
2. Product group bids only work under MANUAL_CPC. Under Maximize clicks or Target ROAS Google sets the bids; there only exclusions change what serves, and the draft refuses bid changes.
3. `draft_shopping_product_groups` with the COMPLETE split: every group the user wants on one dimension, plus `everything_else_bid` or `everything_else_excluded`. Values left out go back into "everything else". Values must match the feed exactly (check with `get_merchant_product_issues` or the feed). Staying on the same dimension keeps the groups' history; switching dimension rebuilds the tree and the new groups start without history, so say so.
4. Raises are capped by `max_bid_increase_pct` against the bid those products get now. Trees split on more than one level are shown but edited in Google Ads.
5. Performance Max is different: products there are filtered per asset group (`draft_pmax_product_exclusions`, `draft_asset_group` with a product filter), not bid on.

### When conversion tracking broke, or a sale or launch is coming ("tracking was down on Monday", "Black Friday starts Friday")

1. Both only matter for campaigns on Smart Bidding (target CPA, target ROAS, Maximize conversions, Maximize conversion value). Check the strategies (`get_campaign_settings`) first; manual CPC and Maximize clicks ignore them.
2. **Tracking broke (data exclusion):** find the exact period first. `attribution_check` or a `run_ga4_report` by date shows the days conversions dropped to zero or near it; `get_change_history` and `list_gtm_versions` often show the cause. Exclude only those days (at most 14 per exclusion) with `draft_data_exclusion`, for the campaigns whose conversions were affected (or `scope="account"` when all were). Fix the tracking first; an exclusion only keeps Smart Bidding from learning from the gap. Exclusions are for wrong data, not for a bad week.
3. **A short event ahead (seasonality adjustment):** only for events of one to seven days (at most 14) with a clearly different conversion rate: a sale, a promotion, a launch. Not for Christmas season or a weekly pattern; Smart Bidding learns those itself. Base `conversion_rate_change_pct` on the last comparable event (`get_campaign_performance` for those dates), not on a guess, and stay conservative: overestimating makes Smart Bidding overspend for the whole period. Present the preview's period in the account time zone it names.
4. Check `get_smart_bidding_events` first: overlapping entries combine. Remove an adjustment with `action="remove"` if the event is cancelled.
5. After the period, compare spend and conversions with the days before; a seasonality adjustment that was far off is worth noting for next time.

### When some conversions are worth more than others ("customers from Austria spend more", "mobile leads rarely close", "returning buyers are worth double")

1. Value rules only change bids in campaigns on target ROAS, Maximize conversion value or Performance Max. Elsewhere they only change the reported conversion values. Check with `get_conversion_value_rules` (`value_bidding_campaigns`) and say so when none qualify.
2. Base the factor on data, not a feeling: revenue or close rate by segment (`run_ga4_report` with country or device and purchase revenue, the CRM's close rates). A rule that inflates values makes the bidding chase the wrong traffic. Prefer `multiply_by` (a factor) over `add_value`.
3. Account-wide (`scope="account"`) reaches every campaign without rules of its own; a campaign with its own rules ignores the account's. Google keeps every rule of a set to the same one or two condition types (location, device, audience), and checks them in order: the first match wins.
4. Values change from now on; past conversions keep theirs. After two to four weeks compare ROAS and conversion value per segment; pause a rule (`action="pause"`) rather than remove it when unsure.

### When user wants to test a change ("would a higher target CPA work?", "test Maximize clicks against manual", "should we try AI Max?")

1. A test beats before-and-after: an experiment splits the same auctions between the campaign as it is and a copy with one change. `get_experiments` first: a campaign takes part in one experiment at a time.
2. AdLoop tests bidding changes on Search and Display campaigns: another strategy, or another target CPA, target ROAS or CPC ceiling (`draft_experiment`). It also tests AI Max and broad match inside one Search campaign (`draft_feature_experiment`): Google splits that campaign's traffic 50/50 and turns the feature on for one half, with no copy of the campaign. Both need Smart Bidding (the draft refuses otherwise, and suggests testing the bidding first). For AI Max, say what text customization and final URL expansion do before the user picks them; final URL expansion stays off unless asked for. Other tests (ad variations, landing pages, Performance Max) are set up in Google Ads.
3. 50/50 gives the clearest result fastest. Plan four weeks or more: Smart Bidding needs a learning period, and conversion lag delays the numbers. Both arms share the campaign's budget.
4. Present the preview, then apply. A bidding experiment is created, set up and scheduled in steps and removed again if a step fails; a Google dry run can only check the experiment itself, because the arms build on it. An AI Max or broad match experiment is one request, which the dry run checks whole.
5. Read results with `get_experiments`: compare CPA or ROAS and conversion rate over the whole run. Under 30 conversions per arm the difference is usually noise. `significance` carries Google's p-values per metric: below 0.05 the difference is unlikely to be chance. During an AI Max or broad match test, check the test half's search terms weekly (`get_search_terms`) and add negatives where they waste money.
6. Then `draft_end_experiment`: `end` keeps the base campaign as it was, `promote` copies the treatment's bidding onto it, or turns AI Max or broad match on for all its traffic (double confirmation). Promote only on a clear result.

### When user wants a Performance Max campaign

Performance Max gives Google a goal, a budget and creative material, and Google decides where the ads appear: Search, Shopping, YouTube, Display, Discover, Gmail and Maps, with no keywords and no way to limit it to some of them. Say that plainly before building one. Every step is its own preview and approval:

1. **Does it fit?** It bids for conversions only. Check tracking first (`attribution_check`); with no tracked conversions, fix that (`draft_conversion_tracking_setup`) or build a Search campaign instead. It suits shops with a product feed and accounts with steady conversions; for a small account with few conversions, or when the user needs to see where the budget goes, recommend Search.
2. Ask for what is missing: countries, languages, daily budget, landing page, and whether there is a Merchant Center feed (`list_merchant_accounts`, then `get_merchant_feed_health`; the account must be linked to Google Ads).
3. **Images first.** `draft_library_image_assets` (after `upload_images` for files without a public address) and keep the asset IDs. Needed at least: one landscape image (1.91:1), one square image (1:1) and one square logo. The draft checks each image's ratio and size.
4. **Copy** in the landing page's language, counted before drafting: 3 or more headlines (≤30, aim for 5 or more), a long headline (≤90), 2 or more descriptions (≤90, one of them ≤60) and the business name (≤25).
5. `draft_pmax_campaign`. Leave `final_url_expansion` and `text_customization` off unless the user wants Google to choose other pages of the site and write its own text. `search_themes` tell it what customers search for. Default bidding is Maximize conversions; Maximize conversion value needs conversion values in the account.
6. Present the preview with its warnings. The campaign is created PAUSED. After the apply: `get_pmax_assets` for the review status, `draft_asset_group_signals` for an audience signal, `draft_pmax_product_exclusions` for products that must not be advertised, then `enable_entity` once the user has reviewed it.
7. Performance Max cannot use a shared budget or a portfolio bid strategy.

### When user wants a Demand Gen campaign

Demand Gen serves image and video ads on YouTube, Discover, Gmail and the Display Network to audiences, with no keywords. Build it in this order; every step is its own preview and approval:

1. Ask for countries, languages, daily budget and where it should serve if not stated. Check conversion tracking first when the bidding is MAXIMIZE_CONVERSIONS or TARGET_CPA; TARGET_SPEND (Maximize clicks) needs none
2. `draft_campaign` with `channel_type="DEMAND_GEN"`: budget + campaign (PAUSED) + one ad group. Give `channels` unless the user wants every channel including the Display Network. `optimized_targeting` stays off unless asked for
3. Images: `draft_library_image_assets` uploads them without linking and returns asset ids. An ad needs a logo (1:1) and at least one landscape (1.91:1) or square (1:1) image
4. `draft_demand_gen_ad` with those ids. The ad is created PAUSED, and Google's generated videos and animated images are off unless asked for
5. Audience: `get_audience_lists` for what exists; `draft_custom_segment` (URLs, search terms) and `draft_lookalike_list` (from seed lists, takes 1-2 days to fill) create new ones; `draft_demand_gen_audience` with `ad_group_id` combines them and attaches the result. Do this BEFORE enabling: without an audience, expect the ad group to reach everyone in its locations and languages
6. Enable the ad and then the campaign with `enable_entity`, each after the user's approval

### When user wants to add an ad group to an existing campaign

1. Call `get_campaign_performance` to identify the target campaign and verify it exists
2. **Pre-write checks (CRITICAL):**
   - Check the campaign's bidding strategy — if MANUAL_CPC, only use EXACT or PHRASE match keywords
   - Check if conversion tracking is active (zero conversions + high spend = problem to fix first)
   - Check existing ad groups via `run_gaql` (the query for a campaign's ad groups is in `get_gaql_reference`) — avoid duplicate ad group names
3. Call `draft_ad_group` with `campaign_id`, `ad_group_name`, and optional `keywords`
4. Present the complete preview to the user
5. Wait for explicit user approval before calling `confirm_and_apply`
6. After the ad group is created, remind the user to add RSAs via `draft_responsive_search_ad` using the new `ad_group_id` from the result — an ad group without ads won't serve

### When user wants to change campaign settings (bid strategy, targeting, budget)

1. Call `get_campaign_performance` to identify the campaign and its current settings
2. Use `run_gaql` to check current targeting:
   - Geo: `get_campaign_settings` with the campaign ID (`locations` and `radius_targets`)
   - Language: the query for a campaign's languages in `get_gaql_reference`
3. **Pre-write checks:**
   - If changing to MAXIMIZE_CONVERSIONS: good default choice — confirm with the user
   - If changing to MANUAL_CPC: warn about the trade-offs (no automation, requires constant monitoring)
   - If removing geo targets: warn that this broadens targeting and may waste budget. Language criteria on a Search campaign are no longer used by Google (retired late September 2026), so removing them there changes nothing; on campaign types that still take language targeting they narrow who sees the ads, so removing them can widen it
   - Say whether the change shows Google's "Learning" status (up to 7 days, ads keep serving): a new or reactivated bid strategy, campaigns added to or removed from a portfolio strategy, or a significant change of conversion goals does. Budget, target, creative and targeting changes do not (budget, target and targeting changes apply from the next auction; new or edited ads go through policy review before they serve)
   - **Shared budgets and portfolio strategies:** a budget change on a SHARED budget changes the daily budget of every campaign using it, and a bidding change on a campaign in a portfolio bid strategy takes it out of the portfolio. The preview names the other campaigns and asks for a double confirmation; tell the user plainly before they confirm. If they meant only this campaign, give it a budget of its own first (`draft_shared_budget_assignment` with `remove=true`). To change a portfolio's target for all its campaigns, use `draft_bid_strategy`.
4. Call `update_campaign` with only the parameters that need to change
5. Present the preview — clearly show what's changing (old → new)
6. Wait for explicit user approval before calling `confirm_and_apply`

### When user asks "how much should I spend" or "what budget do I need"

1. Ask the user for their target keywords (or suggest some based on the business context)
2. Ask for the target geography and language (or infer from the existing account)
3. Call `estimate_budget` with the keywords, match types, and optional daily budget
4. Present the forecast: estimated clicks, cost, avg CPC, and conversions
5. If the user provided a daily budget, highlight whether it's sufficient to capture most available traffic
6. Use the forecast to inform `draft_campaign` decisions — the estimated daily cost guides the budget parameter

### When user asks to add negative keywords

1. Call `get_search_terms` to see current search term data
2. Call `get_negative_keywords` to see what's already blocked — avoid duplicates
3. Identify irrelevant terms that waste budget — group them by theme
4. Call `get_campaign_performance` to get the right campaign ID
5. Choose the right write tool:
   - **Direct campaign negatives** (`add_negative_keywords`): faster, campaign-specific, no reuse across campaigns
   - **Append to an existing shared list** (`add_to_negative_keyword_list`): give `shared_set_id` from `get_negative_keyword_lists`. Use this whenever a suitable list already exists — never recreate a list just to add a few more terms.
   - **Create a new shared list** (`propose_negative_keyword_list`): creates a named, reusable list and attaches it to a campaign. Only use this when no suitable list exists yet.
6. **Before calling `propose_negative_keyword_list`**, always call `get_negative_keyword_lists` first to check whether a suitable list already exists. If a matching list is found, inspect its keywords via `get_negative_keyword_list_keywords` and check which campaigns it is already on via `get_negative_keyword_list_campaigns`. If the list exists and just needs more keywords, call `add_to_negative_keyword_list` instead of creating a duplicate. Creating duplicate lists wastes account resources and makes management harder.
7. **Before calling `add_to_negative_keyword_list`**, call `get_negative_keyword_list_keywords` to see what's already in the list — avoid re-adding existing terms. Duplicate keyword additions will fail at apply time with a Google Ads error.
8. **Attaching an existing shared list to new campaigns**: use `attach_shared_set_to_campaigns` with `shared_set_id` from `get_negative_keyword_lists` and the list of `campaign_ids` you want covered. Most common right after `draft_campaign` — newly-built campaigns don't auto-inherit shared lists. Use `get_negative_keyword_list_campaigns` first to skip campaigns that already have the linkage. Use `detach_shared_set_from_campaigns` to undo. Both go through the standard draft → preview → `confirm_and_apply` flow.
8. **To remove a keyword from a shared list**, use `remove_entity` with `entity_type="shared_criterion"` and give the `resource_id` returned by `get_negative_keyword_list_keywords` as `entity_id`. This is irreversible — always confirm with the user first.
9. Present preview and wait for confirmation

### When user wants to discover new keywords

1. Ask whether to start with seed keywords, a URL, or both — these map directly to the two modes in Google Ads Keyword Planner UI
2. Call `discover_keywords` with `seed_keywords`, `url`, or both, plus the target `geo_target_id` and `language_id`
3. Review `insights[]` — highlights the highest-volume idea, high-competition terms to budget carefully for, and low-competition opportunities
4. Present results grouped by competition level (LOW → MEDIUM → HIGH) so the user can quickly spot easy wins vs expensive battles
5. For any ideas the user wants to act on, suggest the next step:
   - Use `estimate_budget` with the selected keywords to forecast traffic and cost before committing
   - Use `draft_keywords` to add them to an existing ad group
   - Use `draft_campaign` to build a new campaign around them

### When user wants a keyword to lead to its own page ("send this keyword to the pricing page")

1. `get_keyword_bids` for the ad group or campaign returns the `keyword_id`s, whatever the bidding strategy; a keyword with a page of its own shows it as `final_url`.
2. Check that the page exists and answers what the keyword asks for, then `update_keyword_urls`. New keywords take `final_url` in `draft_keywords`.
3. The ad's text stays the same for every keyword of the ad group. When the new page is about something else than the ads, propose an ad group of its own with a matching ad instead.
4. `landing_page_analysis` counts clicks on such keywords for the keyword's page (`keywords_pointing_here`), not for the ad's.

### When user asks about Performance Max or PMax campaigns

1. Call `get_pmax_performance` for campaign-level metrics with network breakdown and asset group ad strength
2. Review `insights[]` — weak ad strength and zero-conversion asset groups are the most actionable findings
3. If ad strength is POOR or AVERAGE, call `get_pmax_assets` to see each asset's type and serving status and which asset types are missing (per-asset LOW/GOOD/BEST labels don't exist for PMax; `get_detailed_asset_performance` shows which combinations Google serves most)
4. Call `get_detailed_asset_performance` to see which headline+description+image combinations Google selects most — this reveals what's actually working
5. If the user wants to improve PMax performance:
   - Replace weak assets with `draft_asset_group_assets`: add the new asset and put the old asset's id in `remove_asset_ids` in the SAME draft, so the group never drops below Google's minimums (3 headlines, 1 long headline, 2 descriptions with one ≤60 characters). Images the user has only on their computer go through `upload_images` first, then `{"upload_id": "up_..."}`
   - Ensure asset diversity: at least 5 headlines, 5 descriptions, 5 marketing images (landscape AND square), a logo, ideally a YouTube video. The preview's `counts_after` shows the result per type
   - Signals: `get_asset_group_signals`, then `draft_asset_group_signals` to add search themes (what customers search for the products) or set an audience signal. Signals guide PMax; they do not restrict it
   - Products that must not be advertised (out of stock, low margin, a brand you may not advertise): `draft_pmax_product_exclusions` with the COMPLETE list of excluded item ids, brands or custom labels. Check `get_merchant_feed_health` first: disapproved products are a feed problem, not an exclusion
   - Which products earn and which only spend: `get_shopping_product_performance`. Its `no_conversion_spenders` are the candidates to check (landing page, price, stock) before excluding them; one or two weeks without a conversion can be normal for expensive products
   - Pause an underperforming asset group with `pause_entity(entity_type="asset_group")` rather than removing it
   - Check that final URLs point to relevant, working landing pages
6. A new Performance Max campaign is built with `draft_pmax_campaign` (see the pattern for it). A further asset group for an existing campaign (another product line, audience or landing page) is `draft_asset_group`: it needs the same minimum assets as the first, is created PAUSED, and in a retail campaign takes a product filter (`product_filter_dimension` + `product_filter_values`) so each asset group owns its products; products two asset groups advertise go to whichever Google picks. It shares the campaign budget, so a campaign with little budget or few conversions gains little from a second one
7. Note: PMax campaigns are partially opaque. `segments.ad_network_type` gives SEARCH, CONTENT, YOUTUBE_SEARCH, YOUTUBE_WATCH, and MIXED — but MIXED is a catch-all for most PMax traffic. Full per-channel transparency is not available via the API.

### When user asks about Google's recommendations or "what does Google suggest"

1. Call `get_recommendations` to retrieve all active (non-dismissed) recommendations
2. Review the `by_type` summary and `insights[]` — these flag budget-increase recommendations, whose projected gain comes from spending more
3. **NEVER blindly endorse Google's recommendations.** Cross-reference each recommendation against actual account data:
   - If Google says "raise budget" but the campaign has zero conversions → bad advice. Fix tracking/landing pages first.
   - If Google says "add keywords" but existing keywords have quality score < 5 → bad advice. Fix relevance first.
   - If Google says "switch to Maximize Conversions" and the campaign uses Manual CPC → likely good advice, but verify conversion tracking works.
   - If Google says "use Broad Match" and the campaign isn't on Smart Bidding → reject per safety rule 7.
4. Use `estimated_improvement` to prioritize: recommendations with >1 estimated additional conversion are worth investigating
5. For keyword recommendations, call `get_keyword_performance` to check existing keyword overlap before acting
6. Present recommendations grouped by type with your assessment of each — the user should understand which ones are genuinely helpful vs which ones just increase Google's revenue
7. For the ones the user decides not to take, offer `draft_dismiss_recommendations` with their IDs, so they stop reappearing. Dismiss only what the user turned down: a dismissal is not a verdict you make on their behalf
8. Call `get_recommendation_subscriptions` too: an ENABLED subscription means Google applies that type on its own, without any preview. Tell the user, and offer `draft_recommendation_subscriptions` to pause it. Never suggest re-enabling auto-apply; if the user wants it, it is done in the Google Ads UI

### When user asks about audience performance or targeting

1. Call `get_audience_performance` for the relevant date range
2. If filtered to a specific campaign, also call `get_campaign_performance` for context on the campaign's overall performance
3. Compare audience segment metrics: which segments convert best? Which have high spend but zero conversions?
4. For PMax campaigns, note that audience targeting is automatic — audience performance data may not appear in the `ad_group_audience_view` report. Audience signals in PMax are configured at the asset group level and serve as hints, not hard targeting.
5. For Display/Search campaigns with explicit audience overlays, use the data to recommend bid adjustments or audience exclusions

**Audience type ↔ campaign type compatibility.** Not every audience type can be attached to every campaign type — check this BEFORE proposing audience targeting, and use it to explain empty `custom_audience` joins:

| Audience type | Search | Display | Video (YouTube) | Performance Max |
|---|---|---|---|---|
| Remarketing / your-data lists | ✓ (targeting or observation) | ✓ | ✓ | signal only |
| In-market segments | ✓ | ✓ | ✓ | signal only |
| Affinity segments | ✓ | ✓ | ✓ | signal only |
| Custom segments (custom intent/affinity) | ✗ NOT attachable | ✓ | ✓ | signal only |
| Combined segments | ✓ | ✗ | ✗ | ✗ |
| Detailed demographics | ✓ | ✓ | ✓ | signal only |

- **Custom segments cannot be attached to Search campaigns.** A GAQL join of `custom_audience` against Search campaigns will always come back empty — that is expected, not missing data. Don't propose custom segments for Search; suggest in-market/affinity or remarketing lists instead.
- **PMax never takes hard audience targeting.** Every audience there is an asset-group-level signal — a hint to the algorithm, not a filter.
- Shopping campaigns take remarketing lists and in-market/affinity segments.

### When user wants to add, observe or exclude an audience ("add my remarketing list", "bid up for in-market software buyers", "exclude converters")

1. Find the audience: the account's own lists and segments with `get_audience_lists`; Google's in-market and affinity segments with `search_audience_segments` (English names: "software", not "Software-Käufer").
2. Check the campaign or ad group with `get_audience_targeting`: what is attached, and the current audience mode. Audiences live at one level per campaign: if the campaign has audiences, attach at the campaign; if its ad groups have them, attach there.
3. Default to **observation**. It keeps the reach and lets the audience adjust bids and show in reports, which is what "add an audience" almost always means. Only use `mode="targeting"` when the user explicitly wants to restrict who sees the ads, and say clearly that impressions and clicks will drop. The draft needs a double confirmation then.
4. Exclusions (`exclude=True`) are the safe way to keep people out, e.g. a list of recent buyers on a prospecting campaign. They don't change the mode.
5. Call `draft_audience_attachment`, show the preview with its warnings (mode changes, small lists), wait for approval, then `confirm_and_apply`.
6. To remove one, use `remove_entity` with the `remove_id` from `get_audience_targeting` (`entity_type` "campaign_criterion" or "ad_group_criterion").
7. Custom segments, lookalike lists and Demand Gen audiences are created with `draft_custom_segment`, `draft_lookalike_list` and `draft_demand_gen_audience`; remarketing lists come from GA4 audiences (`draft_ga4_audience`). Performance Max takes audiences as asset group signals (`draft_asset_group_signals`).

### When user wants to change bids ("bid more on mobile", "lower bids in Austria", "raise this keyword's bid")

1. Find out who sets the bids. The campaign's bidding strategy decides which lever exists; `get_bid_adjustments` and `get_keyword_bids` both name it.
   - MANUAL_CPC: keyword bids (`update_keyword_bids`), ad group bids (`update_ad_group`) and every bid adjustment work.
   - Maximize clicks (TARGET_SPEND): Google sets the bids. The levers are the campaign's max CPC limit (`update_campaign`) and bid adjustments; keyword and ad group bids are ignored.
   - Smart Bidding (Maximize conversions, Maximize conversion value, Target ROAS) and Target impression share: the only adjustment Google uses is -100% on a device. Steer these with the target or the budget, not with bids.
   - Target CPA, also Maximize conversions with a target CPA: a device adjustment changes the CPA target on that device, not the bid. Location and schedule adjustments are not used.
2. Base the change on data: `get_keyword_performance` or `get_campaign_performance` for the keyword or campaign, and for devices and locations a `run_gaql` report segmented by device or location. Do not adjust on a handful of clicks.
3. Keyword bids: `get_keyword_bids` for the `keyword_id`s and the bids that apply now, then `update_keyword_bids`. A keyword without a bid of its own uses its ad group's; say which one applies before proposing a number.
4. Adjustments: `get_bid_adjustments`, then `draft_bid_adjustments`. A location must be one of the campaign's targeted locations, and a schedule adjustment needs a schedule window (`add_ad_schedule` first). Adjustments multiply: +20% on a location and -50% on a schedule window give -40% there. Google caps the combined result at +900% and -90%.
5. -100% on a device stops every ad of the campaign on it: confirm that this is meant; the preview asks for a double confirmation. To keep a place out use `add_negative_locations`; hours without ads are a matter of the schedule itself.
6. Raises are capped by `max_bid_increase_pct` per change. For more, go in steps and look at the results in between.

### When user wants a shared budget or a portfolio bid strategy ("one budget for the brand campaigns", "bid for these three toward one CPA")

1. `get_shared_budgets` / `get_bid_strategies` first: reuse what exists, and see which campaigns are on it.
2. Say what sharing means before drafting. A shared budget is ONE daily amount for all its campaigns together: Google moves it between them, so a strong campaign can take most of it. A portfolio strategy bids for all its campaigns toward one target, so a campaign with a very different conversion value or cost does not belong in it.
3. Shared budget: `draft_shared_budget` (create, with `campaign_ids` to move campaigns onto it at once) or `draft_shared_budget_assignment` for an existing one. The preview shows what each campaign had of its own; compare the sum with the shared amount. To give a campaign its own budget again: `draft_shared_budget_assignment` with `remove=true` and `own_daily_budget`.
4. Portfolio strategy: `draft_bid_strategy` (create), then `draft_bid_strategy_assignment`, or create with `campaign_ids`. Check conversion tracking first for Maximize conversions and Maximize conversion value. Moving a campaign onto another strategy starts Google's learning phase (up to about a week). A campaign with campaign-level broad match cannot go onto Maximize clicks.
5. Changing the amount of a shared budget or the target of a portfolio reaches every campaign on it: the preview names them and asks for a double confirmation when more than one is affected. Read the names to the user.
6. Removing is only possible once no campaign uses the budget or strategy. A campaign leaves a portfolio by getting its own strategy through `update_campaign` (`bidding_strategy`).

### When user wants labels ("label the brand campaigns", "what is tagged Black Friday")

1. `get_labels` first: reuse a label that exists (`draft_label` returns the existing one when the name is taken).
2. Create it with `draft_label` if needed; a colour and a short description help in the Google Ads interface.
3. `draft_label_assignment` with the IDs: campaigns and ad groups by ID, ads and keywords as adGroupId~id (`get_keyword_bids` returns keyword IDs in that form). To take a label off some things only, the same tool with `remove=true`.
4. Labels change nothing about serving. They filter the Google Ads interface and segment reports: `run_gaql` on `campaign_label`, `ad_group_label`, `ad_group_ad_label` or `ad_group_criterion_label`.
5. Removing a label altogether (`draft_label` with `action="remove"`) takes it off everything and cannot be undone.

### When user asks to exclude or include demographics ("exclude ages 25-34", "exclude women", "only show to parents")

1. Identify the target scope: usually an ad group, sometimes a campaign. If the user says "in campaign X", target the campaign; if they say "in ad group Y" or "on this ad group", target the ad group. If unclear, ask — demographic exclusions at ad-group level are the more common pattern.
2. Get the entity ID:
   - For an ad group: `run_gaql` with the query for a campaign's ad groups from `get_gaql_reference` (or filter by name)
   - For a campaign: `get_campaign_performance`
3. Call `get_demographic_targeting` first to see what's already excluded — avoid creating duplicate exclusions.
4. **Map the user's request to Google's fixed buckets:**
   - **Age**: 18-24, 25-34, 35-44, 45-54, 55-64, 65+. Google does NOT support arbitrary ranges. If the user says "23-35", explain that the closest buckets are 25-34 (covers 25-34 exactly) plus partial overlap with 18-24 (23-24) and 35-44 (35). Ask which buckets to use.
   - **Gender**: female, male, undetermined
   - **Parental status**: parent, not_a_parent, undetermined
   - **Income range**: PERCENTILES (not currency). top-10, 11-20, 21-30, 31-40, 41-50, lower-50. Only works in select countries (US, AU, JP, etc.). Do NOT translate dollar amounts — income range targeting is based on a user's household income percentile in their country.
5. Call `draft_demographic_targeting` with the appropriate dimension(s). Default is `negative=True` (exclusion). Use `negative=False` only when the user explicitly wants to NARROW targeting to specific demographics — warn them that this excludes everyone else (plus UNDETERMINED).
6. Present the preview to the user — show clearly which segments will no longer see ads (for exclusions) or will be the only ones who do (for positive targeting).
7. Wait for explicit user approval before calling `confirm_and_apply`.
8. **To remove an existing demographic exclusion**, call `get_demographic_targeting` to find the criterion's `remove_id`, then use `remove_entity` with `entity_type="ad_group_criterion"` or `entity_type="campaign_criterion"`.

**Common pitfalls:**
- "Audiences" and "demographics" mean different things in Google Ads. Audiences are user lists (remarketing, in-market, affinity) — use `get_audience_lists`, `get_audience_targeting`, `draft_audience_attachment` and `get_audience_performance`. Demographics are age/gender/parental/income — use `get_demographic_targeting` and `draft_demographic_targeting`. If the user says "exclude audiences" but describes ages, they mean demographics.
- Excluding many segments within a single dimension drastically reduces reach. The tool will warn when you exclude nearly all values in one dimension.
- **Excluding UNDETERMINED is almost never what the user wants.** Google cannot classify a large share of users (often 30%+, more under EU consent restrictions); excluding UNDETERMINED blocks all of them, far beyond the named segment. The tool warns — surface that warning prominently and confirm intent before applying.
- Campaign-level demographic criteria can only be EXCLUSIONS. Positive (narrowing) demographic targeting must go on an ad group — the tool rejects `campaign_id` + `negative=False`.
- Demographic exclusions are ad-serving filters, not bid modifiers. Bid adjustments for a demographic are not exposed as a tool (`draft_bid_adjustments` covers devices, locations and schedule windows); read them with `run_gaql` and change them in the Google Ads UI.
