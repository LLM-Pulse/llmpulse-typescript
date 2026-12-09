
# SearchConsoleAiComparisonResponsePrevious


## Properties

Name | Type
------------ | -------------
`from` | Date
`to` | Date
`overall` | [SearchConsoleMetrics](SearchConsoleMetrics.md)
`generativeAi` | [SearchConsoleAiMetrics](SearchConsoleAiMetrics.md)
`classic` | [SearchConsoleAiMetrics](SearchConsoleAiMetrics.md)
`aiShare` | [SearchConsoleAiShare](SearchConsoleAiShare.md)
`deltas` | [SearchConsoleAiComparisonResponsePreviousDeltas](SearchConsoleAiComparisonResponsePreviousDeltas.md)

## Example

```typescript
import type { SearchConsoleAiComparisonResponsePrevious } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "from": null,
  "to": null,
  "overall": null,
  "generativeAi": null,
  "classic": null,
  "aiShare": null,
  "deltas": null,
} satisfies SearchConsoleAiComparisonResponsePrevious

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchConsoleAiComparisonResponsePrevious
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


