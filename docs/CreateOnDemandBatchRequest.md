
# CreateOnDemandBatchRequest


## Properties

Name | Type
------------ | -------------
`prompts` | Array&lt;string&gt;
`models` | Array&lt;string&gt;
`runs` | number
`countryCode` | string
`languageCode` | string
`projectId` | number
`locationId` | number
`location` | [CreateOnDemandBatchRequestLocation](CreateOnDemandBatchRequestLocation.md)
`brand` | [CreateOnDemandBatchRequestBrand](CreateOnDemandBatchRequestBrand.md)
`competitors` | [Array&lt;CreateOnDemandBatchRequestCompetitorsInner&gt;](CreateOnDemandBatchRequestCompetitorsInner.md)
`webhookUrl` | string
`metadata` | { [key: string]: any; }
`idempotencyKey` | string

## Example

```typescript
import type { CreateOnDemandBatchRequest } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "prompts": null,
  "models": null,
  "runs": null,
  "countryCode": null,
  "languageCode": null,
  "projectId": null,
  "locationId": null,
  "location": null,
  "brand": null,
  "competitors": null,
  "webhookUrl": null,
  "metadata": null,
  "idempotencyKey": null,
} satisfies CreateOnDemandBatchRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateOnDemandBatchRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


