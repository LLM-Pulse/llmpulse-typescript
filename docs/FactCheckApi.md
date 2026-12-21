# FactCheckApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getFactCheckFinding**](FactCheckApi.md#getfactcheckfinding) | **GET** /fact_check/findings/{id} | Get a Fact Check finding (Scale plan or above) |
| [**getFactCheckSummary**](FactCheckApi.md#getfactchecksummary) | **GET** /fact_check/summary | Fact Check summary (Scale plan or above) |
| [**launchFactCheck**](FactCheckApi.md#launchfactcheck) | **POST** /fact_check/runs | Launch a Fact Check run (Scale plan or above) |
| [**listFactCheckFacts**](FactCheckApi.md#listfactcheckfacts) | **GET** /fact_check/facts | List Fact Check facts (Scale plan or above) |
| [**listFactCheckFindings**](FactCheckApi.md#listfactcheckfindings) | **GET** /fact_check/findings | List Fact Check findings (Scale plan or above) |
| [**listFactCheckRuns**](FactCheckApi.md#listfactcheckruns) | **GET** /fact_check/runs | List Fact Check runs (Scale plan or above) |
| [**listFactCheckSheets**](FactCheckApi.md#listfactchecksheets) | **GET** /fact_check/sheets | List Fact Check fact sheets (Scale plan or above) |



## getFactCheckFinding

> FactCheckFindingResponse getFactCheckFinding(id, projectId)

Get a Fact Check finding (Scale plan or above)

One finding from GET /fact_check/findings: title (what AI answers say), truth, plain-text explanation (why it is wrong) with evidence quote and URL from the brand\&#39;s site, the fact it contradicts, diff_status vs the previous completed run, answers in the run and share, answers per AI model, up to five example answers (claim, quote, prompt, model, app_url), and cited pages stating the error with ownership and recommended action (update_page, request_correction or publish_correction). An id the project does not show returns 404 ERR_NOT_FOUND. Requires the Scale plan or above.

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

> FactCheckSummaryResponse getFactCheckSummary(projectId, runId, factSheetId, model)

Fact Check summary (Scale plan or above)

Summary of the latest completed Fact Check run of a project (or a specific run via run_id, or the latest completed run for a custom fact sheet via fact_sheet_id): accuracy (percentage of checked AI answers holding no confirmed error, null until a run completes), answers_checked, answers_with_error, findings by status (confirmed, partly_true, not_error), pages_stating_errors, diff against the previous completed run of the same mode and fact sheet (new, persists, resolved, accuracy_delta), any currently executing in_flight_run, and the account monthly quota. model narrows accuracy and finding counts to one AI model. Requires the Scale plan or above: otherwise ERR_PLAN_REQUIRED. Not available on a white-label portal domain (ERR_INTEGRATION_UNAVAILABLE).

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
    // number | A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    runId: 56,
    // number | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\'s runs, latest results or facts instead of the checks against the brand\'s website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    factSheetId: 56,
    // 'chatgpt' | 'perplexity' | 'ai_mode' | 'ai_overview' | 'gemini' | 'copilot' | 'amazon_rufus' | 'claude' | 'grok' | 'deepseek' | 'naver_ai' | 'baidu_ai' | 'meta_ai' | 'naver_ai_tab' | 'qwen' | 'doubao' | 'bing_ai_mode' | 'bing_ai_overview' | 'baidu_wenxin' | 'walmart_sparky' | 'mistral' | Filter by one AI model. It must be a model enabled for the API key\'s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. (optional)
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
| **runId** | `number` | A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND. | [Optional] [Defaults to `undefined`] |
| **factSheetId** | `number` | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\&#39;s runs, latest results or facts instead of the checks against the brand\&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [Optional] [Defaults to `undefined`] |
| **model** | `chatgpt`, `perplexity`, `ai_mode`, `ai_overview`, `gemini`, `copilot`, `amazon_rufus`, `claude`, `grok`, `deepseek`, `naver_ai`, `baidu_ai`, `meta_ai`, `naver_ai_tab`, `qwen`, `doubao`, `bing_ai_mode`, `bing_ai_overview`, `baidu_wenxin`, `walmart_sparky`, `mistral` | Filter by one AI model. It must be a model enabled for the API key\&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [Optional] [Defaults to `undefined`] [Enum: chatgpt, perplexity, ai_mode, ai_overview, gemini, copilot, amazon_rufus, claude, grok, deepseek, naver_ai, baidu_ai, meta_ai, naver_ai_tab, qwen, doubao, bing_ai_mode, bing_ai_overview, baidu_wenxin, walmart_sparky, mistral] |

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


## launchFactCheck

> FactCheckRunLaunchResponse launchFactCheck(factCheckRunLaunchRequest)

Launch a Fact Check run (Scale plan or above)

Launches an on-demand real-time Fact Check run for a project, sampling up to 300 recent brand-mentioning AI answers from the last 30 days (prioritizing brand prompts). Choose mode website (default) to check against facts read from the brand\&#39;s website, or mode fact_sheet with fact_sheet_id to check against a custom fact sheet. Spends 1 run from the account\&#39;s monthly Fact Check run allowance (shared across all projects; failed runs do not count). Typically completes in 2 to 4 minutes; poll GET /fact_check/runs until status is completed. Requires a read and write API key and the Scale plan or above.

### Example

```ts
import {
  Configuration,
  FactCheckApi,
} from '@llmpulse/sdk';
import type { LaunchFactCheckRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FactCheckApi(config);

  const body = {
    // FactCheckRunLaunchRequest
    factCheckRunLaunchRequest: ...,
  } satisfies LaunchFactCheckRequest;

  try {
    const data = await api.launchFactCheck(body);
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
| **factCheckRunLaunchRequest** | [FactCheckRunLaunchRequest](FactCheckRunLaunchRequest.md) |  | |

### Return type

[**FactCheckRunLaunchResponse**](FactCheckRunLaunchResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Fact Check run launched |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listFactCheckFacts

> FactCheckFactsResponse listFactCheckFacts(projectId, factSheetId, status, output)

List Fact Check facts (Scale plan or above)

The facts Fact Check checks AI answers against: statements about the brand read from its own website, or set by the brand\&#39;s team (team true; origin customer_edit when reworded, with the site\&#39;s wording in original_statement, manual when added by hand, customer_choice when the team picked a side), each with its topic, source_url and observed_on. status active facts are in use; conflict facts are what the site says against itself or against the team\&#39;s fact, grouped by conflict_key, waiting for the team to pick the true one in the app; off facts were turned off by the team and are never used until turned back on. Omit status for all three. facts_status says whether the site is being read (building), was read (ready) or the last read failed, and facts_refreshed_at when it was last read; at most max_facts facts are active. fact_sheet_id lists one fact sheet\&#39;s facts instead (GET /fact_check/sheets), each with its period when it has one; facts_status and facts_refreshed_at are null then. Requires the Scale plan or above.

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
    // number | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\'s runs, latest results or facts instead of the checks against the brand\'s website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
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
| **factSheetId** | `number` | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\&#39;s runs, latest results or facts instead of the checks against the brand\&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [Optional] [Defaults to `undefined`] |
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

> FactCheckFindingsResponse listFactCheckFindings(projectId, runId, factSheetId, status, model, page, perPage, output)

List Fact Check findings (Scale plan or above)

Lists findings from the latest completed Fact Check run (or a specific run_id, or the latest completed run for fact_sheet_id), ranked most serious first (pricing, plans, policies), then most repeated. Each row includes title (what the AI answers say), truth (from the brand\&#39;s facts), topic, severity, status, diff_status (new or persists vs the previous completed run), answers, share, last_seen_at, own_site (a page of the brand\&#39;s own site states it), fact_id and app_url. Filter by status (confirmed default, partly_true, not_error) and model. A finding whose fact the brand\&#39;s team turned off is omitted. Requires the Scale plan or above.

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
    // number | A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    runId: 56,
    // number | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\'s runs, latest results or facts instead of the checks against the brand\'s website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    factSheetId: 56,
    // 'confirmed' | 'partly_true' | 'not_error' | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. (optional)
    status: status_example,
    // 'chatgpt' | 'perplexity' | 'ai_mode' | 'ai_overview' | 'gemini' | 'copilot' | 'amazon_rufus' | 'claude' | 'grok' | 'deepseek' | 'naver_ai' | 'baidu_ai' | 'meta_ai' | 'naver_ai_tab' | 'qwen' | 'doubao' | 'bing_ai_mode' | 'bing_ai_overview' | 'baidu_wenxin' | 'walmart_sparky' | 'mistral' | Filter by one AI model. It must be a model enabled for the API key\'s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. (optional)
    model: model_example,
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
| **runId** | `number` | A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND. | [Optional] [Defaults to `undefined`] |
| **factSheetId** | `number` | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\&#39;s runs, latest results or facts instead of the checks against the brand\&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [Optional] [Defaults to `undefined`] |
| **status** | `confirmed`, `partly_true`, `not_error` | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. | [Optional] [Defaults to `&#39;confirmed&#39;`] [Enum: confirmed, partly_true, not_error] |
| **model** | `chatgpt`, `perplexity`, `ai_mode`, `ai_overview`, `gemini`, `copilot`, `amazon_rufus`, `claude`, `grok`, `deepseek`, `naver_ai`, `baidu_ai`, `meta_ai`, `naver_ai_tab`, `qwen`, `doubao`, `bing_ai_mode`, `bing_ai_overview`, `baidu_wenxin`, `walmart_sparky`, `mistral` | Filter by one AI model. It must be a model enabled for the API key\&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [Optional] [Defaults to `undefined`] [Enum: chatgpt, perplexity, ai_mode, ai_overview, gemini, copilot, amazon_rufus, claude, grok, deepseek, naver_ai, baidu_ai, meta_ai, naver_ai_tab, qwen, doubao, bing_ai_mode, bing_ai_overview, baidu_wenxin, walmart_sparky, mistral] |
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


## listFactCheckRuns

> FactCheckRunsResponse listFactCheckRuns(projectId, mode, status, factSheetId, page, perPage, output)

List Fact Check runs (Scale plan or above)

Lists on-demand Fact Check runs of a project, most recent first, together with the account\&#39;s monthly Fact Check run quota (shared across all projects; omitted for project-scoped API keys). Each run samples up to 300 recent brand-mentioning AI answers (last 30 days) and checks them in real time against either the brand\&#39;s website facts (mode website) or a custom fact sheet (mode fact_sheet). Failed runs and admin runs do not count against the monthly allowance. Requires the Scale plan or above: otherwise ERR_PLAN_REQUIRED. Not available on a white-label portal domain (ERR_INTEGRATION_UNAVAILABLE).

### Example

```ts
import {
  Configuration,
  FactCheckApi,
} from '@llmpulse/sdk';
import type { ListFactCheckRunsRequest } from '@llmpulse/sdk';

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
    // 'website' | 'fact_sheet' | Filter by launch mode (website or fact_sheet). (optional)
    mode: mode_example,
    // 'pending' | 'processing' | 'completed' | 'failed' | Filter by run status. (optional)
    status: status_example,
    // number | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\'s runs, latest results or facts instead of the checks against the brand\'s website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
    factSheetId: 56,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListFactCheckRunsRequest;

  try {
    const data = await api.listFactCheckRuns(body);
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
| **mode** | `website`, `fact_sheet` | Filter by launch mode (website or fact_sheet). | [Optional] [Defaults to `undefined`] [Enum: website, fact_sheet] |
| **status** | `pending`, `processing`, `completed`, `failed` | Filter by run status. | [Optional] [Defaults to `undefined`] [Enum: pending, processing, completed, failed] |
| **factSheetId** | `number` | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet\&#39;s runs, latest results or facts instead of the checks against the brand\&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [Optional] [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**FactCheckRunsResponse**](FactCheckRunsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated Fact Check runs |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listFactCheckSheets

> FactCheckSheetsResponse listFactCheckSheets(projectId, status, page, perPage, output)

List Fact Check fact sheets (Scale plan or above)

Lists the project\&#39;s custom fact sheets. A fact sheet holds the facts the brand\&#39;s team set for one subject (results for a period, product launch, policy, pricing update), optionally scoped to one collection\&#39;s prompts (null checks all brand-mentioning prompts). Each row counts its accepted facts, completed runs, answers checked in its latest run and confirmed errors in its latest run. Pass an id as fact_sheet_id to POST /fact_check/runs to launch a run with it, or to GET /fact_check/runs, /fact_check/summary, /fact_check/findings or /fact_check/facts to read its results. Requires the Scale plan or above.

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

