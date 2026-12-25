
# CreateInvoiceRequest


## Properties

Name | Type
------------ | -------------
`customerId` | string
`customer` | [CreateInvoiceRequestCustomer](CreateInvoiceRequestCustomer.md)
`description` | string
`externalReference` | string
`currency` | string
`items` | [Array&lt;CreateInvoiceRequestItem&gt;](CreateInvoiceRequestItem.md)
`amount` | number
`totalDiscount` | number
`paymentMethods` | Array&lt;string&gt;
`paymentSettings` | [CreateInvoiceRequestPaymentSettings](CreateInvoiceRequestPaymentSettings.md)
`maxInstallments` | number
`boletoDueDays` | number
`dueAt` | Date
`expiresAt` | Date
`billing` | [CreateInvoiceRequestBilling](CreateInvoiceRequestBilling.md)
`payment` | [CreateInvoiceRequestPayment](CreateInvoiceRequestPayment.md)
`redirectUrl` | string
`cancelUrl` | string
`softDescriptor` | string
`metadata` | { [key: string]: string; }

## Example

```typescript
import type { CreateInvoiceRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "customerId": null,
  "customer": null,
  "description": null,
  "externalReference": null,
  "currency": null,
  "items": null,
  "amount": null,
  "totalDiscount": null,
  "paymentMethods": null,
  "paymentSettings": null,
  "maxInstallments": null,
  "boletoDueDays": null,
  "dueAt": null,
  "expiresAt": null,
  "billing": null,
  "payment": null,
  "redirectUrl": null,
  "cancelUrl": null,
  "softDescriptor": null,
  "metadata": null,
} satisfies CreateInvoiceRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateInvoiceRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


