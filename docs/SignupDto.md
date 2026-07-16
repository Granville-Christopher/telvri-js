
# SignupDto


## Properties

Name | Type
------------ | -------------
`fullName` | string
`email` | string
`company` | string
`password` | string
`confirmPassword` | string

## Example

```typescript
import type { SignupDto } from '@telvri/security'

// TODO: Update the object below with actual values
const example = {
  "fullName": Ada Okonkwo,
  "email": ada@fintech.example,
  "company": Northwind Fintech,
  "password": TelvriSecure123,
  "confirmPassword": TelvriSecure123,
} satisfies SignupDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SignupDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


