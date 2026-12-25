
# AccountCapabilitiesCreditCard


## Properties

Name | Type
------------ | -------------
`enabled` | boolean
`access` | string
`antifraudRequired` | boolean
`antifraud` | [InvoicePaymentSettingsCreditCardThreeDSecure](InvoicePaymentSettingsCreditCardThreeDSecure.md)
`threeDSecure` | [InvoicePaymentSettingsCreditCardThreeDSecure](InvoicePaymentSettingsCreditCardThreeDSecure.md)
`silentOrderPost` | [UpdateCustomerRequestNotifications](UpdateCustomerRequestNotifications.md)

## Example

```typescript
import type { AccountCapabilitiesCreditCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "enabled": null,
  "access": null,
  "antifraudRequired": null,
  "antifraud": null,
  "threeDSecure": null,
  "silentOrderPost": null,
} satisfies AccountCapabilitiesCreditCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AccountCapabilitiesCreditCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


