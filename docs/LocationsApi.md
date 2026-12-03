# LocationsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createLocation**](LocationsApi.md#createlocation) | **POST** /locations | Create a location |
| [**deleteLocation**](LocationsApi.md#deletelocation) | **DELETE** /locations/{id} | Delete a location |
| [**findLocation**](LocationsApi.md#findlocation) | **GET** /locations/lookup | Look up candidate locations |
| [**listLocations**](LocationsApi.md#listlocations) | **GET** /dimensions/locations | List locations |
| [**updateLocation**](LocationsApi.md#updatelocation) | **PATCH** /locations/{id} | Rename a location |



## createLocation

> LocationResponse createLocation(locationCreateRequest)

Create a location

Saves a city as a tracking location in a project from either a city name query or explicit coordinates. kind is optional and only accepts city for now. When a query matches several ambiguous places, returns 422 ERR_LOCATION_AMBIGUOUS with the candidates list in error.meta.candidates. Coordinates, kind and country_code are fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example

```ts
import {
  Configuration,
  LocationsApi,
} from '@llmpulse/sdk';
import type { CreateLocationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LocationsApi(config);

  const body = {
    // LocationCreateRequest
    locationCreateRequest: ...,
  } satisfies CreateLocationRequest;

  try {
    const data = await api.createLocation(body);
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
| **locationCreateRequest** | [LocationCreateRequest](LocationCreateRequest.md) |  | |

### Return type

[**LocationResponse**](LocationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Location saved |  -  |
| **401** | Authentication failed |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteLocation

> LocationDeleteResponse deleteLocation(projectId, id, deletePrompts)

Delete a location

Discards a saved tracking location from a project. When tracked prompts still belong to the location, returns 409 ERR_LOCATION_IN_USE with error.meta.prompts_count unless delete_prompts&#x3D;true is passed to delete those prompts first. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example

```ts
import {
  Configuration,
  LocationsApi,
} from '@llmpulse/sdk';
import type { DeleteLocationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LocationsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // number | Saved location ID
    id: 56,
    // boolean | When true, also deletes tracked prompts attached to this location before discarding it (optional)
    deletePrompts: true,
  } satisfies DeleteLocationRequest;

  try {
    const data = await api.deleteLocation(body);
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
| **id** | `number` | Saved location ID | [Defaults to `undefined`] |
| **deletePrompts** | `boolean` | When true, also deletes tracked prompts attached to this location before discarding it | [Optional] [Defaults to `false`] |

### Return type

[**LocationDeleteResponse**](LocationDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Location deleted |  -  |
| **401** | Authentication failed |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |
| **409** | Location is still used by tracked prompts (ERR_LOCATION_IN_USE) |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## findLocation

> LocationLookupResponse findLocation(projectId, query, countryCode)

Look up candidate locations

Searches for candidate cities matching a query string and returns up to six normalized candidates in the canonical location format without saving them. Pass an optional country_code to narrow matches to one supported country. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example

```ts
import {
  Configuration,
  LocationsApi,
} from '@llmpulse/sdk';
import type { FindLocationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LocationsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | City name to search for (at least 2 characters)
    query: query_example,
    // string | Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES) (optional)
    countryCode: countryCode_example,
  } satisfies FindLocationRequest;

  try {
    const data = await api.findLocation(body);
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
| **query** | `string` | City name to search for (at least 2 characters) | [Defaults to `undefined`] |
| **countryCode** | `string` | Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES) | [Optional] [Defaults to `undefined`] |

### Return type

[**LocationLookupResponse**](LocationLookupResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Candidate locations |  -  |
| **401** | Authentication failed |  -  |
| **403** | Access forbidden |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listLocations

> LocationsListResponse listLocations(projectId, countryCode, output)

List locations

Lists the saved tracking locations for a project, optionally narrowed by country_code, together with each location\&#39;s tracked prompt count. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example

```ts
import {
  Configuration,
  LocationsApi,
} from '@llmpulse/sdk';
import type { ListLocationsRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LocationsApi(config);

  const body = {
    // number | Project ID
    projectId: 56,
    // string | One ISO country code or a comma-separated list (e.g. US,GB,DE) (optional)
    countryCode: countryCode_example,
    // 'flat' | 'csv' | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \'flat\' returns the same metadata plus \'columns\' and \'rows\'; \'csv\' returns those rows as text/csv. Errors are always returned as JSON. (optional)
    output: output_example,
  } satisfies ListLocationsRequest;

  try {
    const data = await api.listLocations(body);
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
| **countryCode** | `string` | One ISO country code or a comma-separated list (e.g. US,GB,DE) | [Optional] [Defaults to `undefined`] |
| **output** | `flat`, `csv` | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. \&#39;flat\&#39; returns the same metadata plus \&#39;columns\&#39; and \&#39;rows\&#39;; \&#39;csv\&#39; returns those rows as text/csv. Errors are always returned as JSON. | [Optional] [Defaults to `undefined`] [Enum: flat, csv] |

### Return type

[**LocationsListResponse**](LocationsListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Saved tracking locations |  -  |
| **401** | Authentication failed |  -  |
| **403** | Access forbidden |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateLocation

> LocationResponse updateLocation(id, locationUpdateRequest)

Rename a location

Renames a saved tracking location. Only label can be changed; coordinates, kind and country_code remain fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example

```ts
import {
  Configuration,
  LocationsApi,
} from '@llmpulse/sdk';
import type { UpdateLocationRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LocationsApi(config);

  const body = {
    // number | Saved location ID
    id: 56,
    // LocationUpdateRequest
    locationUpdateRequest: ...,
  } satisfies UpdateLocationRequest;

  try {
    const data = await api.updateLocation(body);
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
| **id** | `number` | Saved location ID | [Defaults to `undefined`] |
| **locationUpdateRequest** | [LocationUpdateRequest](LocationUpdateRequest.md) |  | |

### Return type

[**LocationResponse**](LocationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Location renamed |  -  |
| **401** | Authentication failed |  -  |
| **403** | API key lacks write permission |  -  |
| **404** | Resource not found |  -  |
| **422** | Invalid parameters |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

