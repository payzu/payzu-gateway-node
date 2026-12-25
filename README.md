# PayZu Gateway para Node.js

SDK oficial da API PayZu Gateway: faturas, assinaturas, planos, clientes, cartões, links de pagamento, contestações e webhooks.

IA: leia o [AGENTS.md](https://github.com/payzu/payzu-gateway-node/blob/main/AGENTS.md).

## Instalação

```bash
npm install @payzu/gateway
```

Node.js 18 ou superior.

## Primeira chamada

```js
import { Configuration, InvoicesApi } from '@payzu/gateway';

const configuration = new Configuration({
  basePath: 'https://api.gateway.sandbox.payzu.dev',
  accessToken: process.env.PAYZU_TOKEN,
});

const invoice = await new InvoicesApi(configuration).createMerchantInvoice({
  idempotencyKey: 'pedido-1234',
  createInvoiceRequest: {
    description: 'Pedido 1234',
    items: [{ name: 'Camiseta', quantity: 1, unitPrice: 9990 }],
    paymentMethods: ['pix', 'credit_card'],
    customer: { name: 'Maria Silva', email: 'maria@example.com', document: '52998224725' },
  },
});

console.log(invoice.id, invoice.url);
```

Valores são inteiros em centavos: `9990` é R$ 99,90.

## Ambientes

| Ambiente | Endereço |
|---|---|
| Teste | `https://api.gateway.sandbox.payzu.dev` |
| Produção | `https://api.payzu.io` |

Cada ambiente tem a sua chave.

## Erros

```js
import { ResponseError } from '@payzu/gateway';

try {
  // chamada
} catch (error) {
  if (!(error instanceof ResponseError)) throw error;
  const body = await error.response.json();
  console.error(error.response.status, body.code);
}
```

Decida pelo código, que não muda, e não pela mensagem.

## Classes

`InvoicesApi`, `SubscriptionsApi`, `PlansApi`, `CustomersApi`, `CardsApi`, `DisputesApi`, `WebhooksApi`, `SettingsApi`, `CheckoutApi`, `OauthApi`, `AccountApi`, `CurrenciesApi`, `PaymentsApi`, `RefundsApi`, `LinksApi`.

As operações e os campos de cada uma estão em [docs](https://github.com/payzu/payzu-gateway-node/tree/main/docs).

## Documentação

[docs.payzu.com.br](https://docs.payzu.com.br)

## Licença

MIT
