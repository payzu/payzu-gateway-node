
# CreateSubscriptionRequest


## Properties

Name | Type
------------ | -------------
`planId` | string
`customerId` | string
`paymentMethod` | string
`cardId` | string
`cardToken` | string
`threeDSecure` | [PayInvoiceRequestThreeDSecure](PayInvoiceRequestThreeDSecure.md)
`fraudAnalysis` | [FraudAnalysisInput](FraudAnalysisInput.md)
`creditCard` | [CreateSubscriptionRequestCreditCard](CreateSubscriptionRequestCreditCard.md)
`code` | string
`chargeNow` | boolean
`metadata` | { [key: string]: string; }
`paymentToken` | string

## Example

```typescript
import type { CreateSubscriptionRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "planId": null,
  "customerId": null,
  "paymentMethod": null,
  "cardId": null,
  "cardToken": null,
  "threeDSecure": null,
  "fraudAnalysis": null,
  "creditCard": null,
  "code": null,
  "chargeNow": null,
  "metadata": null,
  "paymentToken": null,
} satisfies CreateSubscriptionRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateSubscriptionRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


