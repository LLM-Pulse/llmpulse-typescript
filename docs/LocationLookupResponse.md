
# LocationLookupResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`query` | string
`candidates` | [Array&lt;TrackingLocationCandidate&gt;](TrackingLocationCandidate.md)
`requestId` | string

## Example

```typescript
import type { LocationLookupResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "query": null,
  "candidates": null,
  "requestId": null,
} satisfies LocationLookupResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LocationLookupResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


