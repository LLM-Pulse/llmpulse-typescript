
# AiModelCitationsPerAnswerResponseByModelInner


## Properties

Name | Type
------------ | -------------
`answers` | number
`averageCitations` | number
`noCitationsRate` | number
`moreThan5Rate` | number
`moreThan10Rate` | number
`citations` | number
`visibleCitations` | number
`averageVisibleCitations` | number
`noCitations` | number
`moreThan5` | number
`moreThan10` | number
`distribution` | [AiModelCitationTotalsAllOfDistribution](AiModelCitationTotalsAllOfDistribution.md)
`model` | string

## Example

```typescript
import type { AiModelCitationsPerAnswerResponseByModelInner } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "answers": null,
  "averageCitations": null,
  "noCitationsRate": null,
  "moreThan5Rate": null,
  "moreThan10Rate": null,
  "citations": null,
  "visibleCitations": null,
  "averageVisibleCitations": null,
  "noCitations": null,
  "moreThan5": null,
  "moreThan10": null,
  "distribution": null,
  "model": null,
} satisfies AiModelCitationsPerAnswerResponseByModelInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AiModelCitationsPerAnswerResponseByModelInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


