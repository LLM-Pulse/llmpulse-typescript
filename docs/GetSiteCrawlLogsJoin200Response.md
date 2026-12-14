
# GetSiteCrawlLogsJoin200Response


## Properties

Name | Type
------------ | -------------
`projectId` | number
`runId` | number
`hasLogs` | boolean
`kpis` | object
`quadrants` | object
`botWaste` | Array&lt;object&gt;
`topWasteUrls` | Array&lt;object&gt;
`topOrphanUrls` | Array&lt;object&gt;
`queryMs` | number
`requestId` | string

## Example

```typescript
import type { GetSiteCrawlLogsJoin200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "runId": null,
  "hasLogs": null,
  "kpis": null,
  "quadrants": null,
  "botWaste": null,
  "topWasteUrls": null,
  "topOrphanUrls": null,
  "queryMs": null,
  "requestId": null,
} satisfies GetSiteCrawlLogsJoin200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetSiteCrawlLogsJoin200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


