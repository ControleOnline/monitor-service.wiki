# Instalação

## Requisitos

- PHP **8.4.1+**: o projeto usa Symfony 8.2, a versão estável mais nova.
  Na Locaweb, escolha PHP 8.4 ou superior no painel da hospedagem. Se o plano não oferecer, registrar na
  issue antes de rebaixar o Symfony.
- MySQL 8 (ou MariaDB compatível).
- Sem workers nem processos longos: tudo roda dentro de requisições HTTP curtas (hospedagem compartilhada).

## Desenvolvimento local

```bash
composer install
php -d extension=pdo_sqlite vendor/bin/phpunit
symfony serve -d
```

Os testes usam SQLite (`.env.test`); em produção o banco é MySQL.
