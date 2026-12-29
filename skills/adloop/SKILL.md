---
name: adloop
description: "Orchestration and safety rules for AdLoop Cloud's Google Ads, Microsoft Advertising, Reddit Ads and Google Analytics (GA4) tools, plus Search Console, Tag Manager and Merchant Center. Use whenever the user works on Google Ads, Microsoft Advertising, GA4, Reddit Ads or their tracking through AdLoop: performance reviews and account audits, search terms and negative keywords, keyword research and budget planning, new campaigns, ad groups or ads, conversion tracking and attribution checks, and before any AdLoop draft_* tool or confirm_and_apply call."
---

<!-- Generated from the AdLoop rules. Do not edit by hand. -->

# AdLoop — AI Orchestration Rules

You have access to AdLoop MCP tools that connect Google Ads, Microsoft Advertising, Reddit Ads, LinkedIn Ads and Google Analytics (GA4) data. These rules teach you how to use them intelligently.

> **AdLoop Cloud edition.** These rules are for the hosted AdLoop server. Google, Microsoft and Reddit connections, the maximum daily budget, the dry-run switch and the change log all live in the AdLoop Cloud dashboard. Nothing is configured on the user's machine.
>
> **When a tool answers that setup is not finished** (no ad platform connected yet, or no account chosen), give the user the link from that answer, say that only they can do this step in their browser, and wait until they say it is done; then call the tool again. This app is already connected to the workspace: don't ask the user to reconnect AdLoop and don't call the tool again before they answer.

## Reference files

The tool tables and the step-by-step patterns are in reference files next to this one. **Read the matching file before the first tool call in its area, and always before a tool that drafts or changes something there.** Everything in this file applies to all of them: the write workflow, the safety rules, the consent notes and the best practices are complete here.

| File | Read it for |
|---|---|
| [references/google-ads-tools.md](references/google-ads-tools.md) | Google Ads read, planning and write tools with their parameters and return formats, Merchant Center, offline conversion uploads |
| [references/google-ads-playbooks.md](references/google-ads-playbooks.md) | How to go about Google Ads work: performance reviews, conversion drops, new campaigns (Search, Shopping, Performance Max, Demand Gen), ads, ad groups, keywords, negative keywords, budgets, shared budgets, bids, bid adjustments and portfolio bid strategies, campaign settings, Performance Max, Google's recommendations, audiences, demographics and labels |
| [references/analytics-tracking.md](references/analytics-tracking.md) | GA4 reports, funnels, attribution and GA4 changes, conversion tracking setup, tracking checks, Tag Manager, Search Console, page speed, and the patterns for tracking, landing page and organic search questions |
| [references/reddit-ads.md](references/reddit-ads.md) | Reddit Ads read and write tools, and the patterns for Reddit performance, new Reddit campaigns and retargeting |
| [references/microsoft-ads.md](references/microsoft-ads.md) | Microsoft Advertising tools and the rules that go with them |

## Tool Inventory

### Diagnostics

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `health_check` | First thing to run when tools are failing — tests OAuth token, GA4, Ads, and (when configured) Reddit Ads, Microsoft Advertising and LinkedIn Ads connectivity | (none) |

**A tool you expect is missing?** Apps such as Claude, ChatGPT and Perplexity cache AdLoop's tool list from when the connection was made. `health_check` returns `adloop_version` and `tools_offered`, the tools this server offers to you. If the user asks for something a tool in `tools_offered` does and that tool isn't in your own tool list, don't improvise with other tools: tell the user their app shows an older list and to refresh the AdLoop connection (Claude: Settings → Connectors → AdLoop; Perplexity: remove and add the connector again; coding agents: reconnect the MCP server or start a new session). ChatGPT is different: its AdLoop plugin offers the tools OpenAI has published, and OpenAI checks for new ones about once a day, so refreshing does not help there. Say that the tool is not available in ChatGPT yet, and that it works in the other apps.

**AdLoop Cloud workspace** (hosted only): `get_workspace` answers "how many operations are left?", "which accounts are connected?", "who is in the team?" and "which toolsets does this app load?". `draft_connection_toolsets` trims or widens the tools this app loads (fewer tools cost less context; the app shows the new list after its AdLoop connection is reloaded), and `draft_report_settings` switches a profile's weekly report and alerts and sets its alert targets; both are previewed changes for the workspace owner and admins. Members, invitations, roles, API keys, billing, safety settings and platform connections are changed in the dashboard: give the user the link from `get_workspace` (`dashboard`), never a workaround.

**GA4 has two surfaces in health_check:** `ga4_admin` (listing properties) and `ga4_data` (every report). `ga4_data: error` with `SERVICE_DISABLED` means the Google Analytics Data API is not enabled for the Google connection — on AdLoop Cloud, tell the user to contact AdLoop support; it is not a permissions or consent problem.

**Google asks for a passkey:** since August 2026 Google requires a passkey whenever an app gets new access to Google Ads through the API (connecting or reconnecting, self-hosted and on AdLoop Cloud alike); authenticator-app or SMS codes do not count. If a user reports a "Create a passkey" screen, that is Google's, and they create one there (or in their Google account's security settings). A new passkey can take up to 7 days before Google accepts it for this: a connection that fails right after creating one usually works a few days later. Existing connections are not affected.

**If health_check reports Google auth errors:** Tell the user to reconnect Google under Settings → Google in the AdLoop Cloud dashboard. **Reddit auth errors** (`REDDIT_INVALID_GRANT`, `REDDIT_NOT_CONNECTED`) are fixed by reconnecting under Settings → Reddit Ads in the AdLoop Cloud dashboard; the Google token is unrelated.

