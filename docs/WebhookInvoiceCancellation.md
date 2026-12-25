
# WebhookInvoiceCancellation


## Properties

Name | Type
------------ | -------------
`reason` | string
`note` | string

## Example

```typescript
import type { WebhookInvoiceCancellation } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "reason": null,
  "note": null,
} satisfies WebhookInvoiceCancellation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookInvoiceCancellation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


