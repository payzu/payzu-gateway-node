
# Account


## Properties

Name | Type
------------ | -------------
`id` | string
`accountNumber` | string
`status` | string
`checkoutKey` | string
`displayName` | string
`subscriptionsActivatedAt` | Date
`capabilities` | [AccountCapabilities](AccountCapabilities.md)
`environment` | string

## Example

```typescript
import type { Account } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "accountNumber": null,
  "status": null,
  "checkoutKey": null,
  "displayName": null,
  "subscriptionsActivatedAt": null,
  "capabilities": null,
  "environment": null,
} satisfies Account

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Account
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


