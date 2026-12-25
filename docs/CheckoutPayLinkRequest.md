
# CheckoutPayLinkRequest


## Properties

Name | Type
------------ | -------------
`method` | string
`installments` | number
`cardToken` | string
`customer` | [CreateInvoiceRequestCustomer](CreateInvoiceRequestCustomer.md)
`address` | [CustomerAddressRequest](CustomerAddressRequest.md)
`threeDSecure` | [PayInvoiceRequestThreeDSecure](PayInvoiceRequestThreeDSecure.md)
`fraudAnalysis` | [FraudAnalysisInput](FraudAnalysisInput.md)
`paymentToken` | string

## Example

```typescript
import type { CheckoutPayLinkRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "method": null,
  "installments": null,
  "cardToken": null,
  "customer": null,
  "address": null,
  "threeDSecure": null,
  "fraudAnalysis": null,
  "paymentToken": null,
} satisfies CheckoutPayLinkRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutPayLinkRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


