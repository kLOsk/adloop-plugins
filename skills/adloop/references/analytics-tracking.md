<!-- Generated from the AdLoop rules. Do not edit by hand. -->

# AdLoop: Analytics and tracking

Part of the AdLoop skill. The write workflow and the safety rules in SKILL.md apply to everything here.

### GA4 Read Tools

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `get_account_summaries` | First-time discovery — find which GA4 properties exist | (none — uses the connected Google account) |
| `get_ga4_property` | The property's setup in one call: time zone, currency, standard or 360, linked Google Ads accounts, data streams with measurement IDs, data retention, key event count | `property_id` (falls back to the GA4 property chosen in the AdLoop Cloud dashboard) |
| `audit_ga4_property` | "Is my GA4 set up right?": retention, Ads link, streams that stopped sending, key events that never fire, Google signals, enhanced measurement, custom definition limits. Checks come back warn / info / ok | `property_id` |
| `run_ga4_report` | Any analytics question: sessions, users, key events, page performance | `dimensions`, `metrics`, `date_range_start`, `date_range_end`, `limit`; optional `dimension_filter` / `metric_filter` (AND list of `{field, op, value}`, groups `{"any_of": [...]}` / `{"all_of": [...]}`), `order_by` (`[{field, desc}]`), `offset` (paging, see `next_offset`), `compare_start` + `compare_end` (period comparison), `date_ranges` (up to four named periods), `currency_code` |
| `run_realtime_report` | After code deploys — verify tracking fires correctly | `dimensions`, `metrics`; optional `dimension_filter` / `metric_filter`, `order_by`, `limit`, `minute_ranges` (up to two windows, e.g. last 5 minutes vs the 25 before) |
| `run_ga4_funnel` | "Where do users drop off?": users per step, completion and abandonment, the biggest drop | `steps` (2-10 event names or `{"page": "/checkout"}` / `{"event": ..., "directly_followed": true, "within_minutes": 30}`), dates, `open_funnel`, `breakdown` (a dimension), `next_action` (eventName or pagePath), `dimension_filter` |
| `run_ga4_attribution` | "Which channel gets the credit?": conversions, revenue, ad cost, ROAS by channel, campaign or source under DATA_DRIVEN or LAST_CLICK; `COMPARE` shows both and the shift in credit | `dimensions` (defaultChannelGroup, campaignName, source, ...), `metrics`, dates, `conversions` (key event names), `attribution_model` |
| `list_ga4_annotations` | The notes on GA4's charts: "what happened on that day?" | optional date range |
| `list_ga4_audiences` | The property's audiences, the slots left, and `google_ads_readiness`: whether they reach Google Ads as remarketing lists (link, personalized advertising, Google signals) | `property_id` |
| `list_ga4_custom_definitions` | Custom dimensions and metrics with their parameters, and the slots left before the limit | `property_id` |
| `get_tracking_events` | Understanding what events are configured and their volume | `date_range_start`, `date_range_end` |
| `list_key_events` | Which events count as key events (conversions), their counting method, and whether GA4 lets them be deleted | `property_id` (falls back to the GA4 property chosen in the AdLoop Cloud dashboard) |
| `list_ga4_dimensions_and_metrics` | Exact dimension/metric API names for this property, including custom ones, before writing a `run_ga4_report` call | `search` (also matches deprecated names), `kind` (all/dimensions/metrics), `custom_only` |

