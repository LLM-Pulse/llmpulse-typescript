
# LocationsListResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`locations` | [Array&lt;TrackingLocationListItem&gt;](TrackingLocationListItem.md)
`requestId` | string

## Example

```typescript
import type { LocationsListResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "locations": null,
  "requestId": null,
} satisfies LocationsListResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LocationsListResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


