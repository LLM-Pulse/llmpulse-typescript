
# AgentTrafficDiagnosticsResponseWasteScorecard


## Properties

Name | Type
------------ | -------------
`totalRequests` | number
`healthy2xx` | number
`redirects3xx` | number
`clientErrors4xx` | number
`serverErrors5xx` | number
`wasteRequests` | number
`wastePct` | number

## Example

```typescript
import type { AgentTrafficDiagnosticsResponseWasteScorecard } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "totalRequests": null,
  "healthy2xx": null,
  "redirects3xx": null,
  "clientErrors4xx": null,
  "serverErrors5xx": null,
  "wasteRequests": null,
  "wastePct": null,
} satisfies AgentTrafficDiagnosticsResponseWasteScorecard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficDiagnosticsResponseWasteScorecard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


