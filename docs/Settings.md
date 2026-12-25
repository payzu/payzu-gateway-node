
# Settings


## Properties

Name | Type
------------ | -------------
`invoiceDaysBefore` | number
`graceDays` | number
`refundCancelsSubscription` | boolean
`displayName` | string
`checkout` | [SettingsCheckout](SettingsCheckout.md)
`notifications` | { [key: string]: any; }
`notificationPauses` | [Array&lt;SettingsNotificationPause&gt;](SettingsNotificationPause.md)

## Example

```typescript
import type { Settings } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "invoiceDaysBefore": null,
  "graceDays": null,
  "refundCancelsSubscription": null,
  "displayName": null,
  "checkout": null,
  "notifications": null,
  "notificationPauses": null,
} satisfies Settings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Settings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


