
# CompareSiteCrawls200Response


## Properties

Name | Type
------------ | -------------
`projectId` | number
`runId` | number
`baseRunId` | number
`summary` | object
`deltas` | object
`transitions` | Array&lt;object&gt;
`statusTransitions` | Array&lt;object&gt;
`newUrls` | Array&lt;object&gt;
`removedUrls` | Array&lt;object&gt;
`robotsDiff` | object
`queryMs` | number
`requestId` | string

## Example

```typescript
import type { CompareSiteCrawls200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "runId": null,
  "baseRunId": null,
  "summary": null,
  "deltas": null,
  "transitions": null,
  "statusTransitions": null,
  "newUrls": null,
  "removedUrls": null,
  "robotsDiff": null,
  "queryMs": null,
  "requestId": null,
} satisfies CompareSiteCrawls200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CompareSiteCrawls200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


