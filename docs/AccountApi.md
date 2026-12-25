# AccountApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getMerchantAccount**](AccountApi.md#getmerchantaccount) | **GET** /v2/account | Consultar a conta |



## getMerchantAccount

> Account getMerchantAccount()

Consultar a conta

### Example

```ts
import {
  Configuration,
  AccountApi,
} from '@payzu/gateway';
import type { GetMerchantAccountRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AccountApi(config);

  try {
    const data = await api.getMerchantAccount();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Account**](Account.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Dados da conta |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

