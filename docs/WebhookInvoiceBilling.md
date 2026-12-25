
# WebhookInvoiceBilling


## Properties

Name | Type
------------ | -------------
`cycleNumber` | number
`dueAt` | Date
`expiresAt` | Date
`paidAt` | Date
`canceledAt` | Date
`refundedAt` | Date
`chargedbackAt` | Date

## Example

```typescript
import type { WebhookInvoiceBilling } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cycleNumber": null,
  "dueAt": null,
  "expiresAt": null,
  "paidAt": null,
  "canceledAt": null,
  "refundedAt": null,
  "chargedbackAt": null,
} satisfies WebhookInvoiceBilling

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookInvoiceBilling
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


