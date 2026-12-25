
# CheckoutPayInvoiceRequestCard


## Properties

Name | Type
------------ | -------------
`number` | string
`expiration` | string
`cvv` | string
`holderName` | string
`holderDocument` | string

## Example

```typescript
import type { CheckoutPayInvoiceRequestCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "number": null,
  "expiration": null,
  "cvv": null,
  "holderName": null,
  "holderDocument": null,
} satisfies CheckoutPayInvoiceRequestCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutPayInvoiceRequestCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


