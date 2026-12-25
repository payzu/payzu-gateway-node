# WebhooksApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createMerchantWebhookEndpoint**](WebhooksApi.md#createmerchantwebhookendpoint) | **POST** /v2/webhooks | Cadastrar um webhook |
| [**deleteMerchantWebhookEndpoint**](WebhooksApi.md#deletemerchantwebhookendpoint) | **DELETE** /v2/webhooks/{webhook_id} | Excluir um webhook |
| [**getMerchantWebhookEndpoint**](WebhooksApi.md#getmerchantwebhookendpoint) | **GET** /v2/webhooks/{webhook_id} | Consultar um webhook |
| [**listMerchantWebhookDeliveries**](WebhooksApi.md#listmerchantwebhookdeliveries) | **GET** /v2/webhooks/{webhook_id}/deliveries | Listar entregas de um webhook |
| [**listMerchantWebhookEndpoints**](WebhooksApi.md#listmerchantwebhookendpoints) | **GET** /v2/webhooks | Listar os webhooks cadastrados |
| [**retryMerchantWebhookDelivery**](WebhooksApi.md#retrymerchantwebhookdelivery) | **POST** /v2/webhooks/{webhook_id}/deliveries/{delivery_id}/retries | Reenviar uma entrega |
| [**rotateMerchantWebhookSecret**](WebhooksApi.md#rotatemerchantwebhooksecret) | **POST** /v2/webhooks/{webhook_id}/secrets | Trocar o segredo de um webhook |
| [**updateMerchantWebhookEndpoint**](WebhooksApi.md#updatemerchantwebhookendpoint) | **PATCH** /v2/webhooks/{webhook_id} | Alterar um webhook |



## createMerchantWebhookEndpoint

> WebhookEndpointWithSecret createMerchantWebhookEndpoint(createWebhookRequest)

Cadastrar um webhook

### Example

```ts
import {
  Configuration,
  WebhooksApi,
} from '@payzu/gateway';
import type { CreateMerchantWebhookEndpointRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WebhooksApi(config);

  const body = {
    // CreateWebhookRequest
    createWebhookRequest: {"url":"https://loja.example.com/webhooks/payzu","description":"Pedidos da loja","events":["invoice.paid","invoice.payment_failed","subscription.canceled"]},
  } satisfies CreateMerchantWebhookEndpointRequest;

  try {
    const data = await api.createMerchantWebhookEndpoint(body);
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
| **createWebhookRequest** | [CreateWebhookRequest](CreateWebhookRequest.md) |  | |

### Return type

[**WebhookEndpointWithSecret**](WebhookEndpointWithSecret.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Webhook cadastrado |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **422** | Operação recusada |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteMerchantWebhookEndpoint

> deleteMerchantWebhookEndpoint(webhookId, idempotencyKey)

Excluir um webhook

### Example

```ts
import {
  Configuration,
  WebhooksApi,
} from '@payzu/gateway';
import type { DeleteMerchantWebhookEndpointRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WebhooksApi(config);

  const body = {
    // string | ID do webhook.
    webhookId: whe_oeQa3G4R1B4IW9KNJAiP1l,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: e7fed947-7847-4564-bc66-39c2a1bdece5,
  } satisfies DeleteMerchantWebhookEndpointRequest;

  try {
    const data = await api.deleteMerchantWebhookEndpoint(body);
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
| **webhookId** | `string` | ID do webhook. | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Sem conteúdo |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getMerchantWebhookEndpoint

> Webhook getMerchantWebhookEndpoint(webhookId)

Consultar um webhook

### Example

```ts
import {
  Configuration,
  WebhooksApi,
} from '@payzu/gateway';
import type { GetMerchantWebhookEndpointRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WebhooksApi(config);

  const body = {
    // string | ID do webhook.
    webhookId: whe_oeQa3G4R1B4IW9KNJAiP1l,
  } satisfies GetMerchantWebhookEndpointRequest;

  try {
    const data = await api.getMerchantWebhookEndpoint(body);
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
| **webhookId** | `string` | ID do webhook. | [Defaults to `undefined`] |

### Return type

[**Webhook**](Webhook.md)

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


## listMerchantWebhookDeliveries

> WebhookDeliveryPage listMerchantWebhookDeliveries(webhookId, cursor, limit, createdFrom, createdTo, status, eventType)

Listar entregas de um webhook

### Example

```ts
import {
  Configuration,
  WebhooksApi,
} from '@payzu/gateway';
import type { ListMerchantWebhookDeliveriesRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WebhooksApi(config);

  const body = {
    // string | Identificador do webhook cujas entregas serão listadas.
    webhookId: whe_oeQa3G4R1B4IW9KNJAiP1l,
    // string | Copie o valor de next_cursor da página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2013-10-20,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2013-10-20,
    // 'pending' | 'delivered' | 'failed' | Filtra pelo status da entrega. (optional)
    status: failed,
    // 'invoice.created' | 'invoice.paid' | 'invoice.payment_failed' | 'invoice.payment_refunded' | 'invoice.canceled' | 'invoice.expired' | 'invoice.refund_requested' | 'invoice.refunded' | 'invoice.refund_failed' | 'invoice.chargedback' | 'invoice.dispute_alert' | 'payment.paid' | 'payment.failed' | 'payment.refunded' | 'subscription.created' | 'subscription.activated' | 'subscription.renewed' | 'subscription.grace_started' | 'subscription.canceled' | 'subscription.reactivated' | 'subscription.past_due' | 'subscription.updated' | 'dispute.received' | 'dispute.responded' | 'dispute.alerted' | 'dispute.closed' | 'payment_link.paid' | 'payment_link.expired' | Filtra pelo tipo do evento. (optional)
    eventType: invoice.created,
  } satisfies ListMerchantWebhookDeliveriesRequest;

  try {
    const data = await api.listMerchantWebhookDeliveries(body);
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
| **webhookId** | `string` | Identificador do webhook cujas entregas serão listadas. | [Defaults to `undefined`] |
| **cursor** | `string` | Copie o valor de next_cursor da página anterior. | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Quantidade máxima de itens por página. | [Optional] [Defaults to `undefined`] |
| **createdFrom** | `Date` | Criados a partir deste dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **createdTo** | `Date` | Criados até este dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **status** | `pending`, `delivered`, `failed` | Filtra pelo status da entrega. | [Optional] [Defaults to `undefined`] [Enum: pending, delivered, failed] |
| **eventType** | `invoice.created`, `invoice.paid`, `invoice.payment_failed`, `invoice.payment_refunded`, `invoice.canceled`, `invoice.expired`, `invoice.refund_requested`, `invoice.refunded`, `invoice.refund_failed`, `invoice.chargedback`, `invoice.dispute_alert`, `payment.paid`, `payment.failed`, `payment.refunded`, `subscription.created`, `subscription.activated`, `subscription.renewed`, `subscription.grace_started`, `subscription.canceled`, `subscription.reactivated`, `subscription.past_due`, `subscription.updated`, `dispute.received`, `dispute.responded`, `dispute.alerted`, `dispute.closed`, `payment_link.paid`, `payment_link.expired` | Filtra pelo tipo do evento. | [Optional] [Defaults to `undefined`] [Enum: invoice.created, invoice.paid, invoice.payment_failed, invoice.payment_refunded, invoice.canceled, invoice.expired, invoice.refund_requested, invoice.refunded, invoice.refund_failed, invoice.chargedback, invoice.dispute_alert, payment.paid, payment.failed, payment.refunded, subscription.created, subscription.activated, subscription.renewed, subscription.grace_started, subscription.canceled, subscription.reactivated, subscription.past_due, subscription.updated, dispute.received, dispute.responded, dispute.alerted, dispute.closed, payment_link.paid, payment_link.expired] |

### Return type

[**WebhookDeliveryPage**](WebhookDeliveryPage.md)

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


## listMerchantWebhookEndpoints

> WebhookEndpointList listMerchantWebhookEndpoints(cursor, limit, createdFrom, createdTo, status)

Listar os webhooks cadastrados

### Example

```ts
import {
  Configuration,
  WebhooksApi,
} from '@payzu/gateway';
import type { ListMerchantWebhookEndpointsRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WebhooksApi(config);

  const body = {
    // string | Copie o valor de next_cursor da página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2013-10-20,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2013-10-20,
    // 'active' | 'inactive' | Filtra pelo status do webhook. (optional)
    status: active,
  } satisfies ListMerchantWebhookEndpointsRequest;

  try {
    const data = await api.listMerchantWebhookEndpoints(body);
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
| **status** | `active`, `inactive` | Filtra pelo status do webhook. | [Optional] [Defaults to `undefined`] [Enum: active, inactive] |

### Return type

[**WebhookEndpointList**](WebhookEndpointList.md)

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


## retryMerchantWebhookDelivery

> WebhookDelivery retryMerchantWebhookDelivery(webhookId, deliveryId, idempotencyKey)

Reenviar uma entrega

### Example

```ts
import {
  Configuration,
  WebhooksApi,
} from '@payzu/gateway';
import type { RetryMerchantWebhookDeliveryRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WebhooksApi(config);

  const body = {
    // string | Identificador do webhook dono da entrega.
    webhookId: whe_oeQa3G4R1B4IW9KNJAiP1l,
    // string | ID da entrega.
    deliveryId: whd_4KcP9xQmTb2NzWv6LdRh8Y,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 7f97f390-1932-4e99-9199-3d54c052af5b,
  } satisfies RetryMerchantWebhookDeliveryRequest;

  try {
    const data = await api.retryMerchantWebhookDelivery(body);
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
| **webhookId** | `string` | Identificador do webhook dono da entrega. | [Defaults to `undefined`] |
| **deliveryId** | `string` | ID da entrega. | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**WebhookDelivery**](WebhookDelivery.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Entrega reenviada |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## rotateMerchantWebhookSecret

> WebhookEndpointWithSecret rotateMerchantWebhookSecret(webhookId)

Trocar o segredo de um webhook

### Example

```ts
import {
  Configuration,
  WebhooksApi,
} from '@payzu/gateway';
import type { RotateMerchantWebhookSecretRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WebhooksApi(config);

  const body = {
    // string | ID do webhook.
    webhookId: whe_oeQa3G4R1B4IW9KNJAiP1l,
  } satisfies RotateMerchantWebhookSecretRequest;

  try {
    const data = await api.rotateMerchantWebhookSecret(body);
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
| **webhookId** | `string` | ID do webhook. | [Defaults to `undefined`] |

### Return type

[**WebhookEndpointWithSecret**](WebhookEndpointWithSecret.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Segredo trocado |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateMerchantWebhookEndpoint

> Webhook updateMerchantWebhookEndpoint(webhookId, updateWebhookRequest, idempotencyKey)

Alterar um webhook

### Example

```ts
import {
  Configuration,
  WebhooksApi,
} from '@payzu/gateway';
import type { UpdateMerchantWebhookEndpointRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WebhooksApi(config);

  const body = {
    // string | ID do webhook.
    webhookId: whe_oeQa3G4R1B4IW9KNJAiP1l,
    // UpdateWebhookRequest
    updateWebhookRequest: {"status":"inactive"},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 84430925-5c01-4ccc-a134-e844e6c649f9,
  } satisfies UpdateMerchantWebhookEndpointRequest;

  try {
    const data = await api.updateMerchantWebhookEndpoint(body);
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
| **webhookId** | `string` | ID do webhook. | [Defaults to `undefined`] |
| **updateWebhookRequest** | [UpdateWebhookRequest](UpdateWebhookRequest.md) |  | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**Webhook**](Webhook.md)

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
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

