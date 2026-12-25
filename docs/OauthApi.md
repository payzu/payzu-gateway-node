# OauthApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**issueOAuthToken**](OauthApi.md#issueoauthtoken) | **POST** /v2/oauth/token | Gerar um token OAuth 2.0 |



## issueOAuthToken

> OAuthTokenResponse issueOAuthToken(oAuthTokenRequest)

Gerar um token OAuth 2.0

### Example

```ts
import {
  Configuration,
  OauthApi,
} from '@payzu/gateway';
import type { IssueOAuthTokenRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // To configure HTTP basic authorization: basicAuth
    username: "YOUR USERNAME",
    password: "YOUR PASSWORD",
  });
  const api = new OauthApi(config);

  const body = {
    // OAuthTokenRequest
    oAuthTokenRequest: {"grant_type":"client_credentials"},
  } satisfies IssueOAuthTokenRequest;

  try {
    const data = await api.issueOAuthToken(body);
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
| **oAuthTokenRequest** | [OAuthTokenRequest](OAuthTokenRequest.md) |  | |

### Return type

[**OAuthTokenResponse**](OAuthTokenResponse.md)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Dados inválidos |  -  |
| **401** | Não autorizado |  -  |
| **403** | Acesso negado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

