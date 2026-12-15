
# FactCheckQuota

Monthly account Fact Check run quota; null for project-scoped keys

## Properties

Name | Type
------------ | -------------
`used` | number
`limit` | number
`remaining` | number
`unlimited` | boolean
`resetsOn` | Date

## Example

```typescript
import type { FactCheckQuota } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "used": null,
  "limit": null,
  "remaining": null,
  "unlimited": null,
  "resetsOn": null,
} satisfies FactCheckQuota

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckQuota
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


