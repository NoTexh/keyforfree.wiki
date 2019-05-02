# Installationsanleitung

## Benötigte Software
* JDK - https://jdk.java.net/12/
* Netbeans IDE - https://netbeans.apache.org/download/nb110/nb110.html
* MySQL Datenbank - https://dev.mysql.com/downloads/installer/
* TomEE Applikationsserver - https://www.apache.org/dyn/closer.cgi/tomee/tomee-8.0.0-M2/apache-tomee-8.0.0-M2-plume.zip

## Installation von JDK
* Neue Variable mit dem Namen JAVA_HOME anlegen
* Der Wert der Variable muss dem Pfad zum JDK-Ordner entsprechen
* Umgebungsvariable Path um den Pfad zum bin-Ordner im JDK-Ordner erweitern

## Installation von Netbeans
* Netbeans in gewünschtem Pfad installieren
* JDK-Pfad im Netbeans-Ordner unter etc/netbeans.conf angeben (relativ weit unten)

## Einrichten der Entwicklungsumgebung:
### Netzwerkeinstellungen
* Tools -> Options -> General unter Proxy Settings: No Proxy
### benötigte Plugins installieren
* Tools -> Plugins -> Settings -> NetBeans 8.2 Plugin Portal anhaken
* Unter Installed Java Web and EE, Java SE anhaken
### TomEE-Server registrieren
* Unter Tools -> Server -> Add Server...
* Den zuvor heruntergeladenen Server hinzufügen
### PDF-Ordner erstellen
* Unter C: einen Ordner mit dem Namen keyforfree anlegen
* In diesem dann einen Ordner mit dem Namen res anlegen
* In den res-Ordner die Ordner template und output aus dem Projektverzeichnis einfügen (keyforfree\src\main\resources\...)


### KeyForFree-Projekt Öffnen

Bei weiteren Problemen kann folgendes Tutorial zu Rate gezogen werden:
https://www.wpvs.de/software/#1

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
* Nachdem alle Tabellen importiert wurden (insgesamt 4), folgenden SQL-Code ausführen:
```
ALTER TABLE `keyforfree`.`category` 
CHANGE COLUMN `CATEGORY_ID` `CATEGORY_ID` INT(11) NOT NULL ,
ADD PRIMARY KEY (`CATEGORY_ID`),
ADD UNIQUE INDEX `CATEGORY_ID_UNIQUE` (`CATEGORY_ID` ASC) VISIBLE;
;
ALTER TABLE `keyforfree`.`games` 
CHANGE COLUMN `GAME_ID` `GAME_ID` INT(11) NOT NULL ,
ADD PRIMARY KEY (`GAME_ID`),
ADD UNIQUE INDEX `GAME_ID_UNIQUE` (`GAME_ID` ASC) VISIBLE;
;
ALTER TABLE `keyforfree`.`genre` 
CHANGE COLUMN `GENRE_ID` `GENRE_ID` INT(11) NOT NULL ,
ADD PRIMARY KEY (`GENRE_ID`),
ADD UNIQUE INDEX `GENRE_ID_UNIQUE` (`GENRE_ID` ASC) VISIBLE;
;
ALTER TABLE `keyforfree`.`requirements` 
CHANGE COLUMN `REQ_ID` `REQ_ID` INT(11) NOT NULL ,
ADD PRIMARY KEY (`REQ_ID`),
ADD UNIQUE INDEX `REQ_ID_UNIQUE` (`REQ_ID` ASC) VISIBLE;
;
```

## TomEE-Applikationsserver einrichten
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
* In den TomEE Server muss unter "lib" noch die JDBC Lib eingebunden werden, um den zugehörigen Driver benutzen zu können. Die JAR-Datei ist im Projekt enthalten. (NetBeans-Hierarchie: OtherSources -> src/main/resources -> jdbc)