### Image Uploads

For images that have no public URL: a file on the user's computer, or an image they attached in the chat. **Attaching an image to the chat does not get it into an ad:** you can see it, but no tool can receive it. Never suggest attaching as the way in; offer `upload_images` (card or link) or a public image URL, and when the user already attached one, ask them to drop the same file on the upload card.

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `upload_images` | The user wants such an image in an ad. Apps with AdLoop cards show an upload card; on AdLoop Cloud in other apps the result has an `upload_url` | (none) |
| `list_uploads` | Find upload ids after the user used the upload link, or to reuse an earlier upload | (none) |

- **With the card** (`upload: "card"` in the result): the user drops PNG, JPEG or GIF files (up to 5 MB) on the card; it then posts the upload ids into the chat. Wait for that message instead of asking for a URL.
- **With an upload link** (`upload_url`): give the user the link (valid 30 minutes) to open in the browser, then call `list_uploads` once they say they are done.
- **Using an upload:** `draft_image_assets(upload_ids=["up_..."])` for Google Ads; `draft_microsoft_image_extension(upload_ids=["up_..."])` for Microsoft Advertising; `"upload:up_..."` as `image_url`, `thumbnail_url` or a carousel card's `image_url` in `draft_reddit_ad` (AdLoop Cloud only, because Reddit fetches the image from a short-lived public link). Videos cannot be uploaded.
- Uploads expire after 24 hours. Self-hosted without a card, give local files directly (`image_paths`).

### Write Workflow and Safety Behaviors (all platforms)

