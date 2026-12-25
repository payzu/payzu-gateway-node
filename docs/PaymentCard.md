
# PaymentCard


## Properties

Name | Type
------------ | -------------
`brand` | string
`lastDigits` | string

## Example

```typescript
import type { PaymentCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "brand": null,
  "lastDigits": null,
} satisfies PaymentCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PaymentCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


