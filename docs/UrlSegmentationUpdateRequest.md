
# UrlSegmentationUpdateRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`name` | string
`stripWww` | boolean
`otherLabel` | string
`rules` | [Array&lt;UrlSegmentationRule&gt;](UrlSegmentationRule.md)
`dslSource` | string

## Example

```typescript
import type { UrlSegmentationUpdateRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "name": null,
  "stripWww": null,
  "otherLabel": null,
  "rules": null,
  "dslSource": null,
} satisfies UrlSegmentationUpdateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UrlSegmentationUpdateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


