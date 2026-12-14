
# GetSiteCrawlLiveTelemetry200Response


## Properties

Name | Type
------------ | -------------
`projectId` | number
`runId` | number
`status` | string
`finished` | boolean
`live` | object
`requestId` | string

## Example

```typescript
import type { GetSiteCrawlLiveTelemetry200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "runId": null,
  "status": null,
  "finished": null,
  "live": null,
  "requestId": null,
} satisfies GetSiteCrawlLiveTelemetry200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetSiteCrawlLiveTelemetry200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


