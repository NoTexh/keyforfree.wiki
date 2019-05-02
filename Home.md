## Benötigte Software
* JDK
* Maven
* Netbeans IDE - https://netbeans.apache.org/download/nb110/nb110.html
* MySQL Datenbank - https://dev.mysql.com/downloads/installer/
* TomEE Applikationsserver

## Einrichten der Entwicklungsumgebung:
https://www.wpvs.de/software/#1
```Unter Umständen muss das JDK in Netbeans manuell eingetragen werden damit alle Plugins aktiviert werden können```

## Installation der Datenbank
* Installer ausführen
* Custom-Installation auswählen
* Unter MySQL Servers den Server installieren
* Unter Applications die MySQL Workbench installieren
* Unter MySQL Connectors den Connector/J installieren
* Restliche Einstellungen so lassen. Bei Accounts und Roles als Passwort "root" wählen
* Restliche Einstellungen so lassen.

## Einrichten der Datenbank
* Schema mit dem Namen "keyforfree" erstellen ```CREATE SCHEMA `keyforfree` ``` ;
* Vorhandene CSV-Dateien in dem KeyForFree-Projekt keyforfree\src\main\resources\db-csv importieren (In dem Schema rechtsklick auf Tables -> Data Table Import Wizard)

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