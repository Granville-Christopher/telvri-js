# DeveloperAuthApi

All URIs are relative to *https://telvrisecurity.vercel.app*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**authControllerLogin**](DeveloperAuthApi.md#authcontrollerlogin) | **POST** /auth/login | Authenticate a developer account |
| [**authControllerSignup**](DeveloperAuthApi.md#authcontrollersignup) | **POST** /auth/signup | Create a developer account |



## authControllerLogin

> authControllerLogin(email, password)

Authenticate a developer account

Accepts login credentials and redirects to the dashboard on success.

### Example

```ts
import {
  Configuration,
  DeveloperAuthApi,
} from '@telvri/security';
import type { AuthControllerLoginRequest } from '@telvri/security';

async function example() {
  console.log("🚀 Testing @telvri/security SDK...");
  const api = new DeveloperAuthApi();

  const body = {
    // string | Developer account email address.
    email: email_example,
    // string | Account password.
    password: password_example,
  } satisfies AuthControllerLoginRequest;

  try {
    const data = await api.authControllerLogin(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **email** | `string` | Developer account email address. | [Defaults to `undefined`] |
| **password** | `string` | Account password. | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/x-www-form-urlencoded`, `application/json`
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Redirect to dashboard after successful login. |  -  |
| **401** | Invalid credentials. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## authControllerSignup

> authControllerSignup(fullName, email, password, confirmPassword, company)

Create a developer account

Registers a developer account and redirects to the dashboard on success.

### Example

```ts
import {
  Configuration,
  DeveloperAuthApi,
} from '@telvri/security';
import type { AuthControllerSignupRequest } from '@telvri/security';

async function example() {
  console.log("🚀 Testing @telvri/security SDK...");
  const api = new DeveloperAuthApi();

  const body = {
    // string | Full name for the developer account.
    fullName: fullName_example,
    // string | Work email used for dashboard access and API key delivery.
    email: email_example,
    // string | Account password.
    password: password_example,
    // string | Password confirmation.
    confirmPassword: confirmPassword_example,
    // string | Company or team name. (optional)
    company: company_example,
  } satisfies AuthControllerSignupRequest;

  try {
    const data = await api.authControllerSignup(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **fullName** | `string` | Full name for the developer account. | [Defaults to `undefined`] |
| **email** | `string` | Work email used for dashboard access and API key delivery. | [Defaults to `undefined`] |
| **password** | `string` | Account password. | [Defaults to `undefined`] |
| **confirmPassword** | `string` | Password confirmation. | [Defaults to `undefined`] |
| **company** | `string` | Company or team name. | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/x-www-form-urlencoded`, `application/json`
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Redirect to dashboard after successful signup. |  -  |
| **400** | Validation failed or passwords do not match. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

