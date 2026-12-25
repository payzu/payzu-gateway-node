# PlansApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createMerchantPlan**](PlansApi.md#createmerchantplan) | **POST** /v2/plans | Criar um plano |
| [**deleteMerchantPlan**](PlansApi.md#deletemerchantplan) | **DELETE** /v2/plans/{plan_id} | Excluir um plano |
| [**getMerchantPlan**](PlansApi.md#getmerchantplan) | **GET** /v2/plans/{plan_id} | Consultar um plano |
| [**listMerchantPlanEvents**](PlansApi.md#listmerchantplanevents) | **GET** /v2/plans/{plan_id}/events | Listar histórico do plano |
| [**listMerchantPlans**](PlansApi.md#listmerchantplans) | **GET** /v2/plans | Listar os planos |
| [**updateMerchantPlan**](PlansApi.md#updatemerchantplan) | **PATCH** /v2/plans/{plan_id} | Alterar um plano |



## createMerchantPlan

> Plan createMerchantPlan(createPlanRequest, idempotencyKey)

Criar um plano

### Example

```ts
import {
  Configuration,
  PlansApi,
} from '@payzu/gateway';
import type { CreateMerchantPlanRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PlansApi(config);

  const body = {
    // CreatePlanRequest
    createPlanRequest: {"name":"Plano Mensal","description":"Acesso completo, cobrado todo mês","amount":15990,"recurrence":"monthly","payment_methods":["credit_card","pix"],"soft_descriptor":"LOJAEXEMPLO","settings":{"slug":"plano-mensal","redirect_url":"https://loja.example.com/bem-vindo"},"discount":{"type":"percentage","value":10,"cycles":3,"internal_description":"Campanha de lançamento","public_description":"10% nos 3 primeiros meses"},"metadata":{"linha":"assinaturas"}},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: fe774557-5c5b-48cf-a309-b8a09d620440,
  } satisfies CreateMerchantPlanRequest;

  try {
    const data = await api.createMerchantPlan(body);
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
| **createPlanRequest** | [CreatePlanRequest](CreatePlanRequest.md) |  | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**Plan**](Plan.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Plano criado |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **409** | Conflito |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteMerchantPlan

> deleteMerchantPlan(planId, idempotencyKey)

Excluir um plano

### Example

```ts
import {
  Configuration,
  PlansApi,
} from '@payzu/gateway';
import type { DeleteMerchantPlanRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PlansApi(config);

  const body = {
    // string | ID do plano.
    planId: plan_oOsn4Cs4eayZ3LoytwzErn,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: cefaa234-e2c9-46aa-94c3-a3e487be88a8,
  } satisfies DeleteMerchantPlanRequest;

  try {
    const data = await api.deleteMerchantPlan(body);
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
| **planId** | `string` | ID do plano. | [Defaults to `undefined`] |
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
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getMerchantPlan

> Plan getMerchantPlan(planId)

Consultar um plano

### Example

```ts
import {
  Configuration,
  PlansApi,
} from '@payzu/gateway';
import type { GetMerchantPlanRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PlansApi(config);

  const body = {
    // string | ID do plano.
    planId: plan_oOsn4Cs4eayZ3LoytwzErn,
  } satisfies GetMerchantPlanRequest;

  try {
    const data = await api.getMerchantPlan(body);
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
| **planId** | `string` | ID do plano. | [Defaults to `undefined`] |

### Return type

[**Plan**](Plan.md)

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


## listMerchantPlanEvents

> PlanEventPage listMerchantPlanEvents(planId, cursor, limit)

Listar histórico do plano

### Example

```ts
import {
  Configuration,
  PlansApi,
} from '@payzu/gateway';
import type { ListMerchantPlanEventsRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PlansApi(config);

  const body = {
    // string | ID do plano.
    planId: plan_oOsn4Cs4eayZ3LoytwzErn,
    // string | Cursor retornado em next_cursor na página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
  } satisfies ListMerchantPlanEventsRequest;

  try {
    const data = await api.listMerchantPlanEvents(body);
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
| **planId** | `string` | ID do plano. | [Defaults to `undefined`] |
| **cursor** | `string` | Cursor retornado em next_cursor na página anterior. | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Quantidade máxima de itens por página. | [Optional] [Defaults to `undefined`] |

### Return type

[**PlanEventPage**](PlanEventPage.md)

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


## listMerchantPlans

> PlanPage listMerchantPlans(cursor, limit, createdFrom, createdTo, status, recurrence, search)

Listar os planos

### Example

```ts
import {
  Configuration,
  PlansApi,
} from '@payzu/gateway';
import type { ListMerchantPlansRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PlansApi(config);

  const body = {
    // string | Copie o valor de next_cursor da página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2013-10-20,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2013-10-20,
    // 'active' | 'inactive' | 'deleted' | Filtra pelo status do plano. (optional)
    status: active,
    // 'monthly' | 'bimonthly' | 'quarterly' | 'semiannual' | 'annual' | Filtra pela periodicidade. (optional)
    recurrence: monthly,
    // string | Busca no nome do plano. (optional)
    search: search_example,
  } satisfies ListMerchantPlansRequest;

  try {
    const data = await api.listMerchantPlans(body);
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
| **status** | `active`, `inactive`, `deleted` | Filtra pelo status do plano. | [Optional] [Defaults to `undefined`] [Enum: active, inactive, deleted] |
| **recurrence** | `monthly`, `bimonthly`, `quarterly`, `semiannual`, `annual` | Filtra pela periodicidade. | [Optional] [Defaults to `undefined`] [Enum: monthly, bimonthly, quarterly, semiannual, annual] |
| **search** | `string` | Busca no nome do plano. | [Optional] [Defaults to `undefined`] |

### Return type

[**PlanPage**](PlanPage.md)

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


## updateMerchantPlan

> Plan updateMerchantPlan(planId, updatePlanRequest, idempotencyKey)

Alterar um plano

### Example

```ts
import {
  Configuration,
  PlansApi,
} from '@payzu/gateway';
import type { UpdateMerchantPlanRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PlansApi(config);

  const body = {
    // string | ID do plano.
    planId: plan_oOsn4Cs4eayZ3LoytwzErn,
    // UpdatePlanRequest
    updatePlanRequest: {"amount":16990,"discount":{"status":"inactive"}},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: bc28e5fa-f8e7-4920-a917-16e1fe3e8600,
  } satisfies UpdateMerchantPlanRequest;

  try {
    const data = await api.updateMerchantPlan(body);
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
| **planId** | `string` | ID do plano. | [Defaults to `undefined`] |
| **updatePlanRequest** | [UpdatePlanRequest](UpdatePlanRequest.md) |  | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**Plan**](Plan.md)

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
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

