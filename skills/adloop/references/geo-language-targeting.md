<!-- Generated from the AdLoop rules. Do not edit by hand. -->

## Geo & Language Targeting Reference

### Common Geo Target IDs (geoTargetConstants)

| ID | Country |
|----|---------|
| 2276 | Germany |
| 2040 | Austria |
| 2756 | Switzerland |
| 2840 | United States |
| 2826 | United Kingdom |
| 2250 | France |
| 2380 | Italy |
| 2724 | Spain |
| 2528 | Netherlands |
| 2056 | Belgium |

For cities/regions, use `run_gaql` with `geo_target_constant` resource or look up IDs in the Google Ads API Geo Target documentation.

### Common Language IDs (languageConstants)

For the Keyword Planner tools (`discover_keywords`, `estimate_budget`) and for
campaigns that still take language targeting. Search campaigns do not (see
Marketing Best Practices).

Verified against the `language_constant` resource. Google accepts a wrong
language ID silently, so confirm anything not listed here with a `run_gaql` query on that resource.

| ID | Language |
|----|----------|
| 1000 | English |
| 1001 | German |
| 1002 | French |
| 1003 | Spanish |
| 1004 | Italian |
| 1005 | Japanese |
| 1009 | Danish |
| 1010 | Dutch |
| 1011 | Finnish |
| 1014 | Portuguese |
| 1015 | Swedish |
| 1017 | Chinese (simplified) |
| 1019 | Arabic |
| 1021 | Czech |
| 1030 | Polish |
| 1031 | Russian |
| 1037 | Turkish |
