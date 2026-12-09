
# SearchConsoleRowsResponseDataInner


## Properties

Name | Type
------------ | -------------
`date` | Date
`country` | string
`device` | string
`page` | string
`query` | string
`searchAppearance` | string
`brandedClassification` | string
`impressions` | number
`clicks` | number
`ctr` | number
`position` | number
`property` | string

## Example

```typescript
import type { SearchConsoleRowsResponseDataInner } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "date": null,
  "country": null,
  "device": null,
  "page": null,
  "query": null,
  "searchAppearance": null,
  "brandedClassification": null,
  "impressions": null,
  "clicks": null,
  "ctr": null,
  "position": null,
  "property": null,
} satisfies SearchConsoleRowsResponseDataInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchConsoleRowsResponseDataInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


