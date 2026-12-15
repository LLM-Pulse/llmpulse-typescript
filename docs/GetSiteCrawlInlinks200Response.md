
# GetSiteCrawlInlinks200Response


## Properties

Name | Type
------------ | -------------
`projectId` | number
`runId` | number
`total` | number
`totalInlinksUnique` | number
`isCappedSample` | boolean
`data` | Array&lt;object&gt;
`requestId` | string

## Example

```typescript
import type { GetSiteCrawlInlinks200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "runId": null,
  "total": null,
  "totalInlinksUnique": null,
  "isCappedSample": null,
  "data": null,
  "requestId": null,
} satisfies GetSiteCrawlInlinks200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetSiteCrawlInlinks200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


