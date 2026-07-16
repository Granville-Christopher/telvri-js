
# CheckSimSwapDto


## Properties

Name | Type
------------ | -------------
`phoneNumber` | string
`maxAgeHours` | number

## Example

```typescript
import type { CheckSimSwapDto } from '@telvri/security'

// TODO: Update the object below with actual values
const example = {
  "phoneNumber": +2348031234567,
  "maxAgeHours": 24,
} satisfies CheckSimSwapDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckSimSwapDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


