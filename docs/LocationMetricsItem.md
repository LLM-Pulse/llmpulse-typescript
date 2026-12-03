
# LocationMetricsItem


## Properties

Name | Type
------------ | -------------
`location` | [LocationMetricsLocation](LocationMetricsLocation.md)
`answers` | number
`mentions` | number
`mentionRate` | number
`countryBaselineMentionRate` | number
`deltaVsCountryPp` | number
`aiVisibilityScore` | number
`avgPosition` | number
`leader` | [LocationMetricsLeader](LocationMetricsLeader.md)
`modelsAsked` | Array&lt;string&gt;
`modelsEnabledCount` | number
`byModel` | [Array&lt;LocationMetricsByModel&gt;](LocationMetricsByModel.md)

## Example

```typescript
import type { LocationMetricsItem } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "location": null,
  "answers": null,
  "mentions": null,
  "mentionRate": null,
  "countryBaselineMentionRate": null,
  "deltaVsCountryPp": null,
  "aiVisibilityScore": null,
  "avgPosition": null,
  "leader": null,
  "modelsAsked": null,
  "modelsEnabledCount": null,
  "byModel": null,
} satisfies LocationMetricsItem

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LocationMetricsItem
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


