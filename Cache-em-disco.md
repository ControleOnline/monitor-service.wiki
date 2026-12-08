# Cache em disco

A configuração dos clientes (lida do banco do monitor) e o catálogo de serviços lido dos bancos dos clientes
ficam em `var/monitor/cache`, fora de `var/cache`, então o `cache:clear` do deploy não os apaga. É um cache
derivado do banco: nunca é editado e pode ser apagado a qualquer momento. O painel apaga a configuração em
cache a cada alteração.

- Dentro de `MONITOR_CATALOG_TTL`, o `/monitor/run` não consulta o banco.
- Depois do TTL, o banco é consultado de novo. Se falhar, o **último valor bom** continua sendo usado e a
  classe do erro aparece em `configErrors` (configuração) ou `sourceErrors` (bancos dos clientes) (a mensagem do driver não é registrada, pois pode conter a DSN).
