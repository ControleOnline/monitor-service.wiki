# Deploy

Tasks: [monitor-service#29](https://github.com/ControleOnline/monitor-service/issues/29) (SSH no servidor de dev;
substitui o deploy por FTP da Locaweb, [app-community#1859](https://github.com/ControleOnline/app-community/issues/1859)).

## Onde roda

| Item | Valor |
|---|---|
| Servidor | `dd.controleonline.com` (191.252.92.186), nginx + php8.5-fpm |
| Usuário | `monitor` (dono do código; o FPM roda como `www-data`, com ACL de escrita em `var/`) |
| Pasta do app | `/home/monitor/c3po` (clone git deste repo; `public/` é a raiz do site) |
| Nomes | `c3po.controleonline.com`; `r2d2.controleonline.com` é nome alternativo do mesmo app (mesmo vhost) |
| Segredos | `/home/monitor/c3po/.env.local` (só no servidor, nunca no repo nem no deploy) |
| Estado | `/home/monitor/c3po/var/` (estado dos checks, cache em disco, locks) |
| Cron | crontab do `monitor`, a cada minuto: `curl -H "Host: c3po.controleonline.com" -H "X-Forwarded-Proto: https" http://127.0.0.1/monitor/run` |
| HTTPS | certbot no próprio servidor (`/root/c3po-cert.sh`, log `/root/c3po-cert.log`). Hoje só há certificado do `r2d2`; o do `c3po` sai quando o DNS resolver |
| Porta 80 | só redireciona para HTTPS (certbot): `r2d2` → 301, `c3po` → 404 enquanto não tiver certificado. Chamada local vai por HTTPS com `--resolve` |

O deploy não mexe em `.env.local`, `var/`, nginx, crontab nem certbot.

## Como funciona

- Workflow `.github/workflows/deploy.yml`: roda no push em `master` (merge da RC). Execução manual (Actions →
  Deploy monitor (SSH)) publica o commit, tag ou branch informado em `ref` (vazio: o commit da execução); serve
  também para rollback.
- O runner entra por SSH como `monitor@dd.controleonline.com` e roda `scripts/deploy.sh` no servidor (o script vai
  pelo stdin; nada é copiado). Host key fixada no workflow: SSH não aceita servidor desconhecido.
- `scripts/deploy.sh <sha|tag>` em `/home/monitor/c3po`:
  1. `git fetch` e `git checkout --force -B master <sha>`: o código troca de uma vez, sem cópia por cima da árvore
     antiga. `.env.local` e `var/` são ignorados pelo git e ficam como estão.
  2. `composer install --no-dev --optimize-autoloader`. Se falhar, volta o checkout anterior e para.
  3. `php bin/console doctrine:migrations:migrate -n` (migrations só avançam; não há rollback automático depois
     delas).
  4. `cache:clear` e `cache:warmup` com `APP_ENV=prod`.
- Depois, o job confere `/health` pelo nginx do próprio servidor, por HTTPS no loopback
  (`curl -k --resolve c3po.controleonline.com:443:127.0.0.1`), com a versão do arquivo `VERSION`; não depende do
  DNS público.
- Sem o secret cadastrado, o job só avisa e não falha.
- CI: o job `deploy-script` roda o mesmo script contra um clone descartável no runner (commit anterior no ar,
  release por cima, `.env.local` e `var/` intactos, migrations em MySQL, `/health`).

## O que o dono cadastra (Settings → Secrets and variables → Actions do repo monitor-service)

| Tipo | Nome | Conteúdo |
|---|---|---|
| secret | `C3PO_SSH_KEY` | chave privada ed25519; a pública fica em `/home/monitor/.ssh/authorized_keys` |
| variable (opcional) | `C3PO_SSH_HOST` | padrão `dd.controleonline.com` |
| variable (opcional) | `C3PO_SSH_USER` | padrão `monitor` |
| variable (opcional) | `C3PO_APP_DIR` | padrão `/home/monitor/c3po` |
| variable (opcional) | `C3PO_HOSTNAME` | vhost do smoke test, padrão `c3po.controleonline.com` (ou `r2d2.controleonline.com`) |
| variable (opcional) | `C3PO_SSH_KNOWN_HOSTS` | linha do known_hosts, se a host key do servidor mudar |

Os antigos `C3PO_FTP_*`, `R2D2_FTP_*`, `C3PO_FTP_DIR` e `C3PO_URL` não são mais usados e podem ser apagados.

## Deploy à mão (no servidor)

```bash
ssh monitor@dd.controleonline.com   # ou root e depois: sudo -iu monitor
cd ~/c3po
bash scripts/deploy.sh master       # ou um sha / tag vX.Y.Z
curl -sk --resolve c3po.controleonline.com:443:127.0.0.1 https://c3po.controleonline.com/health
```

Rollback: o mesmo comando com a tag ou o sha anterior (o job e o script mostram `anterior -> novo`).

## Primeira instalação

1. Usuário `monitor`, clone em `/home/monitor/c3po`, chave pública do deploy em `~monitor/.ssh/authorized_keys`.
2. Banco MySQL do monitor.
3. `.env.local` a partir do `.env.example`: `APP_ENV=prod`, `APP_SECRET`, `DATABASE_URL`, `DATABASE_READONLY_URL`,
   `MONITOR_NAME` (`c3po`), `MONITOR_SECRET_KEY`, `MAILER_DSN` e `MONITOR_MAIL_FROM`; permissão `640`.
4. ACL em `var/` para o `www-data` do FPM; vhost nginx com `root /home/monitor/c3po/public` para
   `c3po.controleonline.com` e `r2d2.controleonline.com`; certbot.
5. `bash scripts/deploy.sh master`, depois `/setup` para criar o super-admin (sem token).
6. Cron do `monitor` chamando `/monitor/run` a cada minuto (linha acima).
