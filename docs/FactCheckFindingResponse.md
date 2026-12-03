
# FactCheckFindingResponse


## Properties

Name | Type
------------ | -------------
`id` | number
`title` | string
`truth` | string
`topic` | string
`severity` | string
`status` | string
`fixedAt` | Date
`projectId` | number
`factSheet` | [FactCheckSheetRef](FactCheckSheetRef.md)
`from` | Date
`to` | Date
`explanation` | string
`evidenceQuote` | string
`evidenceUrl` | string
`outdated` | boolean
`firstSeenAt` | Date
`lastSeenAt` | Date
`ownSite` | boolean
`fact` | [FactCheckFindingResponseAllOfFact](FactCheckFindingResponseAllOfFact.md)
`answers` | number
`share` | number
`models` | [Array&lt;FactCheckFindingResponseAllOfModels&gt;](FactCheckFindingResponseAllOfModels.md)
`examples` | [Array&lt;FactCheckFindingResponseAllOfExamples&gt;](FactCheckFindingResponseAllOfExamples.md)
`pagesChecked` | boolean
`pages` | [Array&lt;FactCheckFindingResponseAllOfPages&gt;](FactCheckFindingResponseAllOfPages.md)
`granularity` | string
`series` | [Array&lt;FactCheckSeriesPoint&gt;](FactCheckSeriesPoint.md)
`fixImpact` | [FactCheckFindingResponseAllOfFixImpact](FactCheckFindingResponseAllOfFixImpact.md)
`appUrl` | string
`requestId` | string

## Example

```typescript
import type { FactCheckFindingResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "title": null,
  "truth": null,
  "topic": null,
  "severity": null,
  "status": null,
  "fixedAt": null,
  "projectId": null,
  "factSheet": null,
  "from": null,
  "to": null,
  "explanation": null,
  "evidenceQuote": null,
  "evidenceUrl": null,
  "outdated": null,
  "firstSeenAt": null,
  "lastSeenAt": null,
  "ownSite": null,
  "fact": null,
  "answers": null,
  "share": null,
  "models": null,
  "examples": null,
  "pagesChecked": null,
  "pages": null,
  "granularity": null,
  "series": null,
  "fixImpact": null,
  "appUrl": null,
  "requestId": null,
} satisfies FactCheckFindingResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FactCheckFindingResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


