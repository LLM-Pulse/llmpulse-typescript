
# ControlSiteCrawlRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`action` | string
`maxRps` | number
`finalizePartial` | boolean

## Example

```typescript
import type { ControlSiteCrawlRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "action": null,
  "maxRps": null,
  "finalizePartial": null,
} satisfies ControlSiteCrawlRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ControlSiteCrawlRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


