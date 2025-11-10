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

### Funktionen

- [Funktionsübersicht](Funktionen_Übersicht)
- [StorageResource](Funktionen_StorageResource) (Dateindatei- / Datenbank-verwaltung)
    - Storage (Datenbank(mongodb) / Datenbankschema(postgres)) anlegen
    - Storge löschen
    - Verfügbare Collections (Collection (mongodb) / Tabellen (postgres)) auflisten
- [CollectionResource](Funktionen_CollectionResource) (Collection- / Tabellen-verwaltung)
    - Eine Collection inkl. Attribute anlegen
    - Einer Collection Attribute hinzufügen
    - Attribute einer Collection abfragen (inkl. Datentypen)
- [RecordsResource](Funktionen_RecordsResource) (Datenzugriff)
    - Datensätze anlegen
       - Einen Datensatz anlegen (per JSON-Objekt)
       - Mehrere Datensätze anlegen (per JSON-Array)
    - Einen einzelnen Datensatz abfragen
       - Vollständigen Datensatz mit allen Attributen (als JSON-Objekt)
       - Datensatz mit ausgewählten Attributen (als JSON-Objekt)
    - Eine Liste von Datensätzen abfragen
       - Alle Datensätze mit allen Attributen (als JSON-Array)
       - Alle Datensätze mit ausgewählten Attributen (als JSON-Arrray)
       - Eine bestimmte Anzahl an Datensätzen abfragen
       - Datensätze seitenweise Abfragen
       - Filter
           - Datensätze bei denen ein Attribut einen bestimmten Wert besitzt
           - Datensätze bei denen ein Attribut einen Wert größer, kleiner, ungleich, ...
    - [Joins](Funktionen_Joins)
       - Abruf von Datensätzen mit den verknüpften Datensätzen einer 1:n verbundenen Tabelle
       - Abruf von Datensätzen aus einer über eine Verbindungtabelle (m:n) verbundenen Tabelle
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