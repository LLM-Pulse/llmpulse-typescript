
# AgentTrafficTotals


## Properties

Name | Type
------------ | -------------
`requests` | number
`errors` | number
`bytes` | number
`avgTtfbMs` | number
`verifiedRequests` | number

## Example

```typescript
import type { AgentTrafficTotals } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "requests": null,
  "errors": null,
  "bytes": null,
  "avgTtfbMs": null,
  "verifiedRequests": null,
} satisfies AgentTrafficTotals

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficTotals
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


