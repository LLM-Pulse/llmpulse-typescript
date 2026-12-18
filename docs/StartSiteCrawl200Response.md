
# StartSiteCrawl200Response


## Properties

Name | Type
------------ | -------------
`projectId` | number
`dryRun` | boolean
`mode` | string
`renderMode` | string
`maxRenderedUrls` | number
`startUrl` | string
`maxUrls` | number
`maxDepth` | number
`maxRps` | number
`adaptiveSpeed` | boolean
`respectRobotsTxt` | boolean
`captureHtmlArchive` | boolean
`domainVerified` | boolean
`domainVerificationMethod` | string
`effectiveMaxRps` | number
`envelopeUsed` | number
`envelopeLimit` | number
`envelopeRemaining` | number
`estimatedMaxConsumption` | number
`crawlerConfigured` | boolean
`envelope` | object
`requestId` | string

## Example

```typescript
import type { StartSiteCrawl200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "dryRun": null,
  "mode": null,
  "renderMode": null,
  "maxRenderedUrls": null,
  "startUrl": null,
  "maxUrls": null,
  "maxDepth": null,
  "maxRps": null,
  "adaptiveSpeed": null,
  "respectRobotsTxt": null,
  "captureHtmlArchive": null,
  "domainVerified": null,
  "domainVerificationMethod": null,
  "effectiveMaxRps": null,
  "envelopeUsed": null,
  "envelopeLimit": null,
  "envelopeRemaining": null,
  "estimatedMaxConsumption": null,
  "crawlerConfigured": null,
  "envelope": null,
  "requestId": null,
} satisfies StartSiteCrawl200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StartSiteCrawl200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


