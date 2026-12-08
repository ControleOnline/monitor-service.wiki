# Endpoints

## `GET /health`

Healthcheck no contrato padrão da Controle Online (`status`, `version`, `timestamp`). Não consulta o banco:
responde 200 mesmo com o MySQL fora.

## `GET /monitor/run`

Executa um ciclo do monitor. É chamado pelo **cron web** externo (a hospedagem não tem cron frequente).

- Público, **sem token**: o lock, o `min_interval` de cada serviço e o `MONITOR_RUN_MAX_SECONDS` tornam chamadas
  extras inofensivas.
- A resposta traz só contadores (`checked`, `failed`, `deferred`, `transitions` como número), sem identificar
  clientes ou serviços.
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
