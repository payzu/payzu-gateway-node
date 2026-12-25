
# FraudAnalysisInputBrowser


## Properties

Name | Type
------------ | -------------
`cookiesAccepted` | boolean
`email` | string
`hostName` | string
`ipAddress` | string
`type` | string

## Example

```typescript
import type { FraudAnalysisInputBrowser } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "cookiesAccepted": null,
  "email": null,
  "hostName": null,
  "ipAddress": null,
  "type": null,
} satisfies FraudAnalysisInputBrowser

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FraudAnalysisInputBrowser
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


