
# QuerySiteCrawlUrls200Response


## Properties

Name | Type
------------ | -------------
`projectId` | number
`runId` | number
`total` | number
`limit` | number
`offset` | number
`queryMs` | number
`compiledFilters` | Array&lt;object&gt;
`data` | Array&lt;object&gt;
`requestId` | string

## Example

```typescript
import type { QuerySiteCrawlUrls200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "runId": null,
  "total": null,
  "limit": null,
  "offset": null,
  "queryMs": null,
  "compiledFilters": null,
  "data": null,
  "requestId": null,
} satisfies QuerySiteCrawlUrls200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as QuerySiteCrawlUrls200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


