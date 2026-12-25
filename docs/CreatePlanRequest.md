
# CreatePlanRequest


## Properties

Name | Type
------------ | -------------
`name` | string
`description` | string
`amount` | number
`recurrence` | string
`paymentMethods` | Array&lt;string&gt;
`paymentSettings` | [CreatePlanRequestPaymentSettings](CreatePlanRequestPaymentSettings.md)
`softDescriptor` | string
`settings` | [CreatePlanRequestSettings](CreatePlanRequestSettings.md)
`checkout` | [CreatePlanRequestSettings](CreatePlanRequestSettings.md)
`discount` | [CreatePlanRequestDiscount](CreatePlanRequestDiscount.md)
`metadata` | { [key: string]: string; }

## Example

```typescript
import type { CreatePlanRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "description": null,
  "amount": null,
  "recurrence": null,
  "paymentMethods": null,
  "paymentSettings": null,
  "softDescriptor": null,
  "settings": null,
  "checkout": null,
  "discount": null,
  "metadata": null,
} satisfies CreatePlanRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreatePlanRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


