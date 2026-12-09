
# SearchConsoleSchemaResponsePropertiesInner


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`primary` | boolean
`type` | string
`platform` | string
`handle` | string
`status` | string
`lastSyncedAt` | Date

## Example

```typescript
import type { SearchConsoleSchemaResponsePropertiesInner } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "primary": null,
  "type": null,
  "platform": null,
  "handle": null,
  "status": null,
  "lastSyncedAt": null,
} satisfies SearchConsoleSchemaResponsePropertiesInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchConsoleSchemaResponsePropertiesInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


