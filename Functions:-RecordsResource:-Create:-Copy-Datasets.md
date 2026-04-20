## Funktion 35: Kopieren von Datensätzen von einem Schema zu einem anderen

1. Es werden zunächst die Datensätze von RecordsResource.get abgefragt und anschließend wird das abgerufene JSON ohne Änderung an RecordsResource.create geschickt. Lediglich der Name des Schemas und / oder der Tabelle ist unterschiedlich.
    * **testGetSetAndCreateOnSecond()**
    * Die Datensätze werden auf dem Ziel entsprechend angelegt
    * Es wird mit Status 201 CREATED geantwortet

