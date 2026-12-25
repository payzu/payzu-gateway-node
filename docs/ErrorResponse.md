
# ErrorResponse


## Properties

Name | Type
------------ | -------------
`statusCode` | number
`error` | string
`message` | string
`code` | string
`requestId` | string
`details` | any

## Example

```typescript
import type { ErrorResponse } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "statusCode": null,
  "error": null,
  "message": null,
  "code": null,
  "requestId": null,
  "details": null,
} satisfies ErrorResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ErrorResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


