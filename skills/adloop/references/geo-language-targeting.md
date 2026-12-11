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
language ID silently, so confirm anything not listed here with:
`SELECT language_constant.id, language_constant.code, language_constant.name FROM language_constant`

| ID | Code | Language |
|----|------|----------|
| 1000 | en | English |
| 1001 | de | German |
| 1002 | fr | French |
| 1003 | es | Spanish |
| 1004 | it | Italian |
| 1005 | ja | Japanese |
| 1009 | da | Danish |
| 1010 | nl | Dutch |
| 1011 | fi | Finnish |
| 1014 | pt | Portuguese |
| 1015 | sv | Swedish |
| 1017 | zh_CN | Chinese (simplified) |
| 1019 | ar | Arabic |
| 1021 | cs | Czech |
| 1030 | pl | Polish |
| 1031 | ru | Russian |
| 1037 | tr | Turkish |
