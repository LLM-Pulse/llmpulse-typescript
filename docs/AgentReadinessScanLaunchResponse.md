
# AgentReadinessScanLaunchResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`scanId` | string
`domain` | string
`status` | string
`trigger` | string
`createdAt` | Date
`appUrl` | string
`requestId` | string

## Example

```typescript
import type { AgentReadinessScanLaunchResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "scanId": null,
  "domain": null,
  "status": null,
  "trigger": null,
  "createdAt": null,
  "appUrl": null,
  "requestId": null,
} satisfies AgentReadinessScanLaunchResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentReadinessScanLaunchResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


