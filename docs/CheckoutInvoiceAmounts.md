
# CheckoutInvoiceAmounts

Valores da fatura, em centavos.

## Properties

Name | Type
------------ | -------------
`subtotal` | number
`discount` | number
`total` | number
`paid` | number
`refunded` | number

## Example

```typescript
import type { CheckoutInvoiceAmounts } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "subtotal": null,
  "discount": null,
  "total": null,
  "paid": null,
  "refunded": null,
} satisfies CheckoutInvoiceAmounts

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoiceAmounts
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


