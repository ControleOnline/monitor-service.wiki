# Instalação

## Requisitos

- PHP **8.4.1+**: o projeto usa Symfony 8.2, a versão estável mais nova.
  Em produção (`dd.controleonline.com`) roda PHP 8.5 com nginx + php-fpm; veja [[Deploy]].
- MySQL 8 (ou MariaDB compatível).
- Sem workers nem processos longos: tudo roda dentro de requisições HTTP curtas (o cron só chama `/monitor/run`).

## Desenvolvimento local

```bash
composer install
php -d extension=pdo_sqlite vendor/bin/phpunit
symfony serve -d
```

Os testes usam SQLite (`.env.test`); em produção o banco é MySQL.
