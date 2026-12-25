
# CreatedSubscription


## Properties

Name | Type
------------ | -------------
`id` | string
`code` | string
`planId` | string
`customerId` | string
`cardId` | string
`status` | string
`paymentMethod` | string
`billingMode` | string
`recurrenceMode` | string
`name` | string
`amount` | number
`recurrence` | string
`recurrenceEndDate` | string
`paymentMethods` | Array&lt;string&gt;
`softDescriptor` | string
`billingAnchorAt` | string
`nextBillingAt` | string
`billing` | [CreatedSubscriptionBilling](CreatedSubscriptionBilling.md)
`grace` | [CreatedSubscriptionGrace](CreatedSubscriptionGrace.md)
`cancellation` | [CreatedSubscriptionCancellation](CreatedSubscriptionCancellation.md)
`creditCard` | [CreatedSubscriptionCreditCard](CreatedSubscriptionCreditCard.md)
`customer` | [CreatedSubscriptionCustomer](CreatedSubscriptionCustomer.md)
`plan` | [CreatedSubscriptionPlan](CreatedSubscriptionPlan.md)
`consecutiveRenewalFailures` | number
`graceStartedAt` | string
`graceEndsAt` | string
`canceledAt` | string
`canceledBy` | string
`canceledNote` | string
`discount` | [CreatedSubscriptionDiscount](CreatedSubscriptionDiscount.md)
`metadata` | { [key: string]: string; }
`createdAt` | string
`updatedAt` | string
`initialInvoiceId` | string
`invoice` | [InvoiceDetail](InvoiceDetail.md)

## Example

```typescript
import type { CreatedSubscription } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "code": null,
  "planId": null,
  "customerId": null,
  "cardId": null,
  "status": null,
  "paymentMethod": null,
  "billingMode": null,
  "recurrenceMode": null,
  "name": null,
  "amount": null,
  "recurrence": null,
  "recurrenceEndDate": null,
  "paymentMethods": null,
  "softDescriptor": null,
  "billingAnchorAt": null,
  "nextBillingAt": null,
  "billing": null,
  "grace": null,
  "cancellation": null,
  "creditCard": null,
  "customer": null,
  "plan": null,
  "consecutiveRenewalFailures": null,
  "graceStartedAt": null,
  "graceEndsAt": null,
  "canceledAt": null,
  "canceledBy": null,
  "canceledNote": null,
  "discount": null,
  "metadata": null,
  "createdAt": null,
  "updatedAt": null,
  "initialInvoiceId": null,
  "invoice": null,
} satisfies CreatedSubscription

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreatedSubscription
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


