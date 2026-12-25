
# CheckoutSubscriptionPlanDiscount


## Properties

Name | Type
------------ | -------------
`type` | string
`value` | number
`cycles` | number
`status` | string
`internalDescription` | string
`publicDescription` | string

## Example

```typescript
import type { CheckoutSubscriptionPlanDiscount } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "value": null,
  "cycles": null,
  "status": null,
  "internalDescription": null,
  "publicDescription": null,
} satisfies CheckoutSubscriptionPlanDiscount

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutSubscriptionPlanDiscount
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


