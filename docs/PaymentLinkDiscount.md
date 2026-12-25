
# PaymentLinkDiscount


## Properties

Name | Type
------------ | -------------
`paymentMethod` | string
`type` | string
`value` | number
`publicDescription` | string

## Example

```typescript
import type { PaymentLinkDiscount } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "paymentMethod": null,
  "type": null,
  "value": null,
  "publicDescription": null,
} satisfies PaymentLinkDiscount

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PaymentLinkDiscount
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


