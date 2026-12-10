# monitor-service

Monitor distribuído da Controle Online. Cada instância (`c3po.controleonline.com`, `r2d2.controleonline.com`...)
roda sozinha, em hospedagem diferente, e checa os mesmos serviços: a redundância vem de vários monitores
independentes, não de um servidor único.

- Épica: [app-community#1848](https://github.com/ControleOnline/app-community/issues/1848)
- Código aberto, como todos os repositórios da Controle Online. Nenhum segredo vai para o git.

## Páginas

- [[Instalacao]]: requisitos, PHP, primeira instalação.
- [[Configuracao]]: `.env.local` e conexões MySQL.
- [[Autenticacao]]: papéis, login, primeiro super-admin e migrations.
- [[Painel-admin]]: telas, permissões e a escolha por Twig simples.
- [[Configuracao-do-cliente]]: tudo no banco: token da empresa, alertas, monitores, IAs, canais e usuários.
- [[Banco-do-cliente]]: conexão com o banco do cliente e leitura das tenancies.
- [[Endpoints]]: documentação da API na raiz (`/`, spec em `/docs.json`), `/health`, `/monitor/run` e `/monitor/register`.
- [[Registro-e-checks]]: auto-registro do SDK, ciclo de checks, estado e tela de serviços.
- [[Alertas-e-IA]]: canais, anti-spam, circuit breaker e webhook assinado da IA.
- [[Paperclip]]: issue por incidente para o agente responsável e qual credencial gerar.
- [[Healthcheck-dos-frontends]]: proposta para os frontends (aguarda decisão do dono).
- [[Cache-em-disco]]: como o monitor continua funcionando com o banco fora.
- [[Deploy]]: SSH no servidor `dd.controleonline.com`, checkout da release, migrations e cache.
- [[Fluxo-de-release]]: branches, RC e tags.
