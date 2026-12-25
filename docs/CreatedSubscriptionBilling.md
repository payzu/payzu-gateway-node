
# CreatedSubscriptionBilling


## Properties

Name | Type
------------ | -------------
`anchorAt` | string
`nextAt` | string
`canceledAt` | string

## Example

```typescript
import type { CreatedSubscriptionBilling } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "anchorAt": null,
  "nextAt": null,
  "canceledAt": null,
} satisfies CreatedSubscriptionBilling

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreatedSubscriptionBilling
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


