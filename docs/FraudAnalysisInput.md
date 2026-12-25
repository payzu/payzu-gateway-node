
# FraudAnalysisInput


## Properties

Name | Type
------------ | -------------
`fingerPrintId` | string
`browser` | [FraudAnalysisInputBrowser](FraudAnalysisInputBrowser.md)
`definedFields` | [Array&lt;FraudAnalysisDefinedField&gt;](FraudAnalysisDefinedField.md)
`cookiesAccepted` | boolean
`browserType` | string
`ipAddress` | string
`email` | string
`hostName` | string

## Example

```typescript
import type { FraudAnalysisInput } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "fingerPrintId": null,
  "browser": null,
  "definedFields": null,
  "cookiesAccepted": null,
  "browserType": null,
  "ipAddress": null,
  "email": null,
  "hostName": null,
} satisfies FraudAnalysisInput

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FraudAnalysisInput
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


