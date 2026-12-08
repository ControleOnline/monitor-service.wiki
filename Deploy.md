# Deploy

Task: [app-community#1859](https://github.com/ControleOnline/app-community/issues/1859).

## Como funciona

- Workflow `.github/workflows/deploy.yml`: roda no push em `master` (merge da RC) para **c3po** e **r2d2**, cada
  um num job independente. Execução manual (Actions → Deploy monitors) simula por padrão (`dry_run`).
- `scripts/ftp-deploy.sh build`: `composer install --no-dev --classmap-authoritative` no runner (a hospedagem não
  precisa de Composer).
- `scripts/ftp-deploy.sh deploy`: envio **incremental** por FTP (lftp). O servidor guarda `.deploy-manifest` com o
  sha1 de cada arquivo; só vai o que mudou. Nada é apagado, exceto `var/cache/prod` (container recompilado).
- Nunca são enviados nem sobrescritos: `.env.local`, `var/` (estado, filas, cache em disco), testes, docs e
  arquivos de desenvolvimento. Configuração de cliente não é arquivo: fica no banco ([[Configuracao-do-cliente]]).
- Depois do envio, o job confere `GET <URL>/health` com a versão do arquivo `VERSION`.
- Release com migration nova: o job avisa; rode em `/setup`, logado como super-admin.
- Release da monitor-service#22: a migration importa os `config/clients/*.yaml` que ainda existirem no servidor e
  os apaga (veja [[Configuracao-do-cliente]]). Confira o resumo em `/setup` e o painel depois.
- Monitor sem secrets cadastrados: o job só avisa e não falha.

## O que o dono cadastra (Settings → Secrets and variables → Actions do repo monitor-service)

| Tipo | Nome | Conteúdo |
|---|---|---|
| secret | `C3PO_FTP_HOST`, `C3PO_FTP_USER`, `C3PO_FTP_PASSWORD` | FTP do c3po |
| secret (opcional) | `C3PO_FTP_PORT` | porta, se não for 21 |
| variable | `C3PO_FTP_DIR` | pasta do app no FTP (ex.: `/public_html/c3po`) |
| variable | `C3PO_URL` | `https://c3po.controleonline.com` |
| secret/variable | `R2D2_*` | os mesmos, para o r2d2 |

## Primeira instalação em cada monitor

1. Subdomínio na Locaweb (`c3po.controleonline.com`, `r2d2...`) com PHP **8.4+** e HTTPS. Se der para escolher,
   aponte a raiz do domínio para `<pasta>/public`; se não, o `.htaccess` da raiz redireciona tudo para `public/`.
2. Banco MySQL do monitor criado no painel.
3. `.env.local` no servidor (pelo FTP), a partir do `.env.example`: `APP_ENV=prod`, `APP_SECRET`, `DATABASE_URL`,
   `DATABASE_READONLY_URL`, `MONITOR_NAME` (`c3po`/`r2d2`), `MONITOR_SECRET_KEY`,
   `MAILER_DSN` e `MONITOR_MAIL_FROM`.
4. Rodar o workflow (manual, `dry_run` desmarcado) ou fazer o próximo release.
5. Abrir `/setup` logo em seguida e criar o super-admin (as migrations rodam junto). Não há token.

## Cron web

A Locaweb compartilhada não roda processo longo nem cron frequente: um serviço externo chama o monitor.

- O painel da Locaweb não serve: o Crontab da hospedagem só libera as horas 2 e 3, e o agendador HTTP roda no
  máximo uma vez por dia em cada horário.
- Serviço: **cron-job.org** (gratuito, intervalo de 1 minuto, timeout de 30 s).
- Um job por monitor, de preferência em contas separadas (a falha de uma conta não para os dois):
  `GET https://c3po.controleonline.com/monitor/run`, **a cada 1 minuto**, e o mesmo para o r2d2. **Sem token**:
  o cron não carrega segredo.
- `MONITOR_RUN_MAX_SECONDS=20` mantém cada chamada abaixo do timeout do serviço; o lock descarta chamadas
  simultâneas e o `min_interval` de cada serviço impede checagens extras, então chamadas a mais são inofensivas.
- Ative "avisar em falha" no cron-job.org: se o próprio monitor cair, alguém fica sabendo.