**`run_ga4_report` options:**
- Do not guess field names. When unsure of a name, or when looking for a custom dimension such as `customEvent:plan`, call `list_ga4_dimensions_and_metrics` with a `search` first.
- Request `keyEvents`, not `conversions`. GA4 renamed the metric; the old name is only an alias.
- `dimension_filter` ops: `EXACT` (default), `BEGINS_WITH`, `ENDS_WITH`, `CONTAINS`, `FULL_REGEXP`, `PARTIAL_REGEXP`, or `IN_LIST` with `values`. Add `"not": true` to exclude, `"case_sensitive": true` to match case. Example: `[{"field": "sessionDefaultChannelGroup", "op": "EXACT", "value": "Paid Search"}]`.
- `EMPTY` (no `value`) matches rows where the dimension has no value; `"not": true` gives the rows that have one. Google is replacing the `(not set)` label with an empty value in early 2027: filter with `EMPTY`, not for the text `(not set)` (a filter for that text is widened to cover both). In the rows, an empty dimension value means what `(not set)` meant.
- `metric_filter` ops: `EQUAL`, `LESS_THAN`, `LESS_THAN_OR_EQUAL`, `GREATER_THAN`, `GREATER_THAN_OR_EQUAL` (or `=`, `<`, `<=`, `>`, `>=`), or `BETWEEN` with `[from, to]`. Metric filters apply after aggregation, like SQL `HAVING`.
- Every `order_by` field must also be in `dimensions` or `metrics`.
- With `compare_start`/`compare_end`, each row carries `dateRange`: `"current"` or `"comparison"`. Compare like with like (same length, same weekdays) and present the change per row.
- OR: put a group in the filter list, `{"any_of": [<conditions>]}` (any must hold) or `{"all_of": [...]}`, optionally with `"not": true`; groups nest up to three levels. Example: `[{"any_of": [{"field": "sessionSource", "value": "google"}, {"field": "sessionSource", "value": "bing"}]}]`.
- `date_ranges` replaces the start/end pair with up to four named periods (`[{"start": ..., "end": ..., "name": "october"}]`), e.g. this month against the same month last year; rows carry `dateRange` with the name. Not combinable with `compare_start`/`compare_end`.
- Read `insights[]`: GA4 says when it thresholded or sampled the data, grouped rows into "(other)", or the property is close to its API quota. Each makes numbers differ from the GA4 interface; tell the user instead of presenting them as exact.
- Reports over time (a date-type dimension) or comparing periods return the property's `annotations` in those dates. Use them when explaining a jump: "traffic fell on the 3rd" next to an annotation "site relaunch" is the answer.

**Funnels and attribution (Data API v1alpha):**
- `run_ga4_funnel` steps are event names exactly as they fire (check `get_tracking_events` first) or pages (URL contains). A closed funnel (default) counts only users who start at step 1. Present the step table, the overall completion and the biggest drop; with `next_action` say what users do instead at the leaky step.
- `run_ga4_attribution` is GA4's model-based view, not session-based: numbers differ from `run_ga4_report` by design. Use `COMPARE` when the question is "is Google Ads over- or under-credited?". Google is still rolling the report out: an error with a `hint` means the property doesn't have it yet; use the hint's fallback and say so.

### Google Analytics Write Tools (ALL require safety confirmation)

Same draft → preview → `confirm_and_apply` gate as Google Ads. The GA4 Admin API has no validate-only mode: the dry run re-reads what the plan changes (duplicates and limits for a create, "unchanged since the preview" for an update, delete or archive) and fails when the apply would fail or act on something someone changed in GA4 meanwhile. Then draft again.

