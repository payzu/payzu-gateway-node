
# CheckoutInvoicePaymentSettings

Como a fatura pode ser paga.

## Properties

Name | Type
------------ | -------------
`acceptedMethods` | Array&lt;string&gt;
`creditCard` | [CheckoutInvoicePaymentSettingsCreditCard](CheckoutInvoicePaymentSettingsCreditCard.md)
`boleto` | [CreateInvoiceRequestPaymentSettingsBoleto](CreateInvoiceRequestPaymentSettingsBoleto.md)

## Example

```typescript
import type { CheckoutInvoicePaymentSettings } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "acceptedMethods": null,
  "creditCard": null,
  "boleto": null,
} satisfies CheckoutInvoicePaymentSettings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoicePaymentSettings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


