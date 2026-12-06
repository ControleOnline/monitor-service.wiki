# Banco do cliente (servidores no modelo multi-tenancy)

O admin da empresa cadastra a conexão MySQL do **banco dele** em **Configurações → Banco do cliente**
(`/admin/company/{id}/database`). O monitor lê desse banco os serviços a checar, no modelo do
[api-platform-multi-tenancy](https://github.com/ControleOnline/api-platform-multi-tenancy).

## Segurança

- Senha cifrada em repouso (`enc:v1:`, chave `MONITOR_SECRET_KEY` do `.env.local`); nunca volta para a tela.
- Recomende ao cliente um usuário **só leitura** (`GRANT SELECT ON banco.tenancies, banco.servers`).
  O monitor só executa `SELECT`.
- Erros de conexão aparecem como mensagem segura (código SQLSTATE), nunca a mensagem do driver (que pode
  conter host e usuário). Nenhuma senha em log, resposta ou tela.

## O que é lido

Schema conferido no repositório do multi-tenancy (migrations de 2026-07/09): `tenancies` (`id`, `app_host`,
`server_id`, `installation_status`) e `servers` (`driver`, `host`, `db_name`, `user`, `password`...).

```sql
SELECT t.id, t.app_host, s.driver
FROM tenancies t INNER JOIN servers s ON s.id = t.server_id
WHERE t.installation_status = 'installed'   -- opção "só tenancies instaladas"
```

Nunca são lidos `servers.host`, `servers.user` nem `servers.password`.

## Descoberta: URL de check

O registro de servidor (`servers`) descreve o **banco** da tenancy (host do MySQL), não o endereço público.
O campo adequado é **`tenancies.app_host`** (domínio do app da tenancy). A URL de check é montada pelo modelo
configurável `URL de check`, com `{app_host}` substituído: padrão `https://{app_host}/`. Quando a tenancy tiver o
healthcheck SDK instalado, use `https://{app_host}/health` para validar o contrato. Hosts inválidos são ignorados.

## Cache

A lista lida vai para o cache em disco (`servers.<empresa>`). O `/monitor/run` só reconsulta o banco do cliente
quando `MONITOR_CATALOG_TTL` expira; com o banco fora, usa o último cache e registra o erro em `sourceErrors`.
A lista de conexões (do MySQL do monitor) também fica em cache. "Testar conexão" lê na hora e atualiza o cache.
