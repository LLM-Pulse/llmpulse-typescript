
# FactCheckFactsResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`enabled` | boolean
`factSheet` | [FactCheckSheetRef](FactCheckSheetRef.md)
`filters` | [FactCheckFactsResponseFilters](FactCheckFactsResponseFilters.md)
`maxFacts` | number
`factsStatus` | string
`factsRefreshedAt` | Date
`total` | number
`data` | [Array&lt;FactCheckFact&gt;](FactCheckFact.md)
`requestId` | string

## Example

```typescript
import type { FactCheckFactsResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "enabled": null,
  "factSheet": null,
  "filters": null,
  "maxFacts": null,
  "factsStatus": null,
  "factsRefreshedAt": null,
  "total": null,
  "data": null,
  "requestId": null,
} satisfies FactCheckFactsResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckFactsResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


