
# PayInvoiceRequestThreeDSecure

Dados recebidos em Success após o banco autenticar o comprador.

## Properties

Name | Type
------------ | -------------
`cavv` | string
`xid` | string
`eci` | string
`version` | string
`referenceId` | string

## Example

```typescript
import type { PayInvoiceRequestThreeDSecure } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cavv": null,
  "xid": null,
  "eci": null,
  "version": null,
  "referenceId": null,
} satisfies PayInvoiceRequestThreeDSecure

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PayInvoiceRequestThreeDSecure
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


