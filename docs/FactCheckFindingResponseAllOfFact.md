
# FactCheckFindingResponseAllOfFact

The fact it contradicts; null when the finding has none

## Properties

Name | Type
------------ | -------------
`id` | number
`statement` | string
`topic` | string
`status` | string
`period` | string
`origin` | string
`team` | boolean
`sourceUrl` | string
`observedOn` | Date
`originalStatement` | string
`conflictKey` | string

## Example

```typescript
import type { FactCheckFindingResponseAllOfFact } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "statement": null,
  "topic": null,
  "status": null,
  "period": null,
  "origin": null,
  "team": null,
  "sourceUrl": null,
  "observedOn": null,
  "originalStatement": null,
  "conflictKey": null,
} satisfies FactCheckFindingResponseAllOfFact

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckFindingResponseAllOfFact
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


