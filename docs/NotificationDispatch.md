
# NotificationDispatch


## Properties

Name | Type
------------ | -------------
`id` | string
`moment` | string
`channel` | string
`status` | string
`scheduledAt` | string
`sentAt` | string
`failureReason` | string

## Example

```typescript
import type { NotificationDispatch } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "moment": null,
  "channel": null,
  "status": null,
  "scheduledAt": null,
  "sentAt": null,
  "failureReason": null,
} satisfies NotificationDispatch

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as NotificationDispatch
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


