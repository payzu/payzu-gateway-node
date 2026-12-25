
# InvoicePaymentSettingsCreditCard


## Properties

Name | Type
------------ | -------------
`maxInstallments` | number
`threeDSecure` | [InvoicePaymentSettingsCreditCardThreeDSecure](InvoicePaymentSettingsCreditCardThreeDSecure.md)

## Example

```typescript
import type { InvoicePaymentSettingsCreditCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "maxInstallments": null,
  "threeDSecure": null,
} satisfies InvoicePaymentSettingsCreditCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as InvoicePaymentSettingsCreditCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


