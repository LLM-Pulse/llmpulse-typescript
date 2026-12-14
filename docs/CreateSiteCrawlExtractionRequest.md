
# CreateSiteCrawlExtractionRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`name` | string
`slug` | string
`extractorType` | string
`expression` | string
`attributeName` | string
`groupIndex` | number

## Example

```typescript
import type { CreateSiteCrawlExtractionRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "name": null,
  "slug": null,
  "extractorType": null,
  "expression": null,
  "attributeName": null,
  "groupIndex": null,
} satisfies CreateSiteCrawlExtractionRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateSiteCrawlExtractionRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


