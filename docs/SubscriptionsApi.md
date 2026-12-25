# SubscriptionsApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**cancelMerchantSubscription**](SubscriptionsApi.md#cancelmerchantsubscription) | **POST** /v2/subscriptions/{subscription_id}/cancellations | Cancelar uma assinatura |
| [**createMerchantSubscription**](SubscriptionsApi.md#createmerchantsubscription) | **POST** /v2/subscriptions | Criar uma assinatura |
| [**getMerchantSubscription**](SubscriptionsApi.md#getmerchantsubscription) | **GET** /v2/subscriptions/{subscription_id} | Consultar uma assinatura |
| [**listMerchantSubscriptionInvoices**](SubscriptionsApi.md#listmerchantsubscriptioninvoices) | **GET** /v2/subscriptions/{subscription_id}/invoices | Listar faturas da assinatura |
| [**listMerchantSubscriptions**](SubscriptionsApi.md#listmerchantsubscriptions) | **GET** /v2/subscriptions | Listar as assinaturas |
| [**reactivateMerchantSubscription**](SubscriptionsApi.md#reactivatemerchantsubscription) | **POST** /v2/subscriptions/{subscription_id}/reactivations | Reativar uma assinatura |
| [**searchMerchantSubscriptions**](SubscriptionsApi.md#searchmerchantsubscriptions) | **POST** /v2/subscriptions/search | Buscar assinaturas |
| [**updateMerchantSubscription**](SubscriptionsApi.md#updatemerchantsubscription) | **PATCH** /v2/subscriptions/{subscription_id} | Alterar uma assinatura |



## cancelMerchantSubscription

> Subscription cancelMerchantSubscription(subscriptionId, idempotencyKey, cancelSubscriptionRequest)

Cancelar uma assinatura

### Example

```ts
import {
  Configuration,
  SubscriptionsApi,
} from '@payzu/gateway';
import type { CancelMerchantSubscriptionRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SubscriptionsApi(config);

  const body = {
    // string | ID da assinatura.
    subscriptionId: sub_EG9uphTcCTMvYBkHPKr4cc,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: d77c0809-57e9-473f-9b59-462e74d192fa,
    // CancelSubscriptionRequest | Para cancelar a assinatura sem informar motivo ou observação, envie a requisição sem corpo. (optional)
    cancelSubscriptionRequest: {"reason":"customer_request","note":"Cliente pediu pelo atendimento"},
  } satisfies CancelMerchantSubscriptionRequest;

  try {
    const data = await api.cancelMerchantSubscription(body);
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
| **subscriptionId** | `string` | ID da assinatura. | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |
| **cancelSubscriptionRequest** | [CancelSubscriptionRequest](CancelSubscriptionRequest.md) | Para cancelar a assinatura sem informar motivo ou observação, envie a requisição sem corpo. | [Optional] |

### Return type

[**Subscription**](Subscription.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Assinatura cancelada |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createMerchantSubscription

> CreatedSubscription createMerchantSubscription(idempotencyKey, createSubscriptionRequest)

Criar uma assinatura

### Example

```ts
import {
  Configuration,
  SubscriptionsApi,
} from '@payzu/gateway';
import type { CreateMerchantSubscriptionRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SubscriptionsApi(config);

  const body = {
    // string | Repita esta chave e o mesmo corpo se perder a resposta.
    idempotencyKey: a63db62f-3bcf-43a0-b698-3af2059bdf74,
    // CreateSubscriptionRequest
    createSubscriptionRequest: {"plan_id":"plan_oOsn4Cs4eayZ3LoytwzErn","customer_id":"cus_bdQT0ls1QMIXVuhngvhbwC","payment_method":"credit_card","card_id":"card_GL2pIWf5pznF4qwg2KKd5v","charge_now":true},
  } satisfies CreateMerchantSubscriptionRequest;

  try {
    const data = await api.createMerchantSubscription(body);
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
| **idempotencyKey** | `string` | Repita esta chave e o mesmo corpo se perder a resposta. | [Defaults to `undefined`] |
| **createSubscriptionRequest** | [CreateSubscriptionRequest](CreateSubscriptionRequest.md) |  | |

### Return type

[**CreatedSubscription**](CreatedSubscription.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Assinatura criada |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **422** | Operação recusada |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
| **500** | Erro interno |  -  |
| **502** | Cobrança sem confirmação |  -  |
| **503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getMerchantSubscription

> Subscription getMerchantSubscription(subscriptionId)

Consultar uma assinatura

### Example

```ts
import {
  Configuration,
  SubscriptionsApi,
} from '@payzu/gateway';
import type { GetMerchantSubscriptionRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SubscriptionsApi(config);

  const body = {
    // string | ID da assinatura.
    subscriptionId: sub_EG9uphTcCTMvYBkHPKr4cc,
  } satisfies GetMerchantSubscriptionRequest;

  try {
    const data = await api.getMerchantSubscription(body);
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
| **subscriptionId** | `string` | ID da assinatura. | [Defaults to `undefined`] |

### Return type

[**Subscription**](Subscription.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listMerchantSubscriptionInvoices

> InvoicePage listMerchantSubscriptionInvoices(subscriptionId, cursor, limit)

Listar faturas da assinatura

### Example

```ts
import {
  Configuration,
  SubscriptionsApi,
} from '@payzu/gateway';
import type { ListMerchantSubscriptionInvoicesRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SubscriptionsApi(config);

  const body = {
    // string | ID da assinatura.
    subscriptionId: sub_EG9uphTcCTMvYBkHPKr4cc,
    // string | Cursor retornado em next_cursor na página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
  } satisfies ListMerchantSubscriptionInvoicesRequest;

  try {
    const data = await api.listMerchantSubscriptionInvoices(body);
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
| **subscriptionId** | `string` | ID da assinatura. | [Defaults to `undefined`] |
| **cursor** | `string` | Cursor retornado em next_cursor na página anterior. | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Quantidade máxima de itens por página. | [Optional] [Defaults to `undefined`] |

### Return type

[**InvoicePage**](InvoicePage.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listMerchantSubscriptions

> SubscriptionPage listMerchantSubscriptions(cursor, limit, createdFrom, createdTo, status, customerId, planId, search, nextFrom, nextTo)

Listar as assinaturas

### Example

```ts
import {
  Configuration,
  SubscriptionsApi,
} from '@payzu/gateway';
import type { ListMerchantSubscriptionsRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SubscriptionsApi(config);

  const body = {
    // string | Copie o valor de next_cursor da página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2013-10-20,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2013-10-20,
    // 'active' | 'canceled' | 'incomplete' | Filtra pelo status da assinatura. (optional)
    status: active,
    // string | Filtra pelo ID do cliente. (optional)
    customerId: customerId_example,
    // string | Assinaturas deste plano; as avulsas ficam de fora. (optional)
    planId: plan_oOsn4Cs4eayZ3LoytwzErn,
    // string | Busca no código, no nome e no ID da assinatura. (optional)
    search: search_example,
    // Date | Próximo ciclo a partir deste dia, no horário de Brasília. (optional)
    nextFrom: 2027-01-01,
    // Date | Próximo ciclo até este dia, no horário de Brasília. (optional)
    nextTo: 2027-01-31,
  } satisfies ListMerchantSubscriptionsRequest;

  try {
    const data = await api.listMerchantSubscriptions(body);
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
| **cursor** | `string` | Copie o valor de next_cursor da página anterior. | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Quantidade máxima de itens por página. | [Optional] [Defaults to `undefined`] |
| **createdFrom** | `Date` | Criados a partir deste dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **createdTo** | `Date` | Criados até este dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **status** | `active`, `canceled`, `incomplete` | Filtra pelo status da assinatura. | [Optional] [Defaults to `undefined`] [Enum: active, canceled, incomplete] |
| **customerId** | `string` | Filtra pelo ID do cliente. | [Optional] [Defaults to `undefined`] |
| **planId** | `string` | Assinaturas deste plano; as avulsas ficam de fora. | [Optional] [Defaults to `undefined`] |
| **search** | `string` | Busca no código, no nome e no ID da assinatura. | [Optional] [Defaults to `undefined`] |
| **nextFrom** | `Date` | Próximo ciclo a partir deste dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **nextTo** | `Date` | Próximo ciclo até este dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |

### Return type

[**SubscriptionPage**](SubscriptionPage.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## reactivateMerchantSubscription

> Subscription reactivateMerchantSubscription(subscriptionId, idempotencyKey)

Reativar uma assinatura

### Example

```ts
import {
  Configuration,
  SubscriptionsApi,
} from '@payzu/gateway';
import type { ReactivateMerchantSubscriptionRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SubscriptionsApi(config);

  const body = {
    // string | ID da assinatura.
    subscriptionId: sub_EG9uphTcCTMvYBkHPKr4cc,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 48824f82-cd2d-4ef7-abda-b5c46ef8455e,
  } satisfies ReactivateMerchantSubscriptionRequest;

  try {
    const data = await api.reactivateMerchantSubscription(body);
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
| **subscriptionId** | `string` | ID da assinatura. | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**Subscription**](Subscription.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Assinatura reativada |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **500** | Erro interno |  -  |
| **503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## searchMerchantSubscriptions

> SubscriptionPage searchMerchantSubscriptions(searchSubscriptionsRequest)

Buscar assinaturas

### Example

```ts
import {
  Configuration,
  SubscriptionsApi,
} from '@payzu/gateway';
import type { SearchMerchantSubscriptionsRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SubscriptionsApi(config);

  const body = {
    // SearchSubscriptionsRequest
    searchSubscriptionsRequest: {"customer_id":"cus_bdQT0ls1QMIXVuhngvhbwC","status":"active","limit":20},
  } satisfies SearchMerchantSubscriptionsRequest;

  try {
    const data = await api.searchMerchantSubscriptions(body);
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
| **searchSubscriptionsRequest** | [SearchSubscriptionsRequest](SearchSubscriptionsRequest.md) |  | |

### Return type

[**SubscriptionPage**](SubscriptionPage.md)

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
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateMerchantSubscription

> Subscription updateMerchantSubscription(subscriptionId, updateSubscriptionRequest, idempotencyKey)

Alterar uma assinatura

### Example

```ts
import {
  Configuration,
  SubscriptionsApi,
} from '@payzu/gateway';
import type { UpdateMerchantSubscriptionRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SubscriptionsApi(config);

  const body = {
    // string | ID da assinatura.
    subscriptionId: sub_EG9uphTcCTMvYBkHPKr4cc,
    // UpdateSubscriptionRequest
    updateSubscriptionRequest: {"metadata":{"origem":"site"}},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 595b74f7-cdf6-4a14-8b91-fb529e5458f1,
  } satisfies UpdateMerchantSubscriptionRequest;

  try {
    const data = await api.updateMerchantSubscription(body);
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
| **subscriptionId** | `string` | ID da assinatura. | [Defaults to `undefined`] |
| **updateSubscriptionRequest** | [UpdateSubscriptionRequest](UpdateSubscriptionRequest.md) |  | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**Subscription**](Subscription.md)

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
| **409** | Conflito |  -  |
| **422** | Operação recusada |  -  |
| **500** | Erro interno |  -  |
| **503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

