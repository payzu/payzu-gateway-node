
# Dispute


## Properties

Name | Type
------------ | -------------
`id` | string
`paymentId` | string
`number` | string
`status` | string
`amount` | number
`reasonCode` | string
`reasonDescription` | string
`issuedAt` | string
`defenseDeadline` | string
`response` | [DisputeResponse](DisputeResponse.md)
`createdAt` | string
`updatedAt` | string

## Example

```typescript
import type { Dispute } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "paymentId": null,
  "number": null,
  "status": null,
  "amount": null,
  "reasonCode": null,
  "reasonDescription": null,
  "issuedAt": null,
  "defenseDeadline": null,
  "response": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies Dispute

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Dispute
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


