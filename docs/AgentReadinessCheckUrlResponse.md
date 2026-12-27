
# AgentReadinessCheckUrlResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`id` | string
`url` | string
`source` | string
`status` | string
`createdAt` | Date
`appUrl` | string
`requestId` | string

## Example

```typescript
import type { AgentReadinessCheckUrlResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "id": null,
  "url": null,
  "source": null,
  "status": null,
  "createdAt": null,
  "appUrl": null,
  "requestId": null,
} satisfies AgentReadinessCheckUrlResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentReadinessCheckUrlResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


