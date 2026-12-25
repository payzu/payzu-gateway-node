
# CheckoutSubscriptionCard

Dados do cartão usado na operação.

## Properties

Name | Type
------------ | -------------
`id` | string
`lastDigits` | string
`expiration` | string
`holderName` | string

## Example

```typescript
import type { CheckoutSubscriptionCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "lastDigits": null,
  "expiration": null,
  "holderName": null,
} satisfies CheckoutSubscriptionCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutSubscriptionCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


