
# UpdatePlanRequestDiscount


## Properties

Name | Type
------------ | -------------
`type` | string
`value` | number
`cycles` | number
`status` | string
`internalDescription` | string
`publicDescription` | string

## Example

```typescript
import type { UpdatePlanRequestDiscount } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "value": null,
  "cycles": null,
  "status": null,
  "internalDescription": null,
  "publicDescription": null,
} satisfies UpdatePlanRequestDiscount

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdatePlanRequestDiscount
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


