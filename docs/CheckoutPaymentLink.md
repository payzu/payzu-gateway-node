
# CheckoutPaymentLink


## Properties

Name | Type
------------ | -------------
`id` | string
`status` | string
`name` | string
`description` | string
`amount` | number
`expiresAt` | string
`available` | boolean
`paidInvoiceId` | string
`boletoDueDays` | number
`paymentSettings` | [CheckoutPaymentLinkPaymentSettings](CheckoutPaymentLinkPaymentSettings.md)
`checkout` | [CheckoutPaymentLinkCheckout](CheckoutPaymentLinkCheckout.md)
`merchant` | [CheckoutInvoiceMerchant](CheckoutInvoiceMerchant.md)
`branding` | [CheckoutInvoiceBranding](CheckoutInvoiceBranding.md)
`discount` | [CheckoutPaymentLinkDiscount](CheckoutPaymentLinkDiscount.md)

## Example

```typescript
import type { CheckoutPaymentLink } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "status": null,
  "name": null,
  "description": null,
  "amount": null,
  "expiresAt": null,
  "available": null,
  "paidInvoiceId": null,
  "boletoDueDays": null,
  "paymentSettings": null,
  "checkout": null,
  "merchant": null,
  "branding": null,
  "discount": null,
} satisfies CheckoutPaymentLink

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutPaymentLink
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


