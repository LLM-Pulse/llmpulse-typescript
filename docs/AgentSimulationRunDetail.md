
# AgentSimulationRunDetail


## Properties

Name | Type
------------ | -------------
`id` | string
`agentProfile` | string
`model` | string
`accessMode` | string
`mode` | string
`trigger` | string
`goalPrompt` | string
`targetUrl` | string
`status` | string
`outcome` | string
`blockerCategory` | string
`creditsCharged` | number
`creditsRefunded` | boolean
`stepsCount` | number
`durationMs` | number
`summary` | string
`winnerBrand` | string
`startedAt` | Date
`completedAt` | Date
`createdAt` | Date
`appUrl` | string
`projectId` | number
`trace` | [Array&lt;AgentSimulationStep&gt;](AgentSimulationStep.md)
`requestId` | string

## Example

```typescript
import type { AgentSimulationRunDetail } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "agentProfile": null,
  "model": null,
  "accessMode": null,
  "mode": null,
  "trigger": null,
  "goalPrompt": null,
  "targetUrl": null,
  "status": null,
  "outcome": null,
  "blockerCategory": null,
  "creditsCharged": null,
  "creditsRefunded": null,
  "stepsCount": null,
  "durationMs": null,
  "summary": null,
  "winnerBrand": null,
  "startedAt": null,
  "completedAt": null,
  "createdAt": null,
  "appUrl": null,
  "projectId": null,
  "trace": null,
  "requestId": null,
} satisfies AgentSimulationRunDetail

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentSimulationRunDetail
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


