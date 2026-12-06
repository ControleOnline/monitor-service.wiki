# Cache em disco

O catálogo de serviços lido de bancos fica em `var/monitor/cache`, fora de `var/cache`, então o
`cache:clear` do deploy não o apaga.

- Dentro de `MONITOR_CATALOG_TTL`, o `/monitor/run` não consulta o banco.
- Depois do TTL, o banco é consultado de novo. Se falhar, o **último valor bom** continua sendo usado e a
  classe do erro aparece em `sourceErrors` (a mensagem do driver não é registrada, pois pode conter a DSN).
