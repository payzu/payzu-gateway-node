
# WebhookInvoice


## Properties

Name | Type
------------ | -------------
`id` | string
`externalReference` | string
`subscriptionId` | string
`status` | string
`url` | string
`description` | string
`createdAt` | Date
`updatedAt` | Date
`amounts` | [InvoiceAmounts](InvoiceAmounts.md)
`billing` | [WebhookInvoiceBilling](WebhookInvoiceBilling.md)
`items` | [Array&lt;WebhookInvoiceItem&gt;](WebhookInvoiceItem.md)
`paymentSettings` | [WebhookInvoicePaymentSettings](WebhookInvoicePaymentSettings.md)
`checkout` | [InvoiceCheckout](InvoiceCheckout.md)
`customer` | [WebhookInvoiceCustomer](WebhookInvoiceCustomer.md)
`subscription` | [InvoiceSubscription](InvoiceSubscription.md)
`paymentLink` | [WebhookInvoicePaymentLink](WebhookInvoicePaymentLink.md)
`payments` | [Array&lt;WebhookInvoicePayment&gt;](WebhookInvoicePayment.md)
`refunds` | [Array&lt;WebhookInvoiceRefund&gt;](WebhookInvoiceRefund.md)
`cancellation` | [WebhookInvoiceCancellation](WebhookInvoiceCancellation.md)
`chargeback` | [WebhookInvoiceChargeback](WebhookInvoiceChargeback.md)
`metadata` | object

## Example

```typescript
import type { WebhookInvoice } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "externalReference": null,
  "subscriptionId": null,
  "status": null,
  "url": null,
  "description": null,
  "createdAt": null,
  "updatedAt": null,
  "amounts": null,
  "billing": null,
  "items": null,
  "paymentSettings": null,
  "checkout": null,
  "customer": null,
  "subscription": null,
  "paymentLink": null,
  "payments": null,
  "refunds": null,
  "cancellation": null,
  "chargeback": null,
  "metadata": null,
} satisfies WebhookInvoice

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookInvoice
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


