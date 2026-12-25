
# CheckoutPaymentStatus


## Properties

Name | Type
------------ | -------------
`id` | string
`invoiceId` | string
`status` | string
`method` | string
`amount` | number
`paidAt` | string
`expiresAt` | string
`failureCode` | string
`failureMessage` | string

## Example

```typescript
import type { CheckoutPaymentStatus } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "invoiceId": null,
  "status": null,
  "method": null,
  "amount": null,
  "paidAt": null,
  "expiresAt": null,
  "failureCode": null,
  "failureMessage": null,
} satisfies CheckoutPaymentStatus

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutPaymentStatus
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


