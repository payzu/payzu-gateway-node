
# WebhookDispute


## Properties

Name | Type
------------ | -------------
`id` | string
`invoice` | [WebhookDisputeInvoice](WebhookDisputeInvoice.md)
`status` | string
`amount` | number
`issuedAt` | Date
`defenseDeadline` | string
`createdAt` | Date
`updatedAt` | Date
`dispute` | [WebhookDisputeDetail](WebhookDisputeDetail.md)
`response` | [WebhookDisputeResponse](WebhookDisputeResponse.md)

## Example

```typescript
import type { WebhookDispute } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "invoice": null,
  "status": null,
  "amount": null,
  "issuedAt": null,
  "defenseDeadline": null,
  "createdAt": null,
  "updatedAt": null,
  "dispute": null,
  "response": null,
} satisfies WebhookDispute

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookDispute
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


