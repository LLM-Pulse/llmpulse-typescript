
# QuerySiteCrawlUrlsRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`filterGroups` | Array&lt;Array&lt;object&gt;&gt;
`preset` | string
`issueCode` | string
`nlQuery` | string
`search` | string
`dimensionId` | number
`segment` | string
`select` | Array&lt;string&gt;
`sort` | string
`direction` | string
`limit` | number
`offset` | number
`logsDays` | number

## Example

```typescript
import type { QuerySiteCrawlUrlsRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "filterGroups": null,
  "preset": null,
  "issueCode": null,
  "nlQuery": null,
  "search": null,
  "dimensionId": null,
  "segment": null,
  "select": null,
  "sort": null,
  "direction": null,
  "limit": null,
  "offset": null,
  "logsDays": null,
} satisfies QuerySiteCrawlUrlsRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as QuerySiteCrawlUrlsRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


