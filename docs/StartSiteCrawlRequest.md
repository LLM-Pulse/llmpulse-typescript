
# StartSiteCrawlRequest


## Properties

Name | Type
------------ | -------------
`projectId` | number
`startUrl` | string
`mode` | string
`renderMode` | string
`maxRenderedUrls` | number
`maxUrls` | number
`maxDepth` | number
`maxRps` | number
`adaptiveSpeed` | boolean
`respectRobotsTxt` | boolean
`captureHtmlArchive` | boolean
`userAgent` | string
`virtualRobotsTxt` | string
`seedUrls` | Array&lt;string&gt;

## Example

```typescript
import type { StartSiteCrawlRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "startUrl": null,
  "mode": null,
  "renderMode": null,
  "maxRenderedUrls": null,
  "maxUrls": null,
  "maxDepth": null,
  "maxRps": null,
  "adaptiveSpeed": null,
  "respectRobotsTxt": null,
  "captureHtmlArchive": null,
  "userAgent": null,
  "virtualRobotsTxt": null,
  "seedUrls": null,
} satisfies StartSiteCrawlRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StartSiteCrawlRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