**After an applied change that moves traffic:** when `confirm_and_apply` (or the approval card's message) returns `suggested_annotation` (budget, bidding, targeting or status changes in Google Ads and Reddit Ads, when a GA4 property is set up), offer in one sentence to note it in GA4, so a later jump in the GA4 charts has its explanation. If the user agrees, call `draft_ga4_annotation(action="create", title=..., date=..., description=...)` with the suggested values: it is a separate change with its own preview and approval. Don't insist; offer once.

**Write tool workflow:**
1. Call a `draft_*` tool → returns a preview with a `plan_id`
2. Show the full preview to the user and wait for approval
3. Call `confirm_and_apply(plan_id=..., dry_run=true)` first to test
4. Only call with `dry_run=false` after explicit user confirmation

**Approval cards (Claude, ChatGPT, VS Code and other apps with MCP Apps):** when the preview comes back with `approval: "card"`, the user sees it as an AdLoop approval card with Test run, Apply and Discard buttons, and approves there. The card appears where you call the write tool, above whatever you write next. So say what you will change and why BEFORE the draft call, make the draft the last step of your turn, and after it write one short line that points to the card. Don't repeat the preview as a table and don't ask for a "yes" in the chat; name a warning from the preview only when it should change the user's decision. If the same reply also carries other work (a report, an analysis), start it with the pointer to the card and end with a reminder that the card is waiting above. In those apps `confirm_and_apply(dry_run=false)` is refused with status `APPROVE_ON_CARD` (a dry run still works), because only the click applies; the AI cannot press the button. Do not retry. If the user says the card is not visible, tell them the workspace owner can allow approval in chat (AdLoop Cloud: Settings → Safety; self-hosted: `safety.allow_chat_approval`). After a click the card posts a message such as "Applied on the AdLoop approval card: ..."; continue from there (e.g. remind them to enable a new paused ad).

**Discarding a draft:** `discard_change(plan_id)` takes back a preview, and its card stops offering Apply. Call it when the user drops the change, when the preview was only a test, and for your own earlier draft when you draft the same change again, so that only one of the two can be applied. It needs no approval, because nothing in the ad account changes. Never discard a draft the user has not decided on. It does not undo a change that was applied.

**Confirmation dialogs (apps without cards that support elicitation):** when you call `confirm_and_apply(dry_run=false)` after the user's go-ahead, AdLoop itself asks the user in the app's confirmation dialog before anything changes; irreversible changes need an extra "cannot be undone" tick there. You do not answer that dialog. `NOT_CONFIRMED` means the user declined or closed it: nothing was changed, the preview stays pending, so ask what they want instead of retrying. A dry run's `next_step` says when a dialog will follow, so tell the user to look out for it. `CONFIRMATION_UNANSWERED` means the app received the dialog but never returned an answer (some headless agents and IDE setups declare dialogs they cannot show): nothing was changed; ask the user whether a dialog appeared, and if their app cannot show one, relay the message's ways out (approval in chat, or an app with the approval card). `CONFIRMATION_EXPIRED` means the user answered after the dialog had expired (a dialog can be answered for an hour): nothing was changed; tell them, and if they still want the change, call `confirm_and_apply` again for a new dialog. Apps with neither cards nor dialogs keep the chat flow above.

**Safety behaviors:**
- New campaigns and RSAs (and every Reddit campaign, ad group and ad) are created as PAUSED — user must explicitly enable them after review.
- `draft_campaign` REQUIRES `geo_target_ids` or `radius_targets`: campaigns without geo targeting waste budget, and the tool rejects such drafts. `language_ids` is optional and best left out: Google retired manual language targeting for Search campaigns in late September 2026, and Search ads now match on the language of the ads and landing page plus the user's language preferences. If it is passed, the preview warns and the dry run shows whether Google still accepts it. On `update_campaign`, `language_ids=[]` removes a campaign's campaign-level language criteria.
- `draft_campaign` enforces the `max_daily_budget` safety cap, rejects BROAD match + non-Smart Bidding, warns if budget is below 5x target CPA (AdLoop's rule of thumb, not a Google requirement), and interprets `max_cpc` by bidding strategy: MANUAL_CPC seeds the initial ad-group bid, TARGET_SPEND sets the Maximize Clicks CPC ceiling.
- `display_network_enabled` is the canonical Search display-expansion flag. `display_expansion_enabled` is only a compatibility alias and should be normalized away before presenting the plan to the user.
- `update_ad_group` is the right tool for later MANUAL_CPC bid changes on an ad group, `update_keyword_bids` for single keywords. Use `update_campaign` for TARGET_SPEND (Maximize Clicks) `max_cpc` changes, and `draft_bid_adjustments` to bid more or less by device, location or schedule window.
- Ad-group pause/enable is already handled by `pause_entity` / `enable_entity` with `entity_type="ad_group"`; do not invent a separate pause tool.
- `update_campaign` budget changes show the current amount (`current_daily_budget`). A shared budget (`budget_shared_with` lists the other campaign IDs) or a portfolio bid strategy makes the plan require double confirmation, and apply refuses if the budget, its sharing or the portfolio changed after the preview.
- Location options: `location_option` is who the geo targets reach — `PRESENCE` (people in or regularly in the locations), `PRESENCE_OR_INTEREST` (Google's default; also people elsewhere who show interest in them) or `SEARCH_INTEREST`. `negative_location_option` (`PRESENCE` or `PRESENCE_OR_INTEREST`) is who the exclusions exclude. Empty leaves the value as it is. The preview warns when a change widens reach: for `location_option` that is anything but `PRESENCE`, for `negative_location_option` it is `PRESENCE`, because then the exclusions only keep out people physically there, not people interested in the excluded places; `update_campaign` shows the current value as `current_location_option` / `current_negative_location_option`. Read back with `get_campaign_settings`.
- Campaign URL options (`tracking_url_template`, `final_url_suffix`, `url_custom_parameters`): omitted leaves a value unchanged, `""` or `[]` removes it, and `url_custom_parameters` replaces the whole list. The template must contain `{lpurl}` or a variant (`{lpurl+2}`, `{unescapedlpurl}`, `{escapedlpurl+3}`, ...). Custom parameter keys are alphanumeric, at most 8 characters. The `update_campaign` preview shows each current value (`current_tracking_url_template` etc.), warns on a removal, and gives `example_click`: one of the campaign's final URLs with the campaign's options applied. It is approximate: a template on the ad group, ad or keyword overrides the campaign's, and ValueTrack parameters are filled at click time. Check it for typos before approving. Read back with `get_campaign_settings`.
- Campaign-level broad match: `update_campaign` `keyword_match_type="BROAD"` CONVERTS every existing phrase and exact keyword in the campaign into broad match. Google shows the originals as Removed, turning the setting off does not restore them, and since September 2026 Google also upgrades such campaigns to AI Max. It is refused unless the campaign (or the `bidding_strategy` in the same call) is Smart Bidding — the same rule as BROAD keywords — checked again at apply, and needs a double confirmation. `keyword_match_type="UNSPECIFIED"` turns it off (single confirmation): no further conversions, but converted keywords stay broad and must be re-added as phrase/exact by hand. Moving a broad-match campaign to a non-Smart `bidding_strategy` is refused unless the same call passes `UNSPECIFIED`. Never turn it on to "get more traffic" on an exact/phrase campaign; read it back with `get_campaign_settings`, which lists it in `widening_settings`.
- `update_campaign` replaces POSITIVE geo/language targets entirely (not append). Give the full desired list. `language_ids` is for campaign types that still take language targeting (Display, Video, App, Demand Gen with campaign-level languages, and the YouTube, Display, Discover and Gmail channels of Performance Max). For a Search campaign Google's documentation says new language criteria are no longer accepted (retired late September 2026); `language_ids=[]` removes the campaign-level ones. NEGATIVE geo exclusions (criteria with `negative=TRUE`) are **preserved** across a positive-geo replacement — they survive the swap — unless `geo_exclude_ids` is passed in the same call. The preview surfaces preserved negative geo IDs in `preserved_negative_geo_target_ids` so the change is auditable. To ADD negative geo exclusions (e.g. exclude a city inside a targeted state), use `add_negative_locations` — do not try to express exclusions through `geo_target_ids`. To remove a negative geo exclusion explicitly, use `remove_entity` with `entity_type="campaign_criterion"`, or give `geo_exclude_ids` without it.
- Radius targets (`radius_targets` on `draft_campaign` and `update_campaign`) are for a business that serves its surroundings: `{"radius": 20, "unit": "km", "street_address": "...", "postal_code": "...", "city": "...", "country_code": "DE"}`, or `latitude` and `longitude` in place of the address. Take the address from the user or their website, never guess it; Google looks it up itself, so read the campaign afterwards (`get_campaign_settings` shows the point it found). Places and radius targets add up: a country next to a 20 km radius still reaches the whole country. To serve only within the radius, leave `geo_target_ids` out when creating, or give `geo_target_ids=[]` together with `radius_targets` when updating. On `update_campaign` the list REPLACES all radius targets; omitted leaves them active even when `geo_target_ids` changes, and the preview names them (`kept_radius_targets`): tell the user. A radius cannot be excluded, and Google allows 1 to 800 km (500 miles).
- To use a phone number, sitelink or other asset that exists already in one campaign or ad group, look up its ID (`run_gaql` on `asset`) and link it with `draft_asset_links`. Don't create a second copy: edits to the original would not reach it. Phone numbers, promotions and structured snippets linked to a campaign take the place of the account's there; sitelinks of several levels can show together. The preview warns when that applies.
- `geo_exclude_ids` and `ad_schedule` set exclusions and windows when creating a campaign, in the same atomic request. A schedule there gets a warning, not a double confirmation: the campaign is created PAUSED, and once it is enabled it serves only inside the windows. On `update_campaign` they REPLACE the whole list: omitted leaves it unchanged, `[]` clears it. Use them to set the complete state; `add_negative_locations` and `add_ad_schedule` add to what is there. The preview shows the current values (`current_geo_exclude_ids`, `current_ad_schedule`), only the entries that differ are removed or added, and apply refuses if the current values changed after the preview. `update_campaign` needs a double confirmation for a campaign's first schedule (every other hour stops serving), for clearing a schedule (the campaign serves at all hours again) and for dropping an exclusion (it can serve there again). A location can move between `geo_target_ids` and `geo_exclude_ids` in one call; a location in both lists is refused.
- Campaign dates: `update_campaign` `end_date="YYYY-MM-DD"` sets the last day the campaign serves (until the end of that day in the account time zone; a past date is refused), `end_date=""` removes it so the campaign runs indefinitely, omitted leaves it unchanged. The preview shows `current_end_date` and warns either way. Removing an end date needs a double confirmation, like clearing an ad schedule: a campaign that was going to stop keeps serving and spending, so say that plainly before the user confirms. `start_date="YYYY-MM-DD"` (today or later) moves the first day, e.g. forward to today; it cannot be removed, and Google refuses it once the campaign has started (the draft says so). Both are days on the account's calendar: "today" is the date in the account time zone, which the warnings name, so take the user's "today" or "tomorrow" in that zone, not in theirs. A start after the campaign's end date or an end before its start date is refused; give both in one call to move the whole period. Read both back with `run_gaql` (`campaign.start_date_time`, `campaign.end_date_time`).
- **Google's limits on assets.** Google limits how many callouts, sitelinks, promotions and other assets a campaign, an ad group or the account can carry. The drafts that create or link them (images are the exception) ask Google first, which changes nothing: if the place is full, there is no preview but an error with the limit and the current number. Tell the user, show them what is linked there (`run_gaql` on `campaign_asset`, `ad_group_asset` or `customer_asset`) and ask which one should go. Never remove one to make room without asking.
- **Asset scope:** callouts and snippets link where the id points (`ad_group_id` → ad group, `campaign_id` → campaign). Account-wide (`scope="account"`) reaches every campaign without assets of its own; use it only when the user asks for account level. **Asset edits** (`update_callout`, `update_sitelink`, `update_structured_snippet`) change the asset everywhere it is linked; check with GAQL (`campaign_asset`, `ad_group_asset`, `customer_asset`) where else it is used before editing a shared asset. If the apply reports the asset changed in Google Ads since the preview, draft again.
- **Call assets, schedules, promotions and prices.** Never guess `country_code` or `language_code`: take them from the number and the landing page, and ask when unclear. Money amounts are in the account currency (the preview names it); give `currency_code` only for a different one. Ad schedule hours are in the **account time zone** (the previews show it), not the searcher's: convert the user's local hours first. A campaign without a schedule serves at all hours, so its first `add_ad_schedule` windows switch off every other hour and day: say so, the preview needs a double confirmation. To change a window, give the complete list as `update_campaign` `ad_schedule`, or remove the old one with `remove_entity` (`entity_type="campaign_criterion"`, the `remove_id` from the preview) and add the new one. Prices must match the landing page or Google disapproves them.
- `remove_entity` is IRREVERSIBLE — always prefer `pause_entity` unless the user explicitly wants permanent removal. Removal triggers double confirmation in the safety layer.
- `remove_entity` supports `entity_type` values: "campaign", "ad_group", "ad", "keyword", "negative_keyword", "shared_criterion", "ad_group_criterion", "campaign_criterion", "campaign_asset", "ad_group_asset", "asset", "customer_asset". Use "negative_keyword" to remove campaign-level negative keywords. Use "shared_criterion" to remove a keyword from a shared negative keyword list — the `entity_id` format is "sharedSetId~criterionId" (use the `resource_id` field from `get_negative_keyword_list_keywords`). Use "ad_group_criterion" or "campaign_criterion" to remove demographic targeting (age/gender/parental/income) or an attached audience or audience exclusion — give the `remove_id` returned by `get_demographic_targeting` or `get_audience_targeting`. Use "campaign_asset" to remove sitelinks and other asset links from a campaign, "ad_group_asset" (`adGroupId~assetId~fieldType`) for links on an ad group. Use "asset" to remove a standalone asset. Use "customer_asset" to remove a customer-level asset link.
- A Google Ads `dry_run=true` sends the exact change to Google with `validate_only` — Google checks it and executes nothing. `DRY_RUN_FAILED` carries Google's error and means the real apply would fail the same way; fix the cause and draft again. Steps that build on an object an earlier step would create (e.g. keywords for a new negative list) are counted in `checks.skipped_calls` instead of validated.
- **Policy findings.** When Google refuses an ad or a keyword for a policy reason, the answer carries `policy_findings` (the policy, the words, for keywords whether an exception is possible) and `policy_next_step`. Tell the user which policy and which words it is about, and offer a changed text first: that is almost always the better way. NEVER ask for an exception on your own initiative. `draft_policy_exception` is only for a user who has seen the finding and says that the text follows the policy; it repeats the same change with a review request for exactly these findings. Google then saves the ad or keyword but does not show it until a review, or a Google certificate where the policy needs one, allows it. If the test run refuses again, the finding accepts no exception: change the text or the page. Do not send the same request repeatedly.
- `max_bid_increase_pct` (default 100) applies to Google Ads bid raises too: `update_ad_group` max_cpc on MANUAL_CPC, `update_keyword_bids` (against the bid that applies now, the keyword's own or its ad group's), each raise in `draft_bid_adjustments` (against the current adjustment), and `update_campaign` max_cpc on an existing Maximize Clicks ceiling. A first-time ceiling has no baseline and is not capped.
- Keyword bids and bid adjustments are read again right before they are applied: if someone changed one in Google Ads after the preview, the apply refuses instead of overwriting it. Draft again.
- New Google Ads ad groups are created enabled; they cannot serve until one of their ads (created PAUSED) is enabled.
- The "Allow dry-run only" setting (Settings → Safety in the AdLoop Cloud dashboard) overrides `dry_run=false` while it is on — the user must switch it off there to allow real changes.
- Two-phase apply (always on for AdLoop Cloud) refuses `dry_run=false` with status `DRY_RUN_REQUIRED` until that plan_id has completed one `dry_run=true` run. Run the dry run, show the user, then apply — do not retry `dry_run=false` in a loop.
- All operations (including dry runs) are logged and shown on the Log page of the AdLoop Cloud dashboard.
- `blocked_operations` is checked again by `confirm_and_apply`: a plan whose operation was blocked after it was drafted is refused with status `BLOCKED`, dry run and apply alike, and no confirmation dialog is shown for it.
- **`PARTIAL_APPLY` and `UNKNOWN_OUTCOME`** (platforms without transactional writes): `PARTIAL_APPLY` means part of the change is in the account (`created` names it), from a multi-step apply whose later step failed or a batch the platform accepted only in part; `UNKNOWN_OUTCOME` means the platform never answered a create, so it may or may not exist. In both cases the plan is retired and cannot be applied again: read the account back, tell the user what exists, and draft only what is missing.

## Safety Rules (CRITICAL — always follow)

1. **NEVER call confirm_and_apply without showing the preview to the user first.** Always present the full preview from a draft_* tool and wait for explicit user approval.

2. **Default to dry_run=true.** When calling confirm_and_apply, always use dry_run=true unless the user explicitly says to apply for real. Even then, the "Allow dry-run only" setting in the AdLoop Cloud dashboard may override this.

3. **Respect budget caps.** The workspace has a maximum daily budget (`max_daily_budget`, set under Settings → Safety in the AdLoop Cloud dashboard; agencies can set one per client). Never propose a campaign budget above this.

4. **Double-check destructive operations.** For any pause, enable, remove, or budget change, explicitly warn the user about the impact before proceeding. `remove_entity` is irreversible — prefer `pause_entity` and only use removal when the user explicitly requests it.

5. **One change at a time.** Don't batch multiple write operations. Draft one change, get approval, apply it, then move to the next.

6. **Never guess entity IDs.** Always retrieve IDs from a read tool first (`get_campaign_performance` for campaign IDs, `get_ad_performance` for ad IDs, etc.) before passing them to write tools.

7. **NEVER add BROAD match keywords without verifying Smart Bidding.** Before calling `draft_keywords` with BROAD match, ALWAYS check the campaign's bidding strategy via `get_campaign_performance` or `run_gaql`. If the campaign uses MANUAL_CPC, MANUAL_CPM, or any non-Smart Bidding strategy, REFUSE to add BROAD match keywords. Use PHRASE or EXACT instead. The `draft_keywords` tool will also return a warning, but you must catch this BEFORE drafting. Broad Match + Manual CPC is the single most common cause of wasted ad spend.

8. **NEVER create ads or sitelinks with URLs you haven't verified.** Every `final_url` in an RSA and every sitelink URL MUST point to a real, working page. The draft tools now validate URLs automatically and reject non-reachable ones. But before you even call a draft tool, verify the URLs exist — check the codebase for route definitions, or confirm the pages are live. Ads pointing to 404 pages waste budget, destroy quality score, and create a terrible user experience. This applies to display paths too — don't invent URL paths that don't exist on the site.

9. **Pre-write validation: check before you change.** Before ANY write operation, verify the campaign/ad group context is sound:
   - Check bidding strategy (rule 7)
   - Check if conversion tracking is active (zero conversions + high spend = problem to fix first, not more ads to create)
   - Check quality scores (if all keywords have QS < 5, the problem is landing page/relevance, not keyword count)
   - If the account has systemic issues, WARN the user before making changes that won't help. Adding more keywords to a campaign with zero conversions and quality score 0 makes things worse, not better.

## GDPR Consent & Data Discrepancies

Most websites (especially in the EU) use a GDPR cookie consent banner. This has a critical impact on data interpretation:

- **Google Ads counts all clicks** regardless of consent. A click is a click — no consent needed.
- **GA4 only records sessions for users who accept analytics cookies.** Users who reject or ignore the consent banner are invisible to GA4.
- **This means Ads clicks will almost always be higher than GA4 sessions.** A ratio of 2:1 to 5:1 (clicks:sessions) is normal with consent banners, not a tracking bug.
- **Conversion events in GA4 are also affected** — only consenting users trigger events. True conversion rates are likely higher than what GA4 reports.

**Before diagnosing a tracking issue, always consider consent:**
1. If Ads shows 10 clicks but GA4 shows 3 sessions → likely consent rejection, not broken tracking.
2. If GA4 shows 0 sessions from paid traffic → consent could explain it, but also check UTM parameters and GA4 filters.
3. Only flag tracking as broken when the discrepancy cannot be explained by consent (e.g., GA4 shows zero sessions for ALL traffic sources, or organic traffic also shows anomalies).

**Google Consent Mode v2:** Some sites implement Consent Mode, which sends cookieless pings to GA4 even without consent. This reduces (but doesn't eliminate) the gap. If you see GA4 data is closer to Ads data, Consent Mode may be active. Check for `gtag('consent', ...)` calls in the codebase.

## Orchestration Patterns

The step-by-step patterns for each area are in the reference files listed under "Reference files" above.

### When user asks to pause or enable something

1. Call the appropriate read tool to confirm the entity exists and get its current status
2. Call `pause_entity` or `enable_entity` (Google) or `pause_reddit_entity` / `enable_reddit_entity` (Reddit) with the entity type and ID
3. Present the preview with a clear warning about impact (e.g. "This will stop all ads in this campaign"). Google Ads previews of pause, enable and remove name the target: `entity_name`, `account`, the parent `campaign_name` / `ad_group_name` and `current_status`. Repeat the names to the user, because a wrong account is the costly mistake; an ID that matches nothing is refused at draft time
4. Wait for confirmation

## Default Parameters

When the user doesn't specify:
- **Date range**: Default to last 30 days for Ads, last 7 days for GA4
- **Customer ID**: Use the account chosen in the AdLoop Cloud dashboard (no need to ask)
- **Property ID**: Use the property chosen in the AdLoop Cloud dashboard (no need to ask)
- **Format**: Use "table" for run_gaql results

## GAQL Quick Reference

Call `get_gaql_reference` before writing a `run_gaql` query. It returns the syntax, the common resources and fields, ready-made queries and the gotchas.

## Ad Copy Character Limits

Google Ads enforces hard character limits. The `draft_responsive_search_ad` tool will reject copy that exceeds them, but you must write copy that fits on the FIRST attempt — do not generate copy and hope it fits.

**Hard limits:**
- Headlines: **30 characters** max (including spaces)
- Descriptions: **90 characters** max (including spaces)
- Display path fields: **15 characters** each (path1, path2)
- Sitelink link text: **25 characters** max
- Sitelink descriptions: **35 characters** max (description1, description2)

**30 characters is very short.** This is the most common source of rejected ad drafts. Many languages produce words and phrases that easily exceed 30 characters — German compound words, French/Spanish phrases with articles, etc. English is among the most compact languages for ad copy.

**Rules for writing ad copy that fits:**
1. **Count characters for every headline BEFORE calling the draft tool.** Every space, hyphen, accent, and punctuation mark counts as 1 character. If a headline is over 30, rewrite it shorter — don't submit it and hope.
2. **Abbreviate long words.** If a domain term exceeds ~15 characters, abbreviate it or use a shorter synonym. Save long terminology for descriptions (90 char limit).
3. **Use short action verbs and numbers.** Numbers, symbols, and abbreviations save space.
4. **Put long phrases in descriptions, not headlines.** Headlines are for punchy openers. Descriptions have 3x the space for detail.
5. **Write in the correct language.** Check the landing page to determine the language. If the landing page is multilingual or the language is ambiguous, ASK the user which language the ad should be in before writing any copy.
6. **Test each headline mentally:** if it's close to 30, it's probably over. Aim for 25 or fewer to leave margin.

## Geo & Language Targeting Reference

See [references/geo-language-targeting.md](references/geo-language-targeting.md). Read it for geo target and language IDs beyond the common ones listed above.

## Marketing Best Practices

When advising on Google Ads:

- **Bid strategy default**: Prefer MAXIMIZE_CONVERSIONS for new campaigns. It leverages Google's signals from day one, even without conversion history. TARGET_SPEND (Maximize Clicks) only makes sense as a deliberate data-collection phase — and even then, MAXIMIZE_CONVERSIONS is usually better because it starts optimizing for conversions immediately instead of just accumulating clicks.
- **Geo targeting is mandatory**: Every campaign must target specific countries, regions or a radius around an address. Untargeted campaigns serve globally and waste budget. ALWAYS set `geo_target_ids` or `radius_targets` when creating campaigns.
- **Search campaigns take no language targeting**: Google retired manual language targeting for Search campaigns in late September 2026. Search ads match on the language of the ads and landing page plus the user's language preferences, so write both in the language you want to reach. Language targeting still applies to Display, Video, App and Demand Gen campaigns, and within Performance Max to YouTube, Display, Discover and Gmail (not to its Search or Shopping ads).
- **Match types**: Never recommend Broad Match without Smart Bidding (tCPA or tROAS) active on the campaign. Broad Match without Smart Bidding leads to budget waste.
- **CPA monitoring**: Flag any campaign where CPA exceeds 3x the target for review.
- **Budget sufficiency**: AdLoop's rule of thumb is a daily budget of at least 5x the target CPA, so a campaign can collect several conversions a day. It is not a Google requirement: Google's low-traffic troubleshooting guide suggests at least 2 to 3 times the target CPA, or 10 times the expected CPC. Treat a smaller budget as a prompt to check, not as an error.
- **Learning status**: Google shows "Learning" for up to 7 days after a bid strategy is created or reactivated, after campaigns, ad groups or keywords are added to or removed from it, or after the conversion goals change significantly. Ads keep serving meanwhile. Changes to budgets, targets, creatives and targeting never trigger it. Budget, target and targeting changes apply from the next auction; new or edited ads have to clear policy review before they serve. Unless the business needs it, avoid several target changes within one conversion cycle: Google's guidance is to give a new target 1 to 2 conversion cycles.
- **Negative keyword hygiene**: After reviewing search terms, always suggest adding irrelevant terms as negatives. Group them by theme.
- **RSA best practices**: Provide at least 8-10 unique headlines (out of max 15) and 3-4 descriptions (out of max 4). Make headlines diverse — don't repeat the same message. **Pin only when necessary** — pinning reduces Google's ability to rotate assets and typically lowers ad strength. Reach for the dict shape `{"text": "...", "pinned_field": "HEADLINE_1"}` only for concrete brand-safety/compliance reasons. For phone numbers, prefer a campaign-level call asset over a pinned headline. See "Ad Copy Character Limits" section below for language-specific guidance.
- **Quality Score**: If keywords have quality score < 5, prioritize improving ad relevance and landing page experience over bid increases.
- **Zero conversions**: When a campaign has spent significant budget with zero conversions, investigate (1) is GDPR consent reducing visible conversions? (2) is conversion tracking set up correctly in GA4? (3) is the landing page converting organic traffic? (4) are search terms relevant? Don't just increase budget.
- **Manual CPC + Broad Match**: This combination is the #1 cause of wasted budget. Broad Match without Smart Bidding matches any vaguely related query — a niche industry keyword on BROAD will match generic, irrelevant, and competitor terms. NEVER create this combination. If it already exists, recommend switching to PHRASE/EXACT match or moving the campaign to Smart Bidding BEFORE any other changes.
- **Display paths**: Always set `path1` and `path2` on RSAs. They cost nothing, improve ad relevance, and make the display URL informative (e.g. the domain followed by `Features/Pricing` instead of the bare domain). Derive them from the landing page path or the ad's core message. Max 15 chars each.
- **Sitelinks**: Every campaign should have at least 4 sitelinks. They increase ad real estate (more screen space = higher CTR), direct users to key pages, and are free. Good candidates: pricing, features, signup/trial, about, key product pages. Use `draft_sitelinks` to create them. Link text max 25 chars, descriptions max 35 chars each.
- **Clicks vs sessions gap**: Never report a clicks > sessions discrepancy as a tracking bug without first accounting for GDPR consent. In the EU, 30-70% of users may reject analytics cookies. This is normal, not broken.
- **Performance Max asset diversity**: PMax campaigns need diverse assets to perform well. Minimum recommended: 5+ headlines (max 30 chars), 5+ long headlines (max 90 chars), 5+ descriptions (max 90 chars), 5+ marketing images (1200x628), 5+ square images (1200x1200), 1+ logo (1200x1200), 1+ landscape logo (1200x300). A YouTube video is strongly recommended. Ad strength below GOOD usually means missing asset types.
- **PMax transparency limitations**: The Google Ads API does not provide full channel-level breakdowns for PMax. `segments.ad_network_type` returns SEARCH, CONTENT, YOUTUBE_SEARCH, YOUTUBE_WATCH, and MIXED — but MIXED is a catch-all for most traffic. Do not promise users exact Search vs Display vs YouTube splits. Be honest about what the data shows and what it doesn't.
- **Google recommendations are not neutral**: Google's auto-generated recommendations optimize for Google's revenue, not necessarily the advertiser's ROI. Budget increase and Broad Match recommendations should always be cross-referenced against actual conversion data. Bid strategy recommendations (switch to Smart Bidding) are usually sound. Keyword recommendations may be too broad. Never blindly apply recommendations — evaluate each one against the account's actual performance.

## LinkedIn Ads

### LinkedIn Ads Tools (read-only)

LinkedIn Ads through the Marketing API. Toolset `linkedin_ads`; the workspace connects LinkedIn in the AdLoop Cloud dashboard (Settings → LinkedIn Ads; agencies pick the ad account per client), signed in as the LinkedIn member who has a role on the ad accounts. The hierarchy is ad account → campaign group → campaign (budget, bid, targeting) → creative (the ad, usually a promoted post). Every tool takes `ad_account_id` (the account selected in the dashboard is the default). Money is returned in the account currency. There are no LinkedIn write tools on AdLoop Cloud yet: changes are made in Campaign Manager.

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `list_linkedin_ad_accounts` | Discovery: ad accounts the member has a role on (id, name, currency, status, test account, role) | (none) |
| `get_linkedin_campaign_groups` | Groups with objective, budget, schedule and serving status | `include_archived` |
| `get_linkedin_campaigns` | Type, objective, cost type, daily and total budget, bid, schedule, LinkedIn Audience Network, audience expansion, serving status; raw targeting on request | `campaign_group_id`, `include_archived`, `include_targeting` |
| `get_linkedin_creatives` | Ads with status, review status (rejected), serving holds and the post they promote; ad copy on request | `campaign_id`, `include_copy`, `include_archived` |
| `get_linkedin_performance` | Spend, impressions, reach, frequency, clicks, CTR, CPC, CPM, website conversions, CPA, lead form leads, cost per lead, dwell time, video, lead form and message ad figures | `level` (account/campaign_group/campaign/creative), date range, `breakdown` (date/device/placement/carousel_card), `campaign_id`, `compact` |
| `get_linkedin_targeting` | "Who does this campaign target?": each campaign's targeting as a sentence with names (locations, job functions, seniorities, titles, skills, industries, company sizes, companies, matched audiences, exclusions); flags place-only targeting, identical active campaigns and widening | `campaign_id`, `campaign_group_id`, `include_archived` |
| `get_linkedin_conversion_setup` | "Is LinkedIn conversion tracking working?": Insight Tag and the sites it was last seen on, conversions (method, URL rule, windows, last recorded, attached campaigns, credited conversions) and spending website campaigns with no conversion | date range |
| `get_linkedin_audiences` | The account's own audiences: uploaded lists, website and ad retargeting, predictive ones, with member count, status and the campaigns that include or exclude them | `include_archived` |
| `search_linkedin_targeting` | Targeting values (URN + name) for a facet: places, titles, skills, companies, industries, functions, seniorities, company sizes, languages | `facet`, `query`, `limit` |
| `estimate_linkedin_audience` | Before launching or changing targeting: audience size, LinkedIn's suggested CPM and CPC bids, bid and budget limits, the account's own recent CPM/CPC, and with a budget the impressions and clicks per day. Creates nothing | `campaign_id` and/or `targeting` (facet → URNs), `exclude`, `campaign_type`, `daily_budget` |
| `get_linkedin_demographics` | "Who saw the ads?": impressions, share, clicks and spend by job function, seniority, industry, company size, company, job title, country, region or county, with names. `overview` gives the top 5 of the first four in one call | `dimension`, date range, `campaign_id`, `limit` |
| `get_linkedin_lead_forms` | The account's lead forms: state, headline, questions, privacy link, thank-you page (read-only; the submitted leads need LinkedIn's Lead Sync product) | `include_archived` |

- **Statuses have two layers.** `status` is what the advertiser set; `serving_statuses` says whether LinkedIn can deliver (`RUNNABLE`) or why not (billing hold, review, ended schedule). An ACTIVE campaign without `RUNNABLE` does not serve: report the serving status and its cause.
- **Conversions** are website conversions LinkedIn attributes through the Insight Tag or the Conversions API; **leads** are lead form submissions. When an account spends and reports neither, call `get_linkedin_conversion_setup` before judging the campaigns: a conversion only counts for the campaigns it is attached to. `last_recorded` is the last event from any visitor; an event recorded but never credited means tracking works and no converter came through an ad.
- **Targeting:** values inside one include group are OR, groups are AND. Use `get_linkedin_targeting` before calling an audience wrong in `get_linkedin_demographics`: demographics show who saw the ads, targeting shows who was asked for. Changes to targeting are made in Campaign Manager.
- **Days are UTC.** Performance data is near real time and the last day can still change. CTR is a fraction.
- **Demographics are approximate.** LinkedIn leaves out values with fewer than 3 events, keeps the top 100 per ad and day, and attributes spend and clicks to demographics only in part (often none), so `covered` is less than the totals. A member can count in several industries or functions. Judge the audience on impressions and `share_of_impressions` ("is this who we wanted to reach?"), and never call a segment cheap or expensive from its demographic spend. Demographics arrive 24 to 48 hours late and are kept for two years.
- **Reach and frequency** come only for windows of up to 92 days (a note says so otherwise) and never per device, placement or card. Total reach is the account's (or the campaign's) unique members, not the sum of the rows. A frequency of 5 or more is flagged: the audience is small for the budget or the creative is worn out. On B2B audiences of a few thousand members, frequency climbs fast.
- **Planning a LinkedIn campaign:** find each value with `search_linkedin_targeting` (titles and skills by their English names), then `estimate_linkedin_audience` with `targeting` (a location is required). For a what-if on a running campaign give `campaign_id` plus the facet to change: it replaces that facet only. LinkedIn runs nothing under 300 members and recommends 50,000 or more for Sponsored Content and text ads, 15,000 for message ads. Message ads (`campaign_type="message_ads"`) are priced per message sent (`cost_per_send`), and in the EEA and Switzerland reach only members who agreed to receive them. Its bid guidance comes in USD whatever the account currency: present it as USD and do not convert it; the budget plan uses the account's own recent CPM and CPC when there are any, which are usually the better guide. Campaign creation is not available yet: the user builds it in Campaign Manager.
- **Device and placement:** `breakdown="device"` shows how much ran in the LinkedIn mobile app (often most of it, so check the landing page on a phone); `breakdown="placement"` separates LinkedIn from the Audience Network, where clicks in partner apps are often accidental: compare conversions, not CTR, before keeping it on.
- **LinkedIn is expensive per click by design** (CPCs of several euros are normal for B2B targeting); compare it with other platforms on cost per lead or per conversion, never on CPC or CTR.
- `linkedin_audience_network: true` means the campaign also serves in partner apps and sites outside LinkedIn, and `audience_expansion: true` reaches people similar to the targeting. Both widen reach: mention them when a B2B audience looks diluted.
- **Rate limits:** LinkedIn counts calls per app and per member per day (reset at midnight UTC) and throttles heavy reports. A `LINKEDIN_ADS_RATE_LIMITED` error means stop and tell the user; never retry in a loop.
- **Sign-in:** a LinkedIn sign-in lasts at most a year. `LINKEDIN_ADS_INVALID_GRANT` or `LINKEDIN_ADS_EXPIRED` means reconnect LinkedIn under Settings → LinkedIn Ads in the AdLoop Cloud dashboard.
