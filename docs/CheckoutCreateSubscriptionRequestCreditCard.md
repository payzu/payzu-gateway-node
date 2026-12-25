
# CheckoutCreateSubscriptionRequestCreditCard

Dados do cartão na adesão pelo checkout (card_token, three_d_secure e fraud_analysis).

## Properties

Name | Type
------------ | -------------
`cardToken` | string
`threeDSecure` | [PayInvoiceRequestThreeDSecure](PayInvoiceRequestThreeDSecure.md)
`fraudAnalysis` | [FraudAnalysisInput](FraudAnalysisInput.md)
`paymentToken` | string

## Example

```typescript
import type { CheckoutCreateSubscriptionRequestCreditCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cardToken": null,
  "threeDSecure": null,
  "fraudAnalysis": null,
  "paymentToken": null,
} satisfies CheckoutCreateSubscriptionRequestCreditCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutCreateSubscriptionRequestCreditCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


