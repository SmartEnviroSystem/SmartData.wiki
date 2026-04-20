#RecordsResource: Create spatial Datasets API

## Funktion 39: Anlegen eines Datensatzes mit GeoDaten

1. Es können GeoDaten als WKT übergeben werden und diese werden in einem Geometry-Attribut gespeichert.
    * **testCreateGeoSetsSimple()**
    * Die GeoDaten müssen im WKT angegeben werden
    * Der Datensatz wird abgespeichert
    * Es wird mit Status 201 CREATED geantwortet

## Funktion 40: Abrufen eines Datensatzes mit GeoDaten

1. Es können GeoDaten abgerufen werden, diese werden als WKT String ausgeliefert.
    * **testGetGeoSetsSimple()**
    * Die GeoDaten werden als WKT String ausgeliefert
    * Der Datensatz wird korrekt ausgeleifert
    * Es wird mit Status 200 OK geantwortet

## Funktion 41: Anlegen eines Datensatzes mit Geojson

1. Es können Daten als geojson übergeben werden
    * **testCreateGeoSetsSimple()**
    * Die Daten werden in normalen Spalten entsprechend ihres Typs gespeichert
    * Der Datensatz wird abgespeichert
    * Es wird mit Status 201 CREATED geantwortet