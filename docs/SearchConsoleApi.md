# SearchConsoleApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getSearchConsoleAiComparison**](SearchConsoleApi.md#getsearchconsoleaicomparison) | **GET** /search_console/ai_comparison | Search Console Generative AI vs Classic comparison (Growth+) |
| [**getSearchConsoleAiVisibilityGaps**](SearchConsoleApi.md#getsearchconsoleaivisibilitygaps) | **GET** /search_console/ai_visibility_gaps | Search Console queries vs AI tracking (Growth+) |
| [**getSearchConsoleBingComparison**](SearchConsoleApi.md#getsearchconsolebingcomparison) | **GET** /search_console/bing_comparison | Google vs Bing comparison (Growth+) |
| [**getSearchConsoleBrandSplit**](SearchConsoleApi.md#getsearchconsolebrandsplit) | **GET** /search_console/brand_split | Search Console branded vs non-branded split (Growth+) |
| [**getSearchConsoleCannibalization**](SearchConsoleApi.md#getsearchconsolecannibalization) | **GET** /search_console/cannibalization | Search Console keyword cannibalization (Growth+) |
| [**getSearchConsoleDecay**](SearchConsoleApi.md#getsearchconsoledecay) | **GET** /search_console/decay | Search Console content decay (Growth+) |
| [**getSearchConsoleOpportunities**](SearchConsoleApi.md#getsearchconsoleopportunities) | **GET** /search_console/opportunities | Search Console ranking opportunities (Growth+) |
| [**getSearchConsolePages**](SearchConsoleApi.md#getsearchconsolepages) | **GET** /search_console/pages | Top Search Console pages (Growth+) |
| [**getSearchConsoleQueries**](SearchConsoleApi.md#getsearchconsolequeries) | **GET** /search_console/queries | Top Search Console queries (Growth+) |
| [**getSearchConsoleRows**](SearchConsoleApi.md#getsearchconsolerows) | **GET** /search_console/rows | Search Console rows by several dimensions (Growth+) |
| [**getSearchConsoleSchema**](SearchConsoleApi.md#getsearchconsoleschema) | **GET** /search_console/schema | Search Console live query format (Growth+) |
| [**getSearchConsoleSummary**](SearchConsoleApi.md#getsearchconsolesummary) | **GET** /search_console/summary | Search Console summary (Growth+) |
| [**getSearchConsoleTimeseries**](SearchConsoleApi.md#getsearchconsoletimeseries) | **GET** /search_console/timeseries | Search Console time series (Growth+) |
| [**listSearchConsoleProperties**](SearchConsoleApi.md#listsearchconsoleproperties) | **GET** /search_console/properties | List Search Console properties (Growth+) |
| [**querySearchConsole**](SearchConsoleApi.md#querysearchconsoleoperation) | **POST** /search_console/query | Live native Search Console query (Growth+) |



## getSearchConsoleAiComparison

> SearchConsoleAiComparisonResponse getSearchConsoleAiComparison(projectId, property, range, from, to, searchType, country, device, filters, dataState, compare, view, section, search, sort, direction, minImpressions, page, perPage, output)

Search Console Generative AI vs Classic comparison (Growth+)

Compares Google Search Console Generative AI performance (scope&#x3D;generativeAi, available since 2026-05-18 across web, webMultimodal and discover) against Overall and derived Classic (non-AI) Search for the project over a date range. Classic figures are derived as Overall minus Generative AI (clamped at zero). Returns headline totals, AI share of impressions and clicks, CTR gap (AI minus Classic in percentage points), optional period-over-period deltas against the preceding window of equal length, device and country comparisons, URL section rollups, page coverage stats and paginated fragment-folded pages. Use view to focus on all pages, gaps (high classic impressions, low or zero AI share), zero_click (high AI impressions with lower CTR than classic), winners (strong AI CTR or click share), gainers or losers (period-over-period AI momentum). Requires a connected Search Console property (Growth+) and live reads. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access and ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google is unavailable or over quota; wait for Retry-After seconds before retrying.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleAiComparisonRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // 'web' | 'webMultimodal' | 'discover' | Search surface that supports Generative AI performance. (optional)
    searchType: searchType_example,
    // string | Optional ISO 3166-1 alpha-3 country filter (e.g. usa, esp, gbr). (optional)
    country: country_example,
    // 'desktop' | 'mobile' | 'tablet' | Optional device filter (not supported when search_type=discover). (optional)
    device: device_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // boolean | Compare headline totals against the preceding window of equal length. (optional)
    compare: true,
    // 'all' | 'gaps' | 'zero_click' | 'winners' | 'gainers' | 'losers' | Page filter preset (all, gaps, zero_click, winners, gainers or losers). (optional)
    view: view_example,
    // string | Filter pages to one top-level URL section (e.g. /blog/, /solutions/, /). (optional)
    section: section_example,
    // string | Case-insensitive substring filter on page URL. (optional)
    search: search_example,
    // 'ai_impressions' | 'ai_clicks' | 'ai_share' | 'ai_ctr' | 'classic_impressions' | 'classic_clicks' | 'classic_ctr' | 'ctr_diff_pp' | 'overall_impressions' | 'overall_clicks' | 'position' | 'ai_clicks_change' | 'ai_impressions_change' | Sort key for pages (defaults to the best column for the selected view). (optional)
    sort: sort_example,
    // 'asc' | 'desc' | Sort direction. (optional)
    direction: direction_example,
    // number | Optional minimum impressions threshold for gaps and zero_click views. (optional)
    minImpressions: 56,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies GetSearchConsoleAiComparisonRequest;

  try {
    const data = await api.getSearchConsoleAiComparison(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **searchType** | `web`, `webMultimodal`, `discover` | Search surface that supports Generative AI performance. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, discover] |
| **country** | `string` | Optional ISO 3166-1 alpha-3 country filter (e.g. usa, esp, gbr). | [Optional] [Defaults to `undefined`] |
| **device** | `desktop`, `mobile`, `tablet` | Optional device filter (not supported when search_type&#x3D;discover). | [Optional] [Defaults to `undefined`] [Enum: desktop, mobile, tablet] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **compare** | `boolean` | Compare headline totals against the preceding window of equal length. | [Optional] [Defaults to `true`] |
| **view** | `all`, `gaps`, `zero_click`, `winners`, `gainers`, `losers` | Page filter preset (all, gaps, zero_click, winners, gainers or losers). | [Optional] [Defaults to `&#39;all&#39;`] [Enum: all, gaps, zero_click, winners, gainers, losers] |
| **section** | `string` | Filter pages to one top-level URL section (e.g. /blog/, /solutions/, /). | [Optional] [Defaults to `undefined`] |
| **search** | `string` | Case-insensitive substring filter on page URL. | [Optional] [Defaults to `undefined`] |
| **sort** | `ai_impressions`, `ai_clicks`, `ai_share`, `ai_ctr`, `classic_impressions`, `classic_clicks`, `classic_ctr`, `ctr_diff_pp`, `overall_impressions`, `overall_clicks`, `position`, `ai_clicks_change`, `ai_impressions_change` | Sort key for pages (defaults to the best column for the selected view). | [Optional] [Defaults to `undefined`] [Enum: ai_impressions, ai_clicks, ai_share, ai_ctr, classic_impressions, classic_clicks, classic_ctr, ctr_diff_pp, overall_impressions, overall_clicks, position, ai_clicks_change, ai_impressions_change] |
| **direction** | `asc`, `desc` | Sort direction. | [Optional] [Defaults to `&#39;desc&#39;`] [Enum: asc, desc] |
| **minImpressions** | `number` | Optional minimum impressions threshold for gaps and zero_click views. | [Optional] [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**SearchConsoleAiComparisonResponse**](SearchConsoleAiComparisonResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Generative AI vs Classic Search Console comparison |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleAiVisibilityGaps

> SearchConsoleAiVisibilityGapsResponse getSearchConsoleAiVisibilityGaps(projectId, property, range, from, to, minImpressions, unmatchedOnly, page, perPage, output, searchType, filters, dataState, aggregationType)

Search Console queries vs AI tracking (Growth+)

The property\&#39;s queries with at least min_impressions impressions, most impressions first, each matched against the project\&#39;s prompts. A query matches a prompt with the same text (match_type prompt), failing that a prompt whose AI answers ran that same search in the window (match_type fan_out), and failing both a prompt whose AI answers ran a search that contains every word of the query, in any order (match_type fan_out_words). The first two are exact and deliberately conservative: the same text once both are lowercased, accents and similar letters folded the way AI answers are matched for brand mentions, spacing squeezed and leading or trailing punctuation dropped (best crm for agencies matches Best CRM for agencies?, but not What is the best CRM for agencies, and matches a search only when the answer ran exactly that search). fan_out_words is approximate: each word of the query, short words and numbers included, must appear as a whole word in one search, compared the same way, and the query needs at least two words that are neither a number nor a common short word such as for, de or und, so a one-word query such as crm never matches this way. The search can still ask something narrower than the query, which is why these rows have a match_type of their own. When two prompts share a text (other countries or languages), the oldest is the match. When several prompts ran a matching search, the match is the one whose answers ran such searches most often, then the oldest. Searches are read from the successful answers of the project\&#39;s live prompts in the window, over the account\&#39;s enabled models; only some models report them, mainly ChatGPT, and they are usually much longer than a Google query, so exact fan_out matches are few. A matched query carries its prompt_id, match_type, responses (the prompt\&#39;s AI answers in the same window, over the account\&#39;s enabled models) and brand_visibility, the percent of those answers that mention the brand (null before any answer), as /metrics/prompt_summary computes it. unmatched_only&#x3D;true lists only the queries no prompt matches, approximately or exactly: search demand the AI tracking does not cover yet, the strongest candidates to add as prompts. Rows with a prompt and a low brand_visibility are queries people search for where AI answers rarely mention the brand; how low is low is the caller\&#39;s choice. matched_count counts the qualifying queries a prompt matches, whatever the match_type. A team member also needs read access to the Overview, which holds prompt-level Brand Visibility, or gets ERR_INSUFFICIENT_PERMISSION; one without read access to Query Fan-Out gets only the text matches. Reads Google\&#39;s top 25,000 queries per property (truncated: true when reached) and excludes anonymized queries. Requires a connected Search Console property (Growth+). Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences &gt; Project Settings &gt; Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleAiVisibilityGapsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // number | Smallest impressions a query needs. (optional)
    minImpressions: 56,
    // boolean | List only the queries no prompt of the project matches (true or false). (optional)
    unmatchedOnly: true,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
    // 'web' | 'webMultimodal' | 'image' | 'video' | 'news' | 'discover' | 'googleNews' | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. (optional)
    searchType: searchType_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // 'auto' | 'byPage' | 'byProperty' | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. (optional)
    aggregationType: aggregationType_example,
  } satisfies GetSearchConsoleAiVisibilityGapsRequest;

  try {
    const data = await api.getSearchConsoleAiVisibilityGaps(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **minImpressions** | `number` | Smallest impressions a query needs. | [Optional] [Defaults to `100`] |
| **unmatchedOnly** | `boolean` | List only the queries no prompt of the project matches (true or false). | [Optional] [Defaults to `false`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |
| **searchType** | `web`, `webMultimodal`, `image`, `video`, `news`, `discover`, `googleNews` | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, image, video, news, discover, googleNews] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **aggregationType** | `auto`, `byPage`, `byProperty` | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. | [Optional] [Defaults to `&#39;auto&#39;`] [Enum: auto, byPage, byProperty] |

### Return type

[**SearchConsoleAiVisibilityGapsResponse**](SearchConsoleAiVisibilityGapsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Queries matched against the project\&#39;s prompts |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleBingComparison

> SearchConsoleBingComparisonResponse getSearchConsoleBingComparison(projectId, property, site, range, from, to, dimension, presence, sort, direction, search, page, perPage, output)

Google vs Bing comparison (Growth+)

Matches the project\&#39;s Google Search Console pages (or queries, with dimension&#x3D;query) with the stored rows of a connected Bing Webmaster Tools site over a date range, the comparison the in-app Google vs Bing view shows. Pages match ignoring protocol, www, a trailing slash and tracking parameters; queries ignoring case and spacing. Each row gives Google\&#39;s and Bing\&#39;s clicks, impressions and average position (Bing\&#39;s weighted by impressions), clicks summed over both, bing_share (Bing\&#39;s part of those clicks) and leader, the engine ranking the row at least one position higher (null when both rank within one position or a row is on one engine only). Bing reports weeks ending on Friday and only its top rows of each week, so a row missing from Bing may sit below its cut rather than be absent; Google is read over the days the Bing weeks in the window cover, returned as compared_from and compared_to, so the two engines cover the same days. Each engine\&#39;s top 1,000 rows by clicks are compared; truncated is true when either listed more. counts gives the rows per presence for the search, leads the rows each engine ranks higher and shared_bing_share Bing\&#39;s part of the clicks on rows both engines list. property picks the Google property and site the Bing site, defaulting to each primary. Requires a connected Search Console property and Bing Webmaster Tools site (Growth+); without a Bing site it returns ERR_BING_WEBMASTER_NOT_CONNECTED (404) with meta.connect_url. Live Google reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked access and ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google is unavailable or over quota; wait for Retry-After seconds before retrying.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleBingComparisonRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
    // string | Which connected Bing Webmaster Tools site to read, its siteUrl exactly as connected (bing_webmaster.sites in /dimensions/projects/{id} lists them). Omit it for the primary site. A site the project has not connected returns 422 ERR_INVALID_PARAM naming the connected sites. (optional)
    site: https://example.com/,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // 'page' | 'query' | Compare pages or queries. (optional)
    dimension: dimension_example,
    // 'all' | 'both' | 'google_only' | 'bing_only' | Keep the rows both engines list, or the rows one engine lists alone. (optional)
    presence: presence_example,
    // 'clicks' | 'google_clicks' | 'bing_clicks' | 'google_impressions' | 'bing_impressions' | 'bing_share' | Sort key; clicks sums both engines. Rows without the value sort last. (optional)
    sort: sort_example,
    // 'asc' | 'desc' | Sort direction. (optional)
    direction: direction_example,
    // string | Case-insensitive substring filter on the page URL or query. (optional)
    search: search_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies GetSearchConsoleBingComparisonRequest;

  try {
    const data = await api.getSearchConsoleBingComparison(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |
| **site** | `string` | Which connected Bing Webmaster Tools site to read, its siteUrl exactly as connected (bing_webmaster.sites in /dimensions/projects/{id} lists them). Omit it for the primary site. A site the project has not connected returns 422 ERR_INVALID_PARAM naming the connected sites. | [Optional] [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **dimension** | `page`, `query` | Compare pages or queries. | [Optional] [Defaults to `&#39;page&#39;`] [Enum: page, query] |
| **presence** | `all`, `both`, `google_only`, `bing_only` | Keep the rows both engines list, or the rows one engine lists alone. | [Optional] [Defaults to `&#39;all&#39;`] [Enum: all, both, google_only, bing_only] |
| **sort** | `clicks`, `google_clicks`, `bing_clicks`, `google_impressions`, `bing_impressions`, `bing_share` | Sort key; clicks sums both engines. Rows without the value sort last. | [Optional] [Defaults to `&#39;clicks&#39;`] [Enum: clicks, google_clicks, bing_clicks, google_impressions, bing_impressions, bing_share] |
| **direction** | `asc`, `desc` | Sort direction. | [Optional] [Defaults to `&#39;desc&#39;`] [Enum: asc, desc] |
| **search** | `string` | Case-insensitive substring filter on the page URL or query. | [Optional] [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**SearchConsoleBingComparisonResponse**](SearchConsoleBingComparisonResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Google vs Bing comparison |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleBrandSplit

> SearchConsoleBrandSplitResponse getSearchConsoleBrandSplit(projectId, property, range, from, to, searchType, filters, dataState, aggregationType)

Search Console branded vs non-branded split (Growth+)

Splits the property\&#39;s impressions and clicks into branded queries, which contain one of the project\&#39;s brand terms as a whole word, case-insensitively (brand_terms: its brand name, matching names, app names and domain, each also matched with its accents folded and with either apostrophe, so Nestlé also matches nestle and L’Oréal matches l\&#39;oreal), and non-branded ones, next to the unfiltered totals. Google applies the split itself as a regular-expression query filter, so it covers every query Google counts, not only the 25,000 rows one read lists. Use it to see how much search traffic comes from people who already know the brand and how much from discovery searches, and how each side evolves across date ranges. Google leaves anonymized queries out of any query filter, so unclassified holds the impressions and clicks neither side counts. Returns ERR_INVALID_PARAM when the brand terms are too long for one Google filter (4,096 characters, Google\&#39;s documented limit), and ERR_SEARCH_CONSOLE_UPSTREAM (503) if Google refuses the filter built from them; our team is alerted in that case. Requires a connected Search Console property (Growth+). Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences &gt; Project Settings &gt; Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleBrandSplitRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // 'web' | 'webMultimodal' | 'image' | 'video' | 'news' | 'discover' | 'googleNews' | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. (optional)
    searchType: searchType_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // 'auto' | 'byPage' | 'byProperty' | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. (optional)
    aggregationType: aggregationType_example,
  } satisfies GetSearchConsoleBrandSplitRequest;

  try {
    const data = await api.getSearchConsoleBrandSplit(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **searchType** | `web`, `webMultimodal`, `image`, `video`, `news`, `discover`, `googleNews` | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, image, video, news, discover, googleNews] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **aggregationType** | `auto`, `byPage`, `byProperty` | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. | [Optional] [Defaults to `&#39;auto&#39;`] [Enum: auto, byPage, byProperty] |

### Return type

[**SearchConsoleBrandSplitResponse**](SearchConsoleBrandSplitResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Branded and non-branded totals |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleCannibalization

> SearchConsoleCannibalizationResponse getSearchConsoleCannibalization(projectId, property, range, from, to, minImpressions, minShare, page, perPage, output, searchType, filters, dataState, aggregationType)

Search Console keyword cannibalization (Growth+)

Queries with at least min_impressions impressions for which two or more pages each take at least min_share (default 0.1) of the query\&#39;s impressions, most impressions first, each with its competing pages (share, impressions, clicks, ctr, position). Use it to find the keywords several of the site\&#39;s pages fight over, and decide which pages to merge, redirect or differentiate. Google counts page-by-query impressions per page, so a query\&#39;s impressions here can exceed its property-wide figure. Reads Google\&#39;s top 25,000 page-query rows per property (truncated: true when reached). With output&#x3D;flat or csv, each competing page is its own row, with its URL in page_url. Requires a connected Search Console property (Growth+). Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences &gt; Project Settings &gt; Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. Jump links of one page (/post/#section) are merged into its base URL before the shares are computed, so a page never competes with itself; the query string stays.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleCannibalizationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // number | Smallest impressions a query needs. (optional)
    minImpressions: 56,
    // number | Smallest fraction (0.01 to 0.5) of the query\'s impressions a page needs to count as competing. (optional)
    minShare: 8.14,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
    // 'web' | 'webMultimodal' | 'image' | 'video' | 'news' | 'discover' | 'googleNews' | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. (optional)
    searchType: searchType_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // 'auto' | 'byPage' | 'byProperty' | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. (optional)
    aggregationType: aggregationType_example,
  } satisfies GetSearchConsoleCannibalizationRequest;

  try {
    const data = await api.getSearchConsoleCannibalization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **minImpressions** | `number` | Smallest impressions a query needs. | [Optional] [Defaults to `100`] |
| **minShare** | `number` | Smallest fraction (0.01 to 0.5) of the query\&#39;s impressions a page needs to count as competing. | [Optional] [Defaults to `0.1`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |
| **searchType** | `web`, `webMultimodal`, `image`, `video`, `news`, `discover`, `googleNews` | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, image, video, news, discover, googleNews] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **aggregationType** | `auto`, `byPage`, `byProperty` | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. | [Optional] [Defaults to `&#39;auto&#39;`] [Enum: auto, byPage, byProperty] |

### Return type

[**SearchConsoleCannibalizationResponse**](SearchConsoleCannibalizationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Competing pages per query |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleDecay

> SearchConsoleDecayResponse getSearchConsoleDecay(projectId, property, range, from, to, dimension, minClicks, page, perPage, output, searchType, scope, filters, dataState, aggregationType)

Search Console content decay (Growth+)

Pages (or queries, with dimension&#x3D;query) that had at least min_clicks clicks in the window just before the requested one (previous_from to previous_to, the same length) and lost clicks since, biggest loss first, with clicks, impressions and average position in both windows. Use it to find the pages losing traffic and to tell lost rankings (a worse position) from lost demand (fewer impressions at a stable position). The requested window ends at compared_through, the last day Google has published when that is before to, so days Google has not filled in yet never read as a loss. Reads Google\&#39;s top 25,000 rows per window and property (truncated: true when reached); when the requested window reaches that cap, a page or query missing from it is left out rather than read as a loss. Requires a connected Search Console property (Growth+). Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences &gt; Project Settings &gt; Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. With dimension&#x3D;page, a URL with a fragment (/post/#section) is merged into its base URL in both windows; the query string stays.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleDecayRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // 'page' | 'query' | Compare pages or queries. (optional)
    dimension: dimension_example,
    // number | Smallest clicks in the previous window. (optional)
    minClicks: 56,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
    // 'web' | 'webMultimodal' | 'image' | 'video' | 'news' | 'discover' | 'googleNews' | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. (optional)
    searchType: searchType_example,
    // 'overall' | 'generativeAi' | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). (optional)
    scope: scope_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // 'auto' | 'byPage' | 'byProperty' | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. (optional)
    aggregationType: aggregationType_example,
  } satisfies GetSearchConsoleDecayRequest;

  try {
    const data = await api.getSearchConsoleDecay(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **dimension** | `page`, `query` | Compare pages or queries. | [Optional] [Defaults to `&#39;page&#39;`] [Enum: page, query] |
| **minClicks** | `number` | Smallest clicks in the previous window. | [Optional] [Defaults to `10`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |
| **searchType** | `web`, `webMultimodal`, `image`, `video`, `news`, `discover`, `googleNews` | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, image, video, news, discover, googleNews] |
| **scope** | `overall`, `generativeAi` | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). | [Optional] [Defaults to `&#39;overall&#39;`] [Enum: overall, generativeAi] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **aggregationType** | `auto`, `byPage`, `byProperty` | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. | [Optional] [Defaults to `&#39;auto&#39;`] [Enum: auto, byPage, byProperty] |

### Return type

[**SearchConsoleDecayResponse**](SearchConsoleDecayResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Pages or queries losing clicks |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleOpportunities

> SearchConsoleOpportunitiesResponse getSearchConsoleOpportunities(projectId, property, range, from, to, minImpressions, minPosition, maxPosition, page, perPage, output, searchType, filters, dataState, aggregationType)

Search Console ranking opportunities (Growth+)

Queries whose average position is between min_position and max_position (default 4 to 20) with at least min_impressions impressions, ranked by potential_clicks: the clicks a move into the top 3 would add at top_ctr, the CTR the property\&#39;s own queries averaging position 3 or better get in the same window. Use it to find the queries where a small ranking gain would add the most traffic. No outside CTR curve is used: with no top-3 query in the window, top_ctr and potential_clicks are null. Reads Google\&#39;s top 25,000 queries per property (truncated: true when reached) and excludes anonymized queries. Requires a connected Search Console property (Growth+). Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences &gt; Project Settings &gt; Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleOpportunitiesRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // number | Smallest impressions a query needs. (optional)
    minImpressions: 56,
    // number | Best average position to include. (optional)
    minPosition: 8.14,
    // number | Worst average position to include; at least min_position. (optional)
    maxPosition: 8.14,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
    // 'web' | 'webMultimodal' | 'image' | 'video' | 'news' | 'discover' | 'googleNews' | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. (optional)
    searchType: searchType_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // 'auto' | 'byPage' | 'byProperty' | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. (optional)
    aggregationType: aggregationType_example,
  } satisfies GetSearchConsoleOpportunitiesRequest;

  try {
    const data = await api.getSearchConsoleOpportunities(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **minImpressions** | `number` | Smallest impressions a query needs. | [Optional] [Defaults to `100`] |
| **minPosition** | `number` | Best average position to include. | [Optional] [Defaults to `4`] |
| **maxPosition** | `number` | Worst average position to include; at least min_position. | [Optional] [Defaults to `20`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |
| **searchType** | `web`, `webMultimodal`, `image`, `video`, `news`, `discover`, `googleNews` | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, image, video, news, discover, googleNews] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **aggregationType** | `auto`, `byPage`, `byProperty` | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. | [Optional] [Defaults to `&#39;auto&#39;`] [Enum: auto, byPage, byProperty] |

### Return type

[**SearchConsoleOpportunitiesResponse**](SearchConsoleOpportunitiesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Ranking opportunities |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsolePages

> SearchConsoleListResponse getSearchConsolePages(projectId, range, from, to, sort, page, perPage, startRow, output, searchType, scope, filters, dataState, aggregationType, property)

Top Search Console pages (Growth+)

Top Google Search Console landing pages over a date range, ranked by impressions, clicks, ctr or position, paginated. Requires a connected Search Console property (Growth+). X-Search-Console-Backend identifies parquet reads, from the synced history, or live reads, from Google. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences &gt; Project Settings &gt; Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. total counts the rows returned by one Google request, up to 25,000; truncated: true means that limit was reached, and start_row reads the next block. Page rows are counted per page rather than per property, so they can differ from the totals. Sorting and pagination apply to the available set. A page URL that Google reports with a fragment (/post/#section, a table-of-contents jump link) is merged into its base URL (impressions and clicks summed, position impression-weighted, ctr recomputed) before ranking and paging; the query string stays.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsolePagesRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // 'impressions' | 'clicks' | 'ctr' | 'position' (optional)
    sort: sort_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // number | Google ranks rows by clicks and returns at most 25,000 per request. start_row moves that window down the ranking (e.g. 25000 for the next block); sort and pagination apply within the window. (optional)
    startRow: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
    // 'web' | 'webMultimodal' | 'image' | 'video' | 'news' | 'discover' | 'googleNews' | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. (optional)
    searchType: searchType_example,
    // 'overall' | 'generativeAi' | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). (optional)
    scope: scope_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // 'auto' | 'byPage' | 'byProperty' | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. (optional)
    aggregationType: aggregationType_example,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
  } satisfies GetSearchConsolePagesRequest;

  try {
    const data = await api.getSearchConsolePages(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **sort** | `impressions`, `clicks`, `ctr`, `position` |  | [Optional] [Defaults to `&#39;impressions&#39;`] [Enum: impressions, clicks, ctr, position] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **startRow** | `number` | Google ranks rows by clicks and returns at most 25,000 per request. start_row moves that window down the ranking (e.g. 25000 for the next block); sort and pagination apply within the window. | [Optional] [Defaults to `0`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |
| **searchType** | `web`, `webMultimodal`, `image`, `video`, `news`, `discover`, `googleNews` | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, image, video, news, discover, googleNews] |
| **scope** | `overall`, `generativeAi` | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). | [Optional] [Defaults to `&#39;overall&#39;`] [Enum: overall, generativeAi] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **aggregationType** | `auto`, `byPage`, `byProperty` | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. | [Optional] [Defaults to `&#39;auto&#39;`] [Enum: auto, byPage, byProperty] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |

### Return type

[**SearchConsoleListResponse**](SearchConsoleListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Top pages |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleQueries

> SearchConsoleListResponse getSearchConsoleQueries(projectId, range, from, to, sort, page, perPage, startRow, output, searchType, filters, dataState, aggregationType, property)

Top Search Console queries (Growth+)

Top Google Search Console search queries over a date range, ranked by impressions, clicks, ctr or position, paginated. Excludes anonymized queries; for headline totals use /search_console/summary. Requires a connected Search Console property (Growth+). X-Search-Console-Backend identifies parquet reads, from the synced history, or live reads, from Google. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences &gt; Project Settings &gt; Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. total counts the rows returned by one Google request, up to 25,000; truncated: true means that limit was reached, so the rows add up to less than the totals, and start_row reads the next block. Sorting and pagination apply to the available set.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleQueriesRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // 'impressions' | 'clicks' | 'ctr' | 'position' (optional)
    sort: sort_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // number | Google ranks rows by clicks and returns at most 25,000 per request. start_row moves that window down the ranking (e.g. 25000 for the next block); sort and pagination apply within the window. (optional)
    startRow: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
    // 'web' | 'webMultimodal' | 'image' | 'video' | 'news' | 'discover' | 'googleNews' | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. (optional)
    searchType: searchType_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // 'auto' | 'byPage' | 'byProperty' | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. (optional)
    aggregationType: aggregationType_example,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
  } satisfies GetSearchConsoleQueriesRequest;

  try {
    const data = await api.getSearchConsoleQueries(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **sort** | `impressions`, `clicks`, `ctr`, `position` |  | [Optional] [Defaults to `&#39;impressions&#39;`] [Enum: impressions, clicks, ctr, position] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **startRow** | `number` | Google ranks rows by clicks and returns at most 25,000 per request. start_row moves that window down the ranking (e.g. 25000 for the next block); sort and pagination apply within the window. | [Optional] [Defaults to `0`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |
| **searchType** | `web`, `webMultimodal`, `image`, `video`, `news`, `discover`, `googleNews` | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, image, video, news, discover, googleNews] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **aggregationType** | `auto`, `byPage`, `byProperty` | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. | [Optional] [Defaults to `&#39;auto&#39;`] [Enum: auto, byPage, byProperty] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |

### Return type

[**SearchConsoleListResponse**](SearchConsoleListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Top queries |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleRows

> SearchConsoleRowsResponse getSearchConsoleRows(projectId, dimensions, range, from, to, sort, page, perPage, startRow, output, searchType, scope, filters, dataState, aggregationType, property)

Search Console rows by several dimensions (Growth+)

Google Search Console rows grouped by 1 to 3 dimensions (date, country, device, page, query, searchAppearance, property) over a date range, each row carrying its dimension values as fields plus impressions, clicks, ctr (0..1) and position, ranked by impressions, clicks, ctr or position, paginated. Google ranks rows by clicks and returns at most 25,000 per request (truncated: true when reached); start_row moves that window. Query rows exclude anonymized queries, so rows add up to less than the summary totals. Requires a connected Search Console property (Growth+). Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access and ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. A combination Google refuses comes back as ERR_INVALID_PARAM with its reason. Page values are merged the same way: a URL with a fragment (/post/#section) counts in its base URL\&#39;s row, with impressions and clicks summed and position impression-weighted; the query string stays.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleRowsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Comma-separated dimensions to group by, 1 to 3 of date, country, device, page, query, searchAppearance, brandedClassification, property. Each becomes a field of every row; country and device values are lowercase. property is the Search Console property the row comes from (see the property parameter).
    dimensions: page,query,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // 'impressions' | 'clicks' | 'ctr' | 'position' (optional)
    sort: sort_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // number | Google ranks rows by clicks and returns at most 25,000 per request. start_row moves that window down the ranking (e.g. 25000 for the next block); sort and pagination apply within the window. (optional)
    startRow: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
    // 'web' | 'webMultimodal' | 'image' | 'video' | 'news' | 'discover' | 'googleNews' | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. (optional)
    searchType: searchType_example,
    // 'overall' | 'generativeAi' | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). (optional)
    scope: scope_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // 'auto' | 'byPage' | 'byProperty' | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. (optional)
    aggregationType: aggregationType_example,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
  } satisfies GetSearchConsoleRowsRequest;

  try {
    const data = await api.getSearchConsoleRows(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **dimensions** | `string` | Comma-separated dimensions to group by, 1 to 3 of date, country, device, page, query, searchAppearance, brandedClassification, property. Each becomes a field of every row; country and device values are lowercase. property is the Search Console property the row comes from (see the property parameter). | [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **sort** | `impressions`, `clicks`, `ctr`, `position` |  | [Optional] [Defaults to `&#39;impressions&#39;`] [Enum: impressions, clicks, ctr, position] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **startRow** | `number` | Google ranks rows by clicks and returns at most 25,000 per request. start_row moves that window down the ranking (e.g. 25000 for the next block); sort and pagination apply within the window. | [Optional] [Defaults to `0`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |
| **searchType** | `web`, `webMultimodal`, `image`, `video`, `news`, `discover`, `googleNews` | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, image, video, news, discover, googleNews] |
| **scope** | `overall`, `generativeAi` | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). | [Optional] [Defaults to `&#39;overall&#39;`] [Enum: overall, generativeAi] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **aggregationType** | `auto`, `byPage`, `byProperty` | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. | [Optional] [Defaults to `&#39;auto&#39;`] [Enum: auto, byPage, byProperty] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |

### Return type

[**SearchConsoleRowsResponse**](SearchConsoleRowsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Search Console rows |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleSchema

> SearchConsoleSchemaResponse getSearchConsoleSchema(projectId)

Search Console live query format (Growth+)

Describes how to run native Google Search Console Search Analytics API v1 queries against the project via POST /search_console/query: the project\&#39;s connected properties (website and platform properties), the allowed request body fields, supported types (including webMultimodal), scopes (overall and generativeAi), dimensions (including hour and brandedClassification), filter operators, aggregation types, data states (including hourly_all), enforced rules and worked examples. Requires a connected Search Console property and the Growth plan or above; otherwise returns ERR_SEARCH_CONSOLE_NOT_CONNECTED (404) or ERR_PLAN_REQUIRED (403).

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleSchemaRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
  } satisfies GetSearchConsoleSchemaRequest;

  try {
    const data = await api.getSearchConsoleSchema(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |

### Return type

[**SearchConsoleSchemaResponse**](SearchConsoleSchemaResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Native Search Console query schema and connected properties |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleSummary

> SearchConsoleSummaryResponse getSearchConsoleSummary(projectId, range, from, to, dimension, limit, searchType, scope, filters, dataState, aggregationType, property)

Search Console summary (Growth+)

Google Search Console headline totals (impressions, clicks, ctr as a 0..1 fraction, average position) for the project over a date range. Pass dimension&#x3D;country, device, page, query or searchAppearance to also receive the breakdown aggregated over the range, capped by limit, or dimension&#x3D;property for one row per property read (with a property list or property&#x3D;all). With filters and no dimension, totals are the complete figure Google reports for that filter. Breakdown rows are capped by limit and by Google\&#39;s 25,000-row maximum; breakdown_truncated: true means rows were left out. Query rows exclude anonymized queries, and page and searchAppearance rows are counted per page rather than per property, so breakdown rows can differ from the totals. Requires the project to have a connected Search Console property and the Growth plan or above; otherwise returns ERR_SEARCH_CONSOLE_NOT_CONNECTED or ERR_PLAN_REQUIRED. X-Search-Console-Backend identifies parquet reads, from the synced history, or live reads, from Google. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences &gt; Project Settings &gt; Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. A page URL that Google reports with a fragment (/post/#section, a table-of-contents jump link) is merged into its base URL before the breakdown is ranked and limited; the query string stays.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleSummaryRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // 'country' | 'device' | 'page' | 'query' | 'searchAppearance' | 'brandedClassification' | 'property' | Optional breakdown aggregated over the range. country and device are lowercased; page and query keep the casing Google returns, because a page URL is case sensitive. brandedClassification groups Google\'\'s native branded vs non-branded split (not available with scope=generativeAi). property gives one row per property read (see the property parameter). (optional)
    dimension: dimension_example,
    // number | Maximum breakdown rows, sorted by impressions descending. Default and maximum 1000. Use /search_console/queries or /search_console/pages to page through up to 25,000 rows. (optional)
    limit: 56,
    // 'web' | 'webMultimodal' | 'image' | 'video' | 'news' | 'discover' | 'googleNews' | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. (optional)
    searchType: searchType_example,
    // 'overall' | 'generativeAi' | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). (optional)
    scope: scope_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // 'auto' | 'byPage' | 'byProperty' | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. (optional)
    aggregationType: aggregationType_example,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
  } satisfies GetSearchConsoleSummaryRequest;

  try {
    const data = await api.getSearchConsoleSummary(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **dimension** | `country`, `device`, `page`, `query`, `searchAppearance`, `brandedClassification`, `property` | Optional breakdown aggregated over the range. country and device are lowercased; page and query keep the casing Google returns, because a page URL is case sensitive. brandedClassification groups Google\&#39;\&#39;s native branded vs non-branded split (not available with scope&#x3D;generativeAi). property gives one row per property read (see the property parameter). | [Optional] [Defaults to `undefined`] [Enum: country, device, page, query, searchAppearance, brandedClassification, property] |
| **limit** | `number` | Maximum breakdown rows, sorted by impressions descending. Default and maximum 1000. Use /search_console/queries or /search_console/pages to page through up to 25,000 rows. | [Optional] [Defaults to `undefined`] |
| **searchType** | `web`, `webMultimodal`, `image`, `video`, `news`, `discover`, `googleNews` | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, image, video, news, discover, googleNews] |
| **scope** | `overall`, `generativeAi` | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). | [Optional] [Defaults to `&#39;overall&#39;`] [Enum: overall, generativeAi] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **aggregationType** | `auto`, `byPage`, `byProperty` | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. | [Optional] [Defaults to `&#39;auto&#39;`] [Enum: auto, byPage, byProperty] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |

### Return type

[**SearchConsoleSummaryResponse**](SearchConsoleSummaryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Search Console summary |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSearchConsoleTimeseries

> SearchConsoleTimeseriesResponse getSearchConsoleTimeseries(projectId, range, from, to, granularity, output, searchType, scope, filters, dataState, aggregationType, property)

Search Console time series (Growth+)

Google Search Console series (impressions, clicks, ctr, position) bucketed by day, week or month, property-wide unless filters narrows it. Requires a connected Search Console property (Growth+). X-Search-Console-Backend identifies parquet reads, from the synced history, or live reads, from Google. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences &gt; Project Settings &gt; Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { GetSearchConsoleTimeseriesRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\'s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Defaults to 30 days ago. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. (optional)
    to: 2013-10-20,
    // 'day' | 'week' | 'month' (optional)
    granularity: granularity_example,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
    // 'web' | 'webMultimodal' | 'image' | 'video' | 'news' | 'discover' | 'googleNews' | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. (optional)
    searchType: searchType_example,
    // 'overall' | 'generativeAi' | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). (optional)
    scope: scope_example,
    // string | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. (optional)
    filters: [{"dimension":"page","operator":"contains","expression":"/blog/"}],
    // 'final' | 'all' | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. (optional)
    dataState: dataState_example,
    // 'auto' | 'byPage' | 'byProperty' | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. (optional)
    aggregationType: aggregationType_example,
    // string | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. (optional)
    property: all,
  } satisfies GetSearchConsoleTimeseriesRequest;

  try {
    const data = await api.getSearchConsoleTimeseries(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google\&#39;s 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Defaults to 30 days ago. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. | [Optional] [Defaults to `undefined`] |
| **granularity** | `day`, `week`, `month` |  | [Optional] [Defaults to `undefined`] [Enum: day, week, month] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |
| **searchType** | `web`, `webMultimodal`, `image`, `video`, `news`, `discover`, `googleNews` | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. | [Optional] [Defaults to `&#39;web&#39;`] [Enum: web, webMultimodal, image, video, news, discover, googleNews] |
| **scope** | `overall`, `generativeAi` | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). | [Optional] [Defaults to `&#39;overall&#39;`] [Enum: overall, generativeAi] |
| **filters** | `string` | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters&#x3D;[{\&quot;dimension\&quot;:\&quot;page\&quot;,\&quot;operator\&quot;:\&quot;contains\&quot;,\&quot;expression\&quot;:\&quot;/blog/\&quot;}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]&#x3D;page&amp;filters[][operator]&#x3D;contains&amp;filters[][expression]&#x3D;/blog/ is also accepted. | [Optional] [Defaults to `undefined`] |
| **dataState** | `final`, `all` | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. | [Optional] [Defaults to `&#39;final&#39;`] [Enum: final, all] |
| **aggregationType** | `auto`, `byPage`, `byProperty` | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. | [Optional] [Defaults to `&#39;auto&#39;`] [Enum: auto, byPage, byProperty] |
| **property** | `string` | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. | [Optional] [Defaults to `undefined`] |

### Return type

[**SearchConsoleTimeseriesResponse**](SearchConsoleTimeseriesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Search Console time series |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listSearchConsoleProperties

> SearchConsolePropertiesResponse listSearchConsoleProperties(projectId, output)

List Search Console properties (Growth+)

The Google Search Console properties connected to the project, up to max_properties, from one or more Google accounts, primary first. Each id is a value the property parameter of the other /search_console endpoints accepts: omit it for the primary property, pass one id, or a comma-separated list or all to combine several. type is domain (sc-domain:example.com, which counts every subdomain and protocol), url_prefix, or platform (sc-creator-profile:... for YouTube, Instagram, TikTok or X creator profiles, which also include platform and handle). status reconnect_required means Google refused the stored access; reconnect the property in Preferences &gt; Project Settings &gt; Connections. An empty data list means the project has no Search Console connection. Requires the Growth plan or above.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { ListSearchConsolePropertiesRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListSearchConsolePropertiesRequest;

  try {
    const data = await api.listSearchConsoleProperties(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**SearchConsolePropertiesResponse**](SearchConsolePropertiesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Search Console properties |  -  |
| **401** | Authentication failed |  -  |
| **403** | Access forbidden |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## querySearchConsole

> SearchConsoleQueryResponse querySearchConsole(querySearchConsoleRequest)

Live native Search Console query (Growth+)

Runs a live, read-only query written in Google Search Console\&#39;s native Search Analytics API v1 searchAnalytics.query JSON format against one of the project\&#39;s connected properties (primary by default, or one property id from GET /search_console/properties). Any siteUrl in the query body is ignored so only connected properties can be read. Supports every native Search Analytics feature, including scope&#x3D;generativeAi, type&#x3D;webMultimodal, brandedClassification, filterLists, hourly_all / hour breakdowns and platform properties (sc-creator-profile:...). rowLimit defaults to 100 and is capped at 25,000. Identical queries are served from a short cache (2 hours for recent final data, 6 hours for historical final data, 5 minutes for all/hourly_all; cached: true). A query Google rejects returns ERR_INVALID_PARAM (422) with Google\&#39;s validation message. A read: no writable API key is needed and it does not count against the write rate limit. Requires a connected Search Console property (Growth+). Returns ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) when Google refused stored access and ERR_SEARCH_CONSOLE_UPSTREAM (503 with Retry-After) when Google is unavailable, over quota, or the project exceeds 30 uncached native queries per minute.

### Example

```ts
import {
  Configuration,
  SearchConsoleApi,
} from '@llmpulse/sdk';
import type { QuerySearchConsoleOperationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SearchConsoleApi(config);

  const body = {
    // QuerySearchConsoleRequest
    querySearchConsoleRequest: {"project_id":123,"query":{"startDate":"2026-11-01","endDate":"2026-11-30","type":"web","scope":"generativeAi","dimensions":["page"],"rowLimit":25}},
  } satisfies QuerySearchConsoleOperationRequest;

  try {
    const data = await api.querySearchConsole(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **querySearchConsoleRequest** | [QuerySearchConsoleRequest](QuerySearchConsoleRequest.md) |  | |

### Return type

[**SearchConsoleQueryResponse**](SearchConsoleQueryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Native Search Console query result |  -  |
| **401** | Authentication failed |  -  |
| **403** | Plan below Growth (ERR_PLAN_REQUIRED), or Google revoked the project\&#39;s Search Console access (ERR_SEARCH_CONSOLE_ACCESS_REVOKED): reconnect the property |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

