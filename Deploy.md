# Deploy

A hospedagem pode não ter Composer: o `vendor/` é gerado no runner do GitHub Actions
(`composer install --no-dev --optimize-autoloader --classmap-authoritative`) e enviado por FTP junto com o código.

Nunca são sobrescritos no servidor: `.env.local`, `config/clients/*` (exceto o exemplo) e `var/`.

O workflow de deploy (c3po e r2d2) é entregue na task
[app-community#1859](https://github.com/ControleOnline/app-community/issues/1859).
