
# WebhookDelivery


## Properties

Name | Type
------------ | -------------
`id` | string
`endpointId` | string
`eventId` | string
`eventType` | string
`event` | [WebhookDeliveryEvent](WebhookDeliveryEvent.md)
`status` | string
`attempts` | [WebhookDeliveryAttempts](WebhookDeliveryAttempts.md)
`nextAttemptAt` | string
`lastAttemptAt` | string
`lastStatusCode` | number
`lastError` | string
`deliveredAt` | string
`createdAt` | string
`updatedAt` | string

## Example

```typescript
import type { WebhookDelivery } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "endpointId": null,
  "eventId": null,
  "eventType": null,
  "event": null,
  "status": null,
  "attempts": null,
  "nextAttemptAt": null,
  "lastAttemptAt": null,
  "lastStatusCode": null,
  "lastError": null,
  "deliveredAt": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies WebhookDelivery

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookDelivery
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


