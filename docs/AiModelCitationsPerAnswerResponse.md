
# AiModelCitationsPerAnswerResponse

How many URLs each AI model cites in the project\'s answers. The window starts at the tracking period holding its first day, and summary, by_model and chart count that same window.

## Properties

Name | Type
------------ | -------------
`projectId` | number
`from` | Date
`to` | Date
`cadence` | string
`filters` | [AiModelCitationsPerAnswerResponseFilters](AiModelCitationsPerAnswerResponseFilters.md)
`summary` | [AiModelCitationTotals](AiModelCitationTotals.md)
`byModel` | [Array&lt;AiModelCitationsPerAnswerResponseByModelInner&gt;](AiModelCitationsPerAnswerResponseByModelInner.md)
`chart` | [Array&lt;AiModelCitationsPerAnswerResponseChartInner&gt;](AiModelCitationsPerAnswerResponseChartInner.md)
`requestId` | string

## Example

```typescript
import type { AiModelCitationsPerAnswerResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "from": null,
  "to": null,
  "cadence": null,
  "filters": null,
  "summary": null,
  "byModel": null,
  "chart": null,
  "requestId": null,
} satisfies AiModelCitationsPerAnswerResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AiModelCitationsPerAnswerResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


