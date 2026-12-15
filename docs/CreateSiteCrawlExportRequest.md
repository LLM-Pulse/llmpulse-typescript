
# CreateSiteCrawlExportRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`dataset` | string
`fileFormat` | string
`filterGroups` | Array&lt;Array&lt;object&gt;&gt;
`preset` | string
`issueCode` | string
`search` | string
`dimensionId` | number
`segment` | string
`select` | Array&lt;string&gt;
`includeExtractions` | boolean
`inline` | boolean

## Example

```typescript
import type { CreateSiteCrawlExportRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "dataset": null,
  "fileFormat": null,
  "filterGroups": null,
  "preset": null,
  "issueCode": null,
  "search": null,
  "dimensionId": null,
  "segment": null,
  "select": null,
  "includeExtractions": null,
  "inline": null,
} satisfies CreateSiteCrawlExportRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateSiteCrawlExportRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


