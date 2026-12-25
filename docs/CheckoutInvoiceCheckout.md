
# CheckoutInvoiceCheckout

Para onde a página da fatura leva o cliente.

## Properties

Name | Type
------------ | -------------
`redirectUrl` | string
`cancelUrl` | string

## Example

```typescript
import type { CheckoutInvoiceCheckout } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "redirectUrl": null,
  "cancelUrl": null,
} satisfies CheckoutInvoiceCheckout

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoiceCheckout
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


