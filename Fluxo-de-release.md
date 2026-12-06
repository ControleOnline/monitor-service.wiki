# Fluxo de release

Segue a governança do [agents-mcp](https://github.com/ControleOnline/agents-mcp):

1. `task-N` criada a partir de `master`.
2. PR `task-N` → `dev`.
3. `rc/X.Y.Z-rc.N` criada a partir de `master`, com o merge da task e `.release/rc-manifest.json` congelado.
4. PR `rc/X.Y.Z-rc.N` → `master`.
5. Tag anotada `vX.Y.Z` só depois do merge.

O ruleset "ControleOnline protected integration flow" protege `master`, `dev` e `staging`; o workflow
`integration-source-gate` valida a origem de cada PR. A versão da aplicação fica no arquivo `VERSION`.
