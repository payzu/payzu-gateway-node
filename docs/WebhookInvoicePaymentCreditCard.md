
# WebhookInvoicePaymentCreditCard

Dados do cartão; nulo no Pix.

## Properties

Name | Type
------------ | -------------
`installments` | number
`authorizationCode` | string
`card` | [WebhookSubscriptionCard](WebhookSubscriptionCard.md)

## Example

```typescript
import type { WebhookInvoicePaymentCreditCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "installments": null,
  "authorizationCode": null,
  "card": null,
} satisfies WebhookInvoicePaymentCreditCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookInvoicePaymentCreditCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


