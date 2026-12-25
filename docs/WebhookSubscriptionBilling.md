
# WebhookSubscriptionBilling


## Properties

Name | Type
------------ | -------------
`anchorAt` | Date
`nextAt` | Date
`canceledAt` | Date
`renewalFailures` | number

## Example

```typescript
import type { WebhookSubscriptionBilling } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "anchorAt": null,
  "nextAt": null,
  "canceledAt": null,
  "renewalFailures": null,
} satisfies WebhookSubscriptionBilling

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookSubscriptionBilling
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


