
# CheckoutInvoiceBranding

Dados da conta para montar a página de pagamento.

## Properties

Name | Type
------------ | -------------
`displayName` | string
`logoUrl` | string
`brandColor` | string
`siteUrl` | string
`support` | [CheckoutInvoiceMerchantSupport](CheckoutInvoiceMerchantSupport.md)
`tokenizationPublicKey` | string
`threeDSecureEnabled` | boolean
`threeDSecureRequired` | boolean
`antifraudEnabled` | boolean
`antifraudRequired` | boolean

## Example

```typescript
import type { CheckoutInvoiceBranding } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "displayName": null,
  "logoUrl": null,
  "brandColor": null,
  "siteUrl": null,
  "support": null,
  "tokenizationPublicKey": null,
  "threeDSecureEnabled": null,
  "threeDSecureRequired": null,
  "antifraudEnabled": null,
  "antifraudRequired": null,
} satisfies CheckoutInvoiceBranding

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoiceBranding
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


