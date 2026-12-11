
# GetOnDemandBatchResults200Response


## Properties

Name | Type
------------ | -------------
`batchId` | number
`batchStatus` | string
`page` | number
`perPage` | number
`total` | number
`data` | [Array&lt;OnDemandItem&gt;](OnDemandItem.md)
`requestId` | string

## Example

```typescript
import type { GetOnDemandBatchResults200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "batchId": null,
  "batchStatus": null,
  "page": null,
  "perPage": null,
  "total": null,
  "data": null,
  "requestId": null,
} satisfies GetOnDemandBatchResults200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetOnDemandBatchResults200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


