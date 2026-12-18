# SiteCrawlerApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**compareSiteCrawls**](SiteCrawlerApi.md#comparesitecrawls) | **GET** /site_crawls/{id}/compare | Compare two Site Crawler runs |
| [**controlSiteCrawl**](SiteCrawlerApi.md#controlsitecrawloperation) | **POST** /site_crawls/{id}/control | Control an active Site Crawler run |
| [**createSiteCrawlExport**](SiteCrawlerApi.md#createsitecrawlexportoperation) | **POST** /site_crawls/{id}/exports | Create a Site Crawler bulk export |
| [**createSiteCrawlExtraction**](SiteCrawlerApi.md#createsitecrawlextractionoperation) | **POST** /site_crawl_extractions | Create a custom Site Crawler extraction |
| [**deleteSiteCrawlExtraction**](SiteCrawlerApi.md#deletesitecrawlextraction) | **DELETE** /site_crawl_extractions/{id} | Delete a custom Site Crawler extraction |
| [**getSiteCrawl**](SiteCrawlerApi.md#getsitecrawl) | **GET** /site_crawls/{id} | Get a Site Crawler run summary |
| [**getSiteCrawlExport**](SiteCrawlerApi.md#getsitecrawlexport) | **GET** /site_crawls/{id}/exports/{export_id} | Get Site Crawler export status &amp; download URL |
| [**getSiteCrawlInlinks**](SiteCrawlerApi.md#getsitecrawlinlinks) | **GET** /site_crawls/{id}/inlinks | List internal body inlinks for a URL |
| [**getSiteCrawlIssues**](SiteCrawlerApi.md#getsitecrawlissues) | **GET** /site_crawls/{id}/issues | List Site Crawler issues (5-state diff) |
| [**getSiteCrawlLiveTelemetry**](SiteCrawlerApi.md#getsitecrawllivetelemetry) | **GET** /site_crawls/{id}/live | Get live Site Crawler telemetry |
| [**getSiteCrawlLogsJoin**](SiteCrawlerApi.md#getsitecrawllogsjoin) | **GET** /site_crawls/{id}/logs_join | Get Crawl x Logs cross-join report |
| [**getSiteCrawlPageContent**](SiteCrawlerApi.md#getsitecrawlpagecontent) | **GET** /site_crawls/{id}/page_content | Fetch archived page Markdown or HTML (+ optional diff) |
| [**getSiteCrawlSegments**](SiteCrawlerApi.md#getsitecrawlsegments) | **GET** /site_crawls/{id}/segments | Get Site Crawler metrics by URL Segment |
| [**getSiteCrawlStructure**](SiteCrawlerApi.md#getsitecrawlstructure) | **GET** /site_crawls/{id}/structure | Get Site Crawler structure report |
| [**inspectSiteCrawlUrl**](SiteCrawlerApi.md#inspectsitecrawlurl) | **GET** /site_crawls/{id}/url | Inspect a single crawled URL (360-degree dossier) |
| [**listSiteCrawlExtractions**](SiteCrawlerApi.md#listsitecrawlextractions) | **GET** /site_crawl_extractions | List custom Site Crawler extractions |
| [**listSiteCrawls**](SiteCrawlerApi.md#listsitecrawls) | **GET** /site_crawls | List Site Crawler runs |
| [**querySiteCrawlUrls**](SiteCrawlerApi.md#querysitecrawlurlsoperation) | **POST** /site_crawls/{id}/urls/query | Query crawled URLs |
| [**runSiteCrawlExtractions**](SiteCrawlerApi.md#runsitecrawlextractionsoperation) | **POST** /site_crawls/{id}/extractions/run | Re-run custom extractions on 30-day HTML archive |
| [**startSiteCrawl**](SiteCrawlerApi.md#startsitecrawloperation) | **POST** /site_crawls | Start a Site Crawler run |



## compareSiteCrawls

> CompareSiteCrawls200Response compareSiteCrawls(id, projectId, baseRunId, sampleLimit)

Compare two Site Crawler runs

Compares a crawl run against &#x60;base_run_id&#x60; (defaults to &#x60;previous&#x60;), returning executive deltas, robots.txt diff and sample URL transitions.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { CompareSiteCrawlsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // number | Project ID
    projectId: 56,
    // string (optional)
    baseRunId: baseRunId_example,
    // number (optional)
    sampleLimit: 56,
  } satisfies CompareSiteCrawlsRequest;

  try {
    const data = await api.compareSiteCrawls(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **baseRunId** | `string` |  | [Optional] [Defaults to `&#39;previous&#39;`] |
| **sampleLimit** | `number` |  | [Optional] [Defaults to `25`] |

### Return type

[**CompareSiteCrawls200Response**](CompareSiteCrawls200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## controlSiteCrawl

> ControlSiteCrawl200Response controlSiteCrawl(id, controlSiteCrawlRequest)

Control an active Site Crawler run

Sends a live control command (&#x60;pause&#x60;, &#x60;resume&#x60;, &#x60;cancel&#x60;, or &#x60;speed&#x60;) to an active crawl run.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { ControlSiteCrawlOperationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // ControlSiteCrawlRequest
    controlSiteCrawlRequest: ...,
  } satisfies ControlSiteCrawlOperationRequest;

  try {
    const data = await api.controlSiteCrawl(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **controlSiteCrawlRequest** | [ControlSiteCrawlRequest](ControlSiteCrawlRequest.md) |  | |

### Return type

[**ControlSiteCrawl200Response**](ControlSiteCrawl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createSiteCrawlExport

> CreateSiteCrawlExport201Response createSiteCrawlExport(id, createSiteCrawlExportRequest)

Create a Site Crawler bulk export

Creates an async (or inline for small files) bulk export in Parquet or gzipped CSV format.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { CreateSiteCrawlExportOperationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // CreateSiteCrawlExportRequest
    createSiteCrawlExportRequest: ...,
  } satisfies CreateSiteCrawlExportOperationRequest;

  try {
    const data = await api.createSiteCrawlExport(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **createSiteCrawlExportRequest** | [CreateSiteCrawlExportRequest](CreateSiteCrawlExportRequest.md) |  | |

### Return type

[**CreateSiteCrawlExport201Response**](CreateSiteCrawlExport201Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createSiteCrawlExtraction

> CreateSiteCrawlExtraction201Response createSiteCrawlExtraction(createSiteCrawlExtractionRequest)

Create a custom Site Crawler extraction

Creates a project custom extraction rule (&#x60;css&#x60;, &#x60;regex&#x60;, or &#x60;jsonld&#x60;).

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { CreateSiteCrawlExtractionOperationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // CreateSiteCrawlExtractionRequest
    createSiteCrawlExtractionRequest: ...,
  } satisfies CreateSiteCrawlExtractionOperationRequest;

  try {
    const data = await api.createSiteCrawlExtraction(body);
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
| **createSiteCrawlExtractionRequest** | [CreateSiteCrawlExtractionRequest](CreateSiteCrawlExtractionRequest.md) |  | |

### Return type

[**CreateSiteCrawlExtraction201Response**](CreateSiteCrawlExtraction201Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteSiteCrawlExtraction

> DeleteSiteCrawlExtraction200Response deleteSiteCrawlExtraction(id, projectId)

Delete a custom Site Crawler extraction

Permanently deletes a custom extraction rule belonging to the project.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { DeleteSiteCrawlExtractionRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // number
    id: 56,
    // number | Project ID
    projectId: 56,
  } satisfies DeleteSiteCrawlExtractionRequest;

  try {
    const data = await api.deleteSiteCrawlExtraction(body);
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
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |

### Return type

[**DeleteSiteCrawlExtraction200Response**](DeleteSiteCrawlExtraction200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Deleted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSiteCrawl

> GetSiteCrawl200Response getSiteCrawl(id, projectId, includeOverview, logsDays)

Get a Site Crawler run summary

Returns the complete summary for one crawl run (or &#x60;latest&#x60;), including category Health Scores, robots.txt diff and optional overview distributions.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { GetSiteCrawlRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string | Crawl run numeric ID or `latest`.
    id: id_example,
    // number | Project ID
    projectId: 56,
    // boolean (optional)
    includeOverview: true,
    // number (optional)
    logsDays: 56,
  } satisfies GetSiteCrawlRequest;

  try {
    const data = await api.getSiteCrawl(body);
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
| **id** | `string` | Crawl run numeric ID or &#x60;latest&#x60;. | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **includeOverview** | `boolean` |  | [Optional] [Defaults to `true`] |
| **logsDays** | `number` |  | [Optional] [Defaults to `30`] |

### Return type

[**GetSiteCrawl200Response**](GetSiteCrawl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSiteCrawlExport

> CreateSiteCrawlExport201Response getSiteCrawlExport(id, exportId, projectId)

Get Site Crawler export status &amp; download URL

Returns the current status, row count, file size and a fresh download URL for an export.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { GetSiteCrawlExportRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // string
    exportId: exportId_example,
    // number | Project ID
    projectId: 56,
  } satisfies GetSiteCrawlExportRequest;

  try {
    const data = await api.getSiteCrawlExport(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **exportId** | `string` |  | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |

### Return type

[**CreateSiteCrawlExport201Response**](CreateSiteCrawlExport201Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSiteCrawlInlinks

> GetSiteCrawlInlinks200Response getSiteCrawlInlinks(id, projectId, urlId, path, limit, offset, output)

List internal body inlinks for a URL

Lists internal body inlinks pointing to a target URL. Supports &#x60;output&#x3D;flat&#x60; and &#x60;output&#x3D;csv&#x60;.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { GetSiteCrawlInlinksRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // number | Project ID
    projectId: 56,
    // string (optional)
    urlId: urlId_example,
    // string (optional)
    path: path_example,
    // number (optional)
    limit: 56,
    // number (optional)
    offset: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies GetSiteCrawlInlinksRequest;

  try {
    const data = await api.getSiteCrawlInlinks(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **urlId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **path** | `string` |  | [Optional] [Defaults to `undefined`] |
| **limit** | `number` |  | [Optional] [Defaults to `50`] |
| **offset** | `number` |  | [Optional] [Defaults to `0`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**GetSiteCrawlInlinks200Response**](GetSiteCrawlInlinks200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSiteCrawlIssues

> GetSiteCrawlIssues200Response getSiteCrawlIssues(id, projectId, compareRunId, issueCode, state, logsDays, limit, offset, output)

List Site Crawler issues (5-state diff)

Lists issues detected in a crawl run with optional 5-state diff against &#x60;compare_run_id&#x60;. Supports &#x60;output&#x3D;flat&#x60; and &#x60;output&#x3D;csv&#x60;.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { GetSiteCrawlIssuesRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // number | Project ID
    projectId: 56,
    // string (optional)
    compareRunId: compareRunId_example,
    // string (optional)
    issueCode: issueCode_example,
    // 'current' | 'new' | 'added' | 'removed' | 'missing' (optional)
    state: state_example,
    // number (optional)
    logsDays: 56,
    // number (optional)
    limit: 56,
    // number (optional)
    offset: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies GetSiteCrawlIssuesRequest;

  try {
    const data = await api.getSiteCrawlIssues(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **compareRunId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **issueCode** | `string` |  | [Optional] [Defaults to `undefined`] |
| **state** | `current`, `new`, `added`, `removed`, `missing` |  | [Optional] [Defaults to `undefined`] [Enum: current, new, added, removed, missing] |
| **logsDays** | `number` |  | [Optional] [Defaults to `30`] |
| **limit** | `number` |  | [Optional] [Defaults to `50`] |
| **offset** | `number` |  | [Optional] [Defaults to `0`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**GetSiteCrawlIssues200Response**](GetSiteCrawlIssues200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSiteCrawlLiveTelemetry

> GetSiteCrawlLiveTelemetry200Response getSiteCrawlLiveTelemetry(id, projectId)

Get live Site Crawler telemetry

Returns a real-time telemetry snapshot for an active or recently finished crawl run.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { GetSiteCrawlLiveTelemetryRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // number | Project ID
    projectId: 56,
  } satisfies GetSiteCrawlLiveTelemetryRequest;

  try {
    const data = await api.getSiteCrawlLiveTelemetry(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |

### Return type

[**GetSiteCrawlLiveTelemetry200Response**](GetSiteCrawlLiveTelemetry200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSiteCrawlLogsJoin

> GetSiteCrawlLogsJoin200Response getSiteCrawlLogsJoin(id, projectId, logsDays, sampleLimit)

Get Crawl x Logs cross-join report

Cross-joins crawled pages with Agent Analytics server logs to measure bot coverage, crawl waste and orphan URLs.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { GetSiteCrawlLogsJoinRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // number | Project ID
    projectId: 56,
    // number (optional)
    logsDays: 56,
    // number (optional)
    sampleLimit: 56,
  } satisfies GetSiteCrawlLogsJoinRequest;

  try {
    const data = await api.getSiteCrawlLogsJoin(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **logsDays** | `number` |  | [Optional] [Defaults to `30`] |
| **sampleLimit** | `number` |  | [Optional] [Defaults to `25`] |

### Return type

[**GetSiteCrawlLogsJoin200Response**](GetSiteCrawlLogsJoin200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSiteCrawlPageContent

> GetSiteCrawlPageContent200Response getSiteCrawlPageContent(id, projectId, urlId, path, contentFormat, source, diffMode, maxChars, compareRunId)

Fetch archived page Markdown or HTML (+ optional diff)

Reads a single crawled page from the 30-day HTML archive (&#x60;source&#x3D;raw&#x60; or &#x60;source&#x3D;rendered&#x60;), returning clean Markdown (&#x60;content_format&#x3D;markdown&#x60;) or HTML, plus an optional unified diff against &#x60;compare_run_id&#x60; (&#x60;diff_mode&#x3D;previous_run&#x60;) or between raw HTTP and JavaScript-rendered HTML (&#x60;diff_mode&#x3D;raw_vs_rendered&#x60;).

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { GetSiteCrawlPageContentRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // number | Project ID
    projectId: 56,
    // string (optional)
    urlId: urlId_example,
    // string (optional)
    path: path_example,
    // 'markdown' | 'html' (optional)
    contentFormat: contentFormat_example,
    // 'raw' | 'rendered' (optional)
    source: source_example,
    // 'previous_run' | 'raw_vs_rendered' (optional)
    diffMode: diffMode_example,
    // number (optional)
    maxChars: 56,
    // string (optional)
    compareRunId: compareRunId_example,
  } satisfies GetSiteCrawlPageContentRequest;

  try {
    const data = await api.getSiteCrawlPageContent(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **urlId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **path** | `string` |  | [Optional] [Defaults to `undefined`] |
| **contentFormat** | `markdown`, `html` |  | [Optional] [Defaults to `&#39;markdown&#39;`] [Enum: markdown, html] |
| **source** | `raw`, `rendered` |  | [Optional] [Defaults to `&#39;raw&#39;`] [Enum: raw, rendered] |
| **diffMode** | `previous_run`, `raw_vs_rendered` |  | [Optional] [Defaults to `undefined`] [Enum: previous_run, raw_vs_rendered] |
| **maxChars** | `number` |  | [Optional] [Defaults to `12000`] |
| **compareRunId** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

[**GetSiteCrawlPageContent200Response**](GetSiteCrawlPageContent200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSiteCrawlSegments

> GetSiteCrawlSegments200Response getSiteCrawlSegments(id, projectId, dimensionId, logsDays, output)

Get Site Crawler metrics by URL Segment

Evaluates a project\&#39;s Shared URL Segmentation dimension against the crawl run. Supports &#x60;output&#x3D;flat&#x60; and &#x60;output&#x3D;csv&#x60;.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { GetSiteCrawlSegmentsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // number | Project ID
    projectId: 56,
    // number (optional)
    dimensionId: 56,
    // number (optional)
    logsDays: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies GetSiteCrawlSegmentsRequest;

  try {
    const data = await api.getSiteCrawlSegments(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **dimensionId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **logsDays** | `number` |  | [Optional] [Defaults to `30`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**GetSiteCrawlSegments200Response**](GetSiteCrawlSegments200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSiteCrawlStructure

> GetSiteCrawlStructure200Response getSiteCrawlStructure(id, projectId, section, compareRunId, logsDays, limit, offset, output)

Get Site Crawler structure report

Returns one structural diagnostics table selected via &#x60;section&#x60;. Supports &#x60;output&#x3D;flat&#x60; and &#x60;output&#x3D;csv&#x60;.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { GetSiteCrawlStructureRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // number | Project ID
    projectId: 56,
    // 'robots' | 'query_params' | 'sitemaps' | 'canonicals' | 'redirects' | 'duplicates' | 'hreflang' | 'js_parity' (optional)
    section: section_example,
    // string (optional)
    compareRunId: compareRunId_example,
    // number (optional)
    logsDays: 56,
    // number (optional)
    limit: 56,
    // number (optional)
    offset: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies GetSiteCrawlStructureRequest;

  try {
    const data = await api.getSiteCrawlStructure(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **section** | `robots`, `query_params`, `sitemaps`, `canonicals`, `redirects`, `duplicates`, `hreflang`, `js_parity` |  | [Optional] [Defaults to `&#39;robots&#39;`] [Enum: robots, query_params, sitemaps, canonicals, redirects, duplicates, hreflang, js_parity] |
| **compareRunId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **logsDays** | `number` |  | [Optional] [Defaults to `30`] |
| **limit** | `number` |  | [Optional] [Defaults to `50`] |
| **offset** | `number` |  | [Optional] [Defaults to `0`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**GetSiteCrawlStructure200Response**](GetSiteCrawlStructure200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## inspectSiteCrawlUrl

> InspectSiteCrawlUrl200Response inspectSiteCrawlUrl(id, projectId, urlId, url, path, logsDays)

Inspect a single crawled URL (360-degree dossier)

Returns the complete 360-degree diagnostic dossier for one URL identified by &#x60;url_id&#x60;, &#x60;url&#x60;, or &#x60;path&#x60;.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { InspectSiteCrawlUrlRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // number | Project ID
    projectId: 56,
    // string (optional)
    urlId: urlId_example,
    // string (optional)
    url: url_example,
    // string (optional)
    path: path_example,
    // number (optional)
    logsDays: 56,
  } satisfies InspectSiteCrawlUrlRequest;

  try {
    const data = await api.inspectSiteCrawlUrl(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |
| **urlId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **url** | `string` |  | [Optional] [Defaults to `undefined`] |
| **path** | `string` |  | [Optional] [Defaults to `undefined`] |
| **logsDays** | `number` |  | [Optional] [Defaults to `30`] |

### Return type

[**InspectSiteCrawlUrl200Response**](InspectSiteCrawlUrl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listSiteCrawlExtractions

> ListSiteCrawlExtractions200Response listSiteCrawlExtractions(projectId, output)

List custom Site Crawler extractions

Lists custom extraction rules configured for the project. Supports &#x60;output&#x3D;flat&#x60; and &#x60;output&#x3D;csv&#x60;.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { ListSiteCrawlExtractionsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListSiteCrawlExtractionsRequest;

  try {
    const data = await api.listSiteCrawlExtractions(body);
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

[**ListSiteCrawlExtractions200Response**](ListSiteCrawlExtractions200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listSiteCrawls

> ListSiteCrawls200Response listSiteCrawls(projectId, limit, output)

List Site Crawler runs

Lists Site Crawler runs for the specified project in reverse chronological order, along with non-secret crawler configuration and the account monthly URL crawl envelope. Supports &#x60;output&#x3D;flat&#x60; and &#x60;output&#x3D;csv&#x60;.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { ListSiteCrawlsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number (optional)
    limit: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListSiteCrawlsRequest;

  try {
    const data = await api.listSiteCrawls(body);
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
| **limit** | `number` |  | [Optional] [Defaults to `50`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**ListSiteCrawls200Response**](ListSiteCrawls200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## querySiteCrawlUrls

> QuerySiteCrawlUrls200Response querySiteCrawlUrls(id, querySiteCrawlUrlsRequest, output)

Query crawled URLs

Read-only POST endpoint that queries crawled URLs using structured AND/OR filters, presets, or natural-language queries. Supports &#x60;output&#x3D;flat&#x60; and &#x60;output&#x3D;csv&#x60;.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { QuerySiteCrawlUrlsOperationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // QuerySiteCrawlUrlsRequest
    querySiteCrawlUrlsRequest: ...,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies QuerySiteCrawlUrlsOperationRequest;

  try {
    const data = await api.querySiteCrawlUrls(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **querySiteCrawlUrlsRequest** | [QuerySiteCrawlUrlsRequest](QuerySiteCrawlUrlsRequest.md) |  | |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**QuerySiteCrawlUrls200Response**](QuerySiteCrawlUrls200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## runSiteCrawlExtractions

> RunSiteCrawlExtractions200Response runSiteCrawlExtractions(id, runSiteCrawlExtractionsRequest)

Re-run custom extractions on 30-day HTML archive

Scans archived raw or JavaScript-rendered HTML snapshots (&#x60;source&#x3D;raw|rendered&#x60;) for the crawl run and regenerates custom extraction results.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { RunSiteCrawlExtractionsOperationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // string
    id: id_example,
    // RunSiteCrawlExtractionsRequest
    runSiteCrawlExtractionsRequest: ...,
  } satisfies RunSiteCrawlExtractionsOperationRequest;

  try {
    const data = await api.runSiteCrawlExtractions(body);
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
| **id** | `string` |  | [Defaults to `undefined`] |
| **runSiteCrawlExtractionsRequest** | [RunSiteCrawlExtractionsRequest](RunSiteCrawlExtractionsRequest.md) |  | |

### Return type

[**RunSiteCrawlExtractions200Response**](RunSiteCrawlExtractions200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startSiteCrawl

> StartSiteCrawl200Response startSiteCrawl(startSiteCrawlRequest)

Start a Site Crawler run

Starts a new Site Crawler run for the project in &#x60;standard&#x60;, &#x60;list&#x60;, or &#x60;sitemap_only&#x60; mode with optional JavaScript rendering (&#x60;render_mode&#x60;: &#x60;off&#x60;, &#x60;smart&#x60;, or &#x60;full&#x60;). Pass &#x60;dry_run: true&#x60; to validate monthly crawl envelope usage and RPS caps without starting a crawl.

### Example

```ts
import {
  Configuration,
  SiteCrawlerApi,
} from '@llmpulse/sdk';
import type { StartSiteCrawlOperationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SiteCrawlerApi(config);

  const body = {
    // StartSiteCrawlRequest
    startSiteCrawlRequest: ...,
  } satisfies StartSiteCrawlOperationRequest;

  try {
    const data = await api.startSiteCrawl(body);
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
| **startSiteCrawlRequest** | [StartSiteCrawlRequest](StartSiteCrawlRequest.md) |  | |

### Return type

[**StartSiteCrawl200Response**](StartSiteCrawl200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Crawl started |  -  |
| **200** | Dry-run validation preview |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

