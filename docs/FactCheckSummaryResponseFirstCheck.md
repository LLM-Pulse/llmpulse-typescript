
# FactCheckSummaryResponseFirstCheck

Answers checked so far out of every answer queued, project-wide (the fact sheet\'s alone with fact_sheet_id)

## Properties

Name | Type
------------ | -------------
`checked` | number
`total` | number

## Example

```typescript
import type { FactCheckSummaryResponseFirstCheck } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "checked": null,
  "total": null,
} satisfies FactCheckSummaryResponseFirstCheck

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckSummaryResponseFirstCheck
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


