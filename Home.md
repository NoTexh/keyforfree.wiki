## Benötigte Software
* Netbeans IDE
* MySQL Datenbank
* TomEE Applikationsserver

## Einstellungen für die MySQL-DB:

* In dem TomEE-Server unter conf -> tomee.xml folgenden Code eintragen:

***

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

***

* Anschließend in der Datenbank ein Schema mit dem Namen "keyforfree" erstellen und die in dem Projekt unter resources (NetBeans-Hierarchie: OtherSources -> src/main/resources -> db-csv -> games.csv) beiliegende CSV-Datei in einer gleichnamigen Tabelle importieren.

In Zukunft wird die games.csv in mehrere CSVs unterteilt um eine logischere Datenbankhaltung zu realisieren

***

* In den TomEE Server muss unter "lib" noch die JDBC Lib eingebunden werden, um den zugehörigen Driver benutzen zu können. Die JAR-Datei ist im Projekt enthalten. (NetBeans-Hierarchie: OtherSources -> src/main/resources -> jdbc)