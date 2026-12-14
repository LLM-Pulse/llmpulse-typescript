
# UrlSegmentationPreviewRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`rules` | [Array&lt;UrlSegmentationRule&gt;](UrlSegmentationRule.md)
`dslSource` | string
`stripWww` | boolean
`otherLabel` | string
`suggestUnmatched` | boolean

## Example

```typescript
import type { UrlSegmentationPreviewRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "rules": null,
  "dslSource": null,
  "stripWww": null,
  "otherLabel": null,
  "suggestUnmatched": null,
} satisfies UrlSegmentationPreviewRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UrlSegmentationPreviewRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


