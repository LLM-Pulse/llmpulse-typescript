
# SearchConsoleBingComparisonResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`property` | [SearchConsoleProperty](SearchConsoleProperty.md)
`properties` | [Array&lt;SearchConsoleProperty&gt;](SearchConsoleProperty.md)
`excludedProperties` | [Array&lt;SearchConsoleExcludedProperty&gt;](SearchConsoleExcludedProperty.md)
`propertyErrors` | [Array&lt;SearchConsolePropertyError&gt;](SearchConsolePropertyError.md)
`from` | Date
`to` | Date
`dataThrough` | Date
`site` | string
`syncStatus` | string
`historyCurrent` | boolean
`dimension` | string
`comparedFrom` | Date
`comparedTo` | Date
`bingWeeks` | number
`counts` | [SearchConsoleBingComparisonResponseCounts](SearchConsoleBingComparisonResponseCounts.md)
`leads` | [SearchConsoleBingComparisonResponseLeads](SearchConsoleBingComparisonResponseLeads.md)
`sharedBingShare` | number
`presence` | string
`sort` | string
`direction` | string
`page` | number
`perPage` | number
`total` | number
`truncated` | boolean
`data` | [Array&lt;SearchConsoleBingComparisonResponseDataInner&gt;](SearchConsoleBingComparisonResponseDataInner.md)
`requestId` | string

## Example

```typescript
import type { SearchConsoleBingComparisonResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "property": null,
  "properties": null,
  "excludedProperties": null,
  "propertyErrors": null,
  "from": null,
  "to": null,
  "dataThrough": null,
  "site": null,
  "syncStatus": null,
  "historyCurrent": null,
  "dimension": null,
  "comparedFrom": null,
  "comparedTo": null,
  "bingWeeks": null,
  "counts": null,
  "leads": null,
  "sharedBingShare": null,
  "presence": null,
  "sort": null,
  "direction": null,
  "page": null,
  "perPage": null,
  "total": null,
  "truncated": null,
  "data": null,
  "requestId": null,
} satisfies SearchConsoleBingComparisonResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchConsoleBingComparisonResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


