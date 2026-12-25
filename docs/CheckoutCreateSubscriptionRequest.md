
# CheckoutCreateSubscriptionRequest


## Properties

Name | Type
------------ | -------------
`planId` | string
`paymentMethod` | string
`cardToken` | string
`threeDSecure` | [PayInvoiceRequestThreeDSecure](PayInvoiceRequestThreeDSecure.md)
`fraudAnalysis` | [FraudAnalysisInput](FraudAnalysisInput.md)
`creditCard` | [CheckoutCreateSubscriptionRequestCreditCard](CheckoutCreateSubscriptionRequestCreditCard.md)
`customer` | [CreateInvoiceRequestCustomer](CreateInvoiceRequestCustomer.md)
`paymentToken` | string

## Example

```typescript
import type { CheckoutCreateSubscriptionRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "planId": null,
  "paymentMethod": null,
  "cardToken": null,
  "threeDSecure": null,
  "fraudAnalysis": null,
  "creditCard": null,
  "customer": null,
  "paymentToken": null,
} satisfies CheckoutCreateSubscriptionRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutCreateSubscriptionRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


