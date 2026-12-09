# FactCheckApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getFactCheckFinding**](FactCheckApi.md#getfactcheckfinding) | **GET** /fact_check/findings/{id} | Get a Fact Check finding (Scale plan or above) |
| [**getFactCheckSummary**](FactCheckApi.md#getfactchecksummary) | **GET** /fact_check/summary | Fact Check summary (Scale plan or above) |
| [**listFactCheckFacts**](FactCheckApi.md#listfactcheckfacts) | **GET** /fact_check/facts | List Fact Check facts (Scale plan or above) |
| [**listFactCheckFindings**](FactCheckApi.md#listfactcheckfindings) | **GET** /fact_check/findings | List Fact Check findings (Scale plan or above) |
| [**listFactCheckSheets**](FactCheckApi.md#listfactchecksheets) | **GET** /fact_check/sheets | List Fact Check fact sheets (Scale plan or above) |



## getFactCheckFinding

> FactCheckFindingResponse getFactCheckFinding(id, projectId, range, from, to)

Get a Fact Check finding (Scale plan or above)

One finding from GET /fact_check/findings: title (what AI answers say), truth, explanation (why it is wrong) with the evidence quote and URL from the brand\&#39;s site, the fact it contradicts, answers in the window that repeat it and their share of the answers checked, answers per AI model and the five latest example answers (claim, quote, prompt, model, app_url), all time. pages lists the cited pages that state the error, each with its verdict, quote, ownership (owned, competitor or third_party) and action (update_page, request_correction or publish_correction); pages_checked is false while they are still being read. series is the share per tracking period over the window, and fix_impact, once the finding is marked fixed, compares how often answers repeated it in the 30 days before the fix and since (share null when no answer was checked in that span). series is empty and fix_impact null for a not_error finding. A fact sheet\&#39;s finding is read with that sheet\&#39;s results, and fact_sheet names the sheet (null for a finding of the checks against the website). An id the project does not show, or any id while Fact Check is off, returns 404 ERR_NOT_FOUND. Requires the Scale plan or above.

### Example

```ts
import {
  Configuration,
  FactCheckApi,
} from '@llmpulse/sdk';
import type { GetFactCheckFindingRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FactCheckApi(config);

  const body = {
    // number | The finding id from GET /fact_check/findings
    id: 56,
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. (optional)
    to: 2013-10-20,
  } satisfies GetFactCheckFindingRequest;

  try {
    const data = await api.getFactCheckFinding(body);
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
| **id** | `number` | The finding id from GET /fact_check/findings | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. | [Optional] [Defaults to `undefined`] |

### Return type

[**FactCheckFindingResponse**](FactCheckFindingResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The finding |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getFactCheckSummary

> FactCheckSummaryResponse getFactCheckSummary(projectId, factSheetId, range, from, to, model)

Fact Check summary (Scale plan or above)

Whether Fact Check is on for the project and, over the window, the accuracy: the percentage of checked AI answers that hold no confirmed error about the brand (null until an answer was checked), with answers_checked and answers_with_error, and the accuracy per tracking period (accuracy_series, granularity day, week or month from the account tracking cadence). findings counts the findings with answers in the window by status: confirmed errors, partly_true claims (true only for some plans or cases, counted against nothing) and not_error (reviewed as correct); pages_stating_errors counts the cited pages that state a confirmed error. Fact Check reads facts from the brand\&#39;s own website and checks AI answers against them; a second pass against the live site confirms each error before it counts. first_results_at is null until the first check finished, and first_check counts its progress; answers_waiting and findings_verifying count the work still queued. Those three cover the fact sheet named by fact_sheet_id, or the checks against the website without it, whatever the window or model; model narrows every other count to one AI model. With enabled false (Fact Check is off for the project) every count is zero and accuracy null. fact_sheet_id reads one fact sheet (GET /fact_check/sheets) instead of the checks against the website: every count is that sheet\&#39;s, fact_sheet names it, and facts_status, facts_refreshed_at and first_results_at, which describe the website, are null. Requires the Scale plan or above: otherwise ERR_PLAN_REQUIRED. Not available on a white-label portal domain (ERR_INTEGRATION_UNAVAILABLE).

### Example

```ts
import {
  Configuration,
  FactCheckApi,
} from '@llmpulse/sdk';
import type { GetFactCheckSummaryRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FactCheckApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\'s results or facts instead of the checks against the brand\'s website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    factSheetId: 56,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. (optional)
    to: 2013-10-20,
    // 'chatgpt' | 'perplexity' | 'ai_mode' | 'ai_overview' | 'gemini' | 'copilot' | 'amazon_rufus' | 'claude' | 'grok' | 'deepseek' | 'naver_ai' | 'baidu_ai' | 'meta_ai' | 'naver_ai_tab' | 'qwen' | 'doubao' | 'bing_ai_mode' | 'bing_ai_overview' | 'baidu_wenxin' | 'walmart_sparky' | Filter by one AI model. It must be a model enabled for the API key\'s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. (optional)
    model: model_example,
  } satisfies GetFactCheckSummaryRequest;

  try {
    const data = await api.getFactCheckSummary(body);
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
| **factSheetId** | `number` | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\&#39;s results or facts instead of the checks against the brand\&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [Optional] [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. | [Optional] [Defaults to `undefined`] |
| **model** | `chatgpt`, `perplexity`, `ai_mode`, `ai_overview`, `gemini`, `copilot`, `amazon_rufus`, `claude`, `grok`, `deepseek`, `naver_ai`, `baidu_ai`, `meta_ai`, `naver_ai_tab`, `qwen`, `doubao`, `bing_ai_mode`, `bing_ai_overview`, `baidu_wenxin`, `walmart_sparky` | Filter by one AI model. It must be a model enabled for the API key\&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [Optional] [Defaults to `undefined`] [Enum: chatgpt, perplexity, ai_mode, ai_overview, gemini, copilot, amazon_rufus, claude, grok, deepseek, naver_ai, baidu_ai, meta_ai, naver_ai_tab, qwen, doubao, bing_ai_mode, bing_ai_overview, baidu_wenxin, walmart_sparky] |

### Return type

[**FactCheckSummaryResponse**](FactCheckSummaryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Fact Check summary |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listFactCheckFacts

> FactCheckFactsResponse listFactCheckFacts(projectId, factSheetId, status, output)

List Fact Check facts (Scale plan or above)

The facts Fact Check checks AI answers against: statements about the brand read from its own website, or set by the brand\&#39;s team (team true; origin customer_edit when reworded, with the site\&#39;s wording in original_statement, manual when added by hand, customer_choice when the team picked a side), each with its topic, source_url and observed_on. status active facts are in use; conflict facts are what the site says against itself or against the team\&#39;s fact, grouped by conflict_key, waiting for the team to pick the true one in the app; off facts were turned off by the team and are never used until turned back on. Omit status for all three. facts_status says whether the site is being read (building), was read (ready) or the last read failed, and facts_refreshed_at when it was last read; at most max_facts facts are active. fact_sheet_id lists one fact sheet\&#39;s facts instead (GET /fact_check/sheets), each with its period when it has one; facts_status and facts_refreshed_at are null then. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

### Example

```ts
import {
  Configuration,
  FactCheckApi,
} from '@llmpulse/sdk';
import type { ListFactCheckFactsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FactCheckApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\'s results or facts instead of the checks against the brand\'s website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    factSheetId: 56,
    // 'active' | 'conflict' | 'off' | active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three. (optional)
    status: status_example,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListFactCheckFactsRequest;

  try {
    const data = await api.listFactCheckFacts(body);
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
| **factSheetId** | `number` | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\&#39;s results or facts instead of the checks against the brand\&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [Optional] [Defaults to `undefined`] |
| **status** | `active`, `conflict`, `off` | active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three. | [Optional] [Defaults to `undefined`] [Enum: active, conflict, off] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**FactCheckFactsResponse**](FactCheckFactsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The project\&#39;s facts |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listFactCheckFindings

> FactCheckFindingsResponse listFactCheckFindings(projectId, factSheetId, range, from, to, status, model, fixed, page, perPage, output)

List Fact Check findings (Scale plan or above)

The findings with answers in the window: wrong statements AI answers make about the brand, each grouping every answer that repeats it. Each row carries the title (what the answers say), the truth (from the brand\&#39;s facts), topic, severity (high for pricing, plans and policies, medium for product and coverage, low otherwise), answers in the window, share (percentage of the answers checked in the window that repeat it), last_seen_at, fixed_at (when someone marked its source fixed in the app), own_site (a page of the brand\&#39;s own site states it, so the fix is on that site), fact_id and app_url. status confirmed (default) lists the errors a second pass against the live site confirmed; partly_true lists claims true only for some plans or cases; not_error lists the ones reviewed as correct. The most serious come first, then the most repeated. fixed&#x3D;true or false keeps only the findings marked fixed or not; model keeps only the answers of one AI model, for answers and share alike. A finding whose fact the brand\&#39;s team turned off is left out. fact_sheet_id lists one fact sheet\&#39;s findings (GET /fact_check/sheets) instead of the checks against the website; a fact sheet\&#39;s findings are always high severity. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

### Example

```ts
import {
  Configuration,
  FactCheckApi,
} from '@llmpulse/sdk';
import type { ListFactCheckFindingsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FactCheckApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\'s results or facts instead of the checks against the brand\'s website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    factSheetId: 56,
    // number | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
    range: 56,
    // Date | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. (optional)
    from: 2013-10-20,
    // Date | End date (YYYY-MM-DD), inclusive. Defaults to today. (optional)
    to: 2013-10-20,
    // 'confirmed' | 'partly_true' | 'not_error' | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. (optional)
    status: status_example,
    // 'chatgpt' | 'perplexity' | 'ai_mode' | 'ai_overview' | 'gemini' | 'copilot' | 'amazon_rufus' | 'claude' | 'grok' | 'deepseek' | 'naver_ai' | 'baidu_ai' | 'meta_ai' | 'naver_ai_tab' | 'qwen' | 'doubao' | 'bing_ai_mode' | 'bing_ai_overview' | 'baidu_wenxin' | 'walmart_sparky' | Filter by one AI model. It must be a model enabled for the API key\'s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. (optional)
    model: model_example,
    // boolean | true: only findings marked fixed; false: only those not marked fixed. Omit for both. (optional)
    fixed: true,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListFactCheckFindingsRequest;

  try {
    const data = await api.listFactCheckFindings(body);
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
| **factSheetId** | `number` | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\&#39;s results or facts instead of the checks against the brand\&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [Optional] [Defaults to `undefined`] |
| **range** | `number` | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End date (YYYY-MM-DD), inclusive. Defaults to today. | [Optional] [Defaults to `undefined`] |
| **status** | `confirmed`, `partly_true`, `not_error` | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. | [Optional] [Defaults to `&#39;confirmed&#39;`] [Enum: confirmed, partly_true, not_error] |
| **model** | `chatgpt`, `perplexity`, `ai_mode`, `ai_overview`, `gemini`, `copilot`, `amazon_rufus`, `claude`, `grok`, `deepseek`, `naver_ai`, `baidu_ai`, `meta_ai`, `naver_ai_tab`, `qwen`, `doubao`, `bing_ai_mode`, `bing_ai_overview`, `baidu_wenxin`, `walmart_sparky` | Filter by one AI model. It must be a model enabled for the API key\&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [Optional] [Defaults to `undefined`] [Enum: chatgpt, perplexity, ai_mode, ai_overview, gemini, copilot, amazon_rufus, claude, grok, deepseek, naver_ai, baidu_ai, meta_ai, naver_ai_tab, qwen, doubao, bing_ai_mode, bing_ai_overview, baidu_wenxin, walmart_sparky] |
| **fixed** | `boolean` | true: only findings marked fixed; false: only those not marked fixed. Omit for both. | [Optional] [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**FactCheckFindingsResponse**](FactCheckFindingsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated findings |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listFactCheckSheets

> FactCheckSheetsResponse listFactCheckSheets(projectId, status, page, perPage, output)

List Fact Check fact sheets (Scale plan or above)

The project\&#39;s fact sheets. A fact sheet holds the facts the brand\&#39;s team set for one subject, such as its results for a period, a product launch, a policy or an event, and checks the answers to one collection\&#39;s prompts against them instead of against the facts read from the website. status draft sheets check nothing yet; active sheets check answers from checks_from until checks_until, or until another sheet of the same collection replaces them; archived sheets keep their results. period is null when the facts are simply true now. Each row counts its accepted facts, the answers it checked to date and its confirmed errors. Active sheets come first, then drafts, then archived ones, the latest first. Pass an id as fact_sheet_id to GET /fact_check/summary, /fact_check/findings or /fact_check/facts for its results. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

### Example

```ts
import {
  Configuration,
  FactCheckApi,
} from '@llmpulse/sdk';
import type { ListFactCheckSheetsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FactCheckApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // 'draft' | 'active' | 'archived' | draft, active or archived. Omit for all three. (optional)
    status: status_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListFactCheckSheetsRequest;

  try {
    const data = await api.listFactCheckSheets(body);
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
| **status** | `draft`, `active`, `archived` | draft, active or archived. Omit for all three. | [Optional] [Defaults to `undefined`] [Enum: draft, active, archived] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**FactCheckSheetsResponse**](FactCheckSheetsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The project\&#39;s fact sheets |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

