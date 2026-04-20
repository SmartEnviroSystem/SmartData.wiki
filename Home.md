# SmartData

Die SmartData Software dient als REST-Interface für den Datenbankzugriff innerhalb von Webapplikationen. SmartData ist unabhängig von einer Geschäftslogik und vielseitig einsetzbar. Es implementiert den [TreeQL](https://treeql.org/) Standard und weitere, darüber hinausgehende Funktionalitäten.

### Administrationshandbuch

  * Installationsanleitungen
     * [Installation](Administration_Installation)
     * [Abhängigkeiten](Administration_Abhängigkeiten)
  * Konfiguration
     * [Übersicht](Administration_konfiguration)
     * [Datenbankanbindung](Administration_Datenbankanbindung)
     * [Datenbankschutz](Administration_Datenbankschutz)
  * Hilfe bei Fehlern
     * [FAQ](Administration_FAQ)

### Benennungen

- [Begriffstabelle](Benennungen_Datenbankbegriffe)

### API-Nutzung

- [Allgemeine Anleitung](API-Nutzung_Allgemeine_Anleitung)

### Functions

- [StorageResource](Funktionen_StorageResource) (Dateindatei- / Datenbank-verwaltung)
    - Storage (Datenbank(mongodb) / Datenbankschema(postgres)) anlegen
    - Storge löschen
    - Verfügbare Collections (Collection (mongodb) / Tabellen (postgres)) auflisten
- [CollectionResource](Funktionen_CollectionResource) (Collection- / Tabellen-verwaltung)
    - Eine Collection inkl. Attribute anlegen
    - Einer Collection Attribute hinzufügen
    - Attribute einer Collection abfragen (inkl. Datentypen)
- [RecordsResource](https://github.com/SmartEnviroSystem/SmartData/wiki/Functions:-RecordsResource) (Data access)
- [Proxy](Functions_Proxy)
    - Abfrage von Daten anderer Server
- Webhooks
    - [Request Mirroring](Functions_Webhooks_RequestMirroring)

Die vollständige Dokumentation der REST-Schnittstellen finden Sie nach Start des Servers unter: http://localhost:8080/swagger/

### Anwendungs-Szenarien

Hier finden Sie Beispiele und Anleitung zur Umsetzung konkreter Anwendungsfälle

- [Labeling](Anwendungen_Labeling)

### Entwicklerhandbuch

  * Entwicklungsumgebung und Build-Konfiguration
     * [Build-Prozess](Entwicklung_Builds)
     * [Bibliotheken](Entwicklung_Bibliotheken)