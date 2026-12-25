
# WebhookEndpointWithSecret


## Properties

Name | Type
------------ | -------------
`id` | string
`url` | string
`description` | string
`events` | Array&lt;string&gt;
`status` | string
`maskedSecret` | string
`secretVersion` | number
`createdAt` | string
`updatedAt` | string
`secret` | string

## Example

```typescript
import type { WebhookEndpointWithSecret } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "url": null,
  "description": null,
  "events": null,
  "status": null,
  "maskedSecret": null,
  "secretVersion": null,
  "createdAt": null,
  "updatedAt": null,
  "secret": null,
} satisfies WebhookEndpointWithSecret

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WebhookEndpointWithSecret
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


