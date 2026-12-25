
# SearchCustomersRequest


## Properties

Name | Type
------------ | -------------
`cursor` | string
`limit` | number
`createdFrom` | Date
`createdTo` | Date
`query` | string
`document` | string
`email` | string
`subscriptionStatus` | string
`planId` | string

## Example

```typescript
import type { SearchCustomersRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cursor": null,
  "limit": null,
  "createdFrom": null,
  "createdTo": null,
  "query": null,
  "document": null,
  "email": null,
  "subscriptionStatus": null,
  "planId": null,
} satisfies SearchCustomersRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchCustomersRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


