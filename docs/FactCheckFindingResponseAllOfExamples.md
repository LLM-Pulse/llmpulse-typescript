
# FactCheckFindingResponseAllOfExamples


## Properties

Name | Type
------------ | -------------
`answerId` | number
`promptId` | number
`prompt` | string
`model` | string
`executedAt` | Date
`claim` | string
`quote` | string
`appUrl` | string

## Example

```typescript
import type { FactCheckFindingResponseAllOfExamples } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "answerId": null,
  "promptId": null,
  "prompt": null,
  "model": null,
  "executedAt": null,
  "claim": null,
  "quote": null,
  "appUrl": null,
} satisfies FactCheckFindingResponseAllOfExamples

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckFindingResponseAllOfExamples
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


