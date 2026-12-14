
# UrlSegmentationPreviewResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`valid` | boolean
`totalUrls` | number
`totalRequests` | number
`matchedUrls` | number
`matchedRequests` | number
`coverageUrlsPct` | number
`coverageRequestsPct` | number
`sampleSource` | string
`truncated` | boolean
`queryStrippedWarning` | boolean
`durationMs` | number
`dslSource` | string
`segments` | [Array&lt;UrlSegmentationPreviewSegment&gt;](UrlSegmentationPreviewSegment.md)
`unmatchedUrls` | [Array&lt;UrlSegmentationSampleUrl&gt;](UrlSegmentationSampleUrl.md)
`suggestedAdditions` | [Array&lt;UrlSegmentationSuggestedAddition&gt;](UrlSegmentationSuggestedAddition.md)
`requestId` | string

## Example

```typescript
import type { UrlSegmentationPreviewResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "valid": null,
  "totalUrls": null,
  "totalRequests": null,
  "matchedUrls": null,
  "matchedRequests": null,
  "coverageUrlsPct": null,
  "coverageRequestsPct": null,
  "sampleSource": null,
  "truncated": null,
  "queryStrippedWarning": null,
  "durationMs": null,
  "dslSource": null,
  "segments": null,
  "unmatchedUrls": null,
  "suggestedAdditions": null,
  "requestId": null,
} satisfies UrlSegmentationPreviewResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UrlSegmentationPreviewResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


