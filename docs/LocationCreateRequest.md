
# LocationCreateRequest

Save a city as a tracking location, either from a city name query or from explicit coordinates.

## Properties

Name | Type
------------ | -------------
`projectId` | number
`query` | string
`label` | string
`kind` | string
`latitude` | number
`longitude` | number
`countryCode` | string
`region` | string
`city` | string
`district` | string
`postalCode` | string
`timezone` | string

## Example

```typescript
import type { LocationCreateRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "query": null,
  "label": null,
  "kind": null,
  "latitude": null,
  "longitude": null,
  "countryCode": null,
  "region": null,
  "city": null,
  "district": null,
  "postalCode": null,
  "timezone": null,
} satisfies LocationCreateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LocationCreateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


