
# PaymentLinkSummary


## Properties

Name | Type
------------ | -------------
`activeCount` | number
`paidCount` | number
`expiredCount` | number
`canceledCount` | number
`totalPaidPayments` | number

## Example

```typescript
import type { PaymentLinkSummary } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "activeCount": null,
  "paidCount": null,
  "expiredCount": null,
  "canceledCount": null,
  "totalPaidPayments": null,
} satisfies PaymentLinkSummary

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PaymentLinkSummary
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


