# Endpoints

A documentação da API fica na **raiz do monitor** (`/`), no mesmo padrão do `https://api.controleonline.com/`
(renderizador [Scalar](https://github.com/scalar/scalar), o mesmo do API Platform). O painel administrativo é
`/admin`: sem sessão, vai para `/login` e, depois do login, volta para a página pedida (padrão `/admin`).

| Rota | O que é | Autenticação |
| --- | --- | --- |
| `GET /` | Documentação interativa da API (HTML) | pública |
| `GET /docs.json` | Spec OpenAPI 3.1 | pública |
| `GET /health` | Healthcheck do monitor | pública |
| `GET /monitor/run` | Ciclo do monitor (cron web) | pública, **sem token** |
| `POST /monitor/register` | Auto-registro dos agentes | `Bearer <token da empresa>` |
| `GET/POST /login` | Login do painel (HTML) | pública |
| `GET/POST /setup` | Instalação e migrations (HTML) | aberta só na primeira instalação; depois, super-admin |
| `/admin/*` | Painel (veja [[Painel-admin]]) | sessão |

## Spec gerado a partir do código

O `/docs.json` é montado em tempo de execução (`App\OpenApi\SpecBuilder`) a partir das **rotas reais** do
Symfony: caminho, métodos e `operationId` vêm do roteador; resumo, autenticação, exemplos de request/response e
códigos de erro vêm do atributo `#[ApiDoc]` (`App\OpenApi\ApiDoc`) declarado no próprio método do controller.

- Rota pública nova sem `#[ApiDoc]` quebra o `OpenApiTest::testEveryPublicRouteIsDocumented`. Ficam de fora só
  `/admin/*`, `/logout`, `/` e `/docs.json`.
- O Scalar é carregado do jsDelivr com versão fixa e hash SRI (`templates/docs/index.html.twig`); para atualizar,
  troque a versão e o hash juntos.

## `GET /health`

Healthcheck no contrato padrão da Controle Online. Público. Não consulta o banco: responde 200 mesmo com o MySQL
fora. `Cache-Control: no-store`.

```json
{ "status": "ok", "version": "0.10.1", "timestamp": "2026-12-09T12:00:00+00:00" }
```

## `GET /monitor/run`

Executa um ciclo do monitor. É chamado pelo **cron web** externo (a hospedagem não tem cron frequente).

- Público, **sem token**: o lock, o `min_interval` de cada serviço e o `MONITOR_RUN_MAX_SECONDS` tornam chamadas
  extras inofensivas.
- A resposta traz só contadores (`checked`, `failed`, `deferred`, `transitions` como número), sem identificar
  clientes ou serviços. Com outro ciclo em andamento, responde 200 com `skipped`.
- O ciclo respeita `MONITOR_RUN_MAX_SECONDS`, abaixo do limite de execução da hospedagem.

Lê a configuração dos clientes do banco (usuário só leitura) pelo cache em disco com validade
`MONITOR_CATALOG_TTL`; veja [[Configuracao-do-cliente]] e [[Cache-em-disco]].

```json
{
  "monitor": "c3po",
  "version": "0.10.1",
  "startedAt": "2026-12-09T12:00:00+00:00",
  "durationMs": 812,
  "deadlineSeconds": 20,
  "clients": 3,
  "services": 14,
  "due": 5,
  "checked": 5,
  "failed": 1,
  "deferred": 0,
  "transitions": 1,
  "configErrors": {},
  "sourceErrors": {}
}
```

## `POST /monitor/register`

Auto-registro dos agentes de healthcheck (healthcheck-sdk, healthcheck-wordpress) com o **token da empresa**
(`Authorization: Bearer <token>`), gerado no painel e guardado só como hash no banco. Detalhes em
[[Registro-e-checks]].

```json
{
  "url": "https://api.acme.com.br/health",
  "name": "API Acme",
  "client": "acme",
  "version": "2.3.1",
  "environment": "production",
  "sdk": { "name": "healthcheck-sdk", "version": "1.2.0" }
}
```

| Status | Quando | Corpo |
| --- | --- | --- |
| 201 | primeiro registro da URL | `{"status":"registered","id":"…"}` |
| 200 | URL já registrada (atualizada) | `{"status":"registered","id":"…"}` |
| 401 | sem token, token inválido/regenerado ou empresa inativa (`WWW-Authenticate: Bearer`) | `{"error":"unauthorized"}` |
| 403 | `client` diferente do slug da empresa do token | `{"error":"token does not belong to this client"}` |
| 422 | payload inválido (`details` lista os erros) ou limite de serviços atingido | `{"error":"invalid payload","details":[…]}` |
