
# FactCheckSheet


## Properties

Name | Type
------------ | -------------
`id` | number
`name` | string
`period` | string
`status` | string
`checksFrom` | Date
`checksUntil` | Date
`collection` | [FactCheckSheetCollection](FactCheckSheetCollection.md)
`facts` | number
`runs` | number
`answersChecked` | number
`errors` | number
`createdAt` | Date
`appUrl` | string

## Example

```typescript
import type { FactCheckSheet } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "period": null,
  "status": null,
  "checksFrom": null,
  "checksUntil": null,
  "collection": null,
  "facts": null,
  "runs": null,
  "answersChecked": null,
  "errors": null,
  "createdAt": null,
  "appUrl": null,
} satisfies FactCheckSheet

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckSheet
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


