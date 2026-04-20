# RecordsResource: Delete Datasets API


## Funktion 11: Löschen eines Datensatzes

1. Die Anfrage enthält den Namen der Collection und die ID im Pfad
   * **testDeleteSet()**
   * http://epigraf01.ad.fh-bielefeld.de:8080/SmartDataTest/smartdata/records/tbl_observedobject/1?storage=smartmonitoring
   * Der Datensatz wird der in angegebenen Collection gelöscht
   * Es wird mit Status 200 OK geantwortet und die ID des angelegten Datensatzes zurückgegeben

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert

## Funktion 12: Löschen mehrerer Datensätze

1. Es wird ein Datensatz übermittelt mit der id und den neuen Attributwerten
   * **testDeleteSets()**
   * Der Datensatz wird der in angegebenen Collection gelöscht
   * Es wird mit Status 200 OK geantwortet und die ID des angelegten Datensatzes zurückgegeben

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
