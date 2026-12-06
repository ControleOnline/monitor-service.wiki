# Configuração do cliente

Cada cliente (empresa) tem **um arquivo** `config/clients/<identificador>.yaml`. O exemplo completo e
comentado está em [`config/clients/example.yaml`](https://github.com/ControleOnline/monitor-service/blob/master/config/clients/example.yaml).
Os arquivos reais ficam fora do git e o deploy nunca os sobrescreve.

## Decisões

- **Fonte da verdade é o arquivo** (não o MySQL). O admin grava direto no arquivo do cliente; o `/monitor/run`
  só lê os arquivos, sem depender do banco. A próxima execução já usa a configuração nova.
- **Segredos nunca em texto**. Um campo secreto aceita só:
  - `env(NOME)`: valor lido do `.env.local` do servidor (bom para quem edita o arquivo à mão);
  - `enc:v1:...`: valor cifrado com libsodium (secretbox) e a chave `MONITOR_SECRET_KEY` do `.env.local`.
  O admin sempre grava `enc:v1:`. Valor em texto puro é rejeitado na validação.
  `php bin/console app:secret:encrypt` gera um `enc:v1:` para edição manual;
  `php bin/console app:secret:generate-key` gera a chave. Perder a chave obriga a recadastrar os segredos.
- **Gravação atômica**: arquivo temporário na mesma pasta + `rename`, permissão `0640`. A configuração é validada
  antes de gravar; se for inválida, o arquivo anterior fica intacto.
- Arquivo inválido é rejeitado com mensagem clara (no admin e em `configErrors` do `/monitor/run`) e **não
  derruba os outros clientes**. Arquivos `example*.yaml` são ignorados pelo monitor.

## Conteúdo

| Bloco | Campos |
| --- | --- |
| `client`, `name` | `client` deve ser igual ao nome do arquivo. |
| `registration.token_hash` | `sha256:<hex>` do token de registro do SDK (só o hash). |
| `alerts` | `confirm_failures`, `notify_recovery`, `min_seconds_between_alerts`. |
| `monitors[]` | `id`, `name`, `url`, `method` (GET/HEAD/POST), `timeout` (1–30 s), `expected_status`, `min_interval` (≥ 30 s), `source` (manual/sdk/database), `contract`, `enabled`. |
| `ais[]` | `id`, `name`, `webhook_url` (https), `secret` (HMAC), `enabled`. |
| `channels[]` | `id`, `type` (whatsapp/email/telegram), `recipients`, `enabled`; Telegram: `bot_token`; WhatsApp: `provider`, `server_url`, `origin_number`, `phone_number_id`, `api_key`. |

## Admin

Admin da empresa: menu **Configurações**. Super-admin: **Empresas → Configurar**. Cadastra, edita e remove
IAs e canais; os campos secretos são só de escrita (em branco = mantém o atual) e nunca voltam para a tela.
