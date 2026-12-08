# Configuração do cliente

Task: [monitor-service#22](https://github.com/ControleOnline/monitor-service/issues/22).

Tudo sobre um cliente (empresa) fica **no banco do monitor** e é gerido pelo painel. Não existe arquivo de
configuração de cliente: a antiga pasta `config/clients/` não existe mais e nada a recria (nem o painel).

## Decisões

- **Fonte da verdade é o banco.** O painel grava pelo usuário do admin (`DATABASE_URL`); o ciclo do monitor só
  lê, pelo usuário só leitura (`DATABASE_READONLY_URL`).
- **Cache derivado, nunca editado.** O ciclo lê a configuração por um cache em disco (`var/monitor/cache`,
  chave `clients`) com validade `MONITOR_CATALOG_TTL`, para não consultar o MySQL a cada chamada. O painel apaga
  esse cache a cada alteração, então a próxima execução já usa a configuração nova. Com o banco fora, o último
  valor bom continua valendo (veja [[Cache-em-disco]]). O cache é descartável: apagar a pasta só força uma leitura.
- **Segredos nunca em texto.** Token do Telegram, chave da API do WhatsApp e segredo HMAC das IAs são guardados
  cifrados (`enc:v1:`, libsodium secretbox com a `MONITOR_SECRET_KEY` do `.env.local`). Os campos são só de
  escrita: em branco mantém o valor atual e a tela nunca devolve o segredo salvo, nem cifrado.
  `php bin/console app:secret:generate-key` gera a chave. Perder a chave obriga a recadastrar os segredos.
- **Token da empresa só como hash.** Veja abaixo.

## Tabelas

| Tabela | Conteúdo |
| --- | --- |
| `companies` | `name`, `slug` (id do cliente nos agentes, fixo depois de criado), `active`, `registration_token_hash`. |
| `users` | Admin da empresa e usuários de consulta (e os super-admins, sem empresa). |
| `alert_policies` | Uma por empresa: `confirm_failures` (1–10), `notify_recovery`, `min_seconds_between_alerts`. Sem linha = padrão (2, sim, 900 s). |
| `monitors` | `code`, `name`, `url`, `method` (GET/HEAD/POST), `timeout` (1–30 s), `expected_status`, `min_interval` (≥ 30 s), `source` (manual/sdk/database), `contract`, `enabled`. |
| `ai_providers` | `code`, `name`, `webhook_url` (https), `secret_encrypted` (HMAC), `enabled`. |
| `channels` | `code`, `type` (whatsapp/email/telegram), `recipients`, `enabled`; Telegram: `bot_token_encrypted`; WhatsApp: `provider`, `server_url`, `origin_number`, `phone_number_id`, `api_key_encrypted`. |
| `client_databases` | Conexão com o banco do cliente ([[Banco-do-cliente]]). |

O `code` identifica o item dentro da empresa (minúsculas, números e hífen) e é o id usado no estado, nos alertas
e nas URLs do painel.

## Token da empresa (agentes de healthcheck)

- Gerado **ao criar a empresa** e sob demanda em **Configurações → Gerar novo token**. O valor aparece **uma
  única vez**; no banco fica só `sha256:<hex>`. Um token novo invalida o anterior na hora.
- Os agentes ([healthcheck-sdk](https://github.com/ControleOnline/healthcheck-sdk), healthcheck-wordpress) usam
  `HEALTHCHECK_TOKEN=<token>` e `HEALTHCHECK_CLIENT=<slug>` para chamar `POST /monitor/register`
  (veja [[Registro-e-checks]]). Empresa desativada: o token deixa de valer.

## Painel

Admin da empresa: menu **Configurações**. Super-admin: **Empresas → Configurar**.

- **Token da empresa** e instalações registradas pelos agentes (com remoção).
- **Política de alertas** da empresa.
- **Monitores**, **IAs** e **Canais de alerta**: cadastrar, editar, remover (remoção por POST com CSRF).
  Canal inválido (destinatário fora do formato, Telegram sem token, WhatsApp sem chave/servidor) é recusado
  com mensagem clara.
- **Usuários da empresa** (`/admin/company/{id}/users`): lista e cria admin da empresa e usuários comuns; nunca
  super-admin.

## Migração dos arquivos antigos

A migration `Version20261207120000` cria as tabelas e, se ainda houver `config/clients/*.yaml` no servidor,
importa cada arquivo **uma vez** e o apaga:

- cria a empresa se ela ainda não existir; o que já está no banco nunca é sobrescrito;
- `enc:v1:` é mantido como está; `env(NOME)` é cifrado com a `MONITOR_SECRET_KEY` quando a variável existe
  (senão a referência é guardada e continua sendo lida do `.env.local`);
- arquivo inválido não é importado nem apagado: corrija-o ou cadastre pelo painel; o resumo da migration
  diz o que foi importado (sem segredos). Depois disso a pasta é removida.
