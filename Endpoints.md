# Endpoints

## `GET /health`

Healthcheck no contrato padrão da Controle Online (`status`, `version`, `timestamp`). Não consulta o banco:
responde 200 mesmo com o MySQL fora.

## `GET /monitor/run`

Executa um ciclo do monitor. É chamado pelo **cron web** externo (a hospedagem não tem cron frequente).

- Token: `Authorization: Bearer <MONITOR_RUN_TOKEN>` (preferido) ou `?token=<MONITOR_RUN_TOKEN>` para serviços
  de cron web que não enviam cabeçalho.
- Sem token válido: `401`. Token vazio no servidor: sempre `401`.
- O ciclo respeita `MONITOR_RUN_MAX_SECONDS`, abaixo do limite de execução da hospedagem.

Resposta (resumo):

```json
{
  "monitor": "c3po",
  "version": "0.1.0",
  "startedAt": "2026-12-06T12:00:00+00:00",
  "durationMs": 12,
  "deadlineSeconds": 20,
  "timedOut": false,
  "catalogEntries": 0,
  "checked": 0,
  "sourceErrors": {}
}
```
