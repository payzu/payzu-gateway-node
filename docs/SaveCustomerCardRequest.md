
# SaveCustomerCardRequest


## Properties

Name | Type
------------ | -------------
`cardToken` | string
`card` | [SaveCustomerCardRequestCard](SaveCustomerCardRequestCard.md)
`providerCardToken` | string
`lastDigits` | string
`bin` | string
`brand` | string
`expirationMonth` | number
`expirationYear` | number
`holderName` | string
`holderDocument` | string

## Example

```typescript
import type { SaveCustomerCardRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cardToken": null,
  "card": null,
  "providerCardToken": null,
  "lastDigits": null,
  "bin": null,
  "brand": null,
  "expirationMonth": null,
  "expirationYear": null,
  "holderName": null,
  "holderDocument": null,
} satisfies SaveCustomerCardRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SaveCustomerCardRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


