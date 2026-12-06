# Registro e checks

Task: [app-community#1855](https://github.com/ControleOnline/app-community/issues/1855).

## De onde vêm os serviços

Cada execução de `/monitor/run` junta três fontes por cliente. Quando o mesmo id aparece em mais de uma,
vale a primeira: arquivo > SDK > banco.

| Fonte | Origem | Contrato do SDK |
|---|---|---|
| `file` | `monitors:` do arquivo `config/clients/<cliente>.yaml` | só com `contract: true` |
| `sdk` | auto-registro do [healthcheck-sdk](https://github.com/ControleOnline/healthcheck-sdk) | sempre |
| `database` | tenancies do banco do cliente ([[Banco-do-cliente]]) | quando a URL termina em `/health` |

Uma empresa com banco cadastrado e sem arquivo é monitorada com as configurações padrão.

## Auto-registro (`POST /monitor/register`)

- Autenticação: `Authorization: Bearer <token de registro do cliente>`.
- O token é gerado pelo company-admin em **Configurações → SDK de healthcheck** e aparece **uma única vez**.
  No arquivo do cliente fica só o hash (`registration.token_hash: sha256:...`).
- Corpo (contrato `registration.schema.json` do SDK): `url`, `name`, `client`, `version`, `environment`, `sdk`.
- Respostas: `201` criado, `200` atualizado (idempotente pela URL), `401` token inválido,
  `403` token de outro cliente, `422` corpo inválido ou limite de 200 serviços por cliente.
- Os registros ficam em `var/monitor/registrations/<cliente>.json`. Remover um registro pelo painel é seguro:
  se o SDK continuar ativo, ele se registra de novo.

## Ciclo de checks

1. Lock `monitor-run` (FlockStore em `var/monitor/lock`): uma segunda chamada simultânea responde `skipped`.
2. Só checa o que está **devido** (`min_interval`, padrão 60 s), começando pelos checados há mais tempo.
3. Checks em paralelo (Guzzle Pool, 10 por vez). Antes de cada lote confere se ainda cabe no
   `MONITOR_RUN_MAX_SECONDS`; o que não cabe fica como `deferred` para a próxima chamada.
4. Um check falha por: erro de conexão/timeout, status diferente do esperado, `503`, ou, com contrato,
   JSON inválido ou `status: down`.
5. Estado por serviço: `unknown` → `up`/`down`. Só vira `down` depois de `alerts.confirm_failures`
   falhas seguidas (padrão 2). Transições (exceto `unknown → up`) aparecem no resumo e alimentam os alertas.
6. Estado e histórico (100 checks) em `var/monitor/state/<cliente>.json`. Serviços que somem das fontes
   são removidos depois de 7 dias.

## Painel

**Serviços** (`/admin/company/{id}/services`): status, último check, tempo de resposta e fonte; os `down`
aparecem primeiro. O detalhe mostra o histórico, o último erro (mensagem segura, sem segredos) e as métricas
do contrato (memória, CPU, disco). Cada usuário vê só a própria empresa; super-admin vê todas.
