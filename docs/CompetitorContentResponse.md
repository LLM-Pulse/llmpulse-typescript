
# CompetitorContentResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`page` | number
`perPage` | number
`total` | number
`requestId` | string
`from` | Date
`to` | Date
`competitorId` | number
`cited` | boolean
`kpis` | [CompetitorContentKpis](CompetitorContentKpis.md)
`competitors` | [Array&lt;CompetitorContentSiteStatus&gt;](CompetitorContentSiteStatus.md)
`totalPages` | number
`data` | [Array&lt;CompetitorContentPage&gt;](CompetitorContentPage.md)
`appUrl` | string

## Example

```typescript
import type { CompetitorContentResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "page": null,
  "perPage": null,
  "total": null,
  "requestId": null,
  "from": null,
  "to": null,
  "competitorId": null,
  "cited": null,
  "kpis": null,
  "competitors": null,
  "totalPages": null,
  "data": null,
  "appUrl": null,
} satisfies CompetitorContentResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CompetitorContentResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


