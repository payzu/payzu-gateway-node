
# UpdatePaymentLinkRequest


## Properties

Name | Type
------------ | -------------
`name` | string
`description` | string
`amount` | number
`paymentMethods` | Array&lt;string&gt;
`paymentSettings` | [CreateInvoiceRequestPaymentSettings](CreateInvoiceRequestPaymentSettings.md)
`installments` | number
`boletoDueDays` | number
`maxPayments` | number
`externalReference` | string
`softDescriptor` | string
`expiresAt` | Date
`redirectUrl` | string
`checkout` | [CreatePaymentLinkRequestCheckout](CreatePaymentLinkRequestCheckout.md)
`discount` | [CreatePaymentLinkRequestDiscount](CreatePaymentLinkRequestDiscount.md)
`discounts` | [Array&lt;CreatePaymentLinkRequestDiscount&gt;](CreatePaymentLinkRequestDiscount.md)

## Example

```typescript
import type { UpdatePaymentLinkRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "description": null,
  "amount": null,
  "paymentMethods": null,
  "paymentSettings": null,
  "installments": null,
  "boletoDueDays": null,
  "maxPayments": null,
  "externalReference": null,
  "softDescriptor": null,
  "expiresAt": null,
  "redirectUrl": null,
  "checkout": null,
  "discount": null,
  "discounts": null,
} satisfies UpdatePaymentLinkRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdatePaymentLinkRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


