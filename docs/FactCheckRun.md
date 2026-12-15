
# FactCheckRun


## Properties

Name | Type
------------ | -------------
`id` | number
`mode` | string
`status` | string
`stage` | string
`factSheet` | [FactCheckSheetRef](FactCheckSheetRef.md)
`windowFrom` | Date
`windowTo` | Date
`sampleSize` | number
`answersTotal` | number
`answersChecked` | number
`answersWithError` | number
`accuracy` | number
`confirmedCount` | number
`partlyTrueCount` | number
`notErrorCount` | number
`startedAt` | Date
`completedAt` | Date
`createdAt` | Date
`errorMessage` | string
`appUrl` | string

## Example

```typescript
import type { FactCheckRun } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "mode": null,
  "status": null,
  "stage": null,
  "factSheet": null,
  "windowFrom": null,
  "windowTo": null,
  "sampleSize": null,
  "answersTotal": null,
  "answersChecked": null,
  "answersWithError": null,
  "accuracy": null,
  "confirmedCount": null,
  "partlyTrueCount": null,
  "notErrorCount": null,
  "startedAt": null,
  "completedAt": null,
  "createdAt": null,
  "errorMessage": null,
  "appUrl": null,
} satisfies FactCheckRun

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckRun
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


