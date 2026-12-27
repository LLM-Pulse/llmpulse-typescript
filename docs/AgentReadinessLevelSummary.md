
# AgentReadinessLevelSummary


## Properties

Name | Type
------------ | -------------
`level` | number
`key` | string
`score` | number
`passed` | number
`warnings` | number
`failed` | number
`informational` | number
`total` | number
`unlocked` | boolean

## Example

```typescript
import type { AgentReadinessLevelSummary } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "level": null,
  "key": null,
  "score": null,
  "passed": null,
  "warnings": null,
  "failed": null,
  "informational": null,
  "total": null,
  "unlocked": null,
} satisfies AgentReadinessLevelSummary

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentReadinessLevelSummary
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


