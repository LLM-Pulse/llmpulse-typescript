
# TrackingLocation

Canonical tracking location saved on a project (city, neighborhood or exact point). Coordinates, kind and country_code are fixed after creation. Null when a prompt is country-level.

## Properties

Name | Type
------------ | -------------
`id` | number
`label` | string
`kind` | string
`latitude` | number
`longitude` | number
`radiusM` | number
`countryCode` | string
`region` | string
`city` | string
`district` | string
`postalCode` | string
`timezone` | string

## Example

```typescript
import type { TrackingLocation } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "label": null,
  "kind": null,
  "latitude": null,
  "longitude": null,
  "radiusM": null,
  "countryCode": null,
  "region": null,
  "city": null,
  "district": null,
  "postalCode": null,
  "timezone": null,
} satisfies TrackingLocation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TrackingLocation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


