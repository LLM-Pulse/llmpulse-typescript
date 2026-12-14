
# AgentTrafficSegmentSummary


## Properties

Name | Type
------------ | -------------
`slug` | string
`name` | string
`color` | string
`isOther` | boolean
`requests` | number
`uniqueUrls` | number
`errors` | number
`bytes` | number
`avgTtfbMs` | number
`sharePct` | number
`urlSharePct` | number

## Example

```typescript
import type { AgentTrafficSegmentSummary } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "slug": null,
  "name": null,
  "color": null,
  "isOther": null,
  "requests": null,
  "uniqueUrls": null,
  "errors": null,
  "bytes": null,
  "avgTtfbMs": null,
  "sharePct": null,
  "urlSharePct": null,
} satisfies AgentTrafficSegmentSummary

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficSegmentSummary
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


