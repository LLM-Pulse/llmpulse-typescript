# OnDemandAPIApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createOnDemandBatch**](OnDemandAPIApi.md#createondemandbatchoperation) | **POST** /on_demand/batches | Create an On-Demand batch |
| [**getOnDemandBatch**](OnDemandAPIApi.md#getondemandbatch) | **GET** /on_demand/batches/{id} | Get an On-Demand batch |
| [**getOnDemandBatchResults**](OnDemandAPIApi.md#getondemandbatchresults) | **GET** /on_demand/batches/{id}/results | Get On-Demand batch results |
| [**getOnDemandCredits**](OnDemandAPIApi.md#getondemandcredits) | **GET** /on_demand/credits | Get On-Demand credit balance and model catalog |
| [**listOnDemandBatches**](OnDemandAPIApi.md#listondemandbatches) | **GET** /on_demand/batches | List On-Demand batches |



## createOnDemandBatch

> OnDemandBatchCreated createOnDemandBatch(createOnDemandBatchRequest, idempotencyKey)

Create an On-Demand batch

Submits a batch of 1 to 1,000 prompt executions (&#x60;prompts × models × runs&#x60;) across any supported AI models without creating tracked project prompts. Atomically reserves monthly On-Demand credits, dispatches items asynchronously, refunds failed or unanswered items automatically, and notifies an optional &#x60;webhook_url&#x60; and any project &#x60;on_demand_batch.completed&#x60; webhook subscriptions upon completion. The &#x60;webhook_url&#x60; callback is a POST with the &#x60;{event, occurred_at, project_id, batch_id, data}&#x60; body and the &#x60;X-LLMPulse-Event&#x60;, &#x60;X-LLMPulse-Delivery&#x60; and &#x60;X-LLMPulse-Signature&#x60; headers; verify the signature with the &#x60;webhook_secret&#x60; returned by this call. A callback that does not answer 2xx is tried again, up to 5 attempts in total over about 7 minutes. Supply an &#x60;Idempotency-Key&#x60; header (or &#x60;idempotency_key&#x60; body field) to safely deduplicate retries; a replay returns &#x60;200 OK&#x60; with &#x60;replayed&#x3D;true&#x60;. Requires a &#x60;read_write&#x60; account-wide API key, the Scale plan or above with the On-Demand API switched on for the account by our team, and On-Demand credits. Besides a read-only key, a 403 answers an account without the On-Demand API (&#x60;ERR_PLAN_REQUIRED&#x60;), a project-scoped key (&#x60;ERR_KEY_PROJECT_SCOPED&#x60;), a team member without the On-Demand API permission (&#x60;ERR_INSUFFICIENT_PERMISSION&#x60;) and a white-label portal host (&#x60;ERR_INTEGRATION_UNAVAILABLE&#x60;). Past 60 write requests a minute per key, the call answers 429 (&#x60;ERR_RATE_LIMITED&#x60;) with &#x60;Retry-After&#x60;.

### Example

```ts
import {
  Configuration,
  OnDemandAPIApi,
} from '@llmpulse/sdk';
import type { CreateOnDemandBatchOperationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OnDemandAPIApi(config);

  const body = {
    // CreateOnDemandBatchRequest
    createOnDemandBatchRequest: ...,
    // string | Optional idempotency key (1-128 chars) to deduplicate retried submissions safely. (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies CreateOnDemandBatchOperationRequest;

  try {
    const data = await api.createOnDemandBatch(body);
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
| **createOnDemandBatchRequest** | [CreateOnDemandBatchRequest](CreateOnDemandBatchRequest.md) |  | |
| **idempotencyKey** | `string` | Optional idempotency key (1-128 chars) to deduplicate retried submissions safely. | [Optional] [Defaults to `undefined`] |

### Return type

[**OnDemandBatchCreated**](OnDemandBatchCreated.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Accepted and queued for execution |  -  |
| **200** | Idempotent replay of an existing batch |  -  |
| **401** | Authentication failed |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOnDemandBatch

> GetOnDemandBatch200Response getOnDemandBatch(id)

Get an On-Demand batch

Returns the current status, item progress counts, credit accounting (reserved, charged, refunded), metadata, and timestamps of one On-Demand batch. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

```ts
import {
  Configuration,
  OnDemandAPIApi,
} from '@llmpulse/sdk';
import type { GetOnDemandBatchRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OnDemandAPIApi(config);

  const body = {
    // number
    id: 56,
  } satisfies GetOnDemandBatchRequest;

  try {
    const data = await api.getOnDemandBatch(body);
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
| **id** | `number` |  | [Defaults to `undefined`] |

### Return type

[**GetOnDemandBatch200Response**](GetOnDemandBatch200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOnDemandBatchResults

> GetOnDemandBatchResults200Response getOnDemandBatchResults(id, model, status, page, perPage, output)

Get On-Demand batch results

Returns paginated item-level results for one On-Demand batch, including raw AI answers, cited URLs, query fan-outs, shopping products, local businesses, ads, optional brand/competitor mention analysis, and per-item credit settlement state. Supports &#x60;output&#x3D;flat&#x60; and &#x60;output&#x3D;csv&#x60;. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

```ts
import {
  Configuration,
  OnDemandAPIApi,
} from '@llmpulse/sdk';
import type { GetOnDemandBatchResultsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OnDemandAPIApi(config);

  const body = {
    // number
    id: 56,
    // 'chatgpt' | 'perplexity' | 'ai_mode' | 'ai_overview' | 'gemini' | 'copilot' | 'amazon_rufus' | 'claude' | 'grok' | 'deepseek' | 'naver_ai' | 'baidu_ai' | 'meta_ai' | 'naver_ai_tab' | 'qwen' | 'doubao' | 'bing_ai_mode' | 'bing_ai_overview' | 'baidu_wenxin' | 'walmart_sparky' | 'mistral' | Filter results to one AI model. (optional)
    model: model_example,
    // 'pending' | 'submitted' | 'completed' | 'failed' | 'no_result' | Filter results by item execution status. (optional)
    status: status_example,
    // number (optional)
    page: 56,
    // number | Max 100 (default 50). (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies GetOnDemandBatchResultsRequest;

  try {
    const data = await api.getOnDemandBatchResults(body);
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
| **id** | `number` |  | [Defaults to `undefined`] |
| **model** | `chatgpt`, `perplexity`, `ai_mode`, `ai_overview`, `gemini`, `copilot`, `amazon_rufus`, `claude`, `grok`, `deepseek`, `naver_ai`, `baidu_ai`, `meta_ai`, `naver_ai_tab`, `qwen`, `doubao`, `bing_ai_mode`, `bing_ai_overview`, `baidu_wenxin`, `walmart_sparky`, `mistral` | Filter results to one AI model. | [Optional] [Defaults to `undefined`] [Enum: chatgpt, perplexity, ai_mode, ai_overview, gemini, copilot, amazon_rufus, claude, grok, deepseek, naver_ai, baidu_ai, meta_ai, naver_ai_tab, qwen, doubao, bing_ai_mode, bing_ai_overview, baidu_wenxin, walmart_sparky, mistral] |
| **status** | `pending`, `submitted`, `completed`, `failed`, `no_result` | Filter results by item execution status. | [Optional] [Defaults to `undefined`] [Enum: pending, submitted, completed, failed, no_result] |
| **page** | `number` |  | [Optional] [Defaults to `undefined`] |
| **perPage** | `number` | Max 100 (default 50). | [Optional] [Defaults to `undefined`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**GetOnDemandBatchResults200Response**](GetOnDemandBatchResults200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOnDemandCredits

> GetOnDemandCredits200Response getOnDemandCredits()

Get On-Demand credit balance and model catalog

Returns the account\&#39;s On-Demand API credit balance (enabled status, allowance, used, reserved, remaining, overage and soft-cap flag) together with the full catalog of supported AI models and their credit multipliers (1x core, 2x commerce, 4x premium). Credits come from two sources, and the totals add both. Credit-pack credits belong to the current billing period of the pack subscription (&#x60;pack_period_start&#x60; to &#x60;pack_period_end&#x60;, one month at a time for a yearly pack). A pack bought partway through a period gets the share of the period left. Credits agreed with sales (&#x60;monthly_allowance&#x60;) renew every calendar month (&#x60;month&#x60;, &#x60;resets_at&#x60;). New batches use pack credits first. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

```ts
import {
  Configuration,
  OnDemandAPIApi,
} from '@llmpulse/sdk';
import type { GetOnDemandCreditsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OnDemandAPIApi(config);

  try {
    const data = await api.getOnDemandCredits();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**GetOnDemandCredits200Response**](GetOnDemandCredits200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listOnDemandBatches

> ListOnDemandBatches200Response listOnDemandBatches(status, projectId, page, perPage, output)

List On-Demand batches

Lists the account\&#39;s On-Demand API batches newest first, with status, progress counts, reserved/charged/refunded credits, and timestamps. Supports &#x60;output&#x3D;flat&#x60; and &#x60;output&#x3D;csv&#x60;. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

```ts
import {
  Configuration,
  OnDemandAPIApi,
} from '@llmpulse/sdk';
import type { ListOnDemandBatchesRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OnDemandAPIApi(config);

  const body = {
    // 'queued' | 'running' | 'completed' | 'partial' | 'failed' | 'expired' | Filter by batch status. (optional)
    status: status_example,
    // number | Filter batches linked to this project ID. (optional)
    projectId: 56,
    // number (optional)
    page: 56,
    // number | Max 100 (default 20). (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListOnDemandBatchesRequest;

  try {
    const data = await api.listOnDemandBatches(body);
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
| **status** | `queued`, `running`, `completed`, `partial`, `failed`, `expired` | Filter by batch status. | [Optional] [Defaults to `undefined`] [Enum: queued, running, completed, partial, failed, expired] |
| **projectId** | `number` | Filter batches linked to this project ID. | [Optional] [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `undefined`] |
| **perPage** | `number` | Max 100 (default 20). | [Optional] [Defaults to `undefined`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**ListOnDemandBatches200Response**](ListOnDemandBatches200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Authentication failed |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

