
# SearchSubscriptionsRequest


## Properties

Name | Type
------------ | -------------
`cursor` | string
`limit` | number
`createdFrom` | Date
`createdTo` | Date
`status` | string
`customerId` | string
`planId` | string
`code` | string
`query` | string
`nextFrom` | Date
`nextTo` | Date

## Example

```typescript
import type { SearchSubscriptionsRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cursor": null,
  "limit": null,
  "createdFrom": null,
  "createdTo": null,
  "status": null,
  "customerId": null,
  "planId": null,
  "code": null,
  "query": null,
  "nextFrom": null,
  "nextTo": null,
} satisfies SearchSubscriptionsRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchSubscriptionsRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


