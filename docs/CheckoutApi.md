# CheckoutApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createCheckoutPaymentLinkInvoice**](CheckoutApi.md#createcheckoutpaymentlinkinvoice) | **POST** /v2/checkout/links/{link_id}/invoices | Comprar pelo link |
| [**createCheckoutSubscription**](CheckoutApi.md#createcheckoutsubscription) | **POST** /v2/checkout/subscriptions | Criar uma assinatura pela página |
| [**getCheckoutInvoice**](CheckoutApi.md#getcheckoutinvoice) | **GET** /v2/checkout/invoices/{invoice_id} | Consultar uma fatura pela página |
| [**getCheckoutPayment**](CheckoutApi.md#getcheckoutpayment) | **GET** /v2/checkout/payments/{payment_id} | Consultar status do pagamento no checkout |
| [**getCheckoutPaymentLink**](CheckoutApi.md#getcheckoutpaymentlink) | **GET** /v2/checkout/links/{link_id} | Consultar um link de pagamento pela página |
| [**getCheckoutPlan**](CheckoutApi.md#getcheckoutplan) | **GET** /v2/checkout/plans/{plan_id} | Consultar um plano pela página |
| [**getCheckoutSubscription**](CheckoutApi.md#getcheckoutsubscription) | **GET** /v2/checkout/subscriptions/{subscription_id} | Consultar uma assinatura pela página |
| [**payCheckoutInvoice**](CheckoutApi.md#paycheckoutinvoice) | **POST** /v2/checkout/invoices/{invoice_id}/payments | Pagar uma fatura pela página |
| [**payCheckoutPaymentLink**](CheckoutApi.md#paycheckoutpaymentlink) | **POST** /v2/checkout/links/{link_id}/payments | Pagar pelo link no checkout |



## createCheckoutPaymentLinkInvoice

> CheckoutInvoice createCheckoutPaymentLinkInvoice(linkId)

Comprar pelo link

### Example

```ts
import {
  Configuration,
  CheckoutApi,
} from '@payzu/gateway';
import type { CreateCheckoutPaymentLinkInvoiceRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const api = new CheckoutApi();

  const body = {
    // string | Identificador do link de pagamento (pl_...).
    linkId: pl_gVRWtMpkRuCnRuqzEy28zv,
  } satisfies CreateCheckoutPaymentLinkInvoiceRequest;

  try {
    const data = await api.createCheckoutPaymentLinkInvoice(body);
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
| **linkId** | `string` | Identificador do link de pagamento (pl_...). | [Defaults to `undefined`] |

### Return type

[**CheckoutInvoice**](CheckoutInvoice.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Fatura criada |  -  |
| **400** | Requisição inválida |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **422** | Operação recusada |  -  |
| **429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createCheckoutSubscription

> CheckoutSubscription createCheckoutSubscription(checkoutCreateSubscriptionRequest)

Criar uma assinatura pela página

### Example

```ts
import {
  Configuration,
  CheckoutApi,
} from '@payzu/gateway';
import type { CreateCheckoutSubscriptionRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: checkoutKey
    apiKey: "YOUR API KEY",
  });
  const api = new CheckoutApi(config);

  const body = {
    // CheckoutCreateSubscriptionRequest
    checkoutCreateSubscriptionRequest: {"plan_id":"plan_oOsn4Cs4eayZ3LoytwzErn","payment_method":"credit_card","card_token":"UTYi5E0smwqD8P5U8pupcDtT1aIAbpgkc5HLQFGkb3I","fraud_analysis":{"finger_print_id":"6f1c2b9e-4a7d-4f3e-9b8c-1d2e3f4a5b6c","ip_address":"177.38.20.15","email":"maria.souza@example.com","host_name":"lojaexemplo.com.br","defined_fields":[{"id":1,"value":"Guest"},{"id":4,"value":"Web"},{"id":9,"value":"SIM"},{"id":83,"value":"Varejo"}]},"customer":{"name":"Maria Souza","email":"maria.souza@example.com","phone":"11987654321","document":"52998224725","birth_date":"1990-05-17","address":{"street":"Rua das Flores","number":"123","complement":"Apto 45","district":"Jardim Paulista","city":"São Paulo","state":"SP","zip_code":"01415000","country":"BR"}}},
  } satisfies CreateCheckoutSubscriptionRequest;

  try {
    const data = await api.createCheckoutSubscription(body);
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
| **checkoutCreateSubscriptionRequest** | [CheckoutCreateSubscriptionRequest](CheckoutCreateSubscriptionRequest.md) |  | |

### Return type

[**CheckoutSubscription**](CheckoutSubscription.md)

### Authorization

[checkoutKey](../README.md#checkoutKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Assinatura criada |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente ou inválida |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **422** | Operação recusada |  -  |
| **429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
| **500** | Erro interno |  -  |
| **502** | Cobrança sem confirmação |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCheckoutInvoice

> CheckoutInvoice getCheckoutInvoice(invoiceId)

Consultar uma fatura pela página

### Example

```ts
import {
  Configuration,
  CheckoutApi,
} from '@payzu/gateway';
import type { GetCheckoutInvoiceRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const api = new CheckoutApi();

  const body = {
    // string | ID da fatura.
    invoiceId: in_2WcN6xQmLb9TzYv4KdRh8E,
  } satisfies GetCheckoutInvoiceRequest;

  try {
    const data = await api.getCheckoutInvoice(body);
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

[**CheckoutInvoice**](CheckoutInvoice.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Requisição inválida |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCheckoutPayment

> CheckoutPaymentStatus getCheckoutPayment(paymentId)

Consultar status do pagamento no checkout

### Example

```ts
import {
  Configuration,
  CheckoutApi,
} from '@payzu/gateway';
import type { GetCheckoutPaymentRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const api = new CheckoutApi();

  const body = {
    // string | ID da tentativa de pagamento.
    paymentId: pay_8WcN2xQmLb5TzYv9KdRh4G,
  } satisfies GetCheckoutPaymentRequest;

  try {
    const data = await api.getCheckoutPayment(body);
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
| **paymentId** | `string` | ID da tentativa de pagamento. | [Defaults to `undefined`] |

### Return type

[**CheckoutPaymentStatus**](CheckoutPaymentStatus.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **404** | Não encontrado |  -  |
| **429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCheckoutPaymentLink

> CheckoutPaymentLink getCheckoutPaymentLink(linkId)

Consultar um link de pagamento pela página

### Example

```ts
import {
  Configuration,
  CheckoutApi,
} from '@payzu/gateway';
import type { GetCheckoutPaymentLinkRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const api = new CheckoutApi();

  const body = {
    // string | Identificador do link de pagamento (pl_...).
    linkId: pl_gVRWtMpkRuCnRuqzEy28zv,
  } satisfies GetCheckoutPaymentLinkRequest;

  try {
    const data = await api.getCheckoutPaymentLink(body);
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
| **linkId** | `string` | Identificador do link de pagamento (pl_...). | [Defaults to `undefined`] |

### Return type

[**CheckoutPaymentLink**](CheckoutPaymentLink.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Requisição inválida |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCheckoutPlan

> CheckoutPlan getCheckoutPlan(planId, type)

Consultar um plano pela página

### Example

```ts
import {
  Configuration,
  CheckoutApi,
} from '@payzu/gateway';
import type { GetCheckoutPlanRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: checkoutKey
    apiKey: "YOUR API KEY",
  });
  const api = new CheckoutApi(config);

  const body = {
    // string | ID ou slug do plano.
    planId: plano-mensal,
    // 'id' | 'slug' | Sem type, o Gateway trata valores que começam com plan_ como ID e os demais como slug. Para escolher a busca, envie id ou slug. (optional)
    type: slug,
  } satisfies GetCheckoutPlanRequest;

  try {
    const data = await api.getCheckoutPlan(body);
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
| **planId** | `string` | ID ou slug do plano. | [Defaults to `undefined`] |
| **type** | `id`, `slug` | Sem type, o Gateway trata valores que começam com plan_ como ID e os demais como slug. Para escolher a busca, envie id ou slug. | [Optional] [Defaults to `undefined`] [Enum: id, slug] |

### Return type

[**CheckoutPlan**](CheckoutPlan.md)

### Authorization

[checkoutKey](../README.md#checkoutKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente ou inválida |  -  |
| **404** | Não encontrado |  -  |
| **429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCheckoutSubscription

> CheckoutSubscriptionStatus getCheckoutSubscription(subscriptionId)

Consultar uma assinatura pela página

### Example

```ts
import {
  Configuration,
  CheckoutApi,
} from '@payzu/gateway';
import type { GetCheckoutSubscriptionRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: checkoutKey
    apiKey: "YOUR API KEY",
  });
  const api = new CheckoutApi(config);

  const body = {
    // string | ID da assinatura.
    subscriptionId: sub_EG9uphTcCTMvYBkHPKr4cc,
  } satisfies GetCheckoutSubscriptionRequest;

  try {
    const data = await api.getCheckoutSubscription(body);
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

[**CheckoutSubscriptionStatus**](CheckoutSubscriptionStatus.md)

### Authorization

[checkoutKey](../README.md#checkoutKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente ou inválida |  -  |
| **404** | Não encontrado |  -  |
| **429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## payCheckoutInvoice

> CheckoutInvoice payCheckoutInvoice(invoiceId, checkoutPayInvoiceRequest)

Pagar uma fatura pela página

### Example

```ts
import {
  Configuration,
  CheckoutApi,
} from '@payzu/gateway';
import type { PayCheckoutInvoiceRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const api = new CheckoutApi();

  const body = {
    // string | ID da fatura.
    invoiceId: in_3RtY8mKcVb5NwXz2QdLh7E,
    // CheckoutPayInvoiceRequest
    checkoutPayInvoiceRequest: {"method":"credit_card","installments":1,"card_token":"UTYi5E0smwqD8P5U8pupcDtT1aIAbpgkc5HLQFGkb3I","fraud_analysis":{"finger_print_id":"6f1c2b9e-4a7d-4f3e-9b8c-1d2e3f4a5b6c","ip_address":"177.38.20.15","email":"maria.souza@example.com","host_name":"lojaexemplo.com.br","defined_fields":[{"id":1,"value":"Guest"},{"id":4,"value":"Web"},{"id":9,"value":"SIM"},{"id":83,"value":"Varejo"}]}},
  } satisfies PayCheckoutInvoiceRequest;

  try {
    const data = await api.payCheckoutInvoice(body);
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
| **checkoutPayInvoiceRequest** | [CheckoutPayInvoiceRequest](CheckoutPayInvoiceRequest.md) |  | |

### Return type

[**CheckoutInvoice**](CheckoutInvoice.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Tentativa feita |  -  |
| **400** | Requisição inválida |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **422** | Operação recusada |  -  |
| **429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
| **500** | Erro interno |  -  |
| **502** | Cobrança sem confirmação |  -  |
| **503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## payCheckoutPaymentLink

> InvoicePaymentResult payCheckoutPaymentLink(linkId, checkoutPayLinkRequest)

Pagar pelo link no checkout

### Example

```ts
import {
  Configuration,
  CheckoutApi,
} from '@payzu/gateway';
import type { PayCheckoutPaymentLinkRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const api = new CheckoutApi();

  const body = {
    // string | ID do link de pagamento.
    linkId: pl_gVRWtMpkRuCnRuqzEy28zv,
    // CheckoutPayLinkRequest
    checkoutPayLinkRequest: {"method":"pix","customer":{"name":"João Lima","email":"joao.lima@example.com","phone":"21998765432","document":"11144477735"},"address":{"street":"Avenida Atlântica","number":"1702","district":"Copacabana","city":"Rio de Janeiro","state":"RJ","zip_code":"22021001","country":"BR"}},
  } satisfies PayCheckoutPaymentLinkRequest;

  try {
    const data = await api.payCheckoutPaymentLink(body);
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
| **checkoutPayLinkRequest** | [CheckoutPayLinkRequest](CheckoutPayLinkRequest.md) |  | |

### Return type

[**InvoicePaymentResult**](InvoicePaymentResult.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Pagamento criado |  -  |
| **403** | Acesso negado |  -  |
| **409** | Conflito |  -  |
| **422** | Operação recusada |  -  |
| **429** | Limite por IP |  * Retry-After - Segundos até a próxima tentativa. <br>  |
| **500** | Erro interno |  -  |
| **502** | Cobrança sem confirmação |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

