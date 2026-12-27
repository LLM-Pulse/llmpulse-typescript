
# AgentSimulationStep


## Properties

Name | Type
------------ | -------------
`step` | number
`timestamp` | Date
`action` | string
`url` | string
`pageTitle` | string
`httpStatus` | number
`reasoning` | string
`blocker` | string
`consoleErrorsCount` | number
`durationMs` | number
`hasScreenshot` | boolean

## Example

```typescript
import type { AgentSimulationStep } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "step": null,
  "timestamp": null,
  "action": null,
  "url": null,
  "pageTitle": null,
  "httpStatus": null,
  "reasoning": null,
  "blocker": null,
  "consoleErrorsCount": null,
  "durationMs": null,
  "hasScreenshot": null,
} satisfies AgentSimulationStep

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentSimulationStep
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


