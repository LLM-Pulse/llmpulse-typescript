
# SearchConsoleBingComparisonResponseDataInner


## Properties

Name | Type
------------ | -------------
`key` | string
`presence` | string
`clicks` | number
`googleClicks` | number
`googleImpressions` | number
`googlePosition` | number
`bingClicks` | number
`bingImpressions` | number
`bingPosition` | number
`bingShare` | number
`leader` | string

## Example

```typescript
import type { SearchConsoleBingComparisonResponseDataInner } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "key": null,
  "presence": null,
  "clicks": null,
  "googleClicks": null,
  "googleImpressions": null,
  "googlePosition": null,
  "bingClicks": null,
  "bingImpressions": null,
  "bingPosition": null,
  "bingShare": null,
  "leader": null,
} satisfies SearchConsoleBingComparisonResponseDataInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchConsoleBingComparisonResponseDataInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


