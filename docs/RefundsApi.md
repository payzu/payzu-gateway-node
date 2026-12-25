# RefundsApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getMerchantRefund**](RefundsApi.md#getmerchantrefund) | **GET** /v2/refunds/{refund_id} | Consultar um estorno |
| [**listMerchantRefunds**](RefundsApi.md#listmerchantrefunds) | **GET** /v2/refunds | Listar estornos |



## getMerchantRefund

> Refund getMerchantRefund(refundId)

Consultar um estorno

### Example

```ts
import {
  Configuration,
  RefundsApi,
} from '@payzu/gateway';
import type { GetMerchantRefundRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new RefundsApi(config);

  const body = {
    // string | ID do estorno.
    refundId: rfd_2PxL8mQcVb6NwYz4KdTh9R,
  } satisfies GetMerchantRefundRequest;

  try {
    const data = await api.getMerchantRefund(body);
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
| **refundId** | `string` | ID do estorno. | [Defaults to `undefined`] |

### Return type

[**Refund**](Refund.md)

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


## listMerchantRefunds

> RefundPage listMerchantRefunds(cursor, limit, createdFrom, createdTo, status, paymentId)

Listar estornos

### Example

```ts
import {
  Configuration,
  RefundsApi,
} from '@payzu/gateway';
import type { ListMerchantRefundsRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new RefundsApi(config);

  const body = {
    // string | Cursor retornado em next_cursor na página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2013-10-20,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2013-10-20,
    // 'requested' | 'confirmed' | 'failed' | Status do estorno. (optional)
    status: confirmed,
    // string | ID do pagamento estornado. (optional)
    paymentId: paymentId_example,
  } satisfies ListMerchantRefundsRequest;

  try {
    const data = await api.listMerchantRefunds(body);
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
| **status** | `requested`, `confirmed`, `failed` | Status do estorno. | [Optional] [Defaults to `undefined`] [Enum: requested, confirmed, failed] |
| **paymentId** | `string` | ID do pagamento estornado. | [Optional] [Defaults to `undefined`] |

### Return type

[**RefundPage**](RefundPage.md)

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

