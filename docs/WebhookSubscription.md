
# WebhookSubscription


## Properties

Name | Type
------------ | -------------
`id` | string
`code` | string
`status` | string
`name` | string
`amount` | number
`recurrence` | string
`paymentMethod` | string
`createdAt` | Date
`updatedAt` | Date
`creditCard` | [WebhookSubscriptionCreditCard](WebhookSubscriptionCreditCard.md)
`billing` | [WebhookSubscriptionBilling](WebhookSubscriptionBilling.md)
`grace` | [WebhookSubscriptionGrace](WebhookSubscriptionGrace.md)
`cancellation` | [WebhookSubscriptionCancellation](WebhookSubscriptionCancellation.md)
`previousCancellations` | [Array&lt;WebhookSubscriptionPreviousCancellation&gt;](WebhookSubscriptionPreviousCancellation.md)
`customer` | [WebhookInvoiceCustomer](WebhookInvoiceCustomer.md)
`plan` | [WebhookInvoicePaymentLink](WebhookInvoicePaymentLink.md)
`discount` | [CreatedSubscriptionDiscount](CreatedSubscriptionDiscount.md)
`metadata` | object

## Example

```typescript
import type { WebhookSubscription } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "code": null,
  "status": null,
  "name": null,
  "amount": null,
  "recurrence": null,
  "paymentMethod": null,
  "createdAt": null,
  "updatedAt": null,
  "creditCard": null,
  "billing": null,
  "grace": null,
  "cancellation": null,
  "previousCancellations": null,
  "customer": null,
  "plan": null,
  "discount": null,
  "metadata": null,
} satisfies WebhookSubscription

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookSubscription
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


