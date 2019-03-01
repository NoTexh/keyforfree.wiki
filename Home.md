## Einstellungen für die MySQL-DB:

### In dem TomEE-Server unter conf -> tomee.xml folgenden Code eintragen:

```
<Resource id="MySQL-Database-Managed" type="javax.sql.DataSource">
      JdbcDriver = com.mysql.cj.jdbc.Driver
      JdbcUrl    = jdbc:mysql://localhost:3306/keyforfree?serverTimezone=UTC
      UserName   = root
      Password   = root
      JtaManaged = true
</Resource>
	
<Resource id="MySQL-Database-Unmanaged" type="javax.sql.DataSource">
      JdbcDriver = com.mysql.cj.jdbc.Driver
      JdbcUrl    = jdbc:mysql://localhost:3306/keyforfree?serverTimezone=UTC
      UserName   = root
      Password   = root
      JtaManaged = false
</Resource>
```

### Anschließend in der Datenbank ein Schema mit dem Namen "keyforfree" erstellen und die in dem Projekt beiliegende CSV-Datei in der Tabelle "games" importieren.