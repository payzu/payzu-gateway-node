
# PayInvoiceRequestCreditCard

Cartão da tentativa. Depois de Success, envie authentication_id e authenticated_card_id juntos. Pague à vista em reais, sem card_token, saved_card_id, save_card ou three_d_secure.

## Properties

Name | Type
------------ | -------------
`cardToken` | string
`savedCardId` | string
`saveCard` | boolean
`installments` | number
`softDescriptor` | string
`threeDSecure` | [PayInvoiceRequestThreeDSecure](PayInvoiceRequestThreeDSecure.md)
`fraudAnalysis` | [FraudAnalysisInput](FraudAnalysisInput.md)
`authenticationId` | string
`authenticatedCardId` | string
`paymentToken` | string
`providerCardToken` | string
`cvv` | string

## Example

```typescript
import type { PayInvoiceRequestCreditCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cardToken": null,
  "savedCardId": null,
  "saveCard": null,
  "installments": null,
  "softDescriptor": null,
  "threeDSecure": null,
  "fraudAnalysis": null,
  "authenticationId": null,
  "authenticatedCardId": null,
  "paymentToken": null,
  "providerCardToken": null,
  "cvv": null,
} satisfies PayInvoiceRequestCreditCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PayInvoiceRequestCreditCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


