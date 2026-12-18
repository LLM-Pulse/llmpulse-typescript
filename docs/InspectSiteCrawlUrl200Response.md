
# InspectSiteCrawlUrl200Response


## Properties

Name | Type
------------ | -------------
`projectId` | number
`runId` | number
`found` | boolean
`page` | object
`inlinks` | Array&lt;object&gt;
`customExtracts` | object
`hreflangs` | Array&lt;object&gt;
`logsByBot` | Array&lt;object&gt;
`aiCitations` | object
`hasHtmlArchive` | boolean
`hasRenderedHtml` | boolean
`jsParity` | object
`crux` | object
`requestId` | string

## Example

```typescript
import type { InspectSiteCrawlUrl200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "runId": null,
  "found": null,
  "page": null,
  "inlinks": null,
  "customExtracts": null,
  "hreflangs": null,
  "logsByBot": null,
  "aiCitations": null,
  "hasHtmlArchive": null,
  "hasRenderedHtml": null,
  "jsParity": null,
  "crux": null,
  "requestId": null,
} satisfies InspectSiteCrawlUrl200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as InspectSiteCrawlUrl200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


