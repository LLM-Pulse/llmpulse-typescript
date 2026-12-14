
# AgentTrafficUrlsResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`from` | Date
`to` | Date
`view` | string
`tier` | string
`clamped` | boolean
`dimension` | string
`segment` | string
`sort` | string
`sortDir` | string
`page` | number
`perPage` | number
`total` | number
`uniqueUrlCount` | number
`totals` | [AgentTrafficTotals](AgentTrafficTotals.md)
`facets` | [AgentTrafficUrlsFacets](AgentTrafficUrlsFacets.md)
`data` | [Array&lt;AgentTrafficUrlRow&gt;](AgentTrafficUrlRow.md)
`requestId` | string

## Example

```typescript
import type { AgentTrafficUrlsResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "from": null,
  "to": null,
  "view": null,
  "tier": null,
  "clamped": null,
  "dimension": null,
  "segment": null,
  "sort": null,
  "sortDir": null,
  "page": null,
  "perPage": null,
  "total": null,
  "uniqueUrlCount": null,
  "totals": null,
  "facets": null,
  "data": null,
  "requestId": null,
} satisfies AgentTrafficUrlsResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficUrlsResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


