
# SimSwapResponseDto


## Properties

Name | Type
------------ | -------------
`phoneNumber` | string
`swapped` | boolean
`lastSwappedAt` | Date
`provider` | string
`operator` | string

## Example

```typescript
import type { SimSwapResponseDto } from '@telvri/security'

// TODO: Update the object below with actual values
const example = {
  "phoneNumber": +2348031234567,
  "swapped": false,
  "lastSwappedAt": 2026-07-14T16:27Z,
  "provider": MTN Nigeria,
  "operator": MTN Nigeria,
} satisfies SimSwapResponseDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SimSwapResponseDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


