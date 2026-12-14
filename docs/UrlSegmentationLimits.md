
# UrlSegmentationLimits


## Properties

Name | Type
------------ | -------------
`maxDimensions` | number
`maxRules` | number
`usedDimensions` | number
`remainingDimensions` | number
`multipleDimensionsAllowed` | boolean

## Example

```typescript
import type { UrlSegmentationLimits } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "maxDimensions": null,
  "maxRules": null,
  "usedDimensions": null,
  "remainingDimensions": null,
  "multipleDimensionsAllowed": null,
} satisfies UrlSegmentationLimits

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UrlSegmentationLimits
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


