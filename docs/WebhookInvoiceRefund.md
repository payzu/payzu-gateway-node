
# WebhookInvoiceRefund


## Properties

Name | Type
------------ | -------------
`id` | string
`status` | string
`amount` | number
`requestedAt` | Date
`confirmedAt` | Date
`failedAt` | Date
`failure` | [WebhookInvoiceRefundFailure](WebhookInvoiceRefundFailure.md)

## Example

```typescript
import type { WebhookInvoiceRefund } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "status": null,
  "amount": null,
  "requestedAt": null,
  "confirmedAt": null,
  "failedAt": null,
  "failure": null,
} satisfies WebhookInvoiceRefund

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookInvoiceRefund
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


