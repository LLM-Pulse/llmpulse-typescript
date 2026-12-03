
# PromptsImportRequestRowsInner


## Properties

Name | Type
------------ | -------------
`prompt` | string
`countryCode` | string
`languageCode` | string
`locationId` | number
`tags` | Array&lt;string&gt;

## Example

```typescript
import type { PromptsImportRequestRowsInner } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "prompt": null,
  "countryCode": null,
  "languageCode": null,
  "locationId": null,
  "tags": null,
} satisfies PromptsImportRequestRowsInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PromptsImportRequestRowsInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


