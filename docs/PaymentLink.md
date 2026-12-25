
# PaymentLink


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`amount` | number
`status` | string
`url` | string
`paymentMethods` | Array&lt;string&gt;
`paymentSettings` | [PaymentLinkPaymentSettings](PaymentLinkPaymentSettings.md)
`installments` | number
`boletoDueDays` | number
`maxPayments` | number
`paidCount` | number
`pendingCount` | number
`usage` | [PaymentLinkUsage](PaymentLinkUsage.md)
`externalReference` | string
`softDescriptor` | string
`expiresAt` | string
`paidAt` | string
`canceledAt` | string
`canceledNote` | string
`cancellation` | [PaymentLinkCancellation](PaymentLinkCancellation.md)
`redirectUrl` | string
`checkout` | [PaymentLinkCheckout](PaymentLinkCheckout.md)
`discount` | [PaymentLinkDiscount](PaymentLinkDiscount.md)
`discounts` | [Array&lt;PaymentLinkDiscount&gt;](PaymentLinkDiscount.md)
`createdAt` | string
`updatedAt` | string

## Example

```typescript
import type { PaymentLink } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "amount": null,
  "status": null,
  "url": null,
  "paymentMethods": null,
  "paymentSettings": null,
  "installments": null,
  "boletoDueDays": null,
  "maxPayments": null,
  "paidCount": null,
  "pendingCount": null,
  "usage": null,
  "externalReference": null,
  "softDescriptor": null,
  "expiresAt": null,
  "paidAt": null,
  "canceledAt": null,
  "canceledNote": null,
  "cancellation": null,
  "redirectUrl": null,
  "checkout": null,
  "discount": null,
  "discounts": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies PaymentLink

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PaymentLink
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


