## Changer le schéma courant
```sql
alter session set current schema=sys;
```

## Connaître la version du serveur Oracle
```sql
select * from v$version;  -- version Oracle
```

## Fonctions courantes

* `DECODE(expr, expr1, result1, expr2, result2, ..., resultatelse)` : un switch case
* `LTRIM(MY_COL, ' 0')` : left trim, le deuxième paramètre est la liste des caractères à trimmer (optionnel, seul le caractère espace est trimmé par défaut)
* `NVL(MA_COL, '0')` : valeur par défaut
* `REGEXP_LIKE(MA_COL, 'a-z]+$')` : like sur une expression régulière
* `REGEXP_REPLACE(MA_COL, ':[^:]*:[^:]*$)` : replace sur une expression régulière, plusieurs variantes en fonction du nombre d'arguments, dans l'exemple on a supprimé le motif (replace par rien), ex : login:group:env -> login
* `SELECT xxx.NEXTVAL FROM DUAL` : lit la valeur suivante de la séquence xxx
* `SUBSTR(STR, START_POS[, SUBSTR_LENGTH])` : substring d'une chaine
* `SYSDATE` : date courante
* `TO_CHAR(1, '00')` : convertit un nombre en chaine (padding)
* `TO_CHAR(MA_DATE, 'DD-MM-YYYY)` : convertit une date en chaine
* `TO_DATE('28-11-2026', 'DD-MM-YYYY')` : convertit une chaine en date
* `TRUNC(MA_COL, 'YYYY')` : troncage d'une date, ex: 28-11-2026 11:17:02 -> 01/01/2026 00:00:00

## Jdbc

### Url

|Thin style (SID)|Thin style (Service)|Oracle Net connection descriptor style (SID)|Oracle Net connection descriptor style (Service)|
|---|---|---|---|
|jdbc:oracle:thin:@[HOST][:PORT]:SID|jdbc:oracle:thin:@//[HOST][:PORT]/SERVICE|jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS=(COMMUNITY=TCP)(PROTOCOL=TCP)(Host=...)(Port=...))(CONNECT_DATA=(SID=...)(SERVER=DEDICATED)))|jdbc:oracle:thin:@(DESCRIPTION=(ADDRESS=(COMMUNITY=TCP)(PROTOCOL=TCP)(Host=...)(Port=...))(CONNECT_DATA=(SERVICE_NAME=...)(SERVER=DEDICATED)))|

Références :
* Homepage Javadoc : https://docs.oracle.com/en/database/oracle/oracle-database/26/jajdb/index.html
* Documentation Oracle : https://docs.oracle.com/cd/B19306_01/java.102/b14355/urls.htm#BEIJFHHB

### Timeout

* oracle.net.CONNECT_TIMEOUT : timeout lors d'une connexion à Oracle
* oracle.jdbc.ReadTimeout : timeout lors d'une lecture sur la socket
* ...

Réferences :
* Javadoc de OracleConnection : https://docs.oracle.com/en/database/oracle/oracle-database/26/jajdb/oracle/jdbc/OracleConnection.html#Network_Connection

## Customiser les infos d'identification d'une connexion

**Solution 1** : Utiliser les fonctions du package DBMS_APPLICATION_INFO d'Oracle. Documentation : https://docs.oracle.com/en/database/oracle/oracle-database/26/arpls/DBMS_APPLICATION_INFO.html

Exemple paramétrage Hikari avec Spring Boot
```yaml
spring:
  datasource:
    hikari:
      connection-init-sql: CALL DBMS_APPLICATION_INFO.SET_MODULE('${spring.application.name}', NULL)
```

**Solution 2** : En JDBC pure, il est aussi possible de setter les options `v$session.XXX`. Les options supportées sont listées dans la javadoc de OracleConnection : https://docs.oracle.com/en/database/oracle/oracle-database/26/jajdb/oracle/jdbc/OracleConnection.html#Tracing.

Exemple paramétrage Hikari avec Spring Boot
```yaml
spring:
  datasource:
    hikari:
      data-source-properties:
        "[v$session.program]": ${spring.application.name}
```

Pour le monitoring :

```sql
select * from v$session where module = ...
```

## Joindre sur la première ligne seulement

Oracle n'a pas le `distinct on` de postgres, donc il faut rendre unique de manière manuelle (row_number, max/min, fetch first 1 rows only, etc.)

Ref: https://learnsql.com/blog/sql-join-only-first-row/

## JSON

Les propriété d'un JSON contenu dans une colonne VARCHAR2 peuvent être requêtée. 

```sql
select * from ma_table, JSON_TABLE ( ma_colonne_contenant_du_json, '$'
  COLUMNS (
    propriete_json_1 NULL ON ERROR,
    propriete_json_2 VARCHAR2 (200)
  )
)
where
  autre_colonne = ...            -- colonne de ma_table
  and propriete_json_1 = ...     -- colonne issue de ma_table.ma_colonne_contenant_du_json.propriete_json_1
```

## Privilèges

Lister :

```sql
-- roles
select * from dba_role_privs where grantee = 'SCOTT';

-- table grants
select * from dba_tab_privs where grantee = 'SCOTT' and table_name = 'MA_TABLE';

-- grants by type
select Grantee, 'Granted through role' as Grant_type, role, table_name
from role_tab_privs rtp, dba_role_privs drp
where rtp.role = drp.role and table_name = 'MA_TABLE'
union
select Grantee, 'Direct Grant' as Grant_type, null as role, table_name
from dba_tab_privs
where table_name = 'MA_TABLE';
```

Donner :

```sql
-- A faire sur les tables, vues, séquences, procédures stockées, etc.
GRANT SELECT ON ... TO <user>;
```



## Variables
https://forums.oracle.com/ords/apexds/post/pl-sql-101-substitution-vs-bind-variables-6214 \
https://stackoverflow.com/questions/5653423

TLDR; 2 types de variables :
- substitution `&a`
- bind `:a`

Types des variables de substitution
```sql
define a = 1;    -- NUMBER
define b = '1';  -- VARCHAR2

select * from ma_table where num = &a;
select * from ma_table where str = '&a';
```

Comportement variables bind
```sql
var x number;
exec :x := 10;
select :x from dual;
exec select count(*) into :x from dual;
exec print x;

-- si plusieurs rows : ORA-01422 "exact fetch returns more than requested number of rows"
-- si pas de row     : ORA-01403 "no data found"
```
