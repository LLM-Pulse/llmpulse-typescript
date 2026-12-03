
# LocationMetricsLocation


## Properties

Name | Type
------------ | -------------
`id` | number
`label` | string
`kind` | string
`countryCode` | string
`latitude` | number
`longitude` | number
`radiusM` | number
`placeLine` | string

## Example

```typescript
import type { LocationMetricsLocation } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "label": null,
  "kind": null,
  "countryCode": null,
  "latitude": null,
  "longitude": null,
  "radiusM": null,
  "placeLine": null,
} satisfies LocationMetricsLocation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LocationMetricsLocation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


