
# AgentTrafficDiagnosticsResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`from` | Date
`to` | Date
`tier` | string
`clamped` | boolean
`wasteScorecard` | [AgentTrafficDiagnosticsResponseWasteScorecard](AgentTrafficDiagnosticsResponseWasteScorecard.md)
`statusCodes` | [Array&lt;AgentTrafficDiagnosticsResponseStatusCodesInner&gt;](AgentTrafficDiagnosticsResponseStatusCodesInner.md)
`verificationMethods` | [Array&lt;AgentTrafficDiagnosticsResponseVerificationMethodsInner&gt;](AgentTrafficDiagnosticsResponseVerificationMethodsInner.md)
`ttfbDistribution` | [Array&lt;AgentTrafficDiagnosticsResponseTtfbDistributionInner&gt;](AgentTrafficDiagnosticsResponseTtfbDistributionInner.md)
`contentTypes` | [Array&lt;AgentTrafficDiagnosticsResponseContentTypesInner&gt;](AgentTrafficDiagnosticsResponseContentTypesInner.md)
`cacheStatuses` | [Array&lt;AgentTrafficDiagnosticsResponseCacheStatusesInner&gt;](AgentTrafficDiagnosticsResponseCacheStatusesInner.md)
`httpMethods` | [Array&lt;AgentTrafficDiagnosticsResponseHttpMethodsInner&gt;](AgentTrafficDiagnosticsResponseHttpMethodsInner.md)
`topSlowUrls` | [Array&lt;AgentTrafficDiagnosticsResponseTopSlowUrlsInner&gt;](AgentTrafficDiagnosticsResponseTopSlowUrlsInner.md)
`requestId` | string

## Example

```typescript
import type { AgentTrafficDiagnosticsResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "from": null,
  "to": null,
  "tier": null,
  "clamped": null,
  "wasteScorecard": null,
  "statusCodes": null,
  "verificationMethods": null,
  "ttfbDistribution": null,
  "contentTypes": null,
  "cacheStatuses": null,
  "httpMethods": null,
  "topSlowUrls": null,
  "requestId": null,
} satisfies AgentTrafficDiagnosticsResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficDiagnosticsResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


