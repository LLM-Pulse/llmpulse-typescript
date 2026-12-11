
# OnDemandItem


## Properties

Name | Type
------------ | -------------
`id` | number
`batchId` | number
`promptIndex` | number
`runIndex` | number
`prompt` | string
`model` | string
`countryCode` | string
`languageCode` | string
`status` | string
`creditsCost` | number
`creditState` | string
`rawResponse` | string
`citations` | Array&lt;{ [key: string]: any; }&gt;
`fanOutQueries` | Array&lt;string&gt;
`shoppingProducts` | Array&lt;{ [key: string]: any; }&gt;
`localBusinesses` | Array&lt;{ [key: string]: any; }&gt;
`ads` | Array&lt;{ [key: string]: any; }&gt;
`mentions` | { [key: string]: any; }
`errorCode` | string
`duration` | number
`executedAt` | Date

## Example

```typescript
import type { OnDemandItem } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "batchId": null,
  "promptIndex": null,
  "runIndex": null,
  "prompt": null,
  "model": null,
  "countryCode": null,
  "languageCode": null,
  "status": null,
  "creditsCost": null,
  "creditState": null,
  "rawResponse": null,
  "citations": null,
  "fanOutQueries": null,
  "shoppingProducts": null,
  "localBusinesses": null,
  "ads": null,
  "mentions": null,
  "errorCode": null,
  "duration": null,
  "executedAt": null,
} satisfies OnDemandItem

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OnDemandItem
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


