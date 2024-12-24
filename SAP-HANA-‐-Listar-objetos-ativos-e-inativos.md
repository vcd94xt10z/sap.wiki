Para listar os objetos Z/Y que um cliente tem dentro do banco HANA, as instruções abaixo podem ajudar


### Objetos ativos

```sql
select * --count(*)
from "_SYS_REPO"."ACTIVE_OBJECT" 
where object_suffix like '%view'
and package_id NOT LIKE 'sap%' and package_id NOT LIKE 'system%'
AND ( cdata LIKE '%konv%' OR cdata LIKE '%KONV%' OR 
      cdata LIKE '%vbuk%' OR cdata LIKE '%VBUK%' OR
      cdata LIKE '%vbup%' OR cdata LIKE '%VBUP%'
      )
--ORDER BY package_id ASC, object_name ASC
```

### Objetos inativos
```sql
select * --count(*)
from "_SYS_REPO"."INACTIVE_OBJECT" 
where object_suffix like '%view'
and package_id NOT LIKE 'sap%' and package_id NOT LIKE 'system%'
AND ( cdata LIKE '%konv%' OR cdata LIKE '%KONV%' OR 
      cdata LIKE '%vbuk%' OR cdata LIKE '%VBUK%' OR
      cdata LIKE '%vbup%' OR cdata LIKE '%VBUP%'
      )
--ORDER BY package_id ASC, object_name ASC
```

### Tipos de objetos do cliente
```sql
select OBJECT_SUFFIX, COUNT(*) AS total
from "_SYS_REPO"."ACTIVE_OBJECT" 
WHERE package_id NOT LIKE 'sap%' and package_id NOT LIKE 'system%'
GROUP BY object_suffix
ORDER BY total DESC
```