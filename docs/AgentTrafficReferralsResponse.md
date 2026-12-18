
# AgentTrafficReferralsResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`from` | Date
`to` | Date
`tier` | string
`clamped` | boolean
`totals` | [AgentTrafficReferralsResponseTotals](AgentTrafficReferralsResponseTotals.md)
`data` | [Array&lt;AgentTrafficReferralOperator&gt;](AgentTrafficReferralOperator.md)
`requestId` | string

## Example

```typescript
import type { AgentTrafficReferralsResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "from": null,
  "to": null,
  "tier": null,
  "clamped": null,
  "totals": null,
  "data": null,
  "requestId": null,
} satisfies AgentTrafficReferralsResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentTrafficReferralsResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


