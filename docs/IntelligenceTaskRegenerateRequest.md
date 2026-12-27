
# IntelligenceTaskRegenerateRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`userInstructions` | string
`existingContent` | string
`existingContentUrl` | string

## Example

```typescript
import type { IntelligenceTaskRegenerateRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "userInstructions": null,
  "existingContent": null,
  "existingContentUrl": null,
} satisfies IntelligenceTaskRegenerateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntelligenceTaskRegenerateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


