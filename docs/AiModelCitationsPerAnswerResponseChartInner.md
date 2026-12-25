
# AiModelCitationsPerAnswerResponseChartInner


## Properties

Name | Type
------------ | -------------
`answers` | number
`averageCitations` | number
`noCitationsRate` | number
`moreThan5Rate` | number
`moreThan10Rate` | number
`date` | Date
`model` | string

## Example

```typescript
import type { AiModelCitationsPerAnswerResponseChartInner } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "answers": null,
  "averageCitations": null,
  "noCitationsRate": null,
  "moreThan5Rate": null,
  "moreThan10Rate": null,
  "date": null,
  "model": null,
} satisfies AiModelCitationsPerAnswerResponseChartInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AiModelCitationsPerAnswerResponseChartInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


