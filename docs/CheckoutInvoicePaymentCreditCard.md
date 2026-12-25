
# CheckoutInvoicePaymentCreditCard

Dados do cartão; só vem no pagamento com cartão.

## Properties

Name | Type
------------ | -------------
`installments` | number
`authorizationCode` | string
`softDescriptor` | string
`card` | [CheckoutInvoicePaymentCard](CheckoutInvoicePaymentCard.md)

## Example

```typescript
import type { CheckoutInvoicePaymentCreditCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "installments": null,
  "authorizationCode": null,
  "softDescriptor": null,
  "card": null,
} satisfies CheckoutInvoicePaymentCreditCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoicePaymentCreditCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


