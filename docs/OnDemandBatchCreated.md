
# OnDemandBatchCreated


## Properties

Name | Type
------------ | -------------
`id` | number
`status` | string
`projectId` | number
`models` | Array&lt;string&gt;
`runs` | number
`countryCode` | string
`languageCode` | string
`itemsCount` | number
`completedCount` | number
`failedCount` | number
`pendingCount` | number
`progressPercent` | number
`creditsReserved` | number
`creditsCharged` | number
`creditsRefunded` | number
`creditMonth` | Date
`metadata` | { [key: string]: any; }
`webhookUrl` | string
`expiresAt` | Date
`completedAt` | Date
`createdAt` | Date
`replayed` | boolean
`webhookSecret` | string
`requestId` | string

## Example

```typescript
import type { OnDemandBatchCreated } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "status": null,
  "projectId": null,
  "models": null,
  "runs": null,
  "countryCode": null,
  "languageCode": null,
  "itemsCount": null,
  "completedCount": null,
  "failedCount": null,
  "pendingCount": null,
  "progressPercent": null,
  "creditsReserved": null,
  "creditsCharged": null,
  "creditsRefunded": null,
  "creditMonth": null,
  "metadata": null,
  "webhookUrl": null,
  "expiresAt": null,
  "completedAt": null,
  "createdAt": null,
  "replayed": null,
  "webhookSecret": null,
  "requestId": null,
} satisfies OnDemandBatchCreated

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OnDemandBatchCreated
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


