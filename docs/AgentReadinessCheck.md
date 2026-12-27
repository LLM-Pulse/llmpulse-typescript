
# AgentReadinessCheck


## Properties

Name | Type
------------ | -------------
`id` | string
`level` | number
`category` | string
`severity` | string
`status` | string
`title` | string
`detail` | string
`failingPages` | Array&lt;string&gt;

## Example

```typescript
import type { AgentReadinessCheck } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "level": null,
  "category": null,
  "severity": null,
  "status": null,
  "title": null,
  "detail": null,
  "failingPages": null,
} satisfies AgentReadinessCheck

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentReadinessCheck
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


