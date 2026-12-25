
# CheckoutInvoicePaymentCurrencyConversion


## Properties

Name | Type
------------ | -------------
`rate` | string
`originalAmount` | number
`convertedAmount` | number
`targetCurrency` | string

## Example

```typescript
import type { CheckoutInvoicePaymentCurrencyConversion } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "rate": null,
  "originalAmount": null,
  "convertedAmount": null,
  "targetCurrency": null,
} satisfies CheckoutInvoicePaymentCurrencyConversion

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoicePaymentCurrencyConversion
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


