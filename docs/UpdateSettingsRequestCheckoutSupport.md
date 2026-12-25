
# UpdateSettingsRequestCheckoutSupport


## Properties

Name | Type
------------ | -------------
`whatsapp` | string
`email` | string
`phone` | string

## Example

```typescript
import type { UpdateSettingsRequestCheckoutSupport } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "whatsapp": null,
  "email": null,
  "phone": null,
} satisfies UpdateSettingsRequestCheckoutSupport

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdateSettingsRequestCheckoutSupport
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


