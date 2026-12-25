
# CheckoutInvoicePaymentPix

Dados do Pix; só vem no pagamento com Pix.

## Properties

Name | Type
------------ | -------------
`qrCodeText` | string
`qrCodeUrl` | string
`expiresAt` | string
`endToEndId` | string
`qrCode` | string
`copyPaste` | string

## Example

```typescript
import type { CheckoutInvoicePaymentPix } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "qrCodeText": null,
  "qrCodeUrl": null,
  "expiresAt": null,
  "endToEndId": null,
  "qrCode": null,
  "copyPaste": null,
} satisfies CheckoutInvoicePaymentPix

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoicePaymentPix
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


