
# GetSiteCrawlIssues200Response


## Properties

Name | Type
------------ | -------------
`projectId` | number
`runId` | number
`compareRunId` | number
`total` | number
`data` | Array&lt;object&gt;
`urls` | Array&lt;object&gt;
`totalUrls` | number
`requestId` | string

## Example

```typescript
import type { GetSiteCrawlIssues200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "runId": null,
  "compareRunId": null,
  "total": null,
  "data": null,
  "urls": null,
  "totalUrls": null,
  "requestId": null,
} satisfies GetSiteCrawlIssues200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetSiteCrawlIssues200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


