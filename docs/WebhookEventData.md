
# WebhookEventData


## Properties

Name | Type
------------ | -------------
`invoice` | [WebhookInvoice](WebhookInvoice.md)
`amount` | number
`status` | string
`paymentId` | string
`failureCode` | string
`refundId` | string
`reason` | string
`method` | string
`subscription` | [WebhookSubscription](WebhookSubscription.md)
`dispute` | [WebhookDispute](WebhookDispute.md)
`disputeId` | string
`action` | string
`paymentLinkId` | string
`endpointId` | string

## Example

```typescript
import type { WebhookEventData } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "invoice": null,
  "amount": null,
  "status": null,
  "paymentId": null,
  "failureCode": null,
  "refundId": null,
  "reason": null,
  "method": null,
  "subscription": null,
  "dispute": null,
  "disputeId": null,
  "action": null,
  "paymentLinkId": null,
  "endpointId": null,
} satisfies WebhookEventData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookEventData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


