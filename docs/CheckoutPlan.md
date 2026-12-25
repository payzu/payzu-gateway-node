
# CheckoutPlan


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`amount` | number
`recurrence` | string
`paymentSettings` | [CheckoutPlanPaymentSettings](CheckoutPlanPaymentSettings.md)
`checkout` | [CheckoutPlanCheckout](CheckoutPlanCheckout.md)
`merchant` | [CheckoutInvoiceMerchant](CheckoutInvoiceMerchant.md)
`discount` | [CheckoutPlanDiscount](CheckoutPlanDiscount.md)

## Example

```typescript
import type { CheckoutPlan } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "amount": null,
  "recurrence": null,
  "paymentSettings": null,
  "checkout": null,
  "merchant": null,
  "discount": null,
} satisfies CheckoutPlan

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutPlan
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


