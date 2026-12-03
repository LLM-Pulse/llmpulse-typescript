
# FactCheckFindingResponseAllOfPages


## Properties

Name | Type
------------ | -------------
`url` | string
`domain` | string
`title` | string
`ownership` | string
`verdict` | string
`citedIn` | number
`quote` | string
`action` | string

## Example

```typescript
import type { FactCheckFindingResponseAllOfPages } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "url": null,
  "domain": null,
  "title": null,
  "ownership": null,
  "verdict": null,
  "citedIn": null,
  "quote": null,
  "action": null,
} satisfies FactCheckFindingResponseAllOfPages

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckFindingResponseAllOfPages
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


