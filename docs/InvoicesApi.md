# InvoicesApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**cancelMerchantInvoice**](InvoicesApi.md#cancelmerchantinvoice) | **POST** /v2/invoices/{invoice_id}/cancellations | Cancelar uma fatura |
| [**createMerchantInvoice**](InvoicesApi.md#createmerchantinvoice) | **POST** /v2/invoices | Criar uma fatura |
| [**getMerchantInvoice**](InvoicesApi.md#getmerchantinvoice) | **GET** /v2/invoices/{invoice_id} | Consultar uma fatura |
| [**listMerchantInvoices**](InvoicesApi.md#listmerchantinvoices) | **GET** /v2/invoices | Listar as faturas |
| [**payMerchantInvoice**](InvoicesApi.md#paymerchantinvoice) | **POST** /v2/invoices/{invoice_id}/payments | Pagar uma fatura |
| [**refundMerchantInvoice**](InvoicesApi.md#refundmerchantinvoice) | **POST** /v2/invoices/{invoice_id}/refunds | Estornar uma fatura |
| [**searchMerchantInvoices**](InvoicesApi.md#searchmerchantinvoices) | **POST** /v2/invoices/search | Buscar faturas |
| [**sendMerchantInvoiceNotification**](InvoicesApi.md#sendmerchantinvoicenotification) | **POST** /v2/invoices/{invoice_id}/notifications | Enviar uma fatura ao cliente |



## cancelMerchantInvoice

> Invoice cancelMerchantInvoice(invoiceId, idempotencyKey, cancelInvoiceRequest)

Cancelar uma fatura

### Example

```ts
import {
  Configuration,
  InvoicesApi,
} from '@payzu/gateway';
import type { CancelMerchantInvoiceRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new InvoicesApi(config);

  const body = {
    // string | ID da fatura.
    invoiceId: in_2WcN6xQmLb9TzYv4KdRh8E,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 00338f3d-5c34-4866-a535-1f66854bd272,
    // CancelInvoiceRequest | Para cancelar a fatura sem registrar uma observação, envie a requisição sem corpo. (optional)
    cancelInvoiceRequest: {"note":"Pedido desistido pelo cliente"},
  } satisfies CancelMerchantInvoiceRequest;

  try {
    const data = await api.cancelMerchantInvoice(body);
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
| **invoiceId** | `string` | ID da fatura. | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |
| **cancelInvoiceRequest** | [CancelInvoiceRequest](CancelInvoiceRequest.md) | Para cancelar a fatura sem registrar uma observação, envie a requisição sem corpo. | [Optional] |

### Return type

[**Invoice**](Invoice.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Fatura cancelada |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createMerchantInvoice

> Invoice createMerchantInvoice(idempotencyKey, createInvoiceRequest)

Criar uma fatura

### Example

```ts
import {
  Configuration,
  InvoicesApi,
} from '@payzu/gateway';
import type { CreateMerchantInvoiceRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new InvoicesApi(config);

  const body = {
    // string | Obrigatória. Chave única para evitar cobrança duplicada. Se perder a resposta, repita a mesma chave e o mesmo corpo em até 24 horas.
    idempotencyKey: a3f1c9e2-7b4d-4e8a-9c6f-1d2e3f4a5b6c,
    // CreateInvoiceRequest
    createInvoiceRequest: {"description":"Pedido 1234","external_reference":"pedido-1234","amount":10000,"customer":{"name":"Maria Souza","email":"maria@exemplo.com.br","document":"52998224725","document_type":"cpf"},"payment_methods":["credit_card"],"payment":{"method":"credit_card","credit_card":{"card_token":"UTYi5E0smwqD8P5U8pupcDtT1aIAbpgkc5HLQFGkb3I","installments":1}}},
  } satisfies CreateMerchantInvoiceRequest;

  try {
    const data = await api.createMerchantInvoice(body);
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
| **idempotencyKey** | `string` | Obrigatória. Chave única para evitar cobrança duplicada. Se perder a resposta, repita a mesma chave e o mesmo corpo em até 24 horas. | [Defaults to `undefined`] |
| **createInvoiceRequest** | [CreateInvoiceRequest](CreateInvoiceRequest.md) |  | |

### Return type

[**Invoice**](Invoice.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Fatura criada |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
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


## getMerchantInvoice

> InvoiceDetail getMerchantInvoice(invoiceId)

Consultar uma fatura

### Example

```ts
import {
  Configuration,
  InvoicesApi,
} from '@payzu/gateway';
import type { GetMerchantInvoiceRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new InvoicesApi(config);

  const body = {
    // string | ID da fatura.
    invoiceId: in_3RtY8mKcVb5NwXz2QdLh7E,
  } satisfies GetMerchantInvoiceRequest;

  try {
    const data = await api.getMerchantInvoice(body);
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
| **invoiceId** | `string` | ID da fatura. | [Defaults to `undefined`] |

### Return type

[**InvoiceDetail**](InvoiceDetail.md)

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


## listMerchantInvoices

> InvoicePage listMerchantInvoices(cursor, limit, createdFrom, createdTo, status, paymentMethod, customerId, subscriptionId, paymentLinkId, externalReference, dueFrom, dueTo, paidFrom, paidTo, updatedFrom, updatedTo, search)

Listar as faturas

### Example

```ts
import {
  Configuration,
  InvoicesApi,
} from '@payzu/gateway';
import type { ListMerchantInvoicesRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new InvoicesApi(config);

  const body = {
    // string | Copie o valor de next_cursor da página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2026-12-01,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2026-12-31,
    // 'pending' | 'paid' | 'canceled' | 'expired' | 'refunded' | 'chargedback' | Filtra pelo status da fatura. (optional)
    status: paid,
    // 'credit_card' | 'pix' | 'boleto' | Faturas com alguma tentativa neste meio de pagamento. (optional)
    paymentMethod: credit_card,
    // string | Filtra pelo ID do cliente. (optional)
    customerId: customerId_example,
    // string | Filtra pelo ID da assinatura. (optional)
    subscriptionId: subscriptionId_example,
    // string | Filtra pelo ID do link de pagamento. (optional)
    paymentLinkId: paymentLinkId_example,
    // string | Filtra pela sua referência. (optional)
    externalReference: externalReference_example,
    // Date | Vencimento a partir deste dia, no horário de Brasília. (optional)
    dueFrom: 2013-10-20,
    // Date | Vencimento até este dia, no horário de Brasília. (optional)
    dueTo: 2013-10-20,
    // Date | Pagas a partir deste dia, no horário de Brasília. (optional)
    paidFrom: 2013-10-20,
    // Date | Pagas até este dia, no horário de Brasília. (optional)
    paidTo: 2013-10-20,
    // Date | Inclua alterações a partir deste dia, no horário de Brasília. (optional)
    updatedFrom: 2013-10-20,
    // Date | Alteradas até este dia, no horário de Brasília. (optional)
    updatedTo: 2013-10-20,
    // string | Busca na descrição, na sua referência e no ID da fatura. (optional)
    search: search_example,
  } satisfies ListMerchantInvoicesRequest;

  try {
    const data = await api.listMerchantInvoices(body);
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
| **status** | `pending`, `paid`, `canceled`, `expired`, `refunded`, `chargedback` | Filtra pelo status da fatura. | [Optional] [Defaults to `undefined`] [Enum: pending, paid, canceled, expired, refunded, chargedback] |
| **paymentMethod** | `credit_card`, `pix`, `boleto` | Faturas com alguma tentativa neste meio de pagamento. | [Optional] [Defaults to `undefined`] [Enum: credit_card, pix, boleto] |
| **customerId** | `string` | Filtra pelo ID do cliente. | [Optional] [Defaults to `undefined`] |
| **subscriptionId** | `string` | Filtra pelo ID da assinatura. | [Optional] [Defaults to `undefined`] |
| **paymentLinkId** | `string` | Filtra pelo ID do link de pagamento. | [Optional] [Defaults to `undefined`] |
| **externalReference** | `string` | Filtra pela sua referência. | [Optional] [Defaults to `undefined`] |
| **dueFrom** | `Date` | Vencimento a partir deste dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **dueTo** | `Date` | Vencimento até este dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **paidFrom** | `Date` | Pagas a partir deste dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **paidTo** | `Date` | Pagas até este dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **updatedFrom** | `Date` | Inclua alterações a partir deste dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **updatedTo** | `Date` | Alteradas até este dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **search** | `string` | Busca na descrição, na sua referência e no ID da fatura. | [Optional] [Defaults to `undefined`] |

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


## payMerchantInvoice

> InvoiceDetail payMerchantInvoice(invoiceId, idempotencyKey, payInvoiceRequest)

Pagar uma fatura

### Example

```ts
import {
  Configuration,
  InvoicesApi,
} from '@payzu/gateway';
import type { PayMerchantInvoiceRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new InvoicesApi(config);

  const body = {
    // string | ID da fatura.
    invoiceId: in_3RtY8mKcVb5NwXz2QdLh7E,
    // string | Repita esta chave e o mesmo corpo se perder a resposta.
    idempotencyKey: 8e24a4bf-85e4-4a96-af65-694d3336c9f1,
    // PayInvoiceRequest
    payInvoiceRequest: {"method":"credit_card","credit_card":{"saved_card_id":"card_GL2pIWf5pznF4qwg2KKd5v","installments":1}},
  } satisfies PayMerchantInvoiceRequest;

  try {
    const data = await api.payMerchantInvoice(body);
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
| **invoiceId** | `string` | ID da fatura. | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Repita esta chave e o mesmo corpo se perder a resposta. | [Defaults to `undefined`] |
| **payInvoiceRequest** | [PayInvoiceRequest](PayInvoiceRequest.md) |  | |

### Return type

[**InvoiceDetail**](InvoiceDetail.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Tentativa feita |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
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


## refundMerchantInvoice

> Refund refundMerchantInvoice(invoiceId, idempotencyKey, refundInvoiceRequest)

Estornar uma fatura

Confira o pagamento mais recente com status paid. A API aceita estorno integral de cartão ou Pix. Se o pagamento for por boleto, a API retorna 422 com PZ400 e não cria um estorno.

### Example

```ts
import {
  Configuration,
  InvoicesApi,
} from '@payzu/gateway';
import type { RefundMerchantInvoiceRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new InvoicesApi(config);

  const body = {
    // string | ID da fatura.
    invoiceId: in_7Kd2QmXvB9LtYc4WnRz8Hs,
    // string | Repita esta chave e o mesmo corpo se perder a resposta.
    idempotencyKey: e2cc624a-7f7a-4219-850e-c93991139d00,
    // RefundInvoiceRequest | Sem corpo, a API usa refund_cancels_subscription da conta. O cabeçalho Idempotency-Key continua obrigatório. (optional)
    refundInvoiceRequest: {"cancels_subscription":false},
  } satisfies RefundMerchantInvoiceRequest;

  try {
    const data = await api.refundMerchantInvoice(body);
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
| **invoiceId** | `string` | ID da fatura. | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Repita esta chave e o mesmo corpo se perder a resposta. | [Defaults to `undefined`] |
| **refundInvoiceRequest** | [RefundInvoiceRequest](RefundInvoiceRequest.md) | Sem corpo, a API usa refund_cancels_subscription da conta. O cabeçalho Idempotency-Key continua obrigatório. | [Optional] |

### Return type

[**Refund**](Refund.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Estorno pedido |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **422** | Operação recusada. Se o pagamento selecionado for por boleto, a API retorna PZ400. Se a fatura não tiver um pagamento com status paid, retorna PZ407. |  * Idempotent-Replayed - O valor true indica que a API recuperou a primeira resposta para esta chave. <br>  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## searchMerchantInvoices

> InvoicePage searchMerchantInvoices(searchInvoicesRequest)

Buscar faturas

### Example

```ts
import {
  Configuration,
  InvoicesApi,
} from '@payzu/gateway';
import type { SearchMerchantInvoicesRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new InvoicesApi(config);

  const body = {
    // SearchInvoicesRequest
    searchInvoicesRequest: {"customer_id":"cus_bdQT0ls1QMIXVuhngvhbwC","status":"paid","paid_from":"2026-12-01","paid_to":"2026-12-31","limit":20},
  } satisfies SearchMerchantInvoicesRequest;

  try {
    const data = await api.searchMerchantInvoices(body);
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
| **searchInvoicesRequest** | [SearchInvoicesRequest](SearchInvoicesRequest.md) |  | |

### Return type

[**InvoicePage**](InvoicePage.md)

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


## sendMerchantInvoiceNotification

> NotificationDispatch sendMerchantInvoiceNotification(invoiceId, idempotencyKey, notifyInvoiceRequest)

Enviar uma fatura ao cliente

### Example

```ts
import {
  Configuration,
  InvoicesApi,
} from '@payzu/gateway';
import type { SendMerchantInvoiceNotificationRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new InvoicesApi(config);

  const body = {
    // string | ID da fatura.
    invoiceId: in_2WcN6xQmLb9TzYv4KdRh8E,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: fad4f53a-f475-42fc-b5ae-5000cb946a4a,
    // NotifyInvoiceRequest | Se enviar a requisição sem corpo, o cliente recebe o aviso por e-mail. (optional)
    notifyInvoiceRequest: {"channel":"email"},
  } satisfies SendMerchantInvoiceNotificationRequest;

  try {
    const data = await api.sendMerchantInvoiceNotification(body);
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
| **invoiceId** | `string` | ID da fatura. | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |
| **notifyInvoiceRequest** | [NotifyInvoiceRequest](NotifyInvoiceRequest.md) | Se enviar a requisição sem corpo, o cliente recebe o aviso por e-mail. | [Optional] |

### Return type

[**NotificationDispatch**](NotificationDispatch.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Aviso criado |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **422** | Operação recusada |  -  |
| **429** | Uma vez por hora |  -  |
| **500** | Erro interno |  -  |
| **503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

