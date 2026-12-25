
# CheckoutPlanPaymentSettings

Como as assinaturas do plano podem ser pagas.

## Properties

Name | Type
------------ | -------------
`acceptedMethods` | Array&lt;string&gt;

## Example

```typescript
import type { CheckoutPlanPaymentSettings } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "acceptedMethods": null,
} satisfies CheckoutPlanPaymentSettings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutPlanPaymentSettings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


