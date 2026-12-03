
# FactCheckSummaryResponseFindings

Findings with answers in the window, by status

## Properties

Name | Type
------------ | -------------
`confirmed` | number
`partlyTrue` | number
`notError` | number

## Example

```typescript
import type { FactCheckSummaryResponseFindings } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "confirmed": null,
  "partlyTrue": null,
  "notError": null,
} satisfies FactCheckSummaryResponseFindings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckSummaryResponseFindings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


