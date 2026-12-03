
# FactCheckSummaryResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`enabled` | boolean
`factSheet` | [FactCheckSheetRef](FactCheckSheetRef.md)
`from` | Date
`to` | Date
`model` | string
`factsStatus` | string
`factsRefreshedAt` | Date
`firstResultsAt` | Date
`firstCheck` | [FactCheckSummaryResponseFirstCheck](FactCheckSummaryResponseFirstCheck.md)
`answersChecked` | number
`answersWithError` | number
`accuracy` | number
`answersWaiting` | number
`findingsVerifying` | number
`findings` | [FactCheckSummaryResponseFindings](FactCheckSummaryResponseFindings.md)
`pagesStatingErrors` | number
`granularity` | string
`accuracySeries` | [Array&lt;FactCheckSeriesPoint&gt;](FactCheckSeriesPoint.md)
`appUrl` | string
`requestId` | string

## Example

```typescript
import type { FactCheckSummaryResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "enabled": null,
  "factSheet": null,
  "from": null,
  "to": null,
  "model": null,
  "factsStatus": null,
  "factsRefreshedAt": null,
  "firstResultsAt": null,
  "firstCheck": null,
  "answersChecked": null,
  "answersWithError": null,
  "accuracy": null,
  "answersWaiting": null,
  "findingsVerifying": null,
  "findings": null,
  "pagesStatingErrors": null,
  "granularity": null,
  "accuracySeries": null,
  "appUrl": null,
  "requestId": null,
} satisfies FactCheckSummaryResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckSummaryResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


