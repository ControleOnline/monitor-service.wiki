# Configuração

- `.env` (versionado) tem só valores padrão, sem segredos.
- No servidor, os valores reais ficam em **`.env.local`**, fora do git e nunca sobrescrito pelo deploy.
  O modelo está em `.env.example`.

| Variável | Uso |
| --- | --- |
| `APP_ENV`, `APP_DEBUG`, `APP_SECRET` | Padrão Symfony (`prod`, `0`, valor aleatório). |
| `DATABASE_URL` | MySQL do monitor com usuário do **admin** (leitura e escrita). |
| `DATABASE_READONLY_URL` | Mesmo banco com usuário **só leitura** (`SELECT`), usado pelo ciclo do monitor. |
| `MONITOR_NAME` | Nome da instância (`c3po`, `r2d2`...). Aparece no resumo e nos alertas. |
| `MONITOR_RUN_TOKEN` | Token do `/monitor/run`. Vazio = sempre 401. |
| `MONITOR_RUN_MAX_SECONDS` | Tempo máximo de um ciclo (padrão 20 s). |
| `MONITOR_CATALOG_TTL` | Validade, em segundos, do catálogo em cache (padrão 300). |

## Clientes

`config/clients/` tem **um arquivo por cliente** com as monitorias dele. Só `example.yaml` é versionado; os
arquivos reais podem ter segredos e ficam fora do git.
