# CurrenciesApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getCurrencyConversion**](CurrenciesApi.md#getcurrencyconversion) | **GET** /v2/currencies/{code}/conversion | Converter um valor |
| [**getCurrencyRate**](CurrenciesApi.md#getcurrencyrate) | **GET** /v2/currencies/{code}/rate | Consultar a cotação de uma moeda |
| [**listCurrencyRates**](CurrenciesApi.md#listcurrencyrates) | **GET** /v2/currencies/rates | Listar as cotações |



## getCurrencyConversion

> CurrencyConversion getCurrencyConversion(code, amount, type, direction)

Converter um valor

### Example

```ts
import {
  Configuration,
  CurrenciesApi,
} from '@payzu/gateway';
import type { GetCurrencyConversionRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CurrenciesApi(config);

  const body = {
    // string | Código ISO 4217 da moeda estrangeira.
    code: USD,
    // number | Envie de 100 a 2.147.483.647 em centésimos da moeda de origem. Para converter 2.500 ienes em reais, informe 250000 e use to_brl.
    amount: 10000,
    // 'bid' | 'ask' | Lado da cotação usado na conversão. (optional)
    type: ask,
    // 'from_brl' | 'to_brl' | Sentido da conversão. (optional)
    direction: from_brl,
  } satisfies GetCurrencyConversionRequest;

  try {
    const data = await api.getCurrencyConversion(body);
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
| **code** | `string` | Código ISO 4217 da moeda estrangeira. | [Defaults to `undefined`] |
| **amount** | `number` | Envie de 100 a 2.147.483.647 em centésimos da moeda de origem. Para converter 2.500 ienes em reais, informe 250000 e use to_brl. | [Defaults to `undefined`] |
| **type** | `bid`, `ask` | Lado da cotação usado na conversão. | [Optional] [Defaults to `undefined`] [Enum: bid, ask] |
| **direction** | `from_brl`, `to_brl` | Sentido da conversão. | [Optional] [Defaults to `undefined`] [Enum: from_brl, to_brl] |

### Return type

[**CurrencyConversion**](CurrencyConversion.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Dados inválidos |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCurrencyRate

> CurrencyRate getCurrencyRate(code)

Consultar a cotação de uma moeda

### Example

```ts
import {
  Configuration,
  CurrenciesApi,
} from '@payzu/gateway';
import type { GetCurrencyRateRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CurrenciesApi(config);

  const body = {
    // string | Código ISO 4217 da moeda estrangeira (ex.: USD, EUR, GBP).
    code: USD,
  } satisfies GetCurrencyRateRequest;

  try {
    const data = await api.getCurrencyRate(body);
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
| **code** | `string` | Código ISO 4217 da moeda estrangeira (ex.: USD, EUR, GBP). | [Defaults to `undefined`] |

### Return type

[**CurrencyRate**](CurrencyRate.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Dados inválidos |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listCurrencyRates

> CurrencyRatesPage listCurrencyRates()

Listar as cotações

### Example

```ts
import {
  Configuration,
  CurrenciesApi,
} from '@payzu/gateway';
import type { ListCurrencyRatesRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CurrenciesApi(config);

  try {
    const data = await api.listCurrencyRates();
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

[**CurrencyRatesPage**](CurrencyRatesPage.md)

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

