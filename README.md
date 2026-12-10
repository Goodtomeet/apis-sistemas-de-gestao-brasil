# APIs dos sistemas de gestão usados no Brasil

Dados abertos sobre as APIs de 20 sistemas usados por pequenas e médias empresas no Brasil: ERPs, marketplaces, lojas virtuais, CRMs e sistemas financeiros. Cada linha foi conferida na documentação oficial do fornecedor em 25/11/2026.

Em resumo: 16 avisam por webhook, 14 usam OAuth 2.0 e 10 têm ambiente de teste.

A versão para leitura, com uma página por sistema, está em [goodtomeet.com.br/comparativo-apis-sistemas-de-gestao](https://www.goodtomeet.com.br/comparativo-apis-sistemas-de-gestao).

## Arquivos

- `dados/apis.csv`: uma linha por sistema, separador vírgula, UTF-8.
- `dados/apis.json`: os mesmos dados, mais a lista de fontes de cada sistema.

## Campos

| Campo | O que traz |
| --- | --- |
| `sistema` | nome do sistema |
| `grupo` | ERP, marketplace, loja virtual, CRM ou financeiro |
| `tipo_api` | estilo da API (REST/JSON, GraphQL, POST com JSON ou SOAP) |
| `acesso` | como a integração se autentica |
| `oauth2` | `sim` quando o acesso usa OAuth 2.0 |
| `webhooks` | `sim`, `não` ou `não encontrado` |
| `ambiente_de_teste` | `sim`, `não` ou `não encontrado` |
| `limites` | limites de requisição publicados |
| `requisitos` | plano, cadastro ou aprovação exigidos |
| `acesso_detalhe`, `webhooks_detalhe`, `ambiente_de_teste_detalhe` | o que a documentação diz, em texto |
| `documentacao` | endereço da documentação oficial |
| `pagina` | página com a análise completa do sistema |
| `conferido_em` | data da conferência (AAAA-MM-DD) |
| `fontes` (só no JSON) | páginas consultadas e o que cada uma confirma |

`não encontrado` quer dizer que a documentação pública não fala do assunto. Não quer dizer que o recurso não existe.

## Tabela

| Sistema | Grupo | Tipo de API | Acesso | Webhooks | Ambiente de teste | Documentação |
| --- | --- | --- | --- | --- | --- | --- |
| [Bling](https://www.goodtomeet.com.br/integracao-bling) | Sistemas de gestão (ERP) | REST/JSON, API v3 | OAuth 2.0 (JWT) | sim | não | [link](https://developer.bling.com.br) |
| [Conta Azul](https://www.goodtomeet.com.br/integracao-conta-azul) | Sistemas de gestão (ERP) | REST com JSON | OAuth 2.0 | não | não | [link](https://developers.contaazul.com/) |
| [Omie](https://www.goodtomeet.com.br/integracao-omie) | Sistemas de gestão (ERP) | POST com JSON ou SOAP | App key e app secret | sim | sim | [link](https://developer.omie.com.br/service-list/) |
| [Sankhya](https://www.goodtomeet.com.br/integracao-sankhya) | Sistemas de gestão (ERP) | REST/JSON com OpenAPI em api.sankhya.com.br | OAuth 2.0 e X-Token | não | sim | [link](https://developer.sankhya.com.br/reference/guia-integracao) |
| [Tiny (Olist ERP)](https://www.goodtomeet.com.br/integracao-tiny) | Sistemas de gestão (ERP) | REST/JSON, API v3 | OAuth 2.0 | sim | não | [link](https://api-docs.erp.olist.com) |
| [TOTVS](https://www.goodtomeet.com.br/integracao-totvs) | Sistemas de gestão (ERP) | REST/JSON no servidor de cada instalação | Usuário de integração e token JWT | não | não | [link](https://github.com/totvs/ttalk-standard-message) |
| [Magalu](https://www.goodtomeet.com.br/integracao-magalu) | Marketplaces | REST/JSON, Open API Magalu em api.magalu.com | OAuth 2.0 (ID Magalu) | sim | sim | [link](https://developers.magalu.com/docs) |
| [Mercado Livre](https://www.goodtomeet.com.br/integracao-mercado-livre) | Marketplaces | REST com JSON em api.mercadolibre.com | OAuth 2.0 | sim | não | [link](https://developers.mercadolivre.com.br/) |
| [Shopee](https://www.goodtomeet.com.br/integracao-shopee) | Marketplaces | HTTP com JSON | Autorização da loja com token | sim | sim | [link](https://open.shopee.com/developer-guide/4) |
| [Nuvemshop](https://www.goodtomeet.com.br/integracao-nuvemshop) | Lojas virtuais | REST/JSON, Admin API com versões por data | OAuth 2 (token do app) | sim | sim | [link](https://nuvemshop.dev/api/getting-started) |
| [Shopify](https://www.goodtomeet.com.br/integracao-shopify) | Lojas virtuais | GraphQL | OAuth (app personalizado) | sim | sim | [link](https://shopify.dev/docs/api/admin-graphql) |
| [Tray](https://www.goodtomeet.com.br/integracao-tray) | Lojas virtuais | REST/JSON no endereço da própria loja | OAuth 2.0 (Consumer Key e Secret) | sim | não | [link](https://developers.tray.com.br/) |
| [VTEX](https://www.goodtomeet.com.br/integracao-vtex) | Lojas virtuais | REST/JSON, uma API por módulo | Chave de API (appKey e appToken) | sim | não | [link](https://developers.vtex.com/docs/api-reference) |
| [WooCommerce](https://www.goodtomeet.com.br/integracao-woocommerce) | Lojas virtuais | REST/JSON | Consumer key e secret | sim | não | [link](https://developer.woocommerce.com/docs/apis/rest-api/) |
| [HubSpot](https://www.goodtomeet.com.br/integracao-hubspot) | CRM e marketing | REST/JSON em api.hubapi.com, com versões por data | OAuth 2.0 ou token de app privado | sim | sim | [link](https://developers.hubspot.com/docs) |
| [Pipedrive](https://www.goodtomeet.com.br/integracao-pipedrive) | CRM e marketing | REST/JSON em {empresa}.pipedrive.com, rotas /api/v1 e /api/v2 | OAuth 2.0 ou token de API | sim | sim | [link](https://developers.pipedrive.com/docs/api/v1) |
| [Ploomes](https://www.goodtomeet.com.br/integracao-ploomes) | CRM e marketing | REST/JSON com OData | User-Key (usuário de integração) | sim | não | [link](https://developers.ploomes.com) |
| [RD Station](https://www.goodtomeet.com.br/integracao-rd-station) | CRM e marketing | REST/JSON em api.rd.services | OAuth 2.0 | sim | não | [link](https://developers.rdstation.com) |
| [Asaas](https://www.goodtomeet.com.br/integracao-asaas) | Financeiro e contabilidade | REST/JSON, API v3 | Chave de API com permissões | sim | sim | [link](https://docs.asaas.com) |
| [Domínio](https://www.goodtomeet.com.br/integracao-dominio) | Financeiro e contabilidade | REST | Chave do escritório (Onvio) | não encontrado | sim | [link](https://suporte.dominioatendimento.com/central/faces/solucao.html?codigo=8476) |

## Como usar

Os dados podem ser usados em sites, trabalhos e ferramentas, com citação da fonte: Good to Meet, [goodtomeet.com.br/comparativo-apis-sistemas-de-gestao](https://www.goodtomeet.com.br/comparativo-apis-sistemas-de-gestao). Licença [CC BY 4.0](LICENSE.md).

## Correções

APIs mudam. Se uma linha estiver desatualizada, abra uma issue com o link da documentação que mostra a mudança. A correção entra aqui e na página do sistema.
