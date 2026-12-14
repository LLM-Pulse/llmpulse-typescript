
# UrlSegmentationDimension


## Properties

Name | Type
------------ | -------------
`id` | number
`name` | string
`slug` | string
`scope` | string
`stripWww` | boolean
`otherLabel` | string
`rules` | [Array&lt;UrlSegmentationRule&gt;](UrlSegmentationRule.md)
`dslSource` | string
`version` | number
`ruleCount` | number
`position` | number
`createdAt` | Date
`updatedAt` | Date

## Example

```typescript
import type { UrlSegmentationDimension } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "slug": null,
  "scope": null,
  "stripWww": null,
  "otherLabel": null,
  "rules": null,
  "dslSource": null,
  "version": null,
  "ruleCount": null,
  "position": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies UrlSegmentationDimension

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UrlSegmentationDimension
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


