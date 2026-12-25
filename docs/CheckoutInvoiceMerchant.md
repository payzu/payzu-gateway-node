
# CheckoutInvoiceMerchant

Quem recebe o pagamento.

## Properties

Name | Type
------------ | -------------
`displayName` | string
`logoUrl` | string
`brandColor` | string
`siteUrl` | string
`support` | [CheckoutInvoiceMerchantSupport](CheckoutInvoiceMerchantSupport.md)

## Example

```typescript
import type { CheckoutInvoiceMerchant } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "displayName": null,
  "logoUrl": null,
  "brandColor": null,
  "siteUrl": null,
  "support": null,
} satisfies CheckoutInvoiceMerchant

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoiceMerchant
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


