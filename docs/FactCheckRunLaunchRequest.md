
# FactCheckRunLaunchRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`mode` | string
`factSheetId` | number
`refreshFacts` | boolean

## Example

```typescript
import type { FactCheckRunLaunchRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "mode": null,
  "factSheetId": null,
  "refreshFacts": null,
} satisfies FactCheckRunLaunchRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckRunLaunchRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


