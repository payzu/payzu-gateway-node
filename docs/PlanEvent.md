
# PlanEvent


## Properties

Name | Type
------------ | -------------
`id` | string
`planId` | string
`type` | string
`before` | any
`after` | any
`channel` | string
`actor` | [PlanEventActor](PlanEventActor.md)
`operatorId` | string
`apiKeyId` | string
`createdAt` | string

## Example

```typescript
import type { PlanEvent } from '@payzu/gateway'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "planId": null,
  "type": null,
  "before": null,
  "after": null,
  "channel": null,
  "actor": null,
  "operatorId": null,
  "apiKeyId": null,
  "createdAt": null,
} satisfies PlanEvent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PlanEvent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


