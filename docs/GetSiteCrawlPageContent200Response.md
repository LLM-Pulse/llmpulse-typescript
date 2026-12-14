
# GetSiteCrawlPageContent200Response


## Properties

Name | Type
------------ | -------------
`projectId` | number
`runId` | number
`found` | boolean
`format` | string
`compareRunId` | number
`content` | string
`diff` | object
`requestId` | string

## Example

```typescript
import type { GetSiteCrawlPageContent200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "runId": null,
  "found": null,
  "format": null,
  "compareRunId": null,
  "content": null,
  "diff": null,
  "requestId": null,
} satisfies GetSiteCrawlPageContent200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetSiteCrawlPageContent200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


