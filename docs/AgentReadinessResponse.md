
# AgentReadinessResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`scanId` | string
`domain` | string
`status` | string
`trigger` | string
`level` | number
`levelKey` | string
`nextLevel` | number
`nextLevelKey` | string
`overallScore` | number
`grade` | string
`blockingCheckIds` | Array&lt;string&gt;
`pagesCount` | number
`failingPagesCount` | number
`summary` | [AgentReadinessResponseSummary](AgentReadinessResponseSummary.md)
`levels` | [Array&lt;AgentReadinessLevelSummary&gt;](AgentReadinessLevelSummary.md)
`edgeMismatchesCount` | number
`checks` | [Array&lt;AgentReadinessCheck&gt;](AgentReadinessCheck.md)
`completedAt` | Date
`appUrl` | string
`requestId` | string

## Example

```typescript
import type { AgentReadinessResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "scanId": null,
  "domain": null,
  "status": null,
  "trigger": null,
  "level": null,
  "levelKey": null,
  "nextLevel": null,
  "nextLevelKey": null,
  "overallScore": null,
  "grade": null,
  "blockingCheckIds": null,
  "pagesCount": null,
  "failingPagesCount": null,
  "summary": null,
  "levels": null,
  "edgeMismatchesCount": null,
  "checks": null,
  "completedAt": null,
  "appUrl": null,
  "requestId": null,
} satisfies AgentReadinessResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentReadinessResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


