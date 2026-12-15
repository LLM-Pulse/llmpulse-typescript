
# FactCheckFindingsResponseDataInner


## Properties

Name | Type
------------ | -------------
`id` | number
`title` | string
`truth` | string
`topic` | string
`severity` | string
`status` | string
`runId` | number
`diffStatus` | string
`answers` | number
`share` | number
`lastSeenAt` | Date
`ownSite` | boolean
`factId` | number
`appUrl` | string

## Example

```typescript
import type { FactCheckFindingsResponseDataInner } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "title": null,
  "truth": null,
  "topic": null,
  "severity": null,
  "status": null,
  "runId": null,
  "diffStatus": null,
  "answers": null,
  "share": null,
  "lastSeenAt": null,
  "ownSite": null,
  "factId": null,
  "appUrl": null,
} satisfies FactCheckFindingsResponseDataInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckFindingsResponseDataInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


