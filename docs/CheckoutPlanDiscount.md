
# CheckoutPlanDiscount


## Properties

Name | Type
------------ | -------------
`type` | string
`value` | number
`cycles` | number
`publicDescription` | string

## Example

```typescript
import type { CheckoutPlanDiscount } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "value": null,
  "cycles": null,
  "publicDescription": null,
} satisfies CheckoutPlanDiscount

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutPlanDiscount
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


