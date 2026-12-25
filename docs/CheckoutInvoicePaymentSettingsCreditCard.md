
# CheckoutInvoicePaymentSettingsCreditCard


## Properties

Name | Type
------------ | -------------
`maxInstallments` | number
`threeDSecure` | [CheckoutInvoicePaymentSettingsCreditCardThreeDSecure](CheckoutInvoicePaymentSettingsCreditCardThreeDSecure.md)

## Example

```typescript
import type { CheckoutInvoicePaymentSettingsCreditCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "maxInstallments": null,
  "threeDSecure": null,
} satisfies CheckoutInvoicePaymentSettingsCreditCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoicePaymentSettingsCreditCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


