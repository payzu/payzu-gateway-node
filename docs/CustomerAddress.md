
# CustomerAddress


## Properties

Name | Type
------------ | -------------
`id` | string
`isPrimary` | boolean
`street` | string
`number` | string
`complement` | string
`district` | string
`city` | string
`state` | string
`zipCode` | string
`country` | string
`createdAt` | string
`updatedAt` | string

## Example

```typescript
import type { CustomerAddress } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "isPrimary": null,
  "street": null,
  "number": null,
  "complement": null,
  "district": null,
  "city": null,
  "state": null,
  "zipCode": null,
  "country": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies CustomerAddress

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CustomerAddress
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


