
# SearchInvoicesRequest


## Properties

Name | Type
------------ | -------------
`cursor` | string
`limit` | number
`createdFrom` | Date
`createdTo` | Date
`status` | string
`paymentMethod` | string
`customerId` | string
`subscriptionId` | string
`paymentLinkId` | string
`externalReference` | string
`dueFrom` | Date
`dueTo` | Date
`paidFrom` | Date
`paidTo` | Date
`updatedFrom` | Date
`updatedTo` | Date
`query` | string

## Example

```typescript
import type { SearchInvoicesRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cursor": null,
  "limit": null,
  "createdFrom": null,
  "createdTo": null,
  "status": null,
  "paymentMethod": null,
  "customerId": null,
  "subscriptionId": null,
  "paymentLinkId": null,
  "externalReference": null,
  "dueFrom": null,
  "dueTo": null,
  "paidFrom": null,
  "paidTo": null,
  "updatedFrom": null,
  "updatedTo": null,
  "query": null,
} satisfies SearchInvoicesRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchInvoicesRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


