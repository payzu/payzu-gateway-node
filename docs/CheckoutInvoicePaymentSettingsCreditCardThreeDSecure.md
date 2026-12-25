
# CheckoutInvoicePaymentSettingsCreditCardThreeDSecure

Disponibilidade e exigência do 3D Secure para a compra.

## Properties

Name | Type
------------ | -------------
`enabled` | boolean
`required` | boolean

## Example

```typescript
import type { CheckoutInvoicePaymentSettingsCreditCardThreeDSecure } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "enabled": null,
  "required": null,
} satisfies CheckoutInvoicePaymentSettingsCreditCardThreeDSecure

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoicePaymentSettingsCreditCardThreeDSecure
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


