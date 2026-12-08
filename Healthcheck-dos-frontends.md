# Healthcheck dos frontends (proposta)

Task: [app-community#1858](https://github.com/ControleOnline/app-community/issues/1858). **Só proposta**: nada é
implementado antes da decisão do dono. Preferência do dono: evitar PHP nos frontends.

## Frontends existentes (descoberta, dez/2026)

| Frontend | Origem | Hospedagem | Como sobe |
|---|---|---|---|
| Web `manager`, `shop`, `admin`, `mkt` (`*.controleonline.com`) | `app-community` (export web do Expo) | Apache/nginx compartilhado, **sem Cloudflare** na frente | FTP pelo `deploy.yml` (`web-export-deploy`) |
| Web `dev` / `staging` | `app-community` | idem | FTP, mesmo workflow |
| Apps Android (Checkout, CRM, Delivery, Gestor, PDV, PCP, Service, Marketing) e LG webOS | `app-community` | lojas / build nativo | fora do alcance de um healthcheck HTTP |
| Pacotes `ui-*` | npm | não são serviços (bibliotecas) | — |

Os apps nativos usam a API e os domínios acima; o que dá para monitorar por HTTP são os domínios web.

## Opções

### 1. `health.json` estático gerado no build

O build web grava `health.json` (contrato v1: `status: ok`, `version`, `timestamp` do build e um `checks.build`)
junto do `index.html`; o FTP sobe os dois.

- Mede: domínio/DNS/TLS/vhost respondendo, arquivos do deploy no lugar e **qual versão está publicada**
  (o monitor pode alertar se a versão divergir da última tag).
- Não mede: JavaScript rodando no navegador, nem a API (já monitorada pelo SDK).
- Custo: muito baixo (um passo no `web-export-deploy`), zero código em runtime, zero PHP.
- Auto-registro: um passo no fim do deploy faz `POST {monitor}/monitor/register` com o token do cliente
  guardado em secret do GitHub (mesmo payload do SDK, `sdk.name = controleonline/app-community-web`).
  Idempotente: cada deploy só atualiza o registro.

### 2. Cloudflare Worker na frente

- Mede o mesmo que a opção 1 e pode somar checagem sintética (buscar `index.html` e um asset).
- Exige mover o DNS dos domínios para a Cloudflare (hoje não estão) e manter o Worker: **custo e risco altos**
  para pouco ganho; o Worker vira mais um ponto de falha e não mede o servidor de origem se ele servir do cache.
- Auto-registro: o Worker não tem gatilho de deploy próprio; precisaria do mesmo passo de CI da opção 1.

### 3. Proxy pela API (a API responde pelo frontend)

- A API faria `HEAD` no domínio do frontend e responderia no contrato.
- Mede pouco além do que o monitor já faz direto (ele mesmo pode fazer `GET` no domínio) e cria dependência:
  API fora derruba o "frontend" junto. Mistura responsabilidades no `api-community`.
- Auto-registro: o SDK da API registraria URLs extras; acopla configuração dos frontends à API.

## Recomendação

**Opção 1**, com um complemento que já existe: monitor manual cadastrado no painel (**Configurações → Monitores**) fazendo `GET`
no `index.html` (status 200). Juntos medem domínio, TLS, vhost, arquivos e versão publicada, sem PHP e sem
infraestrutura nova. A opção 2 só se a Cloudflare for adotada por outros motivos.

## Tasks sugeridas (depois da decisão)

1. `app-community`: gerar `health.json` no export web (versão do `package.json` + hash do commit + data do build)
   e incluir no upload FTP de cada produto.
2. `app-community`: passo pós-deploy que registra cada domínio nos monitores (`MONITOR_URLS` em vars e
   `MONITOR_REGISTRATION_TOKEN` em secret), sem falhar o deploy se o monitor estiver fora.
3. `monitor-service`: opção de alerta "versão publicada diferente da esperada" para alvos com contrato estático.
