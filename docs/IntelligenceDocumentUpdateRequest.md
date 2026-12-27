
# IntelligenceDocumentUpdateRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`revision` | string
`changes` | [Array&lt;IntelligenceDocumentUpdateRequestChangesInner&gt;](IntelligenceDocumentUpdateRequestChangesInner.md)
`markdown` | string
`seoTitle` | string
`seoDescription` | string
`restoreVersion` | number
`versionName` | string
`version` | number

## Example

```typescript
import type { IntelligenceDocumentUpdateRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "revision": 14.k3v9q2,
  "changes": [{"op":"replace","id":"b4","markdown":"AI visibility is the share of AI answers that mention your brand."},{"op":"insert","after":"b4","markdown":"## How to measure it"}],
  "markdown": null,
  "seoTitle": null,
  "seoDescription": null,
  "restoreVersion": null,
  "versionName": null,
  "version": null,
} satisfies IntelligenceDocumentUpdateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntelligenceDocumentUpdateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


