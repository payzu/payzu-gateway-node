
# UpdateCustomerCardRequest


## Properties

Name | Type
------------ | -------------
`holderName` | string
`holderDocument` | string
`expirationMonth` | number
`expirationYear` | number

## Example

```typescript
import type { UpdateCustomerCardRequest } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "holderName": null,
  "holderDocument": null,
  "expirationMonth": null,
  "expirationYear": null,
} satisfies UpdateCustomerCardRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdateCustomerCardRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


