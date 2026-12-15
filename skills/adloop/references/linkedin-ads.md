<!-- Generated from the AdLoop rules. Do not edit by hand. -->

# AdLoop: LinkedIn Ads

Part of the AdLoop skill. The write workflow and the safety rules in SKILL.md apply to everything here.

### LinkedIn Ads Tools (read-only)

LinkedIn Ads through the Marketing API. Toolset `linkedin_ads`; the workspace connects LinkedIn in the AdLoop Cloud dashboard (Settings → LinkedIn Ads; agencies pick the ad account per client), signed in as the LinkedIn member who has a role on the ad accounts. The hierarchy is ad account → campaign group → campaign (budget, bid, targeting) → creative (the ad, usually a promoted post). Every tool takes `ad_account_id` (the account selected in the dashboard is the default). Money is returned in the account currency. There are no LinkedIn write tools yet: changes are made in Campaign Manager.

| Tool | When to Use | Key Parameters |
|------|-------------|----------------|
| `list_linkedin_ad_accounts` | Discovery: ad accounts the member has a role on (id, name, currency, status, test account, role) | (none) |
| `get_linkedin_campaign_groups` | Groups with objective, budget, schedule and serving status | `include_archived` |
| `get_linkedin_campaigns` | Type, objective, cost type, daily and total budget, bid, schedule, LinkedIn Audience Network, audience expansion, serving status; raw targeting on request | `campaign_group_id`, `include_archived`, `include_targeting` |
| `get_linkedin_creatives` | Ads with status, review status (rejected), serving holds and the post they promote; ad copy on request | `campaign_id`, `include_copy`, `include_archived` |
| `get_linkedin_performance` | Spend, impressions, clicks, CTR, CPC, CPM, website conversions, CPA, lead form leads, cost per lead, video views, engagements | `level` (account/campaign_group/campaign/creative), date range, `breakdown` (date), `campaign_id`, `compact` |

- **Statuses have two layers.** `status` is what the advertiser set; `serving_statuses` says whether LinkedIn can deliver (`RUNNABLE`) or why not (billing hold, review, ended schedule). An ACTIVE campaign without `RUNNABLE` does not serve: report the serving status and its cause.
- **Conversions** are website conversions LinkedIn attributes through the Insight Tag or the Conversions API; **leads** are lead form submissions. When an account spends and reports neither, tracking or lead forms are missing: say so before judging the campaigns.
- **Days are UTC.** Performance data is near real time and the last day can still change. CTR is a fraction.
- **LinkedIn is expensive per click by design** (CPCs of several euros are normal for B2B targeting); compare it with other platforms on cost per lead or per conversion, never on CPC or CTR.
- `linkedin_audience_network: true` means the campaign also serves in partner apps and sites outside LinkedIn, and `audience_expansion: true` reaches people similar to the targeting. Both widen reach: mention them when a B2B audience looks diluted.
- **Rate limits:** LinkedIn counts calls per app and per member per day (reset at midnight UTC) and throttles heavy reports. A `LINKEDIN_ADS_RATE_LIMITED` error means stop and tell the user; never retry in a loop.
- **Sign-in:** a LinkedIn sign-in lasts at most a year. `LINKEDIN_ADS_INVALID_GRANT` or `LINKEDIN_ADS_EXPIRED` means reconnect LinkedIn under Settings → LinkedIn Ads in the AdLoop Cloud dashboard.
