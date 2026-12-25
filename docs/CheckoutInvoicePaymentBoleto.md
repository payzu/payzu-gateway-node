
# CheckoutInvoicePaymentBoleto

Dados do boleto; só vem no pagamento com boleto.

## Properties

Name | Type
------------ | -------------
`url` | string
`digitableLine` | string
`barcode` | string

## Example

```typescript
import type { CheckoutInvoicePaymentBoleto } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "url": null,
  "digitableLine": null,
  "barcode": null,
} satisfies CheckoutInvoicePaymentBoleto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoicePaymentBoleto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


