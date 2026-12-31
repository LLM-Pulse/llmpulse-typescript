
# CreateOnDemandBatchRequestLocation

Optional inline geographic location (city, district, region, country_code, latitude, longitude, radius_m, kind, timezone, label). `latitude` and `longitude` are required when the batch includes ChatGPT, Google AI Mode, Google AI Overviews or Gemini; for Grok and Claude a `city` is enough. It does not set the country of the batch, so send the top-level `country_code` too. Only models that answer from a location accept one (ChatGPT, Google AI Mode, Google AI Overviews, Gemini, Grok and Claude); any other model in the batch is refused with `ERR_INVALID_PARAM` (reason `location_unsupported_model`).

## Properties

Name | Type
------------ | -------------
`city` | string
`district` | string
`region` | string
`countryCode` | string
`latitude` | number
`longitude` | number
`radiusM` | number
`kind` | string
`timezone` | string
`label` | string

## Example

```typescript
import type { CreateOnDemandBatchRequestLocation } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "city": null,
  "district": null,
  "region": null,
  "countryCode": null,
  "latitude": null,
  "longitude": null,
  "radiusM": null,
  "kind": null,
  "timezone": null,
  "label": null,
} satisfies CreateOnDemandBatchRequestLocation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateOnDemandBatchRequestLocation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


