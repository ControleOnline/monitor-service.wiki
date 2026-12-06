# Autenticação e papéis

## Modelo

- `companies`: empresas (clientes do monitor). O `slug` nomeia o arquivo `config/clients/<slug>.yaml`.
- `users`: usuários do admin, ligados a uma empresa (o super-admin pode não ter empresa).
- Senhas com o hash nativo do Symfony (`password_hashers: auto`); nunca em texto.

| Papel | Pode |
| --- | --- |
| `super_admin` | Tudo, em todas as empresas; cria e desativa empresas. |
| `company_admin` | Gerencia usuários, banco, IAs e canais **da própria empresa**. |
| `user` | Consulta os dados da própria empresa. |

O isolamento é feito pelos voters `CompanyVoter` (`COMPANY_VIEW`, `COMPANY_MANAGE`, `COMPANY_ADMINISTER`) e
`UserVoter` (`USER_EDIT`). Usuário desativado ou de empresa desativada não entra (também na renovação da sessão).

## Login

- Formulário em `/login` (Symfony Security), CSRF obrigatório, logout por POST com CSRF.
- `login_throttling`: 5 tentativas por minuto por e-mail+IP.
- Sessão com cookie `HttpOnly`, `SameSite=Lax` e `Secure` em HTTPS.

## Primeiro super-admin e migrations

A hospedagem pode não ter SSH, então há dois caminhos:

1. **Web (uma vez)**: defina `MONITOR_SETUP_TOKEN` no `.env.local`, abra `/setup`, informe o token, nome, e-mail
   e senha (mínimo 12 caracteres). O setup executa as migrations pendentes e cria o super-admin se ainda não
   existir. Depois, **remova** `MONITOR_SETUP_TOKEN` (sem ele `/setup` responde 404).
   O mesmo `/setup` serve para aplicar migrations novas após um deploy.
2. **CLI** (se houver SSH):
   ```bash
   php bin/console doctrine:migrations:migrate
   php bin/console app:user:create-super-admin email@dominio "Nome"
   ```

As migrations usam o usuário de escrita (`DATABASE_URL`); o ciclo do monitor usa o só leitura.
