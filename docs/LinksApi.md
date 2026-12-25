# LinksApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**cancelMerchantLink**](LinksApi.md#cancelmerchantlink) | **POST** /v2/links/{link_id}/cancellations | Cancelar link de pagamento |
| [**createMerchantLink**](LinksApi.md#createmerchantlink) | **POST** /v2/links | Criar link de pagamento |
| [**getMerchantLink**](LinksApi.md#getmerchantlink) | **GET** /v2/links/{link_id} | Consultar link de pagamento |
| [**getMerchantLinksSummary**](LinksApi.md#getmerchantlinkssummary) | **GET** /v2/links/summary | Consultar resumo dos links |
| [**listMerchantLinks**](LinksApi.md#listmerchantlinks) | **GET** /v2/links | Listar links de pagamento |
| [**reactivateMerchantLink**](LinksApi.md#reactivatemerchantlink) | **POST** /v2/links/{link_id}/reactivations | Reativar link de pagamento |
| [**searchMerchantLinks**](LinksApi.md#searchmerchantlinks) | **POST** /v2/links/search | Buscar links de pagamento |
| [**updateMerchantLink**](LinksApi.md#updatemerchantlink) | **PATCH** /v2/links/{link_id} | Alterar link de pagamento |



## cancelMerchantLink

> PaymentLink cancelMerchantLink(linkId, idempotencyKey, cancelPaymentLinkRequest)

Cancelar link de pagamento

### Example

```ts
import {
  Configuration,
  LinksApi,
} from '@payzu/gateway';
import type { CancelMerchantLinkRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LinksApi(config);

  const body = {
    // string | ID do link de pagamento.
    linkId: pl_gVRWtMpkRuCnRuqzEy28zv,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 2bde6305-bde3-4c42-96ae-acb2d76525e8,
    // CancelPaymentLinkRequest | Para cancelar o link sem registrar uma observação, envie a requisição sem corpo. (optional)
    cancelPaymentLinkRequest: {"note":"Evento adiado"},
  } satisfies CancelMerchantLinkRequest;

  try {
    const data = await api.cancelMerchantLink(body);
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
| **linkId** | `string` | ID do link de pagamento. | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |
| **cancelPaymentLinkRequest** | [CancelPaymentLinkRequest](CancelPaymentLinkRequest.md) | Para cancelar o link sem registrar uma observação, envie a requisição sem corpo. | [Optional] |

### Return type

[**PaymentLink**](PaymentLink.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Dados inválidos |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **409** | Conflito |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createMerchantLink

> PaymentLink createMerchantLink(createPaymentLinkRequest, idempotencyKey)

Criar link de pagamento

### Example

```ts
import {
  Configuration,
  LinksApi,
} from '@payzu/gateway';
import type { CreateMerchantLinkRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LinksApi(config);

  const body = {
    // CreatePaymentLinkRequest | Informe os meios de pagamento em payment_methods ou em payment_settings.accepted_methods.
    createPaymentLinkRequest: {"name":"Ingresso VIP","description":"Ingresso com acesso à área VIP","amount":15000,"payment_settings":{"accepted_methods":["pix","credit_card","boleto"],"credit_card":{"max_installments":3},"boleto":{"due_days":5}},"max_payments":100,"external_reference":"evento-2026","soft_descriptor":"LOJA MARIA","expires_at":"2026-12-31T23:59:59.000Z","redirect_url":"https://loja.example.com/obrigado","discounts":[{"payment_method":"pix","type":"percentage","value":5,"public_description":"5% no Pix"}]},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 3ba91ad9-f6d9-47e0-b609-92478fa05c36,
  } satisfies CreateMerchantLinkRequest;

  try {
    const data = await api.createMerchantLink(body);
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
| **createPaymentLinkRequest** | [CreatePaymentLinkRequest](CreatePaymentLinkRequest.md) | Informe os meios de pagamento em payment_methods ou em payment_settings.accepted_methods. | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**PaymentLink**](PaymentLink.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Link criado |  -  |
| **400** | Dados inválidos |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getMerchantLink

> PaymentLink getMerchantLink(linkId)

Consultar link de pagamento

### Example

```ts
import {
  Configuration,
  LinksApi,
} from '@payzu/gateway';
import type { GetMerchantLinkRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LinksApi(config);

  const body = {
    // string | ID do link de pagamento.
    linkId: pl_gVRWtMpkRuCnRuqzEy28zv,
  } satisfies GetMerchantLinkRequest;

  try {
    const data = await api.getMerchantLink(body);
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
| **linkId** | `string` | ID do link de pagamento. | [Defaults to `undefined`] |

### Return type

[**PaymentLink**](PaymentLink.md)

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
| **404** | Não encontrado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getMerchantLinksSummary

> PaymentLinkSummary getMerchantLinksSummary()

Consultar resumo dos links

### Example

```ts
import {
  Configuration,
  LinksApi,
} from '@payzu/gateway';
import type { GetMerchantLinksSummaryRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LinksApi(config);

  try {
    const data = await api.getMerchantLinksSummary();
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

[**PaymentLinkSummary**](PaymentLinkSummary.md)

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


## listMerchantLinks

> PaymentLinkPage listMerchantLinks(cursor, limit, createdFrom, createdTo, status, search)

Listar links de pagamento

### Example

```ts
import {
  Configuration,
  LinksApi,
} from '@payzu/gateway';
import type { ListMerchantLinksRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LinksApi(config);

  const body = {
    // string | Cursor retornado em next_cursor na página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2013-10-20,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2013-10-20,
    // 'active' | 'paid' | 'expired' | 'canceled' | Filtra pelo status do link. (optional)
    status: active,
    // string | Busca no nome, na descrição, na sua referência e no ID do link. (optional)
    search: search_example,
  } satisfies ListMerchantLinksRequest;

  try {
    const data = await api.listMerchantLinks(body);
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
| **cursor** | `string` | Cursor retornado em next_cursor na página anterior. | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Quantidade máxima de itens por página. | [Optional] [Defaults to `undefined`] |
| **createdFrom** | `Date` | Criados a partir deste dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **createdTo** | `Date` | Criados até este dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **status** | `active`, `paid`, `expired`, `canceled` | Filtra pelo status do link. | [Optional] [Defaults to `undefined`] [Enum: active, paid, expired, canceled] |
| **search** | `string` | Busca no nome, na descrição, na sua referência e no ID do link. | [Optional] [Defaults to `undefined`] |

### Return type

[**PaymentLinkPage**](PaymentLinkPage.md)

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


## reactivateMerchantLink

> PaymentLink reactivateMerchantLink(linkId, idempotencyKey)

Reativar link de pagamento

### Example

```ts
import {
  Configuration,
  LinksApi,
} from '@payzu/gateway';
import type { ReactivateMerchantLinkRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LinksApi(config);

  const body = {
    // string | ID do link de pagamento.
    linkId: pl_gVRWtMpkRuCnRuqzEy28zv,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 6ee426ae-1d6e-4d99-b121-948e03450c20,
  } satisfies ReactivateMerchantLinkRequest;

  try {
    const data = await api.reactivateMerchantLink(body);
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
| **linkId** | `string` | ID do link de pagamento. | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**PaymentLink**](PaymentLink.md)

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
| **409** | Conflito |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## searchMerchantLinks

> PaymentLinkPage searchMerchantLinks(searchPaymentLinksRequest)

Buscar links de pagamento

### Example

```ts
import {
  Configuration,
  LinksApi,
} from '@payzu/gateway';
import type { SearchMerchantLinksRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LinksApi(config);

  const body = {
    // SearchPaymentLinksRequest
    searchPaymentLinksRequest: {"external_reference":"evento-2026","limit":20},
  } satisfies SearchMerchantLinksRequest;

  try {
    const data = await api.searchMerchantLinks(body);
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
| **searchPaymentLinksRequest** | [SearchPaymentLinksRequest](SearchPaymentLinksRequest.md) |  | |

### Return type

[**PaymentLinkPage**](PaymentLinkPage.md)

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


## updateMerchantLink

> PaymentLink updateMerchantLink(linkId, updatePaymentLinkRequest, idempotencyKey)

Alterar link de pagamento

### Example

```ts
import {
  Configuration,
  LinksApi,
} from '@payzu/gateway';
import type { UpdateMerchantLinkRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LinksApi(config);

  const body = {
    // string | ID do link de pagamento.
    linkId: pl_gVRWtMpkRuCnRuqzEy28zv,
    // UpdatePaymentLinkRequest | Envie ao menos um campo para alterar o link. Para remover o nome da fatura do cartão, envie soft_descriptor com valor null.
    updatePaymentLinkRequest: {"boleto_due_days":7,"expires_at":"2027-01-15T23:59:59.000Z","max_payments":150,"soft_descriptor":"MARIA EVENTOS"},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 898c51a9-637c-4b26-a2a8-9da6c9255171,
  } satisfies UpdateMerchantLinkRequest;

  try {
    const data = await api.updateMerchantLink(body);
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
| **linkId** | `string` | ID do link de pagamento. | [Defaults to `undefined`] |
| **updatePaymentLinkRequest** | [UpdatePaymentLinkRequest](UpdatePaymentLinkRequest.md) | Envie ao menos um campo para alterar o link. Para remover o nome da fatura do cartão, envie soft_descriptor com valor null. | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**PaymentLink**](PaymentLink.md)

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
| **409** | Conflito |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

