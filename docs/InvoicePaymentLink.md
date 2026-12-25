
# InvoicePaymentLink


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`discount` | [PaymentLinkDiscount](PaymentLinkDiscount.md)

## Example

```typescript
import type { InvoicePaymentLink } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "discount": null,
} satisfies InvoicePaymentLink

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as InvoicePaymentLink
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


