
# UrlSegmentationRule


## Properties

Name | Type
------------ | -------------
`name` | string
`slug` | string
`color` | string
`clauses` | Array&lt;Array&lt;UrlSegmentationCondition&gt;&gt;

## Example

```typescript
import type { UrlSegmentationRule } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "slug": null,
  "color": null,
  "clauses": null,
} satisfies UrlSegmentationRule

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UrlSegmentationRule
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


