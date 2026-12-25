
# CurrencyRatesPage


## Properties

Name | Type
------------ | -------------
`items` | [Array&lt;CurrencyRate&gt;](CurrencyRate.md)
`nextCursor` | string

## Example

```typescript
import type { CurrencyRatesPage } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "items": null,
  "nextCursor": null,
} satisfies CurrencyRatesPage

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CurrencyRatesPage
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


