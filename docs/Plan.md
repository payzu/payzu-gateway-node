
# Plan


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`amount` | number
`status` | string
`recurrence` | string
`url` | string
`activeSubscriptions` | number
`paymentMethods` | Array&lt;string&gt;
`paymentSettings` | [CreatePlanRequestPaymentSettings](CreatePlanRequestPaymentSettings.md)
`softDescriptor` | string
`settings` | [PlanSettings](PlanSettings.md)
`checkout` | [PlanSettings](PlanSettings.md)
`discount` | [PlanDiscount](PlanDiscount.md)
`metadata` | { [key: string]: string; }
`createdAt` | string
`updatedAt` | string

## Example

```typescript
import type { Plan } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "amount": null,
  "status": null,
  "recurrence": null,
  "url": null,
  "activeSubscriptions": null,
  "paymentMethods": null,
  "paymentSettings": null,
  "softDescriptor": null,
  "settings": null,
  "checkout": null,
  "discount": null,
  "metadata": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies Plan

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Plan
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


