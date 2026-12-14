
# UrlSegmentationPreviewSegment


## Properties

Name | Type
------------ | -------------
`index` | number
`slug` | string
`name` | string
`color` | string
`isOther` | boolean
`urlCount` | number
`requests` | number
`urlSharePct` | number
`requestSharePct` | number
`sampleUrls` | [Array&lt;UrlSegmentationSampleUrl&gt;](UrlSegmentationSampleUrl.md)

## Example

```typescript
import type { UrlSegmentationPreviewSegment } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "index": null,
  "slug": null,
  "name": null,
  "color": null,
  "isOther": null,
  "urlCount": null,
  "requests": null,
  "urlSharePct": null,
  "requestSharePct": null,
  "sampleUrls": null,
} satisfies UrlSegmentationPreviewSegment

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UrlSegmentationPreviewSegment
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


