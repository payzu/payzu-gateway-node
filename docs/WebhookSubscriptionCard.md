
# WebhookSubscriptionCard

Dados do cartão usado na operação.

## Properties

Name | Type
------------ | -------------
`id` | string
`brand` | string
`lastDigits` | string
`holderName` | string

## Example

```typescript
import type { WebhookSubscriptionCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "brand": null,
  "lastDigits": null,
  "holderName": null,
} satisfies WebhookSubscriptionCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookSubscriptionCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


