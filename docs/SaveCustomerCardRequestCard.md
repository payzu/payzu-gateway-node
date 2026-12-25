
# SaveCustomerCardRequestCard

Dados do cartão, no lugar de card_token.

## Properties

Name | Type
------------ | -------------
`number` | string
`holderName` | string
`expirationMonth` | number
`expirationYear` | number
`holderDocument` | string

## Example

```typescript
import type { SaveCustomerCardRequestCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "number": null,
  "holderName": null,
  "expirationMonth": null,
  "expirationYear": null,
  "holderDocument": null,
} satisfies SaveCustomerCardRequestCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SaveCustomerCardRequestCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


