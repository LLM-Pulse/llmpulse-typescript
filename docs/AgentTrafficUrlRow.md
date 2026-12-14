
# AgentTrafficUrlRow


## Properties

Name | Type
------------ | -------------
`host` | string
`path` | string
`day` | Date
`segment` | string
`segmentName` | string
`requests` | number
`bytes` | number
`status2xx` | number
`status3xx` | number
`status4xx` | number
`status5xx` | number
`errors` | number
`firstSeen` | Date
`lastSeen` | Date
`avgTtfbMs` | number
`verifiedRequests` | number
`activePage` | boolean
`bots` | [Array&lt;AgentTrafficUrlBotCount&gt;](AgentTrafficUrlBotCount.md)

## Example

```typescript
import type { AgentTrafficUrlRow } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "host": null,
  "path": null,
  "day": null,
  "segment": null,
  "segmentName": null,
  "requests": null,
  "bytes": null,
  "status2xx": null,
  "status3xx": null,
  "status4xx": null,
  "status5xx": null,
  "errors": null,
  "firstSeen": null,
  "lastSeen": null,
  "avgTtfbMs": null,
  "verifiedRequests": null,
  "activePage": null,
  "bots": null,
} satisfies AgentTrafficUrlRow

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficUrlRow
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


