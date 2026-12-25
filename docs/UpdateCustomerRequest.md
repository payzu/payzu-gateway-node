
# UpdateCustomerRequest


## Properties

Name | Type
------------ | -------------
`name` | string
`email` | string
`phone` | string
`birthDate` | string
`document` | string
`address` | [UpdateCustomerAddressRequest](UpdateCustomerAddressRequest.md)
`metadata` | { [key: string]: string; }
`notificationsDisabled` | boolean
`notifications` | [UpdateCustomerRequestNotifications](UpdateCustomerRequestNotifications.md)

## Example

```typescript
import type { UpdateCustomerRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "email": null,
  "phone": null,
  "birthDate": null,
  "document": null,
  "address": null,
  "metadata": null,
  "notificationsDisabled": null,
  "notifications": null,
} satisfies UpdateCustomerRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdateCustomerRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


