
# CheckoutInvoiceRefund


## Properties

Name | Type
------------ | -------------
`id` | string
`origin` | string
`status` | string
`amount` | number
`currency` | string
`requestedAt` | string
`confirmedAt` | string

## Example

```typescript
import type { CheckoutInvoiceRefund } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "origin": null,
  "status": null,
  "amount": null,
  "currency": null,
  "requestedAt": null,
  "confirmedAt": null,
} satisfies CheckoutInvoiceRefund

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoiceRefund
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


