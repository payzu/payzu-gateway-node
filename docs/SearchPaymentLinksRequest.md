
# SearchPaymentLinksRequest


## Properties

Name | Type
------------ | -------------
`cursor` | string
`limit` | number
`status` | string
`query` | string
`externalReference` | string

## Example

```typescript
import type { SearchPaymentLinksRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cursor": null,
  "limit": null,
  "status": null,
  "query": null,
  "externalReference": null,
} satisfies SearchPaymentLinksRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchPaymentLinksRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


