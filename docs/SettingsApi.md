# SettingsApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getMerchantSettings**](SettingsApi.md#getmerchantsettings) | **GET** /v2/settings | Consultar as configurações |
| [**updateMerchantSettings**](SettingsApi.md#updatemerchantsettings) | **PATCH** /v2/settings | Alterar as configurações |



## getMerchantSettings

> Settings getMerchantSettings()

Consultar as configurações

### Example

```ts
import {
  Configuration,
  SettingsApi,
} from '@payzu/gateway';
import type { GetMerchantSettingsRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SettingsApi(config);

  try {
    const data = await api.getMerchantSettings();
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

[**Settings**](Settings.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateMerchantSettings

> Settings updateMerchantSettings(updateSettingsRequest, idempotencyKey)

Alterar as configurações

### Example

```ts
import {
  Configuration,
  SettingsApi,
} from '@payzu/gateway';
import type { UpdateMerchantSettingsRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SettingsApi(config);

  const body = {
    // UpdateSettingsRequest
    updateSettingsRequest: {"grace_days":5,"checkout":{"brand_color":"#0F766E"},"notifications":{"due_reminder":{"email":true,"sms":true,"days_before":2}}},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 2813a9c0-f302-48ea-bdb6-20a0eaf2ba89,
  } satisfies UpdateMerchantSettingsRequest;

  try {
    const data = await api.updateMerchantSettings(body);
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
| **updateSettingsRequest** | [UpdateSettingsRequest](UpdateSettingsRequest.md) |  | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**Settings**](Settings.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **422** | Operação recusada |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

