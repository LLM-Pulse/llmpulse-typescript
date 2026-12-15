
# CompetitorContentPage


## Properties

Name | Type
------------ | -------------
`id` | number
`competitorId` | number
`competitorName` | string
`host` | string
`url` | string
`firstSeenAt` | Date
`lastmod` | Date
`cited` | boolean
`citationsCount` | number
`sourceId` | number
`appUrl` | string

## Example

```typescript
import type { CompetitorContentPage } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "competitorId": null,
  "competitorName": null,
  "host": null,
  "url": null,
  "firstSeenAt": null,
  "lastmod": null,
  "cited": null,
  "citationsCount": null,
  "sourceId": null,
  "appUrl": null,
} satisfies CompetitorContentPage

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CompetitorContentPage
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


