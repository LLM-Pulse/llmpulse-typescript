
# LocationMetricsResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`from` | Date
`to` | Date
`filters` | [MetricsFiltersEcho](MetricsFiltersEcho.md)
`kpis` | [LocationMetricsKpis](LocationMetricsKpis.md)
`data` | [Array&lt;LocationMetricsItem&gt;](LocationMetricsItem.md)
`requestId` | string

## Example

```typescript
import type { LocationMetricsResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "from": null,
  "to": null,
  "filters": null,
  "kpis": null,
  "data": null,
  "requestId": null,
} satisfies LocationMetricsResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LocationMetricsResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