| Tool | What It Does | Key Parameters |
|------|-------------|----------------|
| `draft_key_event` | Mark a GA4 event as a key event (conversion), or change an existing one (counting method, default value; the preview shows before → after, `NO_CHANGE` when nothing differs) — closes the tracking loop after attribution_check finds an untracked conversion | `event_name`, `counting_method` (ONCE_PER_EVENT for purchases / ONCE_PER_SESSION for sign-ups), optional `default_value` + `currency_code` (a lead worth 20 EUR) |
| `draft_delete_key_event` | Remove a GA4 key event (DESTRUCTIVE). The event keeps firing but stops counting as a conversion, for future data only. Refused for key events GA4 marks as not deletable | `event_name` (as listed by `list_key_events`) |
| `draft_ga4_annotation` | Create, change or delete an annotation (a note on a date or range in GA4's charts). Google's own annotations cannot be changed | `action` (create/update/delete), `title` (≤60), `date` (+ `end_date` for a range), `description` (≤150), `color`, `annotation` (ID for update/delete) |
| `draft_ga4_custom_dimension` | Register an event parameter, user property or item parameter as a dimension; rename or archive one (archive cannot be undone) | `action` (create/update/archive), `parameter_name`, `scope` (EVENT/USER/ITEM), `display_name`, `description` |
| `draft_ga4_custom_metric` | Register a numeric event parameter as a metric; change or archive one | `action`, `parameter_name`, `display_name`, `measurement_unit` (STANDARD, CURRENCY, ...), `restricted_metric_type` (required for CURRENCY) |
| `draft_ga4_audience` | Create an audience from events, pages or a sequence (visitors, buyers, visitors who did not buy, pricing-page visitors who did not sign up, people who started checkout after viewing a product); rename or archive one. Linked Google Ads accounts receive it as a remarketing list | `action`, `display_name`, `include_events`, `exclude_events`, `include_pages` / `exclude_pages` (URL contains), `sequence` (2-10 ordered steps: event names or `{"page": "/pricing"}`, optional `directly_followed`, `within_minutes`), `membership_duration_days` (1-540), `exclude_permanently`, `audience` (for update/archive) |
| `draft_ga4_data_retention` | Change how long GA4 keeps event- and user-level data (default 2 months; standard properties allow 14, GA4 360 up to 50). Shortening deletes older data and needs a double confirmation | `event_data_retention` / `user_data_retention` (months: 2, 14, 26, 38, 50), `reset_user_data_on_new_activity` |

- A new custom dimension or metric is filled only from now on: events sent before stay without it, and data can take a day or two to show. Say so before the user approves. `parameter_name` and scope cannot change later, so check the spelling against the code that sends the parameter.
- Check `list_ga4_custom_definitions` before creating: the draft refuses a full property, a duplicate parameter and a taken display name, but the user should hear about the limit before asking.
- **Remarketing lists come from GA4 audiences.** To retarget site visitors: `list_ga4_audiences` first (GA4 creates "All Users" and "Purchasers" by default, so the list may exist already, and `google_ads_readiness` says whether audiences reach Google Ads at all), then `draft_ga4_audience` for what is missing, then after one to two days `get_audience_lists` in Google Ads and `draft_audience_attachment` on the campaign. On Search this needs no display ads: attach the list as observation to bid on past visitors, or exclude buyers. Tell the user before they approve: an audience's conditions and duration cannot be edited later, a list serves only from 100 active users in 30 days (a small site may never get there), and visitors who declined the consent banner never join. Advertisers in sensitive categories (health, finances, and similar) may not use their own audiences for ads at all. Pages match when the full URL contains the text (`/pricing` also matches `/en/pricing` and `/pricing/enterprise`), so check the site's real paths (`run_ga4_report` with `pagePath`) before drafting, and give every language variant of a page. Use `sequence` only when the order matters; "visited A and did not do B" is `include_pages` plus `exclude_events`, which fills faster than a sequence.
- Key events feed Google Ads. Before removing one, or changing how it counts, check with `check_key_event_imports` whether Google Ads imports it: that conversion action changes with it.
- Data retention only limits explorations, funnels and other user-level reports; standard reports are not affected. Longer retention helps from now on only. Before the user approves, remind them that a privacy policy naming a retention period must match the new one.

### Cross-Reference Tools (GA4 + Ads combined)

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `analyze_campaign_conversions` | "What's my real CPA?", paid vs organic comparison, GDPR gap analysis | `date_range_start`, `date_range_end`, `campaign_name` (optional filter) |
| `landing_page_analysis` | "Which landing pages convert?", identify pages with traffic but no conversions | `date_range_start`, `date_range_end` |
| `attribution_check` | "Are my conversions tracked correctly?", Ads vs GA4 conversion discrepancies | `date_range_start`, `date_range_end`, `conversion_events` (optional GA4 event names) |
| `check_key_event_imports` | "Does Google Ads get my GA4 conversions?": every GA4 key event against the Ads conversion actions importing it — not imported (also hidden actions Google created when linking), only secondary (not bid on), imported but receiving nothing while GA4 counts google / cpc key events, imports of events that are no longer key events. Fix gaps with `draft_conversion_tracking_setup` | `date_range_start`, `date_range_end` |

These tools call both APIs internally and return unified results with computed `insights[]`. They are read-only — no mutations. Each returns a `date_range` and auto-generates conditional warnings (GDPR gaps, zero conversions, attribution mismatches, orphaned URLs).

### Conversion Tracking Setup (GA4 → Google Ads, requires safety confirmation)

| Tool | What It Does | Key Parameters |
|------|-------------|----------------|
| `draft_conversion_tracking_setup` | Reads GA4 and Google Ads and plans only the missing steps between a GA4 event and Google Ads bidding, on one approval: link the property to the Ads account, mark key events, turn on auto-tagging, import the conversion actions Google Ads created for the key events (they start hidden and record nothing), make them primary, use their goal for bidding, optionally lengthen data retention. `NO_CHANGE` when all is in place | `events` (names, or `{"event", "counting_method"}`; empty = key events that fired in 28 days), `primary` (default true), `data_retention` (e.g. 14, only lengthens), `ads_personalization` (new link only, default false) |

- Prefer it over walking the user through Google Ads and GA4 screens: "set up conversion tracking", "track sign-ups in Google Ads", or a gap found by `audit_ga4_property` / `check_key_event_imports`.
- Google Ads creates the conversion action for a newly linked property or a new key event by itself, not instantly. Those events come back as warnings starting "After this:": tell the user to run the setup again later (a day is safe) to import them.
- Present `steps` and `already_done` in full. Linking needs Editor on the property and admin access to the Ads account; personalized advertising stays off unless the user asks for it.
- The dry run validates the Google Ads steps with validate_only and re-reads the GA4 ones. Each step skips itself when already done, so after a failed step (the error names it and what finished before it) confirming the same plan again continues.
- It cannot make the website send events: if an event never fired, fix the tracking code first (`generate_tracking_code`, `validate_tracking`).

### Tracking Tools

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `validate_tracking` | Compare codebase event code against actual GA4 events — find missing/broken tracking | `expected_events` (list of event names found in code), `date_range_start`, `date_range_end` |
| `generate_tracking_code` | Generate ready-to-paste GA4 gtag JavaScript for an event | `event_name`, `event_params` (optional), `trigger` (form_submit/button_click/page_load) |

`validate_tracking` requires the AI to first search the codebase for `gtag('event', ...)` or `dataLayer.push({event: ...})` calls, extract event names, then give them to the tool. The tool queries GA4 and returns a structured comparison (matched, missing, unexpected, auto-collected).

`generate_tracking_code` includes recommended parameters for well-known GA4 events (sign_up, purchase, etc.) and optionally checks if the event already fires in GA4.

### Google Tag Manager Read Tools (all read-only)

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `audit_event_coverage` | The GTM headline tool: three-way audit of codebase events ↔ live GTM tags ↔ GA4 actual fires, with a per-event status matrix and insights | `expected_events` (extracted from the codebase first), `gtm_account_id`, `gtm_container_id`, date range |
| `list_gtm_accounts` / `list_gtm_containers` | First-time discovery — find GTM account and container IDs | (accounts: none; containers: `gtm_account_id`) |
| `list_gtm_tags` / `get_gtm_tag` | Inventory tags in the live container / full detail for one tag. With `workspace_id`, reads that workspace's unpublished state instead (a just-drafted tag shows up there, not in the live read) | `gtm_account_id`, `gtm_container_id`, `workspace_id` (+ `tag_id`) |
| `list_gtm_triggers` / `get_gtm_trigger` | Inventory triggers / full detail incl. filter conditions. `workspace_id` reads a workspace like above | `gtm_account_id`, `gtm_container_id`, `workspace_id` (+ `trigger_id`) |
| `list_gtm_variables` | Inventory user-defined and enabled built-in variables (live by default; `built_in_source` says where the built-ins came from) | `gtm_account_id`, `gtm_container_id`, `workspace_id` |
| `list_gtm_workspaces` / `get_gtm_workspace_diff` | See open workspaces / unpublished changes pending in one | `gtm_account_id`, `gtm_container_id` (+ `workspace_id`) |
| `list_gtm_versions` / `get_gtm_version` | Container version history, newest first / name, notes and entity names of one version. The API returns no timestamps or author and does not mark which versions were published | `gtm_account_id`, `gtm_container_id` (+ `container_version_id`) |
| `get_gtm_version_diff` | What a publish changed: added / removed / changed tags, triggers and variables with the changed fields (parameters and trigger conditions key by key), plus built-in variables enabled or disabled. Default compares live with the version created before it | `from_version_id`, `to_version_id` (both optional) |

**GTM API quota:** Tag Manager allows 25 requests per 100 seconds per Google Cloud project. Live reads cost one call; a workspace read costs one call per entity kind; `get_gtm_version_diff` costs two or three. Don't loop over tags with `get_gtm_tag` when `list_gtm_tags` already returns them all.

**GTM prerequisites:** the connected Google account needs at least Read access on the container. A Google connection made before Tag Manager access was granted must be renewed (reconnect Google under Settings → Google in the AdLoop Cloud dashboard) — an `INSUFFICIENT_SCOPES` structured error means exactly that.

### Google Search Console Read Tools (all read-only)

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `list_gsc_sites` | First-time discovery — which GSC properties the connected account can access | (none) |
| `run_gsc_report` | Organic search analytics: clicks, impressions, CTR, avg position by query/page/country/device/date/searchAppearance/hour | `site_url` (from `list_gsc_sites`), `dimensions`, date range (ISO or "28daysAgo"), `dimension_filter_groups`, `search_type`, `data_state`, `aggregation_type`, `start_row` |
| `inspect_gsc_url` | "Is this page indexed?": Google's indexed state of one URL — verdict, coverage state, robots.txt and noindex, last crawl, Google- vs user-declared canonical and rich result issues, plus `issues[]` | `url` (must belong to the property), `site_url`, `language_code` |
| `check_gsc_indexing` | Indexing check for up to 25 URLs (ad final URLs, a sitemap's pages, the pages that lost traffic): counts by verdict and coverage state, URLs grouped by issue | `urls`, `site_url`, `language_code` |
| `list_gsc_sitemaps` | The property's submitted sitemaps: errors, warnings, pending, last read by Google, submitted URLs per content type | `site_url`, `sitemap_index` (lists the children of a sitemap index) |
| `get_gsc_sitemap` | One sitemap's detail | `sitemap_url`, `site_url` |
| `compare_gsc_periods` | Organic change between two periods: totals with the change explained (ranking, impressions or CTR), then the rows that lost and gained most, including new and lost queries or pages | `dimensions` (default `["query"]`, `[]` for totals only), `date_range_start` / `date_range_end` (current period), `compare_start` / `compare_end` (default: last 28 final days vs the 28 days before), `search_type`, `dimension_filter_groups`, `limit`, `data_state` |
| `diagnose_gsc_traffic_drop` | "Why did organic traffic drop?": the last `days` against the period before, the day the clicks stepped down, the pages, queries, devices and countries that lost most, and the indexing state of the top losing pages | `site_url`, `days` (7-180, default 28), `search_type`, `inspect_top` (0-10, default 3) |

**URL inspection:** it reports Google's indexed version, not a live test, and the API cannot request indexing — that stays in the Search Console UI ("Request indexing"). Google allows 2,000 inspections a day and 600 a minute per property: `check_gsc_indexing` takes at most 25 URLs per call and stops at the first quota error, listing the URLs it did not inspect. A URL outside the property is refused; check `list_gsc_sites` for the right property.

**Comparing periods:** compare periods of the same length, in whole weeks (organic traffic has a weekly cycle); `compare_gsc_periods` notes when they are not. For year over year use dates 364 days earlier, so the weekdays line up; Search Console keeps 16 months. `status: outside_current_rows` / `outside_previous_rows` means the row was below the rows fetched for that period, not that it is lost or new: say it that way, and filter to compare it exactly. A `step_down` of null means no day stands out from normal variation; do not name a drop date then. The last two to three days are not final yet, so the default periods end three days ago. `position_change` is positive when the average position got worse (a higher number). A change in average position can come from ranking for new, lower queries rather than losing rank; say so when impressions rose too. Anonymized queries are not returned row by row and page rows count every page shown, so rows do not add up to the totals.

**GSC parameters:** `data_state="final"` (default) returns finalized data only; `"all"` adds the last days' fresh data, which can still change (the response `metadata` names the first incomplete date). The `hour` dimension covers roughly the last 10 days and switches `data_state` to `"hourly_all"` automatically. `aggregation_type` is `"auto"` (default), `"byPage"` or `"byProperty"`; `byProperty` cannot be combined with grouping or filtering by page. One request returns at most 25,000 rows: when a response carries `next_start_row`, give it as `start_row` for the next page.

**GSC prerequisites:** the connected Google account needs access to the property in Search Console. A Google connection made before Search Console access was granted must be renewed by reconnecting Google (`INSUFFICIENT_SCOPES` error tells the user how). Property formats: the full address with scheme and trailing slash (URL-prefix) vs `sc-domain:` followed by the domain (domain property) — use `list_gsc_sites` rather than guessing. `sc-creator-profile:` properties are social profiles (an Instagram or TikTok account): they have search performance data (`run_gsc_report`, `compare_gsc_periods`, `diagnose_gsc_traffic_drop` without URL Inspection) but no sitemaps or URL Inspection.

### Web Performance Tools

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `analyze_page_speed` | Landing page speed audit — Lighthouse score, lab + real-user Core Web Vitals, top fixes with estimated savings. Slow pages depress Quality Score and waste paid clicks. | `url` (required, public http(s)), `strategy` ("mobile" default / "desktop") |

- Run it on ad `final_urls`, mobile first — that's where most paid traffic lands. A Lighthouse run takes 10-30s; that's normal, don't retry.
- Field (CrUX) data is real Chrome users over 28 days; lab data is simulated. When they disagree, trust field. Missing field data means low traffic, not a healthy page.
- `field.scope` says what the field data covers. `"url"` is this page; `"origin"` means the page had too little traffic of its own and the numbers are the whole site's (origin-wide). Say so when reporting origin data, and don't attribute it to the page. Field data includes FCP and TTFB at p75 when CrUX has them.
- Pairs with `landing_page_analysis`: pages with traffic but no conversions + a bad performance score = fix speed before touching ad copy.

### When user asks about organic traffic, SEO, or paid/organic overlap

1. Call `list_gsc_sites` if no site is configured; confirm the property with the user
2. **Paid/organic cannibalization** ("am I paying for clicks I'd get anyway?"): pull `run_gsc_report` with `dimensions=["query"]` and `get_keyword_performance` for the same window. Flag queries where organic position ≤ 3 AND a paid keyword also serves — quantify the paid spend on those queries as potential savings, but warn that pausing brand keywords can still lose total clicks (competitors bid on brands; incrementality varies)
3. **Keyword mining** ("what should I bid on?"): organic queries with high impressions but position > 5 are demand you're not capturing — cross-check against `get_keyword_performance` to skip terms already covered, then propose via `draft_keywords`
4. **Organic drop diagnosis**: `diagnose_gsc_traffic_drop` first — it finds the day the clicks stepped down, the pages, queries, devices and countries that lost, and inspects the top losing pages for indexing causes. Drill into one dimension or a custom pair of periods (year over year) with `compare_gsc_periods`, and check more pages with `check_gsc_indexing`. Cross-reference the drop date with `list_gtm_versions` (a publish near it), `get_change_history` and GA4
5. **Indexing and sitemaps** ("is my page indexed?", "why isn't Google showing this page?"): `inspect_gsc_url` for one page, `check_gsc_indexing` for ad final URLs or a list of pages, `list_gsc_sitemaps` for sitemap errors and sitemaps Google stopped reading. Indexing a single page is requested in the Search Console UI
6. GSC data lags ~2 days — never compare a GSC window against an Ads/GA4 window that includes yesterday

### When user asks "is everything tagged correctly" or wants a GTM audit

1. Search the codebase for `gtag('event', ...)` and `dataLayer.push({event: ...})` calls; extract every distinct event name
2. If GTM account/container IDs are unknown, call `list_gtm_accounts` → `list_gtm_containers` (or take them from the GTM UI: Admin → Container Settings)
3. Call `audit_event_coverage` with the extracted `expected_events` — it returns a per-event status matrix (ok, tag_paused, tag_active_but_not_firing, gtm_paused_but_firing, ga4_only, …) plus insights
4. Walk the non-ok statuses with the user: paused tags that should be live, active tags that never fire (trigger/filter problems — drill in with `get_gtm_trigger`), events firing with no tag or codebase reference (stale or third-party sources)
5. `gtm_paused_but_firing` means the event reaches GA4 from somewhere other than the paused tag — hardcoded gtag, another container, or a mobile SDK; don't advise unpausing without finding the real source first
6. Remember dynamic-event tags (`{{Event}}`) and Custom HTML tags are opaque to the audit — the tool lists them separately for manual review

### When user asks about tracking or event issues

1. **First, consider GDPR consent** — if Ads clicks > GA4 sessions, this is likely consent rejection, not broken tracking. State this before investigating further.
2. If the codebase is accessible, search for `gtag('event'` and `dataLayer.push` calls to extract event names. Also look for consent mode implementation (`gtag('consent', ...)`)
3. Call `validate_tracking` with the extracted event names — it compares codebase events against actual GA4 data and returns matched, missing, and unexpected events
4. Review the `insights[]` from `validate_tracking` — missing events indicate code not deployed or behind untriggered conditions; unexpected events may come from tag managers
5. If the user needs to add new tracking, use `generate_tracking_code` to produce the gtag snippet with recommended parameters
6. For a full check of the GA4 setup (retention, Ads link, dead streams, silent key events), call `audit_ga4_property`; for whether Google Ads receives the key events, `check_key_event_imports`. Gaps in the link, key events, imports or auto-tagging are fixed in one approval with `draft_conversion_tracking_setup`; two-month retention with `draft_ga4_data_retention`.
7. If an event FIRES in GA4 but is not marked as a key event (conversion), call `list_key_events` first to see what is already a key event, then propose `draft_key_event`. It goes through preview → confirm like every write. Remind the user it applies to future data only and Ads needs the GA4 link + conversion import to optimize on it
8. To retire a key event (a duplicate, or one that no longer means a conversion), propose `draft_delete_key_event`. Before applying, check whether Google Ads imports it as a conversion action: removing it starves that conversion action and Smart Bidding of new conversions

### When user asks about a GA4 funnel or checkout drop-off

1. Call `get_tracking_events` to get the exact event names (case-sensitive) for the steps
2. Call `run_ga4_funnel` with the steps in order; a closed funnel unless the user wants entries at any step
3. Present users per step, the overall completion and the biggest drop. For the leaky step, rerun with `breakdown` (deviceCategory, sessionDefaultChannelGroup) to see who drops, or `next_action` to see what they do instead
4. If paid traffic is involved, cross-check `landing_page_analysis` for the pages behind the drop

### When user asks about landing page performance

1. Call `landing_page_analysis` — it combines the final URLs of ads and keywords with GA4 page data in one call
2. Review the `insights[]` for pages with traffic but zero conversions, high bounce rates, or orphaned URLs
3. If the codebase is accessible, read the flagged landing pages to identify UX or content issues
4. Present the results sorted by paid sessions, highlighting problem pages

### When user asks "is my tracking working" or "are conversions set up correctly"

1. Call `attribution_check` with `conversion_events` set to the expected events (e.g. `["sign_up", "purchase"]`)
2. The tool checks: do these events exist in GA4? Do they fire from paid traffic? Does Ads agree?
3. If the `insights[]` mention missing events or zero counts, search the codebase for tracking code and then call `validate_tracking` with the extracted event names for a structured comparison
4. If the `insights[]` mention GDPR consent gaps, explain that this is normal EU behavior, not broken tracking
5. If tracking code needs to be added, use `generate_tracking_code` to produce ready-to-paste gtag snippets with the right parameters

### When user asks "paid vs organic" or "which channel converts better"

1. Call `analyze_campaign_conversions` — it returns both paid campaign metrics and non-paid channel conversion rates
2. Compare `campaigns[].ga4_conversion_rate` (paid) vs `non_paid_channels[].conversion_rate` (organic/direct/referral)
3. If paid conversion rate is significantly lower, investigate landing page relevance and ad targeting before increasing spend
