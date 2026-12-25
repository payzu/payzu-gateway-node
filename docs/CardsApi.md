# CardsApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createCardToken**](CardsApi.md#createcardtokenoperation) | **POST** /v2/cards/tokens | Gerar um token de cartão |



## createCardToken

> CardToken createCardToken(createCardTokenRequest)

Gerar um token de cartão

### Example

```ts
import {
  Configuration,
  CardsApi,
} from '@payzu/gateway';
import type { CreateCardTokenOperationRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: checkoutKey
    apiKey: "YOUR API KEY",
  });
  const api = new CardsApi(config);

  const body = {
    // CreateCardTokenRequest
    createCardTokenRequest: {"number":"4111111111111111","holder_name":"MARIA SOUZA","expiration_month":12,"expiration_year":2030,"cvv":"123","holder_document":"52998224725"},
  } satisfies CreateCardTokenOperationRequest;

  try {
    const data = await api.createCardToken(body);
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
| **createCardTokenRequest** | [CreateCardTokenRequest](CreateCardTokenRequest.md) |  | |

### Return type

[**CardToken**](CardToken.md)

### Authorization

[checkoutKey](../README.md#checkoutKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Token gerado |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente ou inválida |  -  |
| **429** | Limite de 10 chamadas por minuto por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

