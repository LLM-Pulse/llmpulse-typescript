
# GetOnDemandCredits200Response


## Properties

Name | Type
------------ | -------------
`enabled` | boolean
`unlimited` | boolean
`softCapEnabled` | boolean
`month` | Date
`resetsAt` | Date
`allowance` | number
`used` | number
`reserved` | number
`remaining` | number
`overage` | number
`monthlyAllowance` | number
`packAllowance` | number
`packUsed` | number
`packReserved` | number
`packPeriodStart` | Date
`packPeriodEnd` | Date
`models` | [Array&lt;GetOnDemandCredits200ResponseModelsInner&gt;](GetOnDemandCredits200ResponseModelsInner.md)
`requestId` | string

## Example

```typescript
import type { GetOnDemandCredits200Response } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "enabled": null,
  "unlimited": null,
  "softCapEnabled": null,
  "month": null,
  "resetsAt": null,
  "allowance": null,
  "used": null,
  "reserved": null,
  "remaining": null,
  "overage": null,
  "monthlyAllowance": null,
  "packAllowance": null,
  "packUsed": null,
  "packReserved": null,
  "packPeriodStart": null,
  "packPeriodEnd": null,
  "models": null,
  "requestId": null,
} satisfies GetOnDemandCredits200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetOnDemandCredits200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


