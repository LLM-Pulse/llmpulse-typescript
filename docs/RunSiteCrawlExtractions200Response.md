
# RunSiteCrawlExtractions200Response


## Properties

Name | Type
------------ | -------------
`projectId` | number
`runId` | number
`ok` | boolean
`pagesScanned` | number
`matchesExtracted` | number
`matchesBySlug` | object
`rowsWritten` | number
`artifactKey` | string
`samples` | Array&lt;object&gt;
`requestId` | string

## Example

```typescript
import type { RunSiteCrawlExtractions200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "runId": null,
  "ok": null,
  "pagesScanned": null,
  "matchesExtracted": null,
  "matchesBySlug": null,
  "rowsWritten": null,
  "artifactKey": null,
  "samples": null,
  "requestId": null,
} satisfies RunSiteCrawlExtractions200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RunSiteCrawlExtractions200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


