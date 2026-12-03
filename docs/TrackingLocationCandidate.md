
# TrackingLocationCandidate

Unsaved candidate location returned by GET /locations/lookup or ERR_LOCATION_AMBIGUOUS

## Properties

Name | Type
------------ | -------------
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
import type { TrackingLocationCandidate } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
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
} satisfies TrackingLocationCandidate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TrackingLocationCandidate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


