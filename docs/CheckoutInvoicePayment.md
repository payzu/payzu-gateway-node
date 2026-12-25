
# CheckoutInvoicePayment


## Properties

Name | Type
------------ | -------------
`id` | string
`invoiceId` | string
`customerId` | string
`chargeId` | string
`amount` | number
`currency` | string
`currencyConversion` | [CheckoutInvoicePaymentCurrencyConversion](CheckoutInvoicePaymentCurrencyConversion.md)
`fraudAnalysis` | [CheckoutInvoicePaymentFraudAnalysis](CheckoutInvoicePaymentFraudAnalysis.md)
`status` | string
`method` | string
`installments` | number
`cardBrand` | string
`savedCardId` | string
`expiresAt` | string
`paidAt` | string
`failedAt` | string
`canceledAt` | string
`failureCode` | string
`failureMessage` | string
`failure` | [CheckoutInvoicePaymentFailure](CheckoutInvoicePaymentFailure.md)
`pix` | [CheckoutInvoicePaymentPix](CheckoutInvoicePaymentPix.md)
`creditCard` | [CheckoutInvoicePaymentCreditCard](CheckoutInvoicePaymentCreditCard.md)
`boleto` | [CheckoutInvoicePaymentBoleto](CheckoutInvoicePaymentBoleto.md)
`createdAt` | string
`updatedAt` | string

## Example

```typescript
import type { CheckoutInvoicePayment } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "invoiceId": null,
  "customerId": null,
  "chargeId": null,
  "amount": null,
  "currency": null,
  "currencyConversion": null,
  "fraudAnalysis": null,
  "status": null,
  "method": null,
  "installments": null,
  "cardBrand": null,
  "savedCardId": null,
  "expiresAt": null,
  "paidAt": null,
  "failedAt": null,
  "canceledAt": null,
  "failureCode": null,
  "failureMessage": null,
  "failure": null,
  "pix": null,
  "creditCard": null,
  "boleto": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies CheckoutInvoicePayment

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutInvoicePayment
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


