
# CreateInvoiceRequestCustomer

Dados de quem paga, no lugar de customer_id.

## Properties

Name | Type
------------ | -------------
`name` | string
`email` | string
`phone` | string
`birthDate` | string
`document` | string
`address` | [CustomerAddressRequest](CustomerAddressRequest.md)
`metadata` | { [key: string]: string; }
`documentType` | string

## Example

```typescript
import type { CreateInvoiceRequestCustomer } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "email": null,
  "phone": null,
  "birthDate": null,
  "document": null,
  "address": null,
  "metadata": null,
  "documentType": null,
} satisfies CreateInvoiceRequestCustomer

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateInvoiceRequestCustomer
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


