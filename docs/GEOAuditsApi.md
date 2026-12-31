# GEOAuditsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**checkUrlReadiness**](GEOAuditsApi.md#checkurlreadiness) | **POST** /agent_readiness/check_url | Check a URL for Agent Readiness |
| [**compareGeoAuditRuns**](GEOAuditsApi.md#comparegeoauditruns) | **GET** /geo_audits/{id}/comparison | Compare two GEO audit runs |
| [**createGeoAudits**](GEOAuditsApi.md#creategeoaudits) | **POST** /geo_audits | Create GEO audits |
| [**deleteGeoAudit**](GEOAuditsApi.md#deletegeoaudit) | **DELETE** /geo_audits/{id} | Delete (archive) a GEO audit |
| [**getAgentReadiness**](GEOAuditsApi.md#getagentreadiness) | **GET** /agent_readiness | Get Agent Readiness snapshot |
| [**getAgentSimulation**](GEOAuditsApi.md#getagentsimulation) | **GET** /agent_simulations/{id} | Get an Agent Simulation run and trace |
| [**getGeoAudit**](GEOAuditsApi.md#getgeoaudit) | **GET** /geo_audits/{id} | Get a GEO audit |
| [**getGeoAuditRun**](GEOAuditsApi.md#getgeoauditrun) | **GET** /geo_audits/{geo_audit_id}/runs/{sequence} | Get a GEO audit run |
| [**listAgentReadinessPages**](GEOAuditsApi.md#listagentreadinesspages) | **GET** /agent_readiness/pages | List Agent Readiness page checks |
| [**listAgentSimulations**](GEOAuditsApi.md#listagentsimulations) | **GET** /agent_simulations | List Agent Simulation runs |
| [**listGeoAlerts**](GEOAuditsApi.md#listgeoalerts) | **GET** /geo_alerts | List GEO audit alerts |
| [**listGeoAuditFindings**](GEOAuditsApi.md#listgeoauditfindings) | **GET** /geo_audits/{geo_audit_id}/runs/{sequence}/findings | List the findings of a GEO audit run |
| [**listGeoAuditIssues**](GEOAuditsApi.md#listgeoauditissues) | **GET** /geo_audits/{geo_audit_id}/issues | List the issues of a GEO audit |
| [**listGeoAuditRuns**](GEOAuditsApi.md#listgeoauditruns) | **GET** /geo_audits/{geo_audit_id}/runs | List the runs of a GEO audit |
| [**listGeoAudits**](GEOAuditsApi.md#listgeoaudits) | **GET** /geo_audits | List GEO audits |
| [**runAgentReadiness**](GEOAuditsApi.md#runagentreadiness) | **POST** /agent_readiness/scan | Run Agent Readiness scan |
| [**runAgentSimulation**](GEOAuditsApi.md#runagentsimulation) | **POST** /agent_simulations | Launch an Agent Simulation run |
| [**runGeoAudit**](GEOAuditsApi.md#rungeoaudit) | **POST** /geo_audits/{geo_audit_id}/runs | Run a GEO audit now |
| [**updateGeoAudit**](GEOAuditsApi.md#updategeoaudit) | **PATCH** /geo_audits/{id} | Update a GEO audit |
| [**updateGeoAuditIssue**](GEOAuditsApi.md#updategeoauditissue) | **PATCH** /geo_audits/{geo_audit_id}/issues/{id} | Accept or reopen a GEO audit issue |



## checkUrlReadiness

> AgentReadinessCheckUrlResponse checkUrlReadiness(agentReadinessCheckUrlRequest)

Check a URL for Agent Readiness

Queues an ad-hoc Agent Readiness check for a single public HTTP or HTTPS URL in the project. Private, loopback and non-HTTP URLs are refused with 422 ERR_INVALID_PARAM. Up to 20 checks per project per hour and 100 per account per day (429 ERR_RATE_LIMITED). Requires a &#x60;read_write&#x60; scope API key.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { CheckUrlReadinessRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // AgentReadinessCheckUrlRequest
    agentReadinessCheckUrlRequest: ...,
  } satisfies CheckUrlReadinessRequest;

  try {
    const data = await api.checkUrlReadiness(body);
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
| **agentReadinessCheckUrlRequest** | [AgentReadinessCheckUrlRequest](AgentReadinessCheckUrlRequest.md) |  | |

### Return type

[**AgentReadinessCheckUrlResponse**](AgentReadinessCheckUrlResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Queued URL readiness check |  -  |
| **403** | API key lacks write permission |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## compareGeoAuditRuns

> GeoAuditComparison compareGeoAuditRuns(projectId, id, fromRun, toRun)

Compare two GEO audit runs

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { CompareGeoAuditRunsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Audit id
    id: id_example,
    // number | Run number to compare from (default the run before to_run) (optional)
    fromRun: 56,
    // number | Run number to compare to (default the latest completed run) (optional)
    toRun: 56,
  } satisfies CompareGeoAuditRunsRequest;

  try {
    const data = await api.compareGeoAuditRuns(body);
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
| **id** | `string` | Audit id | [Defaults to `undefined`] |
| **fromRun** | `number` | Run number to compare from (default the run before to_run) | [Optional] [Defaults to `undefined`] |
| **toRun** | `number` | Run number to compare to (default the latest completed run) | [Optional] [Defaults to `undefined`] |

### Return type

[**GeoAuditComparison**](GeoAuditComparison.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The comparison |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createGeoAudits

> GeoAuditCreateResponse createGeoAudits(geoAuditCreateRequest)

Create GEO audits

Creates one audit per entry of audit_types (content_readiness or discoverability) and starts the first run of each (counts against the manual run limits: 6 per audit per hour, 200 per account per day). Retired types (agent_readiness, robots_txt, crawlability, schema, site_structure) are rejected with 422 ERR_INVALID_PARAM; use /agent_readiness endpoints instead. Creating an audit that was archived restores it with its history. Requires a &#x60;read_write&#x60; scope API key.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { CreateGeoAuditsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // GeoAuditCreateRequest
    geoAuditCreateRequest: ...,
  } satisfies CreateGeoAuditsRequest;

  try {
    const data = await api.createGeoAudits(body);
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
| **geoAuditCreateRequest** | [GeoAuditCreateRequest](GeoAuditCreateRequest.md) |  | |

### Return type

[**GeoAuditCreateResponse**](GeoAuditCreateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The created audits |  -  |
| **403** | API key lacks write permission |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteGeoAudit

> GeoAuditArchived deleteGeoAudit(projectId, id)

Delete (archive) a GEO audit

Archives the audit. Requires a &#x60;read_write&#x60; scope API key and, for team members, delete permission on Agent Readiness.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { DeleteGeoAuditRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Audit id
    id: id_example,
  } satisfies DeleteGeoAuditRequest;

  try {
    const data = await api.deleteGeoAudit(body);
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
| **id** | `string` | Audit id | [Defaults to `undefined`] |

### Return type

[**GeoAuditArchived**](GeoAuditArchived.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Archived |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgentReadiness

> AgentReadinessResponse getAgentReadiness(projectId, includeChecks, level, status)

Get Agent Readiness snapshot

Returns the latest completed (or in-flight) Agent Readiness scan for a project, including its 5-level progressive readiness score, grade, blocking check IDs for the next level, level breakdown, and individual checks.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { GetAgentReadinessRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // boolean | Include the full checks array in the response (default true). (optional)
    includeChecks: true,
    // number | Filter checks to one readiness level (1 Reachable through 5 Transactable). (optional)
    level: 56,
    // 'pass' | 'warn' | 'fail' | 'info' | Filter checks by status. (optional)
    status: status_example,
  } satisfies GetAgentReadinessRequest;

  try {
    const data = await api.getAgentReadiness(body);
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
| **includeChecks** | `boolean` | Include the full checks array in the response (default true). | [Optional] [Defaults to `undefined`] |
| **level** | `number` | Filter checks to one readiness level (1 Reachable through 5 Transactable). | [Optional] [Defaults to `undefined`] |
| **status** | `pass`, `warn`, `fail`, `info` | Filter checks by status. | [Optional] [Defaults to `undefined`] [Enum: pass, warn, fail, info] |

### Return type

[**AgentReadinessResponse**](AgentReadinessResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Latest Agent Readiness snapshot |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAgentSimulation

> AgentSimulationRunDetail getAgentSimulation(id, projectId)

Get an Agent Simulation run and trace

Returns a single Agent Simulation run and its ordered step-by-step trace. Requires Scale+ plan or above.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { GetAgentSimulationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // string | Simulation run public ID.
    id: id_example,
    // number | Project ID
    projectId: 56,
  } satisfies GetAgentSimulationRequest;

  try {
    const data = await api.getAgentSimulation(body);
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
| **id** | `string` | Simulation run public ID. | [Defaults to `undefined`] |
| **projectId** | `number` | Project ID | [Defaults to `undefined`] |

### Return type

[**AgentSimulationRunDetail**](AgentSimulationRunDetail.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Agent Simulation run detail with step trace |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getGeoAudit

> GeoAuditResponse getGeoAudit(projectId, id)

Get a GEO audit

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { GetGeoAuditRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Audit id
    id: id_example,
  } satisfies GetGeoAuditRequest;

  try {
    const data = await api.getGeoAudit(body);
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
| **id** | `string` | Audit id | [Defaults to `undefined`] |

### Return type

[**GeoAuditResponse**](GeoAuditResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The audit |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getGeoAuditRun

> GeoAuditRunDetail getGeoAuditRun(projectId, geoAuditId, sequence)

Get a GEO audit run

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { GetGeoAuditRunRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Audit id
    geoAuditId: geoAuditId_example,
    // number | Run number within the audit
    sequence: 56,
  } satisfies GetGeoAuditRunRequest;

  try {
    const data = await api.getGeoAuditRun(body);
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
| **geoAuditId** | `string` | Audit id | [Defaults to `undefined`] |
| **sequence** | `number` | Run number within the audit | [Defaults to `undefined`] |

### Return type

[**GeoAuditRunDetail**](GeoAuditRunDetail.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The run with its result |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listAgentReadinessPages

> AgentReadinessPageCheckList listAgentReadinessPages(projectId, source, status, page, perPage, output)

List Agent Readiness page checks

Lists sampled and ad-hoc Agent Readiness page checks for a project, newest first. Supports flat and CSV output.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { ListAgentReadinessPagesRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // 'home' | 'cited' | 'crawler' | 'sitemap' | 'manual' | Filter by how the URL entered the check set. (optional)
    source: source_example,
    // 'queued' | 'running' | 'completed' | 'failed' | Filter by page check status. (optional)
    status: status_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListAgentReadinessPagesRequest;

  try {
    const data = await api.listAgentReadinessPages(body);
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
| **source** | `home`, `cited`, `crawler`, `sitemap`, `manual` | Filter by how the URL entered the check set. | [Optional] [Defaults to `undefined`] [Enum: home, cited, crawler, sitemap, manual] |
| **status** | `queued`, `running`, `completed`, `failed` | Filter by page check status. | [Optional] [Defaults to `undefined`] [Enum: queued, running, completed, failed] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**AgentReadinessPageCheckList**](AgentReadinessPageCheckList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated Agent Readiness page checks |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listAgentSimulations

> AgentSimulationRunList listAgentSimulations(projectId, status, outcome, agentProfile, page, perPage, output)

List Agent Simulation runs

Lists synthetic Agent Simulation runs for a project, newest first. Requires Scale+ plan or above.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { ListAgentSimulationsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // 'queued' | 'running' | 'completed' | 'failed' | 'canceled' | Filter by run status. (optional)
    status: status_example,
    // 'succeeded' | 'blocked' | 'failed' | 'timeout' | 'budget_exceeded' | 'canceled' | Filter by final simulation outcome. (optional)
    outcome: outcome_example,
    // 'fast' | 'standard' | 'frontier' | Filter by model tier (`fast`, `standard`, `frontier`). (optional)
    agentProfile: agentProfile_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListAgentSimulationsRequest;

  try {
    const data = await api.listAgentSimulations(body);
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
| **status** | `queued`, `running`, `completed`, `failed`, `canceled` | Filter by run status. | [Optional] [Defaults to `undefined`] [Enum: queued, running, completed, failed, canceled] |
| **outcome** | `succeeded`, `blocked`, `failed`, `timeout`, `budget_exceeded`, `canceled` | Filter by final simulation outcome. | [Optional] [Defaults to `undefined`] [Enum: succeeded, blocked, failed, timeout, budget_exceeded, canceled] |
| **agentProfile** | `fast`, `standard`, `frontier` | Filter by model tier (&#x60;fast&#x60;, &#x60;standard&#x60;, &#x60;frontier&#x60;). | [Optional] [Defaults to `undefined`] [Enum: fast, standard, frontier] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**AgentSimulationRunList**](AgentSimulationRunList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated Agent Simulation runs |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listGeoAlerts

> GeoAlertList listGeoAlerts(projectId, auditId, page, perPage)

List GEO audit alerts

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { ListGeoAlertsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Only alerts of this audit (optional)
    auditId: auditId_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
  } satisfies ListGeoAlertsRequest;

  try {
    const data = await api.listGeoAlerts(body);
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
| **auditId** | `string` | Only alerts of this audit | [Optional] [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |

### Return type

[**GeoAlertList**](GeoAlertList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated alerts |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listGeoAuditFindings

> GeoAuditFindingList listGeoAuditFindings(projectId, geoAuditId, sequence, page, perPage, output)

List the findings of a GEO audit run

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { ListGeoAuditFindingsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Audit id
    geoAuditId: geoAuditId_example,
    // number | Run number within the audit
    sequence: 56,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListGeoAuditFindingsRequest;

  try {
    const data = await api.listGeoAuditFindings(body);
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
| **geoAuditId** | `string` | Audit id | [Defaults to `undefined`] |
| **sequence** | `number` | Run number within the audit | [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**GeoAuditFindingList**](GeoAuditFindingList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated findings |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listGeoAuditIssues

> GeoAuditIssueList listGeoAuditIssues(projectId, geoAuditId, state, page, perPage)

List the issues of a GEO audit

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { ListGeoAuditIssuesRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Audit id
    geoAuditId: geoAuditId_example,
    // 'open' | 'accepted' | 'fixed' | 'gone' | open means open and not accepted; default all (optional)
    state: state_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
  } satisfies ListGeoAuditIssuesRequest;

  try {
    const data = await api.listGeoAuditIssues(body);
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
| **geoAuditId** | `string` | Audit id | [Defaults to `undefined`] |
| **state** | `open`, `accepted`, `fixed`, `gone` | open means open and not accepted; default all | [Optional] [Defaults to `undefined`] [Enum: open, accepted, fixed, gone] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |

### Return type

[**GeoAuditIssueList**](GeoAuditIssueList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated issues |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listGeoAuditRuns

> GeoAuditRunList listGeoAuditRuns(projectId, geoAuditId, page, perPage, output)

List the runs of a GEO audit

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { ListGeoAuditRunsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Audit id
    geoAuditId: geoAuditId_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListGeoAuditRunsRequest;

  try {
    const data = await api.listGeoAuditRuns(body);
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
| **geoAuditId** | `string` | Audit id | [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**GeoAuditRunList**](GeoAuditRunList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated runs |  -  |
| **404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listGeoAudits

> GeoAuditList listGeoAudits(projectId, auditType, status, cadence, page, perPage)

List GEO audits

Lists the project\&#39;s audits, most recently updated first, including historical audits of retired types (agent_readiness, robots_txt, crawlability, schema, site_structure). Archived audits are left out unless status&#x3D;archived.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { ListGeoAuditsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // 'agent_readiness' | 'robots_txt' | 'crawlability' | 'schema' | 'content_readiness' | 'discoverability' | 'site_structure' (optional)
    auditType: auditType_example,
    // 'active' | 'paused' | 'archived' (optional)
    status: status_example,
    // 'once' | 'weekly' | 'monthly' (optional)
    cadence: cadence_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
  } satisfies ListGeoAuditsRequest;

  try {
    const data = await api.listGeoAudits(body);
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
| **auditType** | `agent_readiness`, `robots_txt`, `crawlability`, `schema`, `content_readiness`, `discoverability`, `site_structure` |  | [Optional] [Defaults to `undefined`] [Enum: agent_readiness, robots_txt, crawlability, schema, content_readiness, discoverability, site_structure] |
| **status** | `active`, `paused`, `archived` |  | [Optional] [Defaults to `undefined`] [Enum: active, paused, archived] |
| **cadence** | `once`, `weekly`, `monthly` |  | [Optional] [Defaults to `undefined`] [Enum: once, weekly, monthly] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |

### Return type

[**GeoAuditList**](GeoAuditList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated audits |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## runAgentReadiness

> AgentReadinessScanLaunchResponse runAgentReadiness(agentReadinessScanLaunchRequest)

Run Agent Readiness scan

Queues a new Agent Readiness scan for the project domain, returning the queued scan immediately (or the existing in-flight scan when one is already running). Subject to a 15-minute cooldown, 6 manual scans per hour per project and 50 per day per account. Requires a &#x60;read_write&#x60; scope API key.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { RunAgentReadinessRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // AgentReadinessScanLaunchRequest
    agentReadinessScanLaunchRequest: ...,
  } satisfies RunAgentReadinessRequest;

  try {
    const data = await api.runAgentReadiness(body);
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
| **agentReadinessScanLaunchRequest** | [AgentReadinessScanLaunchRequest](AgentReadinessScanLaunchRequest.md) |  | |

### Return type

[**AgentReadinessScanLaunchResponse**](AgentReadinessScanLaunchResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Queued Agent Readiness scan |  -  |
| **403** | API key lacks write permission |  -  |
| **422** | Invalid parameters |  -  |
| **429** | Too many requests for this user or project; retry later |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## runAgentSimulation

> AgentSimulationRunCreated runAgentSimulation(agentSimulationCreateRequest)

Launch an Agent Simulation run

Queues a synthetic Agent Simulation run against a public HTTP or HTTPS URL. Spends monthly simulation credits (&#x60;fast&#x60;: 1, &#x60;standard&#x60;: 5, &#x60;frontier&#x60;: 20; credits expire monthly with no rollover). Requires Scale+ plan or above and a &#x60;read_write&#x60; scope API key.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { RunAgentSimulationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // AgentSimulationCreateRequest
    agentSimulationCreateRequest: ...,
  } satisfies RunAgentSimulationRequest;

  try {
    const data = await api.runAgentSimulation(body);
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
| **agentSimulationCreateRequest** | [AgentSimulationCreateRequest](AgentSimulationCreateRequest.md) |  | |

### Return type

[**AgentSimulationRunCreated**](AgentSimulationRunCreated.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Queued Agent Simulation run |  -  |
| **403** | Endpoint requires a higher plan tier |  -  |
| **422** | Invalid parameters |  -  |
| **429** | Too many requests for this user or project; retry later |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## runGeoAudit

> GeoAuditRunResponse runGeoAudit(projectId, geoAuditId)

Run a GEO audit now

Starts a run of an active audit (content_readiness or discoverability) and returns it with status queued; poll GET /geo_audits/{geo_audit_id}/runs/{sequence} until status is completed, failed or unreachable. Retired audit types (agent_readiness, robots_txt, crawlability, schema, site_structure) return 422 ERR_INVALID_PARAM; use POST /agent_readiness/scan or POST /agent_readiness/check_url instead. Limited to 6 manual runs per audit per rolling hour and 200 per account per day (ERR_LIMIT_REACHED). Requires a &#x60;read_write&#x60; scope API key.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { RunGeoAuditRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | Audit id
    geoAuditId: geoAuditId_example,
  } satisfies RunGeoAuditRequest;

  try {
    const data = await api.runGeoAudit(body);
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
| **geoAuditId** | `string` | Audit id | [Defaults to `undefined`] |

### Return type

[**GeoAuditRunResponse**](GeoAuditRunResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The new run |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateGeoAudit

> GeoAuditResponse updateGeoAudit(id, geoAuditUpdateRequest)

Update a GEO audit

Updates email alerts, status, or schedule on an audit. Retired audit types can only be paused, archived, or have email alerts toggled (rescheduling or resuming returns &#x60;422 ERR_INVALID_PARAM&#x60;). Current creatable audit types are one-off. Requires a &#x60;read_write&#x60; scope API key and, for team members, update permission on Agent Readiness (archiving also requires delete permission).

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { UpdateGeoAuditRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // string | Audit id
    id: id_example,
    // GeoAuditUpdateRequest
    geoAuditUpdateRequest: ...,
  } satisfies UpdateGeoAuditRequest;

  try {
    const data = await api.updateGeoAudit(body);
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
| **id** | `string` | Audit id | [Defaults to `undefined`] |
| **geoAuditUpdateRequest** | [GeoAuditUpdateRequest](GeoAuditUpdateRequest.md) |  | |

### Return type

[**GeoAuditResponse**](GeoAuditResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated audit |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateGeoAuditIssue

> GeoAuditIssueResponse updateGeoAuditIssue(geoAuditId, id, geoAuditIssueUpdateRequest)

Accept or reopen a GEO audit issue

Requires a &#x60;read_write&#x60; scope API key and, for team members, update permission on Agent Readiness.

### Example

```ts
import {
  Configuration,
  GEOAuditsApi,
} from '@llmpulse/sdk';
import type { UpdateGeoAuditIssueRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new GEOAuditsApi(config);

  const body = {
    // string | Audit id
    geoAuditId: geoAuditId_example,
    // number | Issue id
    id: 56,
    // GeoAuditIssueUpdateRequest
    geoAuditIssueUpdateRequest: ...,
  } satisfies UpdateGeoAuditIssueRequest;

  try {
    const data = await api.updateGeoAuditIssue(body);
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
| **geoAuditId** | `string` | Audit id | [Defaults to `undefined`] |
| **id** | `number` | Issue id | [Defaults to `undefined`] |
| **geoAuditIssueUpdateRequest** | [GeoAuditIssueUpdateRequest](GeoAuditIssueUpdateRequest.md) |  | |

### Return type

[**GeoAuditIssueResponse**](GeoAuditIssueResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated issue |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

