
# CheckoutInvoiceBilling

Prazos e datas da fatura.

## Properties

Name | Type
------------ | -------------
`cycleNumber` | number
`dueAt` | string
`expiresAt` | string
`paidAt` | string
`canceledAt` | string
`refundedAt` | string
`chargedbackAt` | string
`disputeAlertedAt` | string

## Example

```typescript
import type { CheckoutInvoiceBilling } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cycleNumber": null,
  "dueAt": null,
  "expiresAt": null,
  "paidAt": null,
  "canceledAt": null,
  "refundedAt": null,
  "chargedbackAt": null,
  "disputeAlertedAt": null,
} satisfies CheckoutInvoiceBilling

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoiceBilling
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


