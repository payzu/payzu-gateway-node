
# WebhookSubscriptionPreviousCancellation


## Properties

Name | Type
------------ | -------------
`canceledAt` | Date
`reason` | string
`note` | string
`reactivatedAt` | Date

## Example

```typescript
import type { WebhookSubscriptionPreviousCancellation } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "canceledAt": null,
  "reason": null,
  "note": null,
  "reactivatedAt": null,
} satisfies WebhookSubscriptionPreviousCancellation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookSubscriptionPreviousCancellation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


