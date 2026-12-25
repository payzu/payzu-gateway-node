
# CreateInvoiceRequestBilling

Prazos da fatura.

## Properties

Name | Type
------------ | -------------
`dueAt` | Date
`expiresAt` | Date

## Example

```typescript
import type { CreateInvoiceRequestBilling } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "dueAt": null,
  "expiresAt": null,
} satisfies CreateInvoiceRequestBilling

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateInvoiceRequestBilling
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


