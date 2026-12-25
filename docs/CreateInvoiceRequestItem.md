
# CreateInvoiceRequestItem


## Properties

Name | Type
------------ | -------------
`description` | string
`name` | string
`sku` | string
`amount` | number
`unitPrice` | number
`quantity` | number

## Example

```typescript
import type { CreateInvoiceRequestItem } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "description": null,
  "name": null,
  "sku": null,
  "amount": null,
  "unitPrice": null,
  "quantity": null,
} satisfies CreateInvoiceRequestItem

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateInvoiceRequestItem
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


