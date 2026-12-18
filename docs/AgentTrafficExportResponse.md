
# AgentTrafficExportResponse


## Properties

Name | Type
------------ | -------------
`id` | number
`exportId` | string
`projectId` | number
`dataset` | string
`format` | string
`status` | string
`rowsExported` | number
`fileBytes` | number
`downloadUrl` | string
`expiresAt` | Date
`errorMessage` | string
`createdAt` | Date
`requestId` | string

## Example

```typescript
import type { AgentTrafficExportResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "exportId": null,
  "projectId": null,
  "dataset": null,
  "format": null,
  "status": null,
  "rowsExported": null,
  "fileBytes": null,
  "downloadUrl": null,
  "expiresAt": null,
  "errorMessage": null,
  "createdAt": null,
  "requestId": null,
} satisfies AgentTrafficExportResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficExportResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


