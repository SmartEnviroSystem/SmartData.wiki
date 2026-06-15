## Funktion 35: Anlegen eines Datensatzes mit JSON Daten

1. Es können JSON-Daten als String oder als JSON-Object oder als JSON-Array übergeben werden und diese werden in einem JSON-Attribut gespeichert.
    * **testCreateSetSimple()**
    * Der Datensatz wird abgespeichert
    * Es wird mit Status 201 CREATED geantwortet

## Funktion 36: Anlegen eines Datensatzes mit JSONB Daten

1. Es können JSON-Daten als String oder als JSON-Object oder als JSON-Array übergeben werden und diese werden in einem JSON-Attribut gespeichert.
    * Der Datensatz wird abgespeichert
    * Es wird mit Status 201 CREATED geantwortet

Added: 15.06.2026

## Funktion 37: Anlegen eines Datensatzes mit binären Daten

1. Es können binäre Daten als base64 kodierter String übergeben werden und diese werden in einem bytea-Attribut gespeichert.
    * **testCreateSetBinary()**
    * Die Binärdaten müssen inklusive base64-header geliefert werden (z.B. data:image/jpeg;base64,)
    * Der Datensatz wird abgespeichert
    * Es wird mit Status 201 CREATED geantwortet