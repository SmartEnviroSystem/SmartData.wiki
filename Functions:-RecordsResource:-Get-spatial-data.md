# RecordsResource: Get spatial data

## Funktion 42: Abrufen eines Datensatzes als Geojson

1. Es können Datensätze als geojson abgerufen werden.
    * **testGetGeoSetsGeoJson()**
    * Daten in Geospalten werden entsprechend umgewandelt
    * Der Datensatz wird korrekt ausgeleifert
    * Es wird mit Status 200 OK geantwortet

## Funktion 43: Transformation des Referenzsystems von Geodaten

1. Es können Geodaten transformiert abgerufen werden.
    * **testGetGeoSets2DTransform()**
    * **testGetGeoSets§DTransform()**
    * Die GeoDaten werden als geojson ausgeliefert
    * Der Datensatz wird korrekt ausgeleifert
    * Es wird mit Status 200 OK geantwortet

## Funktion 44: Transformation der Geodaten in lat/lon Attribute

1. Es können Geodaten transformiert abgerufen werden.
    * **testGetGeoSetsLatLonTransform()**
    * Die Geokoordinaten werden als [Spaltenname]_lon und [Spaltenname]_lat ausgeliefert
    * Der Datensatz wird korrekt ausgeleifert
    * Es wird mit Status 200 OK geantwortet

Beispiel-Anfrage:
`http://localhost:8080/SmartDataAirquality/smartdata/records/airquality_a1?storage=smartmonitoring&geotransform=latlon`
