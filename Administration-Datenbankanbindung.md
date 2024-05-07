Die Datenbankanbindung kann über eine Konfigurationsdatei konfiguriert werden.

Hinweis: Wird keine Datenbankanbindung konfiguriert wird automatisch eine postgre-Datenbank unter der JDBC-Resource "jdbc/SmartData" erwartet.

Konfiguration der Datenbankanbindung:

1. Falls sie noch nicht existiert, legen Sie die Datei "IHRAPPLICATIONNAME_config.properties" im config-Verzeichnis des Webservers an (z.B. payara5/glassfish/domains/domain1/config)
2. Fügen Sie in der Datei die Konfigurationseinträge für die Datenbank hinzu
     1. Postgredatenbank:
     `postgres.jndi = Name der JDBC Resource // z.B. jdbc/SmartData`
     2. mongodb:
     `mongo.url = Mongodb URL // z.B. mongodb://localhost:27017`
3. Sie sollten die Webapplikation nach Ändern der Datenbankeinstellung neu starten