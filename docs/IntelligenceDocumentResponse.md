
# IntelligenceDocumentResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`taskId` | number
`title` | string
`seoTitle` | string
`seoDescription` | string
`revision` | string
`editedAt` | Date
`version` | number
`blocks` | [Array&lt;IntelligenceDocumentBlock&gt;](IntelligenceDocumentBlock.md)
`requestId` | string
`versions` | [Array&lt;IntelligenceDocumentVersion&gt;](IntelligenceDocumentVersion.md)

## Example

```typescript
import type { IntelligenceDocumentResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "taskId": null,
  "title": null,
  "seoTitle": null,
  "seoDescription": null,
  "revision": 14.k3v9q2,
  "editedAt": null,
  "version": null,
  "blocks": null,
  "requestId": null,
  "versions": null,
} satisfies IntelligenceDocumentResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntelligenceDocumentResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


