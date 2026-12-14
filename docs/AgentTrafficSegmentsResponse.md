
# AgentTrafficSegmentsResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`from` | Date
`to` | Date
`tier` | string
`clamped` | boolean
`dimension` | [AgentTrafficSegmentsDimension](AgentTrafficSegmentsDimension.md)
`totals` | [AgentTrafficTotals](AgentTrafficTotals.md)
`uniqueUrlCount` | number
`data` | [Array&lt;AgentTrafficSegmentSummary&gt;](AgentTrafficSegmentSummary.md)
`requestId` | string

## Example

```typescript
import type { AgentTrafficSegmentsResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "from": null,
  "to": null,
  "tier": null,
  "clamped": null,
  "dimension": null,
  "totals": null,
  "uniqueUrlCount": null,
  "data": null,
  "requestId": null,
} satisfies AgentTrafficSegmentsResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficSegmentsResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


