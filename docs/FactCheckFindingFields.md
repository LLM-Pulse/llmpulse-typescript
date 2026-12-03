
# FactCheckFindingFields


## Properties

Name | Type
------------ | -------------
`id` | number
`title` | string
`truth` | string
`topic` | string
`severity` | string
`status` | string
`fixedAt` | Date

## Example

```typescript
import type { FactCheckFindingFields } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "title": null,
  "truth": null,
  "topic": null,
  "severity": null,
  "status": null,
  "fixedAt": null,
} satisfies FactCheckFindingFields

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckFindingFields
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


