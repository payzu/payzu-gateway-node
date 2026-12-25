# PaymentsApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getMerchantPayment**](PaymentsApi.md#getmerchantpayment) | **GET** /v2/payments/{payment_id} | Consultar um pagamento |
| [**listMerchantPayments**](PaymentsApi.md#listmerchantpayments) | **GET** /v2/payments | Listar pagamentos |



## getMerchantPayment

> Payment getMerchantPayment(paymentId)

Consultar um pagamento

### Example

```ts
import {
  Configuration,
  PaymentsApi,
} from '@payzu/gateway';
import type { GetMerchantPaymentRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PaymentsApi(config);

  const body = {
    // string | ID da tentativa de pagamento.
    paymentId: pay_Nfa3VKU4p0ojE3jMQeunRD,
  } satisfies GetMerchantPaymentRequest;

  try {
    const data = await api.getMerchantPayment(body);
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

[**Payment**](Payment.md)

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


## listMerchantPayments

> PaymentPage listMerchantPayments(cursor, limit, createdFrom, createdTo, status, method, invoiceId, customerId)

Listar pagamentos

### Example

```ts
import {
  Configuration,
  PaymentsApi,
} from '@payzu/gateway';
import type { ListMerchantPaymentsRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PaymentsApi(config);

  const body = {
    // string | Cursor retornado em next_cursor na página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2013-10-20,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2013-10-20,
    // 'pending' | 'processing' | 'paid' | 'failed' | 'expired' | 'error' | 'canceled' | 'refund_requested' | 'refunded' | 'chargedback' | Status da tentativa de pagamento. (optional)
    status: status_example,
    // 'credit_card' | 'pix' | 'boleto' | Meio de pagamento. (optional)
    method: method_example,
    // string | Filtra pela fatura. (optional)
    invoiceId: in_3RtY8mKcVb5NwXz2QdLh7E,
    // string | Filtra pelo ID do cliente. (optional)
    customerId: customerId_example,
  } satisfies ListMerchantPaymentsRequest;

  try {
    const data = await api.listMerchantPayments(body);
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
| **status** | `pending`, `processing`, `paid`, `failed`, `expired`, `error`, `canceled`, `refund_requested`, `refunded`, `chargedback` | Status da tentativa de pagamento. | [Optional] [Defaults to `undefined`] [Enum: pending, processing, paid, failed, expired, error, canceled, refund_requested, refunded, chargedback] |
| **method** | `credit_card`, `pix`, `boleto` | Meio de pagamento. | [Optional] [Defaults to `undefined`] [Enum: credit_card, pix, boleto] |
| **invoiceId** | `string` | Filtra pela fatura. | [Optional] [Defaults to `undefined`] |
| **customerId** | `string` | Filtra pelo ID do cliente. | [Optional] [Defaults to `undefined`] |

### Return type

[**PaymentPage**](PaymentPage.md)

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

