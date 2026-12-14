
# UrlSegmentationSuggestedAddition


## Properties

Name | Type
------------ | -------------
`action` | string
`reason` | string
`targetSlug` | string
`targetName` | string
`rule` | [UrlSegmentationRule](UrlSegmentationRule.md)
`addClauses` | Array&lt;Array&lt;UrlSegmentationCondition&gt;&gt;
`dslSnippet` | string
`addedUrls` | number
`addedRequests` | number
`addedUrlSharePct` | number
`addedRequestSharePct` | number
`sampleMatchedUrls` | [Array&lt;UrlSegmentationSampleUrl&gt;](UrlSegmentationSampleUrl.md)

## Example

```typescript
import type { UrlSegmentationSuggestedAddition } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "action": null,
  "reason": null,
  "targetSlug": null,
  "targetName": null,
  "rule": null,
  "addClauses": null,
  "dslSnippet": null,
  "addedUrls": null,
  "addedRequests": null,
  "addedUrlSharePct": null,
  "addedRequestSharePct": null,
  "sampleMatchedUrls": null,
} satisfies UrlSegmentationSuggestedAddition

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UrlSegmentationSuggestedAddition
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


