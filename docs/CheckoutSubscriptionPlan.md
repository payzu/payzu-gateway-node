
# CheckoutSubscriptionPlan


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`amount` | number
`status` | string
`recurrence` | string
`paymentSettings` | [CheckoutPlanPaymentSettings](CheckoutPlanPaymentSettings.md)
`softDescriptor` | string
`checkout` | [CheckoutPlanCheckout](CheckoutPlanCheckout.md)
`discount` | [CheckoutSubscriptionPlanDiscount](CheckoutSubscriptionPlanDiscount.md)
`createdAt` | string

## Example

```typescript
import type { CheckoutSubscriptionPlan } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "amount": null,
  "status": null,
  "recurrence": null,
  "paymentSettings": null,
  "softDescriptor": null,
  "checkout": null,
  "discount": null,
  "createdAt": null,
} satisfies CheckoutSubscriptionPlan

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutSubscriptionPlan
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


