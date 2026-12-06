# Painel admin

## Escolha: Twig simples (não EasyAdmin)

O painel usa **Twig + Symfony Form**, com CSS embutido no layout: nada de build de Node, nada de assets para
compilar no servidor e poucas dependências, o que roda bem na hospedagem compartilhada. O EasyAdmin foi
descartado porque traz muito mais código e assets para entregar por FTP e porque as telas seguintes (banco do
cliente, IAs, canais, detalhes dos serviços) não são CRUDs simples de entidade.

## Telas

| Tela | Rota | Quem acessa |
| --- | --- | --- |
| Login | `/login` | público |
| Início | `/admin` | todos os papéis |
| Empresas (listar, criar, editar, desativar) | `/admin/companies` | super-admin |
| Usuários (listar, criar, editar, desativar) | `/admin/users` | super-admin (todas as empresas) e admin da empresa (só a própria) |

- Listagens com busca (`?q=`) e paginação (20 por página); estados de vazio.
- Formulários e ações de desativar protegidos por CSRF; desativar é um POST.
- O identificador (`slug`) da empresa fica fixo após a criação, porque nomeia o arquivo do cliente.
- Admin da empresa não escolhe a empresa nem cria super-admin; o servidor força a empresa dele.
- Ninguém desativa nem muda o papel do próprio usuário.
- O menu (`templates/admin/_nav.html.twig`) é a base de navegação das telas seguintes.
