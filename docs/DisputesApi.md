# DisputesApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**acceptMerchantDispute**](DisputesApi.md#acceptmerchantdispute) | **POST** /v2/disputes/{dispute_id}/acceptances | Aceitar uma contestação |
| [**defendMerchantDispute**](DisputesApi.md#defendmerchantdispute) | **POST** /v2/disputes/{dispute_id}/defenses | Defender uma contestação |
| [**getMerchantDispute**](DisputesApi.md#getmerchantdispute) | **GET** /v2/disputes/{dispute_id} | Consultar uma contestação |
| [**getMerchantDisputeDocument**](DisputesApi.md#getmerchantdisputedocument) | **GET** /v2/disputes/{dispute_id}/document | Baixar documento da contestação |
| [**listMerchantDisputes**](DisputesApi.md#listmerchantdisputes) | **GET** /v2/disputes | Listar as contestações |



## acceptMerchantDispute

> Dispute acceptMerchantDispute(disputeId, idempotencyKey)

Aceitar uma contestação

### Example

```ts
import {
  Configuration,
  DisputesApi,
} from '@payzu/gateway';
import type { AcceptMerchantDisputeRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DisputesApi(config);

  const body = {
    // string | Identificador da contestação (chb_...).
    disputeId: chb_4TnW8xQcLb2MzYv7KdRh3E,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 71d08784-d6c1-414f-aa73-adb12b2a39e8,
  } satisfies AcceptMerchantDisputeRequest;

  try {
    const data = await api.acceptMerchantDispute(body);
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
| **disputeId** | `string` | Identificador da contestação (chb_...). | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**Dispute**](Dispute.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Contestação aceita |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **422** | Operação recusada |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## defendMerchantDispute

> Dispute defendMerchantDispute(disputeId, reason, document)

Defender uma contestação

### Example

```ts
import {
  Configuration,
  DisputesApi,
} from '@payzu/gateway';
import type { DefendMerchantDisputeRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DisputesApi(config);

  const body = {
    // string | Identificador da contestação (chb_...).
    disputeId: chb_4TnW8xQcLb2MzYv7KdRh3E,
    // string | Justificativa da defesa.
    reason: reason_example,
    // Blob | Um arquivo PDF, JPEG ou PNG de até 8 MB.
    document: BINARY_DATA_HERE,
  } satisfies DefendMerchantDisputeRequest;

  try {
    const data = await api.defendMerchantDispute(body);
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
| **disputeId** | `string` | Identificador da contestação (chb_...). | [Defaults to `undefined`] |
| **reason** | `string` | Justificativa da defesa. | [Defaults to `undefined`] |
| **document** | `Blob` | Um arquivo PDF, JPEG ou PNG de até 8 MB. | [Defaults to `undefined`] |

### Return type

[**Dispute**](Dispute.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Defesa enviada |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **413** | Documento acima do limite |  -  |
| **422** | Operação recusada |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getMerchantDispute

> Dispute getMerchantDispute(disputeId)

Consultar uma contestação

### Example

```ts
import {
  Configuration,
  DisputesApi,
} from '@payzu/gateway';
import type { GetMerchantDisputeRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DisputesApi(config);

  const body = {
    // string | Identificador da contestação (chb_...).
    disputeId: chb_4TnW8xQcLb2MzYv7KdRh3E,
  } satisfies GetMerchantDisputeRequest;

  try {
    const data = await api.getMerchantDispute(body);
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
| **disputeId** | `string` | Identificador da contestação (chb_...). | [Defaults to `undefined`] |

### Return type

[**Dispute**](Dispute.md)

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


## getMerchantDisputeDocument

> Blob getMerchantDisputeDocument(disputeId)

Baixar documento da contestação

### Example

```ts
import {
  Configuration,
  DisputesApi,
} from '@payzu/gateway';
import type { GetMerchantDisputeDocumentRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DisputesApi(config);

  const body = {
    // string | Identificador da contestação.
    disputeId: chb_4TnW8xQcLb2MzYv7KdRh3E,
  } satisfies GetMerchantDisputeDocumentRequest;

  try {
    const data = await api.getMerchantDisputeDocument(body);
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
| **disputeId** | `string` | Identificador da contestação. | [Defaults to `undefined`] |

### Return type

**Blob**

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/pdf`, `image/*`, `application/octet-stream`, `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Arquivo binário da defesa. |  * Content-Disposition - Nome original do documento de defesa em anexo (RFC 5987 UTF-8). <br>  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listMerchantDisputes

> DisputePage listMerchantDisputes(cursor, limit, createdFrom, createdTo, status, invoiceId)

Listar as contestações

### Example

```ts
import {
  Configuration,
  DisputesApi,
} from '@payzu/gateway';
import type { ListMerchantDisputesRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DisputesApi(config);

  const body = {
    // string | Copie o valor de next_cursor da página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2013-10-20,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2013-10-20,
    // 'received' | 'accepted' | 'defended' | Filtra pelo status da contestação. (optional)
    status: received,
    // string | Filtra pelo ID da fatura. (optional)
    invoiceId: invoiceId_example,
  } satisfies ListMerchantDisputesRequest;

  try {
    const data = await api.listMerchantDisputes(body);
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
| **status** | `received`, `accepted`, `defended` | Filtra pelo status da contestação. | [Optional] [Defaults to `undefined`] [Enum: received, accepted, defended] |
| **invoiceId** | `string` | Filtra pelo ID da fatura. | [Optional] [Defaults to `undefined`] |

### Return type

[**DisputePage**](DisputePage.md)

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

