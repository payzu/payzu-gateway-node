
# Refund


## Properties

Name | Type
------------ | -------------
`id` | string
`chargeId` | string
`paymentId` | string
`origin` | string
`status` | string
`amount` | number
`currency` | string
`cancelsSubscription` | boolean
`requestedAt` | string
`confirmedAt` | string
`failedAt` | string
`createdAt` | string
`updatedAt` | string

## Example

```typescript
import type { Refund } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "chargeId": null,
  "paymentId": null,
  "origin": null,
  "status": null,
  "amount": null,
  "currency": null,
  "cancelsSubscription": null,
  "requestedAt": null,
  "confirmedAt": null,
  "failedAt": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies Refund

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Refund
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


