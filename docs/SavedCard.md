
# SavedCard


## Properties

Name | Type
------------ | -------------
`id` | string
`lastDigits` | string
`brand` | string
`expiration` | string
`expirationMonth` | number
`expirationYear` | number
`holderName` | string
`holderDocument` | string
`chargeable` | boolean
`lastUsedAt` | string
`createdAt` | string
`updatedAt` | string

## Example

```typescript
import type { SavedCard } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "lastDigits": null,
  "brand": null,
  "expiration": null,
  "expirationMonth": null,
  "expirationYear": null,
  "holderName": null,
  "holderDocument": null,
  "chargeable": null,
  "lastUsedAt": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies SavedCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SavedCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


