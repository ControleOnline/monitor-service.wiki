# Autenticação e papéis

## Modelo

- `companies`: empresas (clientes do monitor). O `slug` é o id do cliente usado pelos agentes; a empresa guarda
  só o hash do seu token de registro. O resto da configuração está em [[Configuracao-do-cliente]].
- `users`: usuários do admin, ligados a uma empresa (o super-admin pode não ter empresa).
- Senhas com o hash nativo do Symfony (`password_hashers: auto`); nunca em texto.

| Papel | Pode |
| --- | --- |
| `super_admin` | Tudo, em todas as empresas; cria e desativa empresas. |
| `company_admin` | Gerencia usuários, token, política de alertas, monitores, banco, IAs e canais **da própria empresa**. |
| `user` | Consulta os dados da própria empresa. |

O isolamento é feito pelos voters `CompanyVoter` (`COMPANY_VIEW`, `COMPANY_MANAGE`, `COMPANY_ADMINISTER`) e
`UserVoter` (`USER_EDIT`). Usuário desativado ou de empresa desativada não entra (também na renovação da sessão).

## Login

- Formulário em `/login` (Symfony Security), CSRF obrigatório, logout por POST com CSRF.
- `login_throttling`: 5 tentativas por minuto por e-mail+IP.
- Sessão com cookie `HttpOnly`, `SameSite=Lax` e `Secure` em HTTPS.

## Primeiro super-admin e migrations

A hospedagem pode não ter SSH, então há dois caminhos:

1. **Web, sem token**: enquanto não existe super-admin, `/setup` fica aberto. Informe nome, e-mail e senha
   (mínimo 12 caracteres); ele executa as migrations pendentes e cria o super-admin. Faça isso logo após o
   primeiro deploy: quem abrir primeiro cria o super-admin.
   Depois disso, `/setup` só abre para super-admin logado e serve para aplicar migrations novas após um deploy.
   Tokens existem só por empresa (registro dos agentes no monitor), nunca no setup.
2. **CLI** (se houver SSH):
   ```bash
   php bin/console doctrine:migrations:migrate
   php bin/console app:user:create-super-admin email@dominio "Nome"
   ```

As migrations usam o usuário de escrita (`DATABASE_URL`); o ciclo do monitor usa o só leitura.
