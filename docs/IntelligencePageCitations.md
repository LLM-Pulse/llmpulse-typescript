
# IntelligencePageCitations

The AI answers to the project\'s prompts that cite the page in published_url, from the AI models the project tracks now. Null while the task is not published, and for whoever may not see the project\'s citations. It shows how citations moved, not why

## Properties

Name | Type
------------ | -------------
`countedFrom` | Date
`citedAnswers` | number
`answers` | number
`citationRate` | number
`firstCitedOn` | Date
`byModel` | [Array&lt;IntelligencePageCitationsByModelInner&gt;](IntelligencePageCitationsByModelInner.md)
`granularity` | string
`overTime` | [Array&lt;IntelligencePageCitationsOverTimeInner&gt;](IntelligencePageCitationsOverTimeInner.md)
`before` | [IntelligencePageCitationsBefore](IntelligencePageCitationsBefore.md)

## Example

```typescript
import type { IntelligencePageCitations } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "countedFrom": null,
  "citedAnswers": null,
  "answers": null,
  "citationRate": null,
  "firstCitedOn": null,
  "byModel": null,
  "granularity": null,
  "overTime": null,
  "before": null,
} satisfies IntelligencePageCitations

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntelligencePageCitations
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


