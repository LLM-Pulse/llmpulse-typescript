
# IntelligencePageCitationsBefore

The same count for the 4 weeks up to published_on, 3 months for projects tracked monthly; answers is 0 when there were none then, and before is null once the page is over six months old

## Properties

Name | Type
------------ | -------------
`from` | Date
`to` | Date
`citedAnswers` | number
`answers` | number
`citationRate` | number

## Example

```typescript
import type { IntelligencePageCitationsBefore } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "from": null,
  "to": null,
  "citedAnswers": null,
  "answers": null,
  "citationRate": null,
} satisfies IntelligencePageCitationsBefore

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntelligencePageCitationsBefore
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


