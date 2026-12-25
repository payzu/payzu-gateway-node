
# AccountCapabilitiesWallets

Carteiras digitais disponíveis na conta. No sandbox, todas vêm desligadas.

## Properties

Name | Type
------------ | -------------
`applePay` | [UpdateCustomerRequestNotifications](UpdateCustomerRequestNotifications.md)
`googlePay` | [UpdateCustomerRequestNotifications](UpdateCustomerRequestNotifications.md)
`samsungPay` | [UpdateCustomerRequestNotifications](UpdateCustomerRequestNotifications.md)

## Example

```typescript
import type { AccountCapabilitiesWallets } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "applePay": null,
  "googlePay": null,
  "samsungPay": null,
} satisfies AccountCapabilitiesWallets

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AccountCapabilitiesWallets
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


