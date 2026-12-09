
# SearchConsoleQueryResponse


## Properties

Name | Type
------------ | -------------
`projectId` | number
`property` | [SearchConsoleQueryResponseProperty](SearchConsoleQueryResponseProperty.md)
`query` | { [key: string]: any; }
`cached` | boolean
`fetchedAt` | Date
`responseAggregationType` | string
`metadata` | [SearchConsoleQueryResponseMetadata](SearchConsoleQueryResponseMetadata.md)
`columns` | [Array&lt;SearchConsoleQueryResponseColumnsInner&gt;](SearchConsoleQueryResponseColumnsInner.md)
`rows` | [Array&lt;SearchConsoleQueryResponseRowsInner&gt;](SearchConsoleQueryResponseRowsInner.md)
`rowCount` | number
`requestId` | string

## Example

```typescript
import type { SearchConsoleQueryResponse } from '@llmpulse/sdk'

// TODO: Update the object below with actual values
const example = {
  "projectId": null,
  "property": null,
  "query": null,
  "cached": null,
  "fetchedAt": null,
  "responseAggregationType": null,
  "metadata": null,
  "columns": null,
  "rows": null,
  "rowCount": null,
  "requestId": null,
} satisfies SearchConsoleQueryResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchConsoleQueryResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


