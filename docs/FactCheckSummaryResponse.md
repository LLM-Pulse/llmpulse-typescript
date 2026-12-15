
# FactCheckSummaryResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`enabled` | boolean
`factSheet` | [FactCheckSheetRef](FactCheckSheetRef.md)
`run` | [FactCheckRun](FactCheckRun.md)
`inFlightRun` | [FactCheckRun](FactCheckRun.md)
`quota` | [FactCheckQuota](FactCheckQuota.md)
`model` | string
`factsStatus` | string
`factsRefreshedAt` | Date
`answersChecked` | number
`answersWithError` | number
`accuracy` | number
`findings` | [FactCheckSummaryResponseFindings](FactCheckSummaryResponseFindings.md)
`pagesStatingErrors` | number
`diff` | [FactCheckDiffSummary](FactCheckDiffSummary.md)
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
  "run": null,
  "inFlightRun": null,
  "quota": null,
  "model": null,
  "factsStatus": null,
  "factsRefreshedAt": null,
  "answersChecked": null,
  "answersWithError": null,
  "accuracy": null,
  "findings": null,
  "pagesStatingErrors": null,
  "diff": null,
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


