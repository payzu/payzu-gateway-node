
# CreateSubscriptionRequestCreditCard

Cartão da assinatura.

## Properties

Name | Type
------------ | -------------
`cardId` | string
`threeDSecure` | [PayInvoiceRequestThreeDSecure](PayInvoiceRequestThreeDSecure.md)
`fraudAnalysis` | [FraudAnalysisInput](FraudAnalysisInput.md)
`paymentToken` | string

## Example

```typescript
import type { CreateSubscriptionRequestCreditCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cardId": null,
  "threeDSecure": null,
  "fraudAnalysis": null,
  "paymentToken": null,
} satisfies CreateSubscriptionRequestCreditCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateSubscriptionRequestCreditCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


