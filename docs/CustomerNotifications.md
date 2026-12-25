
# CustomerNotifications


## Properties

Name | Type
------------ | -------------
`enabled` | boolean
`optedOutAt` | string

## Example

```typescript
import type { CustomerNotifications } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "enabled": null,
  "optedOutAt": null,
} satisfies CustomerNotifications

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CustomerNotifications
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


