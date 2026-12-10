# Paperclip

Quando um serviço cai (incidente), o C3PO abre uma **issue no Paperclip**, com status `todo`, atribuída ao **agente responsável**, para que ele investigue e corrija. Origem: [monitor-service#44](https://github.com/ControleOnline/monitor-service/issues/44).

## Tela

**Configurações** no menu do admin (`/admin/settings`), só para super-admin:

- **URL base do Paperclip**: `https://ia.controleonline.com`.
- **Credencial de API**: guardada cifrada (SecretBox, `MONITOR_SECRET_KEY`) e nunca exibida depois de salva. Em branco mantém a atual.
- **Empresa do Paperclip** e **Agente responsável**: selects com os nomes lidos da API do Paperclip (`GET /api/companies` e `GET /api/companies/{empresa}/agents`). Só ids presentes nessas listas são aceitos.
- **Abrir issues no Paperclip para os incidentes**: liga e desliga a integração.
- **Testar conexão**: lê as empresas e os agentes com a credencial salva e confere que o agente escolhido continua ativo.
- Lista dos incidentes abertos com issue, falhas e tentativas.

Fluxo: salve URL e credencial → escolha e salve a empresa → escolha o agente, marque a opção e salve → **Testar conexão**.

## Comportamento

- **Uma issue por incidente.** O incidente nasce na transição para DOWN (depois de `confirm_failures` falhas seguidas) e fica em `var/monitor/paperclip/incidents.json` com o id da issue. Enquanto o serviço continuar DOWN, nenhuma outra issue é criada.
- **Conteúdo da issue:** título `[C3PO] Fora do ar: <serviço> (<empresa>)`; descrição com serviço, URL (sem usuário nem query string), empresa, erro e HTTP, horário de início (Brasília), tipo (`monitor_type`), frequência de checagem, tempo de resposta e os dados do `/health` da última leitura válida.
- **Volta do serviço:** o C3PO comenta na issue que o serviço normalizou, com a duração da queda, e fecha o incidente. Quem fecha a issue é o agente.
- **Falha do Paperclip:** o erro fica no incidente (sem a credencial), aparece na tela e no histórico de alertas do serviço, e a chamada é refeita na rodada seguinte. A issue usa `idempotencyKey` fixo por incidente e o comentário usa `clientRequestId` fixo: uma nova tentativa nunca duplica.
- Incidentes abertos antes de a integração estar pronta (desligada, sem credencial, empresa ou agente) não geram issue.
- Cada chamada usa até 5 s e só roda se ainda houver tempo no `/monitor/run`; o que não couber fica para a próxima rodada.

## Qual credencial gerar

O Paperclip aceita dois tipos de credencial `Authorization: Bearer` para sistemas externos:

| Tipo | Lista empresas | Lista agentes | Cria e atribui issues | Onde se gera |
| --- | --- | --- | --- | --- |
| **Board API key** (recomendada) | sim | sim | sim, com as permissões do usuário do board | CLI do Paperclip (o painel não tem tela para ela) |
| API key de agente | só a própria empresa | sim | depende da permissão `tasks:assign` do agente | Painel: Agentes → agente → API Keys |

Use a **board API key** de um usuário do board com acesso à empresa da Controle Online. Ela age como esse usuário: lista empresas e agentes, cria a issue atribuída ao agente escolhido e comenta.

### Como gerar a board API key

Numa máquina com Node, logado no painel do Paperclip no navegador:

```bash
# 1. Autorizar o CLI como usuário do board (abre o navegador para aprovar)
npx paperclipai auth login --api-base https://ia.controleonline.com

# 2. Criar a chave nomeada para o C3PO
npx paperclipai token board create --api-base https://ia.controleonline.com --name "C3PO" --never-expires
```

O segundo comando mostra a chave **uma única vez**: cole-a direto no campo **Credencial de API** da tela de Configurações do C3PO e salve. Não guarde a chave em arquivo nem em chat. Opcionalmente, guarde uma cópia no TeamPass.

- Para listar ou revogar: `npx paperclipai token board list` e `npx paperclipai token board revoke <id>` (mesmo `--api-base`).
- A chave fica ligada ao usuário que a criou; se esse usuário perder o acesso à empresa, a integração para (o **Testar conexão** mostra o erro).
- Alternativa pelo painel, se não der para usar o CLI: no agente que vai abrir as issues, **API Keys** → criar. Funciona só se esse agente puder atribuir tarefas ao agente responsável; com uma chave do próprio SysAdmin, as issues ficam criadas e atribuídas por ele mesmo.
