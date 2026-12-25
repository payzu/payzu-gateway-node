
# CurrencyConversion


## Properties

Name | Type
------------ | -------------
`sourceCurrency` | string
`targetCurrency` | string
`sourceAmount` | number
`convertedAmount` | number
`exactAmount` | number
`rateType` | string
`rate` | number

## Example

```typescript
import type { CurrencyConversion } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "sourceCurrency": null,
  "targetCurrency": null,
  "sourceAmount": null,
  "convertedAmount": null,
  "exactAmount": null,
  "rateType": null,
  "rate": null,
} satisfies CurrencyConversion

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CurrencyConversion
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


