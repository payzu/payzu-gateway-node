
# AccountCapabilities


## Properties

Name | Type
------------ | -------------
`creditCard` | [AccountCapabilitiesCreditCard](AccountCapabilitiesCreditCard.md)
`foreignCreditCard` | [AccountCapabilitiesForeignCreditCard](AccountCapabilitiesForeignCreditCard.md)
`pix` | [UpdateCustomerRequestNotifications](UpdateCustomerRequestNotifications.md)
`boleto` | [UpdateCustomerRequestNotifications](UpdateCustomerRequestNotifications.md)
`wallets` | [AccountCapabilitiesWallets](AccountCapabilitiesWallets.md)
`amountRange` | [AccountCapabilitiesAmountRange](AccountCapabilitiesAmountRange.md)

## Example

```typescript
import type { AccountCapabilities } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "creditCard": null,
  "foreignCreditCard": null,
  "pix": null,
  "boleto": null,
  "wallets": null,
  "amountRange": null,
} satisfies AccountCapabilities

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AccountCapabilities
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


