
# WebhookInvoiceCustomer


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`email` | string
`document` | string
`documentType` | string

## Example

```typescript
import type { WebhookInvoiceCustomer } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "email": null,
  "document": null,
  "documentType": null,
} satisfies WebhookInvoiceCustomer

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookInvoiceCustomer
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


