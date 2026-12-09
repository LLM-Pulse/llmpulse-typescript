
# SearchConsoleAiComparisonResponseTotals


## Properties

Name | Type
------------ | -------------
`overall` | [SearchConsoleMetrics](SearchConsoleMetrics.md)
`generativeAi` | [SearchConsoleAiMetrics](SearchConsoleAiMetrics.md)
`classic` | [SearchConsoleAiMetrics](SearchConsoleAiMetrics.md)
`aiShare` | [SearchConsoleAiShare](SearchConsoleAiShare.md)
`ctrDiffPp` | number
`ctrRatio` | number

## Example

```typescript
import type { SearchConsoleAiComparisonResponseTotals } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "overall": null,
  "generativeAi": null,
  "classic": null,
  "aiShare": null,
  "ctrDiffPp": null,
  "ctrRatio": null,
} satisfies SearchConsoleAiComparisonResponseTotals

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchConsoleAiComparisonResponseTotals
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


