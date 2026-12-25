
# WebhookInvoicePayment


## Properties

Name | Type
------------ | -------------
`id` | string
`status` | string
`method` | string
`amount` | number
`createdAt` | Date
`paidAt` | Date
`failedAt` | Date
`failure` | [WebhookInvoicePaymentFailure](WebhookInvoicePaymentFailure.md)
`creditCard` | [WebhookInvoicePaymentCreditCard](WebhookInvoicePaymentCreditCard.md)
`pix` | [WebhookInvoicePaymentPix](WebhookInvoicePaymentPix.md)

## Example

```typescript
import type { WebhookInvoicePayment } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "status": null,
  "method": null,
  "amount": null,
  "createdAt": null,
  "paidAt": null,
  "failedAt": null,
  "failure": null,
  "creditCard": null,
  "pix": null,
} satisfies WebhookInvoicePayment

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookInvoicePayment
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


