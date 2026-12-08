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
| `MONITOR_RUN_MAX_SECONDS` | Tempo máximo de um ciclo (padrão 20 s). |
| `MONITOR_CATALOG_TTL` | Validade, em segundos, do cache da configuração dos clientes e dos serviços lidos dos bancos (padrão 300). |
| `MONITOR_SECRET_KEY` | Chave (base64, 32 bytes) que cifra os segredos salvos pelo painel (`enc:v1:`). Gere com `php bin/console app:secret:generate-key`. |
| `MAILER_DSN`, `MONITOR_MAIL_FROM` | SMTP e remetente dos alertas por e-mail. |

## Clientes

A configuração de cada cliente (token da empresa, política de alertas, monitores, IAs, canais e usuários) fica
**só no banco** e é gerida pelo painel: veja [[Configuracao-do-cliente]]. Não existe arquivo de configuração de
cliente nem `MONITOR_CLIENTS_DIR`.
