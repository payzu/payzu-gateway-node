
# WebhookInvoicePaymentPix

Dados do Pix; nulo no cartão.

## Properties

Name | Type
------------ | -------------
`qrCodeText` | string
`expiresAt` | Date
`endToEndId` | string
`payer` | [WebhookInvoicePaymentPixPayer](WebhookInvoicePaymentPixPayer.md)

## Example

```typescript
import type { WebhookInvoicePaymentPix } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "qrCodeText": null,
  "expiresAt": null,
  "endToEndId": null,
  "payer": null,
} satisfies WebhookInvoicePaymentPix

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookInvoicePaymentPix
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


