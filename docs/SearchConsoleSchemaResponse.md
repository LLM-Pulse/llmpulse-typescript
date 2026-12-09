
# SearchConsoleSchemaResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`provider` | string
`docsUrl` | string
`properties` | [Array&lt;SearchConsoleSchemaResponsePropertiesInner&gt;](SearchConsoleSchemaResponsePropertiesInner.md)
`queryLanguage` | string
`allowedFields` | Array&lt;string&gt;
`types` | Array&lt;string&gt;
`scopes` | Array&lt;string&gt;
`dimensions` | Array&lt;string&gt;
`filterOperators` | Array&lt;string&gt;
`aggregationTypes` | Array&lt;string&gt;
`dataStates` | Array&lt;string&gt;
`rules` | Array&lt;string&gt;
`examples` | [Array&lt;SearchConsoleSchemaResponseExamplesInner&gt;](SearchConsoleSchemaResponseExamplesInner.md)
`requestId` | string

## Example

```typescript
import type { SearchConsoleSchemaResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "provider": null,
  "docsUrl": null,
  "properties": null,
  "queryLanguage": null,
  "allowedFields": null,
  "types": null,
  "scopes": null,
  "dimensions": null,
  "filterOperators": null,
  "aggregationTypes": null,
  "dataStates": null,
  "rules": null,
  "examples": null,
  "requestId": null,
} satisfies SearchConsoleSchemaResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchConsoleSchemaResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


