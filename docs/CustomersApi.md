# CustomersApi

All URIs are relative to *https://api.payzu.io*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createMerchantCustomer**](CustomersApi.md#createmerchantcustomer) | **POST** /v2/customers | Criar um cliente |
| [**createMerchantCustomerAddress**](CustomersApi.md#createmerchantcustomeraddress) | **POST** /v2/customers/{customer_id}/addresses | Cadastrar endereço do cliente |
| [**createMerchantCustomerCard**](CustomersApi.md#createmerchantcustomercard) | **POST** /v2/customers/{customer_id}/cards | Salvar um cartão |
| [**createMerchantCustomerCardAuthentication**](CustomersApi.md#createmerchantcustomercardauthentication) | **POST** /v2/customers/{customer_id}/cards/{card_id}/authentications | Iniciar o 3DS com um cartão salvo |
| [**deleteMerchantCustomer**](CustomersApi.md#deletemerchantcustomer) | **DELETE** /v2/customers/{customer_id} | Excluir um cliente |
| [**deleteMerchantCustomerAddress**](CustomersApi.md#deletemerchantcustomeraddress) | **DELETE** /v2/customers/{customer_id}/addresses/{address_id} | Excluir endereço do cliente |
| [**deleteMerchantCustomerCard**](CustomersApi.md#deletemerchantcustomercard) | **DELETE** /v2/customers/{customer_id}/cards/{card_id} | Excluir um cartão salvo |
| [**getMerchantCustomer**](CustomersApi.md#getmerchantcustomer) | **GET** /v2/customers/{customer_id} | Consultar um cliente |
| [**getMerchantCustomerAddress**](CustomersApi.md#getmerchantcustomeraddress) | **GET** /v2/customers/{customer_id}/addresses/{address_id} | Consultar endereço do cliente |
| [**getMerchantCustomerCard**](CustomersApi.md#getmerchantcustomercard) | **GET** /v2/customers/{customer_id}/cards/{card_id} | Consultar um cartão salvo |
| [**listMerchantCustomerAddresses**](CustomersApi.md#listmerchantcustomeraddresses) | **GET** /v2/customers/{customer_id}/addresses | Listar endereços do cliente |
| [**listMerchantCustomerCards**](CustomersApi.md#listmerchantcustomercards) | **GET** /v2/customers/{customer_id}/cards | Listar os cartões salvos de um cliente |
| [**listMerchantCustomers**](CustomersApi.md#listmerchantcustomers) | **GET** /v2/customers | Listar os clientes |
| [**searchMerchantCustomers**](CustomersApi.md#searchmerchantcustomers) | **POST** /v2/customers/search | Buscar clientes |
| [**updateMerchantCustomer**](CustomersApi.md#updatemerchantcustomer) | **PATCH** /v2/customers/{customer_id} | Alterar um cliente |
| [**updateMerchantCustomerAddress**](CustomersApi.md#updatemerchantcustomeraddress) | **PATCH** /v2/customers/{customer_id}/addresses/{address_id} | Alterar endereço do cliente |
| [**updateMerchantCustomerCard**](CustomersApi.md#updatemerchantcustomercard) | **PATCH** /v2/customers/{customer_id}/cards/{card_id} | Alterar um cartão salvo |



## createMerchantCustomer

> Customer createMerchantCustomer(createCustomerRequest, idempotencyKey)

Criar um cliente

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { CreateMerchantCustomerRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // CreateCustomerRequest
    createCustomerRequest: {"name":"Maria Souza","email":"maria.souza@example.com","phone":"11987654321","document":"52998224725","birth_date":"1990-05-17","address":{"street":"Rua das Flores","number":"123","complement":"Apto 45","district":"Jardim Paulista","city":"São Paulo","state":"SP","zip_code":"01415000","country":"BR"},"metadata":{"crm_id":"88213"}},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 9ae8a736-66f4-439b-b9ab-fd8ea65fda89,
  } satisfies CreateMerchantCustomerRequest;

  try {
    const data = await api.createMerchantCustomer(body);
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
| **createCustomerRequest** | [CreateCustomerRequest](CreateCustomerRequest.md) |  | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**Customer**](Customer.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Cliente criado |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **409** | Conflito |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createMerchantCustomerAddress

> CustomerAddress createMerchantCustomerAddress(customerId, customerAddressRequest, idempotencyKey)

Cadastrar endereço do cliente

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { CreateMerchantCustomerAddressRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // CustomerAddressRequest
    customerAddressRequest: {"street":"Rua das Flores","number":"123","complement":"Apto 45","district":"Jardim Paulista","city":"São Paulo","state":"SP","zip_code":"01415000","country":"BR","is_primary":true},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 51527bab-d897-4720-aa2c-2d3b060be9a9,
  } satisfies CreateMerchantCustomerAddressRequest;

  try {
    const data = await api.createMerchantCustomerAddress(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **customerAddressRequest** | [CustomerAddressRequest](CustomerAddressRequest.md) |  | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**CustomerAddress**](CustomerAddress.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Endereço criado |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createMerchantCustomerCard

> SavedCard createMerchantCustomerCard(customerId, saveCustomerCardRequest)

Salvar um cartão

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { CreateMerchantCustomerCardRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // SaveCustomerCardRequest
    saveCustomerCardRequest: {"card_token":"UTYi5E0smwqD8P5U8pupcDtT1aIAbpgkc5HLQFGkb3I"},
  } satisfies CreateMerchantCustomerCardRequest;

  try {
    const data = await api.createMerchantCustomerCard(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **saveCustomerCardRequest** | [SaveCustomerCardRequest](SaveCustomerCardRequest.md) |  | |

### Return type

[**SavedCard**](SavedCard.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Cartão salvo |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **500** | Erro interno |  -  |
| **503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createMerchantCustomerCardAuthentication

> CardAuthentication createMerchantCustomerCardAuthentication(customerId, cardId, cardAuthenticationRequest)

Iniciar o 3DS com um cartão salvo

Crie uma sessão de uso único antes de autenticar uma compra avulsa em reais. Requer 3DS ativo e SDK compatível com savedAuthenticationId.

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { CreateMerchantCustomerCardAuthenticationRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // string | ID do cartão salvo.
    cardId: card_GL2pIWf5pznF4qwg2KKd5v,
    // CardAuthenticationRequest
    cardAuthenticationRequest: {"amount":10000,"external_reference":"pedido-1234"},
  } satisfies CreateMerchantCustomerCardAuthenticationRequest;

  try {
    const data = await api.createMerchantCustomerCardAuthentication(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **cardId** | `string` | ID do cartão salvo. | [Defaults to `undefined`] |
| **cardAuthenticationRequest** | [CardAuthenticationRequest](CardAuthenticationRequest.md) |  | |

### Return type

[**CardAuthentication**](CardAuthentication.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Sessão criada |  -  |
| **400** | Requisição inválida |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **404** | Não encontrado |  -  |
| **422** | Autenticação indisponível |  -  |
| **429** | Limite de 30 chamadas por minuto |  * Retry-After - Segundos até a próxima tentativa. <br>  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteMerchantCustomer

> deleteMerchantCustomer(customerId, idempotencyKey)

Excluir um cliente

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { DeleteMerchantCustomerRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: db2bcacd-dfee-4779-b5e9-c81db41edd14,
  } satisfies DeleteMerchantCustomerRequest;

  try {
    const data = await api.deleteMerchantCustomer(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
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


## deleteMerchantCustomerAddress

> deleteMerchantCustomerAddress(customerId, addressId, idempotencyKey)

Excluir endereço do cliente

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { DeleteMerchantCustomerAddressRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // string | ID do endereço.
    addressId: addr_9QmT4xWcLb7NzYv2KdRh6P,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 6fce3597-6e20-4730-bbc4-d6b36a7dd288,
  } satisfies DeleteMerchantCustomerAddressRequest;

  try {
    const data = await api.deleteMerchantCustomerAddress(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **addressId** | `string` | ID do endereço. | [Defaults to `undefined`] |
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
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteMerchantCustomerCard

> deleteMerchantCustomerCard(customerId, cardId, idempotencyKey)

Excluir um cartão salvo

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { DeleteMerchantCustomerCardRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // string | ID do cartão salvo.
    cardId: card_GL2pIWf5pznF4qwg2KKd5v,
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: acbf3a3a-e25e-4002-9fec-9dbbf4ef4458,
  } satisfies DeleteMerchantCustomerCardRequest;

  try {
    const data = await api.deleteMerchantCustomerCard(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **cardId** | `string` | ID do cartão salvo. | [Defaults to `undefined`] |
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


## getMerchantCustomer

> Customer getMerchantCustomer(customerId)

Consultar um cliente

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { GetMerchantCustomerRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
  } satisfies GetMerchantCustomerRequest;

  try {
    const data = await api.getMerchantCustomer(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |

### Return type

[**Customer**](Customer.md)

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


## getMerchantCustomerAddress

> CustomerAddress getMerchantCustomerAddress(customerId, addressId)

Consultar endereço do cliente

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { GetMerchantCustomerAddressRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // string | ID do endereço.
    addressId: addr_9QmT4xWcLb7NzYv2KdRh6P,
  } satisfies GetMerchantCustomerAddressRequest;

  try {
    const data = await api.getMerchantCustomerAddress(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **addressId** | `string` | ID do endereço. | [Defaults to `undefined`] |

### Return type

[**CustomerAddress**](CustomerAddress.md)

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


## getMerchantCustomerCard

> SavedCard getMerchantCustomerCard(customerId, cardId)

Consultar um cartão salvo

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { GetMerchantCustomerCardRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // string | ID do cartão salvo.
    cardId: card_GL2pIWf5pznF4qwg2KKd5v,
  } satisfies GetMerchantCustomerCardRequest;

  try {
    const data = await api.getMerchantCustomerCard(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **cardId** | `string` | ID do cartão salvo. | [Defaults to `undefined`] |

### Return type

[**SavedCard**](SavedCard.md)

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


## listMerchantCustomerAddresses

> CustomerAddressList listMerchantCustomerAddresses(customerId)

Listar endereços do cliente

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { ListMerchantCustomerAddressesRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
  } satisfies ListMerchantCustomerAddressesRequest;

  try {
    const data = await api.listMerchantCustomerAddresses(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |

### Return type

[**CustomerAddressList**](CustomerAddressList.md)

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


## listMerchantCustomerCards

> SavedCardList listMerchantCustomerCards(customerId, cursor, limit, createdFrom, createdTo)

Listar os cartões salvos de um cliente

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { ListMerchantCustomerCardsRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // string | Copie o valor de next_cursor da página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2013-10-20,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2013-10-20,
  } satisfies ListMerchantCustomerCardsRequest;

  try {
    const data = await api.listMerchantCustomerCards(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **cursor** | `string` | Copie o valor de next_cursor da página anterior. | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Quantidade máxima de itens por página. | [Optional] [Defaults to `undefined`] |
| **createdFrom** | `Date` | Criados a partir deste dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |
| **createdTo** | `Date` | Criados até este dia, no horário de Brasília. | [Optional] [Defaults to `undefined`] |

### Return type

[**SavedCardList**](SavedCardList.md)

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


## listMerchantCustomers

> CustomerPage listMerchantCustomers(cursor, limit, createdFrom, createdTo, search, subscriptionStatus, planId)

Listar os clientes

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { ListMerchantCustomersRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | Copie o valor de next_cursor da página anterior. (optional)
    cursor: cursor_example,
    // number | Quantidade máxima de itens por página. (optional)
    limit: 20,
    // Date | Criados a partir deste dia, no horário de Brasília. (optional)
    createdFrom: 2013-10-20,
    // Date | Criados até este dia, no horário de Brasília. (optional)
    createdTo: 2013-10-20,
    // string | Busca no nome, no e-mail, no documento ou no celular do cliente. (optional)
    search: search_example,
    // 'active' | 'canceled' | 'incomplete' | Clientes com assinatura neste status. (optional)
    subscriptionStatus: active,
    // string | Clientes com assinatura deste plano. (optional)
    planId: plan_oOsn4Cs4eayZ3LoytwzErn,
  } satisfies ListMerchantCustomersRequest;

  try {
    const data = await api.listMerchantCustomers(body);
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
| **search** | `string` | Busca no nome, no e-mail, no documento ou no celular do cliente. | [Optional] [Defaults to `undefined`] |
| **subscriptionStatus** | `active`, `canceled`, `incomplete` | Clientes com assinatura neste status. | [Optional] [Defaults to `undefined`] [Enum: active, canceled, incomplete] |
| **planId** | `string` | Clientes com assinatura deste plano. | [Optional] [Defaults to `undefined`] |

### Return type

[**CustomerPage**](CustomerPage.md)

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


## searchMerchantCustomers

> CustomerPage searchMerchantCustomers(searchCustomersRequest)

Buscar clientes

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { SearchMerchantCustomersRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // SearchCustomersRequest
    searchCustomersRequest: {"document":"52998224725","limit":20},
  } satisfies SearchMerchantCustomersRequest;

  try {
    const data = await api.searchMerchantCustomers(body);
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
| **searchCustomersRequest** | [SearchCustomersRequest](SearchCustomersRequest.md) |  | |

### Return type

[**CustomerPage**](CustomerPage.md)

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


## updateMerchantCustomer

> Customer updateMerchantCustomer(customerId, updateCustomerRequest, idempotencyKey)

Alterar um cliente

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { UpdateMerchantCustomerRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // UpdateCustomerRequest
    updateCustomerRequest: {"notifications_disabled":true},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 0884b244-059b-40a7-9ab4-111917c90202,
  } satisfies UpdateMerchantCustomerRequest;

  try {
    const data = await api.updateMerchantCustomer(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **updateCustomerRequest** | [UpdateCustomerRequest](UpdateCustomerRequest.md) |  | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**Customer**](Customer.md)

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


## updateMerchantCustomerAddress

> CustomerAddress updateMerchantCustomerAddress(customerId, addressId, updateCustomerAddressRequest, idempotencyKey)

Alterar endereço do cliente

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { UpdateMerchantCustomerAddressRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // string | ID do endereço.
    addressId: addr_9QmT4xWcLb7NzYv2KdRh6P,
    // UpdateCustomerAddressRequest
    updateCustomerAddressRequest: {"complement":"Apto 46"},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: e4b234d7-1a7c-4c98-b149-01bfcf24624f,
  } satisfies UpdateMerchantCustomerAddressRequest;

  try {
    const data = await api.updateMerchantCustomerAddress(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **addressId** | `string` | ID do endereço. | [Defaults to `undefined`] |
| **updateCustomerAddressRequest** | [UpdateCustomerAddressRequest](UpdateCustomerAddressRequest.md) |  | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**CustomerAddress**](CustomerAddress.md)

### Authorization

[merchantApiKey](../README.md#merchantApiKey), [oauthBearer](../README.md#oauthBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Sucesso |  -  |
| **401** | Chave ausente, inválida ou expirada |  -  |
| **403** | Acesso negado |  -  |
| **500** | Erro interno |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateMerchantCustomerCard

> SavedCard updateMerchantCustomerCard(customerId, cardId, updateCustomerCardRequest, idempotencyKey)

Alterar um cartão salvo

### Example

```ts
import {
  Configuration,
  CustomersApi,
} from '@payzu/gateway';
import type { UpdateMerchantCustomerCardRequest } from '@payzu/gateway';

async function example() {
  console.log("🚀 Testing @payzu/gateway SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: merchantApiKey
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: oauthBearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CustomersApi(config);

  const body = {
    // string | ID do cliente.
    customerId: cus_bdQT0ls1QMIXVuhngvhbwC,
    // string | ID do cartão salvo.
    cardId: card_GL2pIWf5pznF4qwg2KKd5v,
    // UpdateCustomerCardRequest
    updateCustomerCardRequest: {"expiration_month":12,"expiration_year":2031},
    // string | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. (optional)
    idempotencyKey: 91649731-09aa-49a7-92e9-ded53f812c35,
  } satisfies UpdateMerchantCustomerCardRequest;

  try {
    const data = await api.updateMerchantCustomerCard(body);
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
| **customerId** | `string` | ID do cliente. | [Defaults to `undefined`] |
| **cardId** | `string` | ID do cartão salvo. | [Defaults to `undefined`] |
| **updateCustomerCardRequest** | [UpdateCustomerCardRequest](UpdateCustomerCardRequest.md) |  | |
| **idempotencyKey** | `string` | Opcional. Envie uma chave única para poder repetir a chamada com segurança em até 24 horas. | [Optional] [Defaults to `undefined`] |

### Return type

[**SavedCard**](SavedCard.md)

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
| **503** | Serviço indisponível |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

