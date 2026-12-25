
# PayInvoiceRequest


## Properties

Name | Type
------------ | -------------
`method` | string
`installments` | number
`cardToken` | string
`savedCardId` | string
`saveCard` | boolean
`softDescriptor` | string
`threeDSecure` | [PayInvoiceRequestThreeDSecure](PayInvoiceRequestThreeDSecure.md)
`fraudAnalysis` | [FraudAnalysisInput](FraudAnalysisInput.md)
`creditCard` | [PayInvoiceRequestCreditCard](PayInvoiceRequestCreditCard.md)
`pix` | [PayInvoiceRequestPix](PayInvoiceRequestPix.md)
`paymentToken` | string
`providerCardToken` | string
`cvv` | string

## Example

```typescript
import type { PayInvoiceRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "method": null,
  "installments": null,
  "cardToken": null,
  "savedCardId": null,
  "saveCard": null,
  "softDescriptor": null,
  "threeDSecure": null,
  "fraudAnalysis": null,
  "creditCard": null,
  "pix": null,
  "paymentToken": null,
  "providerCardToken": null,
  "cvv": null,
} satisfies PayInvoiceRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PayInvoiceRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


