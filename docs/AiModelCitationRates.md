
# AiModelCitationRates

Answers, their average number of citations and the share of them under or over each limit. A rate is a percentage of the answers. Averages and rates are null with no answer behind them.

## Properties

Name | Type
------------ | -------------
`answers` | number
`averageCitations` | number
`noCitationsRate` | number
`moreThan5Rate` | number
`moreThan10Rate` | number

## Example

```typescript
import type { AiModelCitationRates } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "answers": null,
  "averageCitations": null,
  "noCitationsRate": null,
  "moreThan5Rate": null,
  "moreThan10Rate": null,
} satisfies AiModelCitationRates

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AiModelCitationRates
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


