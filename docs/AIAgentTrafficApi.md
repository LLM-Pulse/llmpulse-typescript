# AIAgentTrafficApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createAgentTrafficExport**](AIAgentTrafficApi.md#createagenttrafficexport) | **POST** /agent_traffic/exports | Create an Agent Analytics bulk export (Scale plan or above) |
| [**createUrlSegmentation**](AIAgentTrafficApi.md#createurlsegmentation) | **POST** /url_segmentations | Create a Shared URL Segmentation (Scale plan or above) |
| [**deleteUrlSegmentation**](AIAgentTrafficApi.md#deleteurlsegmentation) | **DELETE** /url_segmentations/{id} | Delete a Shared URL Segmentation (Scale plan or above) |
| [**getAgentTraffic**](AIAgentTrafficApi.md#getagenttraffic) | **GET** /metrics/agent_traffic | AI bot crawler traffic (Scale plan or above) |
| [**getAgentTrafficDiagnostics**](AIAgentTrafficApi.md#getagenttrafficdiagnostics) | **GET** /agent_traffic/diagnostics | Agent crawl diagnostics &amp; waste audit (Scale plan or above) |
| [**getAgentTrafficExport**](AIAgentTrafficApi.md#getagenttrafficexport) | **GET** /agent_traffic/exports/{export_id} | Get an Agent Analytics export status &amp; download URL (Scale plan or above) |
| [**getAgentTrafficReferrals**](AIAgentTrafficApi.md#getagenttrafficreferrals) | **GET** /agent_traffic/referrals | Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above) |
| [**getAgentTrafficSegments**](AIAgentTrafficApi.md#getagenttrafficsegments) | **GET** /agent_traffic/segments | Segmented AI bot &amp; crawler traffic (Scale plan or above) |
| [**getAiTraffic**](AIAgentTrafficApi.md#getaitraffic) | **GET** /metrics/ai_traffic | AI referral traffic (Scale plan or above) |
| [**getWebAnalyticsSchema**](AIAgentTrafficApi.md#getwebanalyticsschema) | **GET** /web_analytics/schema | Web analytics query format (Growth+) |
| [**listAgentBots**](AIAgentTrafficApi.md#listagentbots) | **GET** /dimensions/agent_bots | AI bot catalog (Scale plan or above) |
| [**listAgentTrafficUrls**](AIAgentTrafficApi.md#listagenttrafficurls) | **GET** /agent_traffic/urls | Per-URL AI bot &amp; crawler traffic (Scale plan or above) |
| [**listUrlSegmentations**](AIAgentTrafficApi.md#listurlsegmentations) | **GET** /url_segmentations | List Shared URL Segmentations (Scale plan or above) |
| [**previewUrlSegmentation**](AIAgentTrafficApi.md#previewurlsegmentation) | **POST** /url_segmentations/preview | Preview Shared URL Segmentation rules (Scale plan or above) |
| [**queryWebAnalytics**](AIAgentTrafficApi.md#querywebanalyticsoperation) | **POST** /web_analytics/query | Live web analytics query (Growth+) |
| [**updateUrlSegmentation**](AIAgentTrafficApi.md#updateurlsegmentation) | **PATCH** /url_segmentations/{id} | Update a Shared URL Segmentation (Scale plan or above) |



## createAgentTrafficExport

> AgentTrafficExportResponse createAgentTrafficExport(agentTrafficExportCreateRequest)

Create an Agent Analytics bulk export (Scale plan or above)

Creates an Agent Analytics bulk export in EU R2 storage (csv.gz, csv, or Enterprise-only parquet) across 6 datasets (per_url, bots_summary, segments_breakdown, crawl_x_logs, diagnostics_waste, referrals_ratio). Scale exports up to 14 days and Googlebot + OAI-SearchBot in csv.gz/csv; Scale+ through Partner++ export up to 30 days plus ChatGPT-User, PerplexityBot and Claude-SearchBot; Enterprise unlocks all 47 bots, 180 days, parquet, and crawl_x_logs. Requires a read_write API key and the Scale plan or above.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { CreateAgentTrafficExportRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // AgentTrafficExportCreateRequest
    agentTrafficExportCreateRequest: ...,
  } satisfies CreateAgentTrafficExportRequest;

  try {
    const data = await api.createAgentTrafficExport(body);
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
| **agentTrafficExportCreateRequest** | [AgentTrafficExportCreateRequest](AgentTrafficExportCreateRequest.md) |  | |

### Return type

[**AgentTrafficExportResponse**](AgentTrafficExportResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Export created |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createUrlSegmentation

> UrlSegmentationMutationResponse createUrlSegmentation(urlSegmentationCreateRequest)

Create a Shared URL Segmentation (Scale plan or above)

Creates a Shared URL Segmentation dimension for a project from either structured rules or Segment Language DSL (dsl_source). Scale supports 1 dimension with up to 20 rules; Scale+ through Partner++ support up to 3 dimensions with 30 rules each; Enterprise supports up to 10 dimensions with 50 rules each. Exceeding the dimension cap returns 422 ERR_LIMIT_REACHED. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { CreateUrlSegmentationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // UrlSegmentationCreateRequest
    urlSegmentationCreateRequest: ...,
  } satisfies CreateUrlSegmentationRequest;

  try {
    const data = await api.createUrlSegmentation(body);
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
| **urlSegmentationCreateRequest** | [UrlSegmentationCreateRequest](UrlSegmentationCreateRequest.md) |  | |

### Return type

[**UrlSegmentationMutationResponse**](UrlSegmentationMutationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created URL segmentation dimension |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteUrlSegmentation

> UrlSegmentationDeleteResponse deleteUrlSegmentation(projectId, id)

Delete a Shared URL Segmentation (Scale plan or above)

Deletes a Shared URL Segmentation dimension and its rules irreversibly. Underlying bot logs are not affected. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { DeleteUrlSegmentationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Dimension ID
    id: 56,
  } satisfies DeleteUrlSegmentationRequest;

  try {
    const data = await api.deleteUrlSegmentation(body);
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
| **id** | `number` | Dimension ID | [Defaults to `undefined`] |

### Return type

[**UrlSegmentationDeleteResponse**](UrlSegmentationDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Deleted URL segmentation dimension |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgentTraffic

> AgentTrafficResponse getAgentTraffic(projectId, range, from, to, bot, company, groupBy, granularity)

AI bot crawler traffic (Scale plan or above)

Aggregated AI bot and search crawler traffic hitting the project\&#39;s origin server (Googlebot, OAI-SearchBot, GPTBot, PerplexityBot, ClaudeBot, Google-Extended, etc.). Sourced from Cloudflare, Bunny CDN, log drains, S3/CloudFront, EU R2 Dropzone, or log uploads. Requires the Scale plan or above; lower tiers receive ERR_PLAN_REQUIRED. Scale returns Googlebot and OAI-SearchBot over the last 14 days; Scale+ through Partner++ unlock 30 days plus ChatGPT-User, PerplexityBot and Claude-SearchBot; Enterprise unlocks all 47 bots and up to 180 days. A range below 1, or a window whose from is later than its to, returns ERR_INVALID_PARAM.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { GetAgentTrafficRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. (optional)
    range: 56,
    // Date (optional)
    from: 2013-10-20T19:20:30+01:00,
    // Date | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. (optional)
    to: 2013-10-20T19:20:30+01:00,
    // string | Filter by bot slug (e.g. gptbot, claudebot, perplexitybot) (optional)
    bot: bot_example,
    // string | Filter by company (e.g. openai, anthropic, google) (optional)
    company: company_example,
    // 'bot' | 'company' (optional)
    groupBy: groupBy_example,
    // 'day' | 'week' | 'month' (optional)
    granularity: granularity_example,
  } satisfies GetAgentTrafficRequest;

  try {
    const data = await api.getAgentTraffic(body);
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
| **range** | `number` | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` |  | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [Optional] [Defaults to `undefined`] |
| **bot** | `string` | Filter by bot slug (e.g. gptbot, claudebot, perplexitybot) | [Optional] [Defaults to `undefined`] |
| **company** | `string` | Filter by company (e.g. openai, anthropic, google) | [Optional] [Defaults to `undefined`] |
| **groupBy** | `bot`, `company` |  | [Optional] [Defaults to `&#39;bot&#39;`] [Enum: bot, company] |
| **granularity** | `day`, `week`, `month` |  | [Optional] [Defaults to `undefined`] [Enum: day, week, month] |

### Return type

[**AgentTrafficResponse**](AgentTrafficResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Agent traffic data |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgentTrafficDiagnostics

> AgentTrafficDiagnosticsResponse getAgentTrafficDiagnostics(projectId, range, from, to, bot, botCategory, host, dimension, segment, verifiedOnly, granularity)

Agent crawl diagnostics &amp; waste audit (Scale plan or above)

Crawl health diagnostics for AI bots and search crawlers: waste scorecard (2xx/3xx/4xx/5xx), exact HTTP status codes, bot verification breakdown (RFC 9421, IP CIDR, edge, unverified), TTFB latency histogram, content-type buckets, cache statuses, HTTP methods, and slowest URLs. Requires the Scale plan or above and a connected or imported agent traffic source.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { GetAgentTrafficDiagnosticsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. (optional)
    range: 56,
    // Date (optional)
    from: 2013-10-20T19:20:30+01:00,
    // Date | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. (optional)
    to: 2013-10-20T19:20:30+01:00,
    // string | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot). (optional)
    bot: bot_example,
    // 'ai_crawler' | 'ai_assistant' | 'ai_search' | 'reference' | Filter by bot intent category. (optional)
    botCategory: botCategory_example,
    // string | Filter by exact host. (optional)
    host: host_example,
    // string | Optional Shared URL segmentation dimension slug. (optional)
    dimension: dimension_example,
    // string | Optional segment slug filter within the dimension. (optional)
    segment: segment_example,
    // boolean | Only include requests verified as authentic crawlers. (optional)
    verifiedOnly: true,
    // 'day' | 'week' | 'month' (optional)
    granularity: granularity_example,
  } satisfies GetAgentTrafficDiagnosticsRequest;

  try {
    const data = await api.getAgentTrafficDiagnostics(body);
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
| **range** | `number` | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` |  | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [Optional] [Defaults to `undefined`] |
| **bot** | `string` | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot). | [Optional] [Defaults to `undefined`] |
| **botCategory** | `ai_crawler`, `ai_assistant`, `ai_search`, `reference` | Filter by bot intent category. | [Optional] [Defaults to `undefined`] [Enum: ai_crawler, ai_assistant, ai_search, reference] |
| **host** | `string` | Filter by exact host. | [Optional] [Defaults to `undefined`] |
| **dimension** | `string` | Optional Shared URL segmentation dimension slug. | [Optional] [Defaults to `undefined`] |
| **segment** | `string` | Optional segment slug filter within the dimension. | [Optional] [Defaults to `undefined`] |
| **verifiedOnly** | `boolean` | Only include requests verified as authentic crawlers. | [Optional] [Defaults to `false`] |
| **granularity** | `day`, `week`, `month` |  | [Optional] [Defaults to `undefined`] [Enum: day, week, month] |

### Return type

[**AgentTrafficDiagnosticsResponse**](AgentTrafficDiagnosticsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Agent crawl health diagnostics |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgentTrafficExport

> AgentTrafficExportResponse getAgentTrafficExport(projectId, exportId)

Get an Agent Analytics export status &amp; download URL (Scale plan or above)

Returns the status, row count, file size, expiry, and a fresh presigned download URL for a completed Agent Analytics export. Requires the Scale plan or above.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { GetAgentTrafficExportRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Export public_id (e.g. aae_...).
    exportId: exportId_example,
  } satisfies GetAgentTrafficExportRequest;

  try {
    const data = await api.getAgentTrafficExport(body);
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
| **exportId** | `string` | Export public_id (e.g. aae_...). | [Defaults to `undefined`] |

### Return type

[**AgentTrafficExportResponse**](AgentTrafficExportResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Agent Analytics export metadata and download URL |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgentTrafficReferrals

> AgentTrafficReferralsResponse getAgentTrafficReferrals(projectId, range, from, to, dimension, segment, output)

Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above)

Compares AI bot crawl volume against human referral visits by operator (OpenAI, Anthropic, Perplexity, Google, Bing), combining server-log human referrers and connected GA4 AI referral sessions. Supports output&#x3D;flat and output&#x3D;csv. Requires the Scale plan or above and a connected or imported agent traffic source.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { GetAgentTrafficReferralsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. (optional)
    range: 56,
    // Date (optional)
    from: 2013-10-20T19:20:30+01:00,
    // Date | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. (optional)
    to: 2013-10-20T19:20:30+01:00,
    // string | Optional Shared URL segmentation dimension slug. (optional)
    dimension: dimension_example,
    // string | Optional segment slug filter within the dimension. (optional)
    segment: segment_example,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies GetAgentTrafficReferralsRequest;

  try {
    const data = await api.getAgentTrafficReferrals(body);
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
| **range** | `number` | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` |  | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [Optional] [Defaults to `undefined`] |
| **dimension** | `string` | Optional Shared URL segmentation dimension slug. | [Optional] [Defaults to `undefined`] |
| **segment** | `string` | Optional segment slug filter within the dimension. | [Optional] [Defaults to `undefined`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**AgentTrafficReferralsResponse**](AgentTrafficReferralsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Crawl-to-human referral ratio by operator |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgentTrafficSegments

> AgentTrafficSegmentsResponse getAgentTrafficSegments(projectId, range, from, to, dimension, bot, company, host, path, pathMatch, status, verifiedOnly, activePagesOnly, output)

Segmented AI bot &amp; crawler traffic (Scale plan or above)

Aggregated AI bot and search crawler traffic grouped by a project\&#39;s Shared URL Segmentation dimension. Returns requests, unique URL count, 4xx/5xx errors, bytes, average TTFB, and traffic/URL shares per segment (including __other__). When the project has no shared dimension configured, dimension is null and data is empty. Supports output&#x3D;flat and output&#x3D;csv. Requires the Scale plan or above and a connected or imported agent traffic source.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { GetAgentTrafficSegmentsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. (optional)
    range: 56,
    // Date (optional)
    from: 2013-10-20T19:20:30+01:00,
    // Date | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. (optional)
    to: 2013-10-20T19:20:30+01:00,
    // string | Shared URL segmentation dimension slug (defaults to the project\'s primary shared dimension). (optional)
    dimension: dimension_example,
    // string | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot). (optional)
    bot: bot_example,
    // string | Filter by bot company (e.g. openai, anthropic, google, perplexity). (optional)
    company: company_example,
    // string | Filter by exact host. (optional)
    host: host_example,
    // string | Filter by URL path (substring match by default; exact match when path_match=exact). (optional)
    path: path_example,
    // 'contains' | 'exact' | How to match the path filter. (optional)
    pathMatch: pathMatch_example,
    // '2xx' | '3xx' | '4xx' | '5xx' | Filter to URLs with hits in a specific HTTP status class. (optional)
    status: status_example,
    // boolean | Restrict to requests verified as authentic crawlers. (optional)
    verifiedOnly: true,
    // boolean | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic). (optional)
    activePagesOnly: true,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies GetAgentTrafficSegmentsRequest;

  try {
    const data = await api.getAgentTrafficSegments(body);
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
| **range** | `number` | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` |  | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [Optional] [Defaults to `undefined`] |
| **dimension** | `string` | Shared URL segmentation dimension slug (defaults to the project\&#39;s primary shared dimension). | [Optional] [Defaults to `undefined`] |
| **bot** | `string` | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot). | [Optional] [Defaults to `undefined`] |
| **company** | `string` | Filter by bot company (e.g. openai, anthropic, google, perplexity). | [Optional] [Defaults to `undefined`] |
| **host** | `string` | Filter by exact host. | [Optional] [Defaults to `undefined`] |
| **path** | `string` | Filter by URL path (substring match by default; exact match when path_match&#x3D;exact). | [Optional] [Defaults to `undefined`] |
| **pathMatch** | `contains`, `exact` | How to match the path filter. | [Optional] [Defaults to `&#39;contains&#39;`] [Enum: contains, exact] |
| **status** | `2xx`, `3xx`, `4xx`, `5xx` | Filter to URLs with hits in a specific HTTP status class. | [Optional] [Defaults to `undefined`] [Enum: 2xx, 3xx, 4xx, 5xx] |
| **verifiedOnly** | `boolean` | Restrict to requests verified as authentic crawlers. | [Optional] [Defaults to `false`] |
| **activePagesOnly** | `boolean` | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic). | [Optional] [Defaults to `false`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**AgentTrafficSegmentsResponse**](AgentTrafficSegmentsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Agent traffic breakdown by URL segment |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAiTraffic

> AiTrafficResponse getAiTraffic(projectId, range, from, to, source, granularity)

AI referral traffic (Scale plan or above)

AI referral traffic for a project: human visits arriving from AI assistants (ChatGPT, Perplexity, Gemini, Claude, etc.), measured from the connected web analytics provider (Google Analytics 4, Adobe Analytics, PostHog, Plausible, Matomo or Piano). Sessions with a paid medium (such as cpc) are left out on Google Analytics 4 and Piano, the providers that report one. Returns per-source users, sessions and conversions with totals and a conversion rate. Requires a connected provider and the Scale plan; otherwise returns ERR_AI_TRAFFIC_NOT_CONNECTED or ERR_PLAN_REQUIRED. A range below 1, or a window whose from is later than its to, returns ERR_INVALID_PARAM.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { GetAiTrafficRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. (optional)
    range: 56,
    // Date (optional)
    from: 2013-10-20T19:20:30+01:00,
    // Date | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. (optional)
    to: 2013-10-20T19:20:30+01:00,
    // string | Filter by a single AI source slug (e.g. chatgpt, perplexity, gemini, claude) (optional)
    source: source_example,
    // 'day' | 'week' | 'month' (optional)
    granularity: granularity_example,
  } satisfies GetAiTrafficRequest;

  try {
    const data = await api.getAiTraffic(body);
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
| **range** | `number` | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` |  | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [Optional] [Defaults to `undefined`] |
| **source** | `string` | Filter by a single AI source slug (e.g. chatgpt, perplexity, gemini, claude) | [Optional] [Defaults to `undefined`] |
| **granularity** | `day`, `week`, `month` |  | [Optional] [Defaults to `undefined`] [Enum: day, week, month] |

### Return type

[**AiTrafficResponse**](AiTrafficResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | AI referral traffic data |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getWebAnalyticsSchema

> WebAnalyticsSchemaResponse getWebAnalyticsSchema(projectId)

Web analytics query format (Growth+)

How to query the web analytics provider connected to the project, live: the provider, the property every query runs on, the native query format it accepts, the allowed top-level fields, the rules the bridge enforces (the connected property is always used, only reads run, row limits), a worked example and, where the provider offers it, its live field list. Cached for an hour. Supported providers: Google Analytics 4, Adobe Analytics or Customer Journey Analytics, Matomo, PostHog, Plausible and Piano, connected on the AI Traffic page. Requires the Growth plan or above; otherwise ERR_PLAN_REQUIRED. Without a connected provider returns ERR_WEB_ANALYTICS_NOT_CONNECTED (404); a provider that refuses the stored credentials returns ERR_WEB_ANALYTICS_ACCESS_REVOKED (403); an unavailable provider, an exhausted provider quota, more than 20 uncached queries a minute or too many running at once for the project returns ERR_WEB_ANALYTICS_UPSTREAM (503): wait for the number of seconds in Retry-After before retrying.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { GetWebAnalyticsSchemaRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
  } satisfies GetWebAnalyticsSchemaRequest;

  try {
    const data = await api.getWebAnalyticsSchema(body);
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

[**WebAnalyticsSchemaResponse**](WebAnalyticsSchemaResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query format for the connected provider |  -  |
| **403** | Access forbidden |  -  |
| **404** | Resource not found |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listAgentBots

> AgentBotsResponse listAgentBots(projectId, output)

AI bot catalog (Scale plan or above)

Static catalog of AI bots and search crawlers that Agent Analytics identifies. Useful for rendering filter UIs that mirror our internal classification (slug, display name, company, category, Cloudflare verified-bot mapping, description). Requires the Scale plan or above; lower tiers receive ERR_PLAN_REQUIRED. The equivalent MCP tool list_agent_bots is available on the Scale plan or above.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { ListAgentBotsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Accepted for compatibility and ignored. The catalog is the same for every project, so any value returns the same list and the project is not checked.
    projectId: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListAgentBotsRequest;

  try {
    const data = await api.listAgentBots(body);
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
| **projectId** | `number` | Accepted for compatibility and ignored. The catalog is the same for every project, so any value returns the same list and the project is not checked. | [Defaults to `undefined`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**AgentBotsResponse**](AgentBotsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Bot catalog |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listAgentTrafficUrls

> AgentTrafficUrlsResponse listAgentTrafficUrls(projectId, range, from, to, view, bot, company, host, path, pathMatch, status, dimension, segment, verifiedOnly, activePagesOnly, sort, sortDir, page, perPage, output)

Per-URL AI bot &amp; crawler traffic (Scale plan or above)

Paginated per-URL AI bot and search crawler traffic hitting the project\&#39;s origin server. Returns requests, HTTP status breakdown (2xx/3xx/4xx/5xx and errors), bytes, average TTFB, verified request count, active-page flag, per-bot counts, and matched URL segment. Filter by bot, company, host, path, HTTP status class, URL segmentation dimension/segment, verified crawlers, or active pages; view aggregated (per host+path) or by_day (per day+host+path). Supports output&#x3D;flat and output&#x3D;csv. Requires the Scale plan or above (Scale: Googlebot and OAI-SearchBot over the last 14 days; Scale+ through Partner++: 30 days plus ChatGPT-User, PerplexityBot and Claude-SearchBot; Enterprise: all 47 bots over up to 180 days). Projects with no connected or imported agent traffic source receive ERR_AGENT_TRAFFIC_NOT_CONNECTED (404).

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { ListAgentTrafficUrlsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. (optional)
    range: 56,
    // Date (optional)
    from: 2013-10-20T19:20:30+01:00,
    // Date | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. (optional)
    to: 2013-10-20T19:20:30+01:00,
    // 'aggregated' | 'by_day' | Grouping granularity for rows (aggregated per host+path, or by_day per day+host+path). (optional)
    view: view_example,
    // string | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot). (optional)
    bot: bot_example,
    // string | Filter by bot company (e.g. openai, anthropic, google, perplexity). (optional)
    company: company_example,
    // string | Filter by exact host (e.g. www.example.com). (optional)
    host: host_example,
    // string | Filter by URL path (substring match by default; exact match when path_match=exact). (optional)
    path: path_example,
    // 'contains' | 'exact' | How to match the path filter. (optional)
    pathMatch: pathMatch_example,
    // '2xx' | '3xx' | '4xx' | '5xx' | Filter to URLs with hits in a specific HTTP status class. (optional)
    status: status_example,
    // string | Shared URL segmentation dimension slug (defaults to the project\'s primary shared dimension; pass none to disable). (optional)
    dimension: dimension_example,
    // string | Filter to a single segment slug within the active dimension (including __other__). (optional)
    segment: segment_example,
    // boolean | Restrict to requests verified as authentic crawlers. (optional)
    verifiedOnly: true,
    // boolean | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic). (optional)
    activePagesOnly: true,
    // 'requests' | 'errors' | 'bytes' | 'avg_ttfb_ms' | 'last_seen' | 'first_seen' | 'day' | Sort field (default requests for aggregated, day for by_day; day is valid only when view=by_day). (optional)
    sort: sort_example,
    // 'asc' | 'desc' | Sort direction. (optional)
    sortDir: sortDir_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListAgentTrafficUrlsRequest;

  try {
    const data = await api.listAgentTrafficUrls(body);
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
| **range** | `number` | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [Optional] [Defaults to `undefined`] |
| **from** | `Date` |  | [Optional] [Defaults to `undefined`] |
| **to** | `Date` | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [Optional] [Defaults to `undefined`] |
| **view** | `aggregated`, `by_day` | Grouping granularity for rows (aggregated per host+path, or by_day per day+host+path). | [Optional] [Defaults to `&#39;aggregated&#39;`] [Enum: aggregated, by_day] |
| **bot** | `string` | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot). | [Optional] [Defaults to `undefined`] |
| **company** | `string` | Filter by bot company (e.g. openai, anthropic, google, perplexity). | [Optional] [Defaults to `undefined`] |
| **host** | `string` | Filter by exact host (e.g. www.example.com). | [Optional] [Defaults to `undefined`] |
| **path** | `string` | Filter by URL path (substring match by default; exact match when path_match&#x3D;exact). | [Optional] [Defaults to `undefined`] |
| **pathMatch** | `contains`, `exact` | How to match the path filter. | [Optional] [Defaults to `&#39;contains&#39;`] [Enum: contains, exact] |
| **status** | `2xx`, `3xx`, `4xx`, `5xx` | Filter to URLs with hits in a specific HTTP status class. | [Optional] [Defaults to `undefined`] [Enum: 2xx, 3xx, 4xx, 5xx] |
| **dimension** | `string` | Shared URL segmentation dimension slug (defaults to the project\&#39;s primary shared dimension; pass none to disable). | [Optional] [Defaults to `undefined`] |
| **segment** | `string` | Filter to a single segment slug within the active dimension (including __other__). | [Optional] [Defaults to `undefined`] |
| **verifiedOnly** | `boolean` | Restrict to requests verified as authentic crawlers. | [Optional] [Defaults to `false`] |
| **activePagesOnly** | `boolean` | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic). | [Optional] [Defaults to `false`] |
| **sort** | `requests`, `errors`, `bytes`, `avg_ttfb_ms`, `last_seen`, `first_seen`, `day` | Sort field (default requests for aggregated, day for by_day; day is valid only when view&#x3D;by_day). | [Optional] [Defaults to `undefined`] [Enum: requests, errors, bytes, avg_ttfb_ms, last_seen, first_seen, day] |
| **sortDir** | `asc`, `desc` | Sort direction. | [Optional] [Defaults to `&#39;desc&#39;`] [Enum: asc, desc] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**AgentTrafficUrlsResponse**](AgentTrafficUrlsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Per-URL agent traffic rows and summary |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listUrlSegmentations

> UrlSegmentationsListResponse listUrlSegmentations(projectId, output)

List Shared URL Segmentations (Scale plan or above)

Lists the Shared URL Segmentation dimensions configured for a project, with their structured rules, Segment Language DSL source, version, rule counts, and account dimension/rule limits. Supports output&#x3D;flat and output&#x3D;csv. Requires the Scale plan or above; team members need Project Settings read permission.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { ListUrlSegmentationsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListUrlSegmentationsRequest;

  try {
    const data = await api.listUrlSegmentations(body);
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

[**UrlSegmentationsListResponse**](UrlSegmentationsListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Project URL segmentation dimensions and limits |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## previewUrlSegmentation

> UrlSegmentationPreviewResponse previewUrlSegmentation(urlSegmentationPreviewRequest)

Preview Shared URL Segmentation rules (Scale plan or above)

Evaluates candidate Shared URL Segmentation rules or Segment Language DSL (dsl_source) against real project URLs (up to 50,000 log URLs or owned cited URLs) without saving. Returns per-segment URL and request coverage, sample matched URLs, and top unmatched URLs. Pass suggest_unmatched&#x3D;true to receive validated additive AI rule suggestions (new_rule or extend_rule) covering unmatched URLs while keeping existing rules intact (requires an active spendable account, Project Settings update permission for team members, and is unavailable on client portals). Suggestions use the monthly LLM Pulse Agent allowance of the account, and return ERR_QUOTA_EXCEEDED once it is used up. Read-only POST: works with read-only API keys. Requires the Scale plan or above and Project Settings read permission for team members.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { PreviewUrlSegmentationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // UrlSegmentationPreviewRequest
    urlSegmentationPreviewRequest: ...,
  } satisfies PreviewUrlSegmentationRequest;

  try {
    const data = await api.previewUrlSegmentation(body);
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
| **urlSegmentationPreviewRequest** | [UrlSegmentationPreviewRequest](UrlSegmentationPreviewRequest.md) |  | |

### Return type

[**UrlSegmentationPreviewResponse**](UrlSegmentationPreviewResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Live segmentation preview results |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **429** | Too many requests for this user or project; retry later |  -  |
| **502** | The AI generation failed; retry the request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## queryWebAnalytics

> WebAnalyticsQueryResponse queryWebAnalytics(queryWebAnalyticsRequest)

Live web analytics query (Growth+)

Runs a read-only query, written in the connected provider\&#39;s native format, against the project\&#39;s property and returns columns and rows: a GA4 Data API runReport body, an Adobe Analytics or Customer Journey Analytics report request, Matomo Reporting API parameters (get methods only), PostHog HogQL, a Plausible Stats API v2 query or a Piano getData body. The connected property, site, report suite or project is always used and any property field in the query is ignored. Rows default to 100 and are capped at 5,000. Identical queries are answered from a 10-minute cache (cached: true). A query the provider rejects returns ERR_WEB_ANALYTICS_INVALID_QUERY (422) with the provider\&#39;s own validation message. Each uncached query spends the customer\&#39;s provider API quota. A read: no writable key is needed. Supported providers: Google Analytics 4, Adobe Analytics or Customer Journey Analytics, Matomo, PostHog, Plausible and Piano, connected on the AI Traffic page. Requires the Growth plan or above; otherwise ERR_PLAN_REQUIRED. Without a connected provider returns ERR_WEB_ANALYTICS_NOT_CONNECTED (404); a provider that refuses the stored credentials returns ERR_WEB_ANALYTICS_ACCESS_REVOKED (403); an unavailable provider, an exhausted provider quota, more than 20 uncached queries a minute or too many running at once for the project returns ERR_WEB_ANALYTICS_UPSTREAM (503): wait for the number of seconds in Retry-After before retrying.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { QueryWebAnalyticsOperationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // QueryWebAnalyticsRequest
    queryWebAnalyticsRequest: {"project_id":123,"query":{"dateRanges":[{"startDate":"28daysAgo","endDate":"yesterday"}],"dimensions":[{"name":"sessionDefaultChannelGroup"}],"metrics":[{"name":"sessions"},{"name":"keyEvents"}],"limit":20}},
  } satisfies QueryWebAnalyticsOperationRequest;

  try {
    const data = await api.queryWebAnalytics(body);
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
| **queryWebAnalyticsRequest** | [QueryWebAnalyticsRequest](QueryWebAnalyticsRequest.md) |  | |

### Return type

[**WebAnalyticsQueryResponse**](WebAnalyticsQueryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query result as columns and rows |  -  |
| **403** | Access forbidden |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |
| **503** | Connected service unavailable, retry after the number of seconds in the Retry-After header: Google\&#39;s own value when it sent one, otherwise 900 after a quota error and 60 after an outage |  * Retry-After - Seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateUrlSegmentation

> UrlSegmentationMutationResponse updateUrlSegmentation(id, urlSegmentationUpdateRequest)

Update a Shared URL Segmentation (Scale plan or above)

Updates a Shared URL Segmentation dimension\&#39;s name, strip_www, other_label, and/or rules (or dsl_source). Changing the rules automatically increments the dimension version. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Example

```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { UpdateUrlSegmentationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // number | Dimension ID
    id: 56,
    // UrlSegmentationUpdateRequest
    urlSegmentationUpdateRequest: ...,
  } satisfies UpdateUrlSegmentationRequest;

  try {
    const data = await api.updateUrlSegmentation(body);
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
| **id** | `number` | Dimension ID | [Defaults to `undefined`] |
| **urlSegmentationUpdateRequest** | [UrlSegmentationUpdateRequest](UrlSegmentationUpdateRequest.md) |  | |

### Return type

[**UrlSegmentationMutationResponse**](UrlSegmentationMutationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Updated URL segmentation dimension |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

