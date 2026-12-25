
# WebhookInvoiceItem


## Properties

Name | Type
------------ | -------------
`name` | string
`sku` | string
`quantity` | number
`unitPrice` | number

## Example

```typescript
import type { WebhookInvoiceItem } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "sku": null,
  "quantity": null,
  "unitPrice": null,
} satisfies WebhookInvoiceItem

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookInvoiceItem
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


