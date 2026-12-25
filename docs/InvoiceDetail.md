
# InvoiceDetail


## Properties

Name | Type
------------ | -------------
`id` | string
`subscriptionId` | string
`customerId` | string
`paymentLinkId` | string
`status` | string
`url` | string
`description` | string
`externalReference` | string
`currency` | string
`originalAmount` | number
`totalDiscount` | number
`amount` | number
`amounts` | [InvoiceAmounts](InvoiceAmounts.md)
`billing` | [InvoiceBilling](InvoiceBilling.md)
`items` | [Array&lt;InvoiceItem&gt;](InvoiceItem.md)
`paymentMethods` | Array&lt;string&gt;
`maxInstallments` | number
`paymentSettings` | [InvoicePaymentSettings](InvoicePaymentSettings.md)
`checkout` | [InvoiceCheckout](InvoiceCheckout.md)
`customer` | [InvoiceCustomer](InvoiceCustomer.md)
`subscription` | [InvoiceSubscription](InvoiceSubscription.md)
`paymentLink` | [InvoicePaymentLink](InvoicePaymentLink.md)
`boletoDueDays` | number
`cycleNumber` | number
`dueAt` | string
`expiresAt` | string
`redirectUrl` | string
`cancelUrl` | string
`softDescriptor` | string
`metadata` | { [key: string]: string; }
`paidAt` | string
`canceledReason` | string
`canceledNote` | string
`closedAt` | string
`shortCode` | string
`payments` | [Array&lt;InvoicePaymentResult&gt;](InvoicePaymentResult.md)
`refunds` | [Array&lt;InvoiceRefund&gt;](InvoiceRefund.md)
`createdAt` | string
`updatedAt` | string

## Example

```typescript
import type { InvoiceDetail } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "subscriptionId": null,
  "customerId": null,
  "paymentLinkId": null,
  "status": null,
  "url": null,
  "description": null,
  "externalReference": null,
  "currency": null,
  "originalAmount": null,
  "totalDiscount": null,
  "amount": null,
  "amounts": null,
  "billing": null,
  "items": null,
  "paymentMethods": null,
  "maxInstallments": null,
  "paymentSettings": null,
  "checkout": null,
  "customer": null,
  "subscription": null,
  "paymentLink": null,
  "boletoDueDays": null,
  "cycleNumber": null,
  "dueAt": null,
  "expiresAt": null,
  "redirectUrl": null,
  "cancelUrl": null,
  "softDescriptor": null,
  "metadata": null,
  "paidAt": null,
  "canceledReason": null,
  "canceledNote": null,
  "closedAt": null,
  "shortCode": null,
  "payments": null,
  "refunds": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies InvoiceDetail

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as InvoiceDetail
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


