# Painel admin

## Escolha: Twig simples (não EasyAdmin)

O painel usa **Twig + Symfony Form**, com CSS embutido no layout: nada de build de Node, nada de assets para
compilar no servidor e poucas dependências, o que roda bem na hospedagem compartilhada. O EasyAdmin foi
descartado porque traz muito mais código e assets para entregar por FTP e porque as telas seguintes (banco do
cliente, IAs, canais, detalhes dos serviços) não são CRUDs simples de entidade.

## Telas

| Tela | Rota | Quem acessa |
| --- | --- | --- |
| Documentação da API | `/` | público (veja [[Endpoints]]) |
| Login | `/login` | público; depois do login volta para a página pedida (padrão `/admin`) |
| Início | `/admin` | todos os papéis |
| Empresas (listar, criar, editar, desativar) | `/admin/companies` | super-admin |
| Usuários (listar, criar, editar, desativar) | `/admin/users` | super-admin (todas as empresas) e admin da empresa (só a própria) |
| Configurações da empresa (token, política de alertas, monitores, IAs, canais) | `/admin/company/{id}/settings` | super-admin e admin da empresa |
| Usuários da empresa (admin da empresa e usuários comuns) | `/admin/company/{id}/users` | super-admin e admin da empresa |
| Banco do cliente | `/admin/company/{id}/database` | super-admin e admin da empresa |
| Serviços | `/admin/company/{id}/services` | todos da empresa |

- Listagens com busca (`?q=`) e paginação (20 por página); estados de vazio.
- Formulários e ações de desativar protegidos por CSRF; desativar é um POST.
- O identificador (`slug`) da empresa fica fixo após a criação: é o id do cliente nos agentes e no estado.
- Ao criar a empresa, o painel abre as configurações dela mostrando o token da empresa uma única vez.
- Admin da empresa não escolhe a empresa nem cria super-admin; o servidor força a empresa dele.
- Ninguém desativa nem muda o papel do próprio usuário.
- O menu (`templates/admin/_nav.html.twig`) é a base de navegação das telas seguintes.
