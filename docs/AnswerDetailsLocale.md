
# AnswerDetailsLocale


## Properties

Name | Type
------------ | -------------
`countryCode` | string
`languageCode` | string
`location` | [TrackingLocation](TrackingLocation.md)

## Example

```typescript
import type { AnswerDetailsLocale } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "countryCode": null,
  "languageCode": null,
  "location": null,
} satisfies AnswerDetailsLocale

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AnswerDetailsLocale
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


