
# UpdateSubscriptionRequest


## Properties

Name | Type
------------ | -------------
`amount` | number
`cardId` | string
`metadata` | { [key: string]: string; }

## Example

```typescript
import type { UpdateSubscriptionRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "amount": null,
  "cardId": null,
  "metadata": null,
} satisfies UpdateSubscriptionRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdateSubscriptionRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


