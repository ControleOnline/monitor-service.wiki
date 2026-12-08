# Alertas e IA

Task: [app-community#1856](https://github.com/ControleOnline/app-community/issues/1856).

## Quando avisa

- Só nas transições: `→ down` (queda confirmada por `alerts.confirm_failures` falhas seguidas) e,
  com `alerts.notify_recovery: true`, `down → up` (recuperação). Serviço que continua fora não gera novo aviso.
- Queda: todos os canais ativos + todas as IAs ativas. Recuperação: só os canais.
- Os alertas saem no mesmo `GET /monitor/run`, depois dos checks (o estado já está gravado). Cada envio tem
  timeout de até 5 s e só começa se ainda sobrarem 6 s do `MONITOR_RUN_MAX_SECONDS`; o resto fica na fila
  (`var/monitor/alerts/queue.json`) para a próxima chamada, sem envio duplicado. Itens com mais de 1 h expiram.

## Anti-spam e circuit breaker

- **Rate limit** (Symfony RateLimiter, token bucket em disco em `var/monitor/ratelimit`): no máximo 1 aviso por
  serviço + destino + evento a cada `alerts.min_seconds_between_alerts` (padrão 900 s). Um serviço instável
  avisa a primeira queda e a primeira recuperação; as seguintes ficam como `limitado (anti-spam)` no histórico.
- **Circuit breaker** por canal e por IA (`var/monitor/alerts/circuits.json`): 3 falhas seguidas abrem o circuito
  por 10 min; nesse tempo o destino nem é chamado (`circuito aberto`). Depois, uma tentativa: sucesso fecha.
- Cada tentativa fica no histórico do serviço (tela **Serviços → detalhe → Alertas**): enviado, falhou (com motivo
  curto e seguro), limitado ou circuito aberto.

## Canais

| Tipo | Como envia | Configuração |
|---|---|---|
| `email` | Symfony Mailer | `MAILER_DSN` e `MONITOR_MAIL_FROM` no `.env.local` |
| `telegram` | Bot API `sendMessage` (Guzzle) | token do bot cifrado no banco (`channels.bot_token_encrypted`); `recipients` = chat ids |
| `whatsapp` | [`controleonline/whatsapp-sdk`](https://github.com/ControleOnline/whatsapp-sdk-php), a mesma integração do `api-whatsapp` | `provider`, `server_url`/`origin_number` ou `phone_number_id`, chave da API cifrada no banco |

HTTP externo sempre com `GuzzleHttp\Client` (regra da org), não com o HttpClient do Symfony.
Limitação conhecida: o whatsapp-sdk 1.0.3 cria o próprio cliente Guzzle sem timeout; o monitor só o chama
quando ainda há tempo no ciclo. Vale adicionar uma opção de timeout no SDK.

## Webhook da IA

`POST` JSON para `webhook_url` (só https), com os cabeçalhos:

- `X-Monitor-Name`: monitor de origem (`c3po`, `r2d2`...)
- `X-Monitor-Timestamp`: epoch em segundos
- `X-Monitor-Signature`: `sha256=` + HMAC-SHA256 de `"<timestamp>.<corpo>"` com o `secret` da IA

Validação no lado da IA (PHP):

```php
$expected = 'sha256=' . hash_hmac('sha256', $timestamp . '.' . $body, $secret);
$valid = hash_equals($expected, $signature) && abs(time() - (int) $timestamp) < 300;
```

Corpo: `event` (`service.down`), `incident` (`<cliente>/<serviço>`), `monitor`, `detected_at`, `client`,
`service` (id, nome, URL sem query string, método, origem), `status`, `since`, `consecutive_failures`,
`last_result`, `history` (10 últimos checks) e `metrics` (do contrato do SDK). Nunca vai credencial: a IA usa as
próprias para investigar.

## Vários monitores, mesmo incidente

Os monitores não conversam entre si (sem dependência). Cada aviso leva o monitor de origem no assunto
(`[c3po] FORA DO AR: ...`) e a chave do incidente (`Incidente: acme/site`), iguais em todos os monitores.
Quem recebe sabe que são o mesmo incidente; a IA deve deduplicar por `incident` numa janela de tempo
(ex.: ignorar o segundo acionamento do mesmo `incident` em 15 min).

## Sem segredos

URLs vão sem usuário/senha e sem query string; erros viram descrições curtas (`connection failed`, `HTTP 502`);
tokens e chaves só são decifrados na hora do envio e nunca vão para estado, fila, histórico ou resposta do run.
