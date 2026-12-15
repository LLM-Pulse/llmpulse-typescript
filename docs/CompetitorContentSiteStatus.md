
# CompetitorContentSiteStatus


## Properties

Name | Type
------------ | -------------
`competitorId` | number
`brandName` | string
`domain` | string
`host` | string
`status` | string
`knownPages` | number
`lastCheckedAt` | Date
`redirectsTo` | string

## Example

```typescript
import type { CompetitorContentSiteStatus } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "competitorId": null,
  "brandName": null,
  "domain": null,
  "host": null,
  "status": null,
  "knownPages": null,
  "lastCheckedAt": null,
  "redirectsTo": null,
} satisfies CompetitorContentSiteStatus

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CompetitorContentSiteStatus
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


