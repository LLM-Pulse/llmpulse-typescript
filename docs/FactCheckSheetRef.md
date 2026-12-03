
# FactCheckSheetRef

The fact sheet the response reads, or null for the checks against the brand\'s website

## Properties

Name | Type
------------ | -------------
`id` | number
`name` | string
`period` | string
`status` | string

## Example

```typescript
import type { FactCheckSheetRef } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "period": null,
  "status": null,
} satisfies FactCheckSheetRef

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckSheetRef
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


