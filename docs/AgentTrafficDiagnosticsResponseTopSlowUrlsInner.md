
# AgentTrafficDiagnosticsResponseTopSlowUrlsInner


## Properties

Name | Type
------------ | -------------
`host` | string
`path` | string
`requests` | number
`avgTtfbMs` | number
`errors` | number

## Example

```typescript
import type { AgentTrafficDiagnosticsResponseTopSlowUrlsInner } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "host": null,
  "path": null,
  "requests": null,
  "avgTtfbMs": null,
  "errors": null,
} satisfies AgentTrafficDiagnosticsResponseTopSlowUrlsInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficDiagnosticsResponseTopSlowUrlsInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


