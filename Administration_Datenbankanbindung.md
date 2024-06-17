Die Datenbankanbindung wird immer aus dem JDBC-Resourcen des Payaras verwendet. Sie können die zu verwendende JDBC-Resource in der Konfigurationsdatei festlegen.

Hinweis: Wird keine Datenbankanbindung konfiguriert, wird automatisch eine postgre-Datenbank unter der JDBC-Resource "jdbc/SmartData" erwartet.

Konfigurationseinträge für die Datenbankanbindung:

|Datenbanktyp|Konfigurationseintrag|Erläuterung                                    |
|------------|---------------------|-----------------------------------------------|
|postgres    |postgres.jndi        |Name der JDBC Resource // z.B. jdbc/SmartData` |
|mongodb     |mongo.url            |Mongodb URL // z.B. mongodb://localhost:27017` |

Beispiel-Konfigurationsdatei:

`postgres.jndi = jdbc/SmartMonitoringGewaesser`

Hinweis:
Nach einer Änderung der Konfigurationsdatei starten Sie die SmartData-Instanz neu, damit die Änderungen wirksam werden. Ein Neustart kann durch reload der Application in der Payara-Admin-Oberfläche erfolgen, oder durch kompletten Neustart des Servers.