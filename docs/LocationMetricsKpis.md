
# LocationMetricsKpis


## Properties

Name | Type
------------ | -------------
`locationsTracked` | number
`countryBaseline` | number
`strongest` | [LocationMetricsKpiHighlight](LocationMetricsKpiHighlight.md)
`weakest` | [LocationMetricsKpiHighlight](LocationMetricsKpiHighlight.md)
`leadingCount` | number
`leadingTotal` | number

## Example

```typescript
import type { LocationMetricsKpis } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "locationsTracked": null,
  "countryBaseline": null,
  "strongest": null,
  "weakest": null,
  "leadingCount": null,
  "leadingTotal": null,
} satisfies LocationMetricsKpis

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LocationMetricsKpis
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


