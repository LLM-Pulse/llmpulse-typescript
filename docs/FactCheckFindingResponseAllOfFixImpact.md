
# FactCheckFindingResponseAllOfFixImpact

Once marked fixed, how often answers repeated it in the 30 days before the fix and since

## Properties

Name | Type
------------ | -------------
`before` | [FactCheckFixWindow](FactCheckFixWindow.md)
`after` | [FactCheckFixWindow](FactCheckFixWindow.md)

## Example

```typescript
import type { FactCheckFindingResponseAllOfFixImpact } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "before": null,
  "after": null,
} satisfies FactCheckFindingResponseAllOfFixImpact

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckFindingResponseAllOfFixImpact
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


