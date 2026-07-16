# SIMSwapIntelligenceApi

All URIs are relative to *https://telvrisecurity.vercel.app*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**simSwapControllerCheckSimSwap**](SIMSwapIntelligenceApi.md#simswapcontrollerchecksimswap) | **POST** /v1/security/sim-check | Run a real-time SIM-swap risk check |



## simSwapControllerCheckSimSwap

> SimSwapResponseDto simSwapControllerCheckSimSwap(checkSimSwapDto, xAPIKey)

Run a real-time SIM-swap risk check

Checks a subscriber phone number against mocked telecom registry intelligence and returns whether recent SIM-swap activity is present.

### Example

```ts
import {
  Configuration,
  SIMSwapIntelligenceApi,
} from '@telvri/security';
import type { SimSwapControllerCheckSimSwapRequest } from '@telvri/security';

async function example() {
  console.log("🚀 Testing @telvri/security SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: X-API-Key
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SIMSwapIntelligenceApi(config);

  const body = {
    // CheckSimSwapDto
    checkSimSwapDto: ...,
    // string | Developer API key. Alternative: Authorization: Bearer <KEY>. (optional)
    xAPIKey: xAPIKey_example,
  } satisfies SimSwapControllerCheckSimSwapRequest;

  try {
    const data = await api.simSwapControllerCheckSimSwap(body);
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
| **checkSimSwapDto** | [CheckSimSwapDto](CheckSimSwapDto.md) |  | |
| **xAPIKey** | `string` | Developer API key. Alternative: Authorization: Bearer &lt;KEY&gt;. | [Optional] [Defaults to `undefined`] |

### Return type

[**SimSwapResponseDto**](SimSwapResponseDto.md)

### Authorization

[X-API-Key](../README.md#X-API-Key), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | SIM-swap intelligence response. |  -  |
| **400** | Request body failed validation. |  -  |
| **401** | Missing, malformed, or unverified developer API key. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

