
# DisputeResponse


## Properties

Name | Type
------------ | -------------
`action` | string
`reason` | string
`documentName` | string
`documentType` | string
`documentSize` | number
`respondedBy` | string
`acquirerMessage` | string
`sentAt` | string
`createdAt` | string

## Example

```typescript
import type { DisputeResponse } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "action": null,
  "reason": null,
  "documentName": null,
  "documentType": null,
  "documentSize": null,
  "respondedBy": null,
  "acquirerMessage": null,
  "sentAt": null,
  "createdAt": null,
} satisfies DisputeResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DisputeResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


