
# PaymentLinkPaymentSettings


## Properties

Name | Type
------------ | -------------
`acceptedMethods` | Array&lt;string&gt;
`creditCard` | [PaymentLinkPaymentSettingsCreditCard](PaymentLinkPaymentSettingsCreditCard.md)
`boleto` | [InvoicePaymentSettingsBoleto](InvoicePaymentSettingsBoleto.md)

## Example

```typescript
import type { PaymentLinkPaymentSettings } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "acceptedMethods": null,
  "creditCard": null,
  "boleto": null,
} satisfies PaymentLinkPaymentSettings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PaymentLinkPaymentSettings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


