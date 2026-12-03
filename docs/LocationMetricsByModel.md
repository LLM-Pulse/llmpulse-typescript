
# LocationMetricsByModel


## Properties

Name | Type
------------ | -------------
`model` | string
`supported` | boolean
`answers` | number
`mentions` | number
`mentionRate` | number

## Example

```typescript
import type { LocationMetricsByModel } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "model": null,
  "supported": null,
  "answers": null,
  "mentions": null,
  "mentionRate": null,
} satisfies LocationMetricsByModel

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LocationMetricsByModel
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


