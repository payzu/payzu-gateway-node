
# Customer


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`email` | string
`phone` | string
`birthDate` | string
`document` | string
`documentType` | string
`address` | [CustomerAddress](CustomerAddress.md)
`metadata` | { [key: string]: string; }
`notificationsDisabled` | boolean
`notificationsOptedOut` | boolean
`notifications` | [CustomerNotifications](CustomerNotifications.md)
`createdAt` | string
`updatedAt` | string

## Example

```typescript
import type { Customer } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "email": null,
  "phone": null,
  "birthDate": null,
  "document": null,
  "documentType": null,
  "address": null,
  "metadata": null,
  "notificationsDisabled": null,
  "notificationsOptedOut": null,
  "notifications": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies Customer

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Customer
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


