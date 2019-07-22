## Consultas para Zabbix MySQL
### Registro mas antiguo, from_unixtime convierte el tiempo epoch del campo clock
`SELECT MIN(FROM_UNIXTIME(clock,'%y%m%d %h:%i:%s %x'))FROM history_uint;`
### Ver tamaño bd
`SELECT table_schema "database", sum(data_length + index_length)/1024/1024 "size in MB" FROM information_schema.TABLES WHERE table_schema='zabbix' GROUP BY table_schema;`
### Registro mas antiguo, from_unixtime convierte el tiempo epoch del campo clock

`SELECT FROM_UNIXTIME(clock) FROM history order by clock ASC LIMIT 3`