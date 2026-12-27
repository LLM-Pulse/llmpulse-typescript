
# IntelligenceTaskDocument

The current text of the task, with every edit made to it. Null until status is completed, and always null for product_listing

## Properties

Name | Type
------------ | -------------
`title` | string
`seoTitle` | string
`seoDescription` | string
`markdown` | string
`html` | string
`revision` | string
`editedAt` | Date

## Example

```typescript
import type { IntelligenceTaskDocument } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "title": null,
  "seoTitle": null,
  "seoDescription": null,
  "markdown": null,
  "html": null,
  "revision": 14.k3v9q2,
  "editedAt": null,
} satisfies IntelligenceTaskDocument

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntelligenceTaskDocument
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


