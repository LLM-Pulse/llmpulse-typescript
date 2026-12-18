
# AgentTrafficExportCreateRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`dataset` | string
`fileFormat` | string
`range` | number
`from` | Date
`to` | Date
`bot` | string
`company` | string
`botCategory` | string
`host` | string
`status` | string
`verifiedOnly` | boolean
`activePagesOnly` | boolean
`path` | string
`pathMatch` | string
`dimension` | string
`segment` | string
`inline` | boolean

## Example

```typescript
import type { AgentTrafficExportCreateRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "dataset": null,
  "fileFormat": null,
  "range": null,
  "from": null,
  "to": null,
  "bot": null,
  "company": null,
  "botCategory": null,
  "host": null,
  "status": null,
  "verifiedOnly": null,
  "activePagesOnly": null,
  "path": null,
  "pathMatch": null,
  "dimension": null,
  "segment": null,
  "inline": null,
} satisfies AgentTrafficExportCreateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficExportCreateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


