In dieser Dokumentation sind die Funktionen mit den zugehörigen Schnittstellen und ihr Verhalten dokumentiert. Sie finden Beispiel-URLs für einige Funktionsaufrufe. Weitere Informationen und ein Testinterface finden Sie in jeder installierten SmartDeveloper Instanz unter http://localhost:8080/swagger.

## Funktion 1: Anlegen eines Datensatzes

1. Es wird ein Datensatz übermittelt mit Key-Value Paaren
   * **testCreateSetSimple()**
   * Der Datensatz wird der angegebenen Tabelle hinzugefügt
   * Es wird mit Status 201 CREATED geantwortet und die ID des angelegten Datensatzes zurückgegeben
2. Es wird ein Datensatz übermittelt mit Key-Value Paaren deren Keys sich in Groß-Klein-schreibung von den Attributnamen unterscheiden
   * Der Datensatz wird der angegebenen Collection hinzugefügt
   * Es wird mit Status 201 CREATED geantwortet und die ID des angelegten Datensatzes zurückgegeben

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Es wurden Werte mit Unicode-Zeichen im Datensatz übermittelt
   * **testCreateSetUnicode()**
   * Der Datensatz wird angelegt
3. Es wurden Messwerte für Attribute übermittelt, die es keine Attribute gibt
   * Für jeden dieser Messwerte wird eine Warnung zurückgegeben
   * Die annehmbaren Daten werden in die Datenbank geschrieben
4. Es wurden ausschließlich Messwerte für Attribute übermittelt, die nicht existieren
   * Die Schnittstelle antwortet mit Status 412 (Precondition failed)
   * Es wird eine entsprechende Fehlermeldung zurückgegeben
5. Es wurde ein Datensatz übermittelt, der bereits existiert (identische identitycolumn)
   * **testReCreateSetSimple()**
   * Es wird mit Status 409 (Conflict) und einer entsprechenden Fehlermeldung geantwortet.

**Beispiel:**

Methode: POST

URL:     http://localhost:8080/SmartData/smartdata/records/my_table?storage=smartmonitoring

Payload: `{"name":"Neuer Datensatz", "desc": "Dies ist der Inhalt des neuen Datensatzes"}`


## Funktion 2: Anlegen mehrerer Datensätze

1. Es werden mehrere Datensätze auf einmal übermittelt mit Key-Value Paaren
   * **testCreateSetsSimple()**
   * Die Datensätze werden der angegebenen Collection hinzugefügt
   * Es wird mit Status 201 CREATED geantwortet.
   * Wird in der Konfiguration `spec.version=2020fhbi` gesetzt, werden bei der Antwort die IDs der angelegten Datensätze zurückgegeben
2. Es werden Datensätze übermittelt mit Key-Value Paaren deren Keys sich in Groß-Klein-schreibung von den Attributnamen unterscheiden
   * Die Datensätze werden der angegebenen Tabelle hinzugefügt
   * Es wird mit Status 201 CREATED geantwortet und die ID des angelegten Datensatzes zurückgegeben

**Beispiel:**

Methode: POST

URL:     http://localhost:8080/SmartData/smartdata/records/my_table?storage=smartmonitoring

Payload: `[{"name":"Neuer Datensatz", "desc": "Dies ist der Inhalt des neuen Datensatzes"},{"name":"Neuer Datensatz 2", "desc": "Dies ist der Inhalt des neuen Datensatzes 2"}]`

## Funktion 3: Datensätze abrufen

1. Abfrage aller verfügbaren Datensätze
   * **testGetSets()**
   * http://epigraf01.ad.fh-bielefeld.de:28080/SmartDataTeststand/smartdata/records/tbl_observedobject?storage=smartmonitoring
   * Liefert die Datensätze des angegebenen Objekts

Ausnahmen:
1. Es wurde kein storage angegeben
   * Es werden die Datensätze aus dem storage "public" geliefert so fern er existiert
2. Es werden Daten von einer Collection angefragt, die nicht existiert
   * **testGetSetsNotExists()**
   * Es wird eine Fehlermeldung mit den entsprechenden Hinweis geliefert
3. Es sind keine Datensätze vorhanden
   * Es wird eine leere Liste geliefert

## Funktion 4: Abfrage nur eines Attributes aus den Datensätzen

1. Es wird in einer Anfrage mit abgegeben, welches Attribut zurückgeliefert werden sollen
   *  http://epigraf01.ad.fh-bielefeld.de:28080/SmartDataTeststand/smartdata/records/tbl_observedobject?storage=smartmonitoring&includes=attribut1
   * **testGetSetsWithExistingInclude()**
   * Es werden nur die Daten des angegebenen Attributs und die id zurückgeliefert

Ausnahmen:
1. Es wird ein Attribut angegeben, das nicht existiert
   * **testGetSetsWithNotExistingInclude()**
   * Es wird mit dem Datensatzids geantwortet
   * Die Antwort enthält eine entsprechende Warnung

## Funktion 5: Angabe der gewünschten Attribute

1. Es wird in einer Anfrage mit abgegeben, welche Attribute zurückgeliefert werden sollen
   *  http://epigraf01.ad.fh-bielefeld.de:28080/SmartDataTeststand/smartdata/records/tbl_observedobject?storage=smartmonitoring&includes=attribut1,attribut2
   * **testGetSetsWithExistingIncludes()**
   * Es werden nur die Daten der angegebenen Attribute zurückgeliefert

Ausnahmen:
1. Es wird ein Attribut angegeben, das nicht existiert
   * Es werden die Daten der existierenden Attribute zurückgegeben
   * Die Antwort enthält eine Warnung für die nicht existenden Attribute

## Funktion 6: Anzahl der abgefragten Datensätze einschränken

1. Die Anzahl der abgefragten Datensätze kann eingeschränkt werden
   * **testGetSetsLimit()**
http://epigraf01.ad.fh-bielefeld.de:28080/SmartDataTeststand/smartdata/records/tbl_observedobject?storage=smartmonitoring&size=2
   * Es wird nur die eingestellte Anzahl an Datensätzen geliefert

Ausnahmen:
1. Es wird ein Limit von 0 angegeben
   * Es werden alle Datensätze zurückgeliefert (max. bis Hardlimit)
2. Es wird ein negatives Limit angegeben
   * **testGetSetsNegativeLimit()**
   * Es wird mit Status 406 und einer entsprechenden Fehlermeldung geantwortet

## Funktion 7: Harte Abfragebeschränkung

Vorbedingung:
* In der Konfigurationsdatei wurde der Eintrag "hardLimit" gesetzt

1. Es werden mehr Datensätze abgefragt, als maximal zulässig ist laut Systemeinstellungen
   * Es wird der Parameter "size" mit angegeben und auf einen Wert gesetzt, der höher ist, als der Wert im Eintrag "hardlimit"
   * Es werden nur so viele Datensätze zurückgeliefert wie das Hardlimit erlaubt
   * In der Antwort wird eine entsprechende Warnung mitgeliefert

## Funktion 8: Sortierung der abgefragten Datensätze

1. Es wird angegeben, wonach und wie sortiert werden soll
   * **testGetSetsWithOrderDESC()**
   * **testGetSetsWithOrderASC()**
   * http://epigraf01.ad.fh-bielefeld.de:28080/SmartDataTeststand/smartdata/records/tbl_observedobject?storage=smartmonitoring&order=attribut1,DESC
   * Die Daten werden nach dem Attribut sortiert zurück geliefert

Ausnahmen:
1. Das Attribut nach dem sortiert werden soll, existiert nicht
   * **testGetSetsWithNotExistingOrder()**
   * Die Daten werden unsortiert zurück geliefert
   * Es wird eine entsprechende Warnmeldung zurückgegeben
2. Es wird die Kombination von Attributliste und OrderBy abgefragt, wobei in der Messwertliste der Messwert nach dem sortiert werden soll, nicht vorkommt
   * Das Attribut nach dem sortiert werden soll wird automatisch zur Abfrageliste hinzugefügt
   * Es werden die Daten zurück geliefert inkl. des Messwerts nach dem sortiert wurde
3. Es wurde eine ungültige Angabe bei der Sortierart gemacht werden
   * Die Daten werden nach ASC sortiert zurück geliefert

## Funktion 9: Aktualisierung eines Datensatzes

1. Es wird ein Datensatz wird übermittelt mit der id und den neuen Attributwerten
   * **testUpdateSetSimple()**
   * Der Datensatz wird der in angegebenen Collection aktualisiert
   * Es wird mit Status 200 OK geantwortet und die ID des angelegten Datensatzes zurückgegeben

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Es wurden Werte mit Unicode-Zeichen im Datensatz übermittelt
   * Der Datensatz wird aktualisiert
3. Es wurden Messwerte für Attribute übermittelt, die es nicht gibt
   * Für jeden dieser Messwerte wird eine Warnung zurückgegeben
   * Die annehmbaren Daten werden in die Datenbank geschrieben
4. Es wurden ausschließlich Messwerte für Attribute übermittelt, die nicht existieren
   * Die Schnittstelle antwortet mit Status 412 (Precondition failed)
   * Es wird eine entsprechende Fehlermeldung zurückgegeben

## Funktion 10: Aktualisierung mehrerer Datensätze

1. Es wird ein Datensatz wird übermittelt mit der id und den neuen Attributwerten
   * **testUpdateSetsSimple()**
   * Die Datensätze wird der in angegebenen Collection aktualisiert
   * Es wird mit Status 200 OK geantwortet und die ID des angelegten Datensatzes zurückgegeben

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Es wurden Werte mit Unicode-Zeichen im Datensatz übermittelt
   * Die Datensätze werden aktualisiert
3. Es wurden Messwerte für Attribute übermittelt, die es nicht gibt
   * Für jeden dieser Messwerte wird eine Warnung zurückgegeben
   * Die annehmbaren Daten werden in die Datenbank geschrieben
4. Es wurden ausschließlich Messwerte für Attribute übermittelt, die nicht existieren
   * Die Schnittstelle antwortet mit Status 412 (Precondition failed)
   * Es wird eine entsprechende Fehlermeldung zurückgegeben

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

## Funktion 13: Filter: Werte auf Gleichheit prüfen (EQ-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut einen bestimmten Wert besitzt
   * http://epigraf01.ad.fh-bielefeld.de:8080/SmartDataTeststand/smartdata/records/data_10?storage=smartmonitoring&filter=id,eq,2
   * **testEQFilterFound()**
   * **testEQFilterBoolean()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testEQFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testEQFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 14: Filter: Werte auf Ungleichheit prüfen (NEQ-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut einen bestimmten Wert nicht besitzt
   * **testNEQFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNEQFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 15: Filter: Werte, die einen bestimmten String enthalten (CS-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut einen bestimmten String enthält
   * **testCSFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testCSFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testCSFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 16: Filter: Werte, die einen bestimmten String nicht enthalten (NCS-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut einen bestimmten String nicht enthält
   * **testNCSFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNCSFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testNCSFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 17: Filter: Werte, die mit einem bestimmten String beginnen (SW-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut mit einem bestimmten String beginnt
   * **testSWFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testSWFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testSWFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 18: Filter: Werte, die nicht mit einem bestimmten String beginnen (NSW-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut nicht mit einem bestimmten String beginnt
   * **testNSWFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNSWFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testNSWFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 19: Filter: Werte, die mit einem bestimmten String enden (EW-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut mit einem bestimmten String endet
   * **testEWFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testEWFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testEWFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 20: Filter: Werte, die nicht mit einem bestimmten String enden (NEW-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut nicht mit einem bestimmten String endet
   * **testNEWFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNEWFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testNEWFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 21: Filter: Werte auf kleiner als prüfen (LT-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut kleiner als ein bestimmter Wert ist
   * **testLTFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testLTFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testLTFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 22: Filter: Werte auf nicht kleiner als prüfen (NLT-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut nicht kleiner als ein bestimmter Wert ist
   * **testNLTFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNLTFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testNLTFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 23: Filter: Werte auf kleiner als/gleich prüfen (LE-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut kleiner oder gleich einem bestimmten Wert ist
   * **testLEFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testLEFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testLEFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 24: Filter: Werte auf nicht kleiner als/gleich prüfen (NLE-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut nicht kleiner oder gleich einem bestimmten Wert ist
   * **testNLEFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNLEFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testNLEFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 25: Filter: Werte auf größer als/gleich prüfen (GE-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut größer oder gleich einem bestimmten Wert ist
   * **testGEFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testGEFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testGEFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 26: Filter: Werte auf nicht größer als/gleich prüfen (NGE-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut nicht größer oder gleich einem bestimmten Wert ist
   * **testNGEFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNGEFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testNGEFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 27: Filter: Werte auf größer als prüfen (GT-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut größer als ein bestimmter Wert ist
   * **testGTFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testGTFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testGTFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 28: Filter: Werte auf nicht größer als prüfen (NGT-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut nicht größer als ein bestimmter Wert ist
   * **testNGTFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNGTFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testNGTFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 29: Filter: Werte, die zwischen zwei bestimmten Werten liegen (BT-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut zwischen zwei bestimmten Werten liegt
   * **testBTFilterFound()**
   * **testBTFilterTimestamp()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testBTFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testBTFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 30: Filter: Werte, die nicht zwischen zwei bestimmten Werten liegen (NBT-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut nicht zwischen zwei bestimmten Werten liegt
   * **testNBTFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNBTFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testNBTFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 31: Filter: Werte, die in einer Liste mit bestimmten Werten vorhanden sind (IN-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut in einer Liste von bestimmten Werten vorhanden ist
   * **testINFilterFound()**
   * **testINFilterTimestamp()**
   * **testINFilterString()**
   * **testINFilterDouble()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testINFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testINFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

Example: http://localhost:8080/SmartData/smartdata/records/my_table?storage=smartmonitoring&filter=my_column_id,in,1,2,3,4,5
Gets all datasets where "my_column_id" contains the values 1,2,3,4 or 5.

## Funktion 32: Filter: Werte, die nicht in einer Liste mit bestimmten Werten vorhanden sind (NIN-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut nicht in einer Liste von bestimmten Werten vorhanden ist
   * **testNINFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNINFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testNINFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 33: Filter: Werte, die null sind (IS-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut null ist
   * **testISFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testISFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * **testISFilterNotFound()**
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 34: Filter: Werte, die nicht null sind (NIS-Filter)

1. Es werden Datensätze abgefragt, bei denen ein Attribut nicht null ist
   * **testNISFilterFound()**
   * Es werden passende Datensätze zurückgeliefert
   * Es wird mit Status 200 OK geantwortet

Ausnahmen:
1. Es wurde kein storage angegeben
   * Der Datensatz wird im storage "public" angelegt, sofern dieser existiert
2. Das angegebene Attribut existiert nicht
   * **testNISFilterMissingAttribute()**
   * Es wird mit Status BAD REQUEST geantwortet
3. Es gibt keine passenden Datensätze
   * Es wird mit Status 200 OK und einer leeren Liste geantwortet

## Funktion 35: Kopieren von Datensätzen von einem Schema zu einem anderen

1. Es werden zunächst die Datensätze von RecordsResource.get abgefragt und anschließend wird das abgerufene JSON ohne Änderung an RecordsResource.create geschickt. Lediglich der Name des Schemas und / oder der Tabelle ist unterschiedlich.
    * **testGetSetAndCreateOnSecond()**
    * Die Datensätze werden auf dem Ziel entsprechend angelegt
    * Es wird mit Status 201 CREATED geantwortet

## Funktion 36: Deflatten Abruf von Datensätzen

1. Daten eines Datensatzes, können so abgerufen werden, dass die enthaltenen Daten in mehrere Datensätze transformiert werden. Dies funktioniert für beliebig viele Attribute mit identischem Prefix gefolgt von einer laufenden Zahl.
    * **testGetSetDeflatted()**
    * Der Datensatz wird abgerufen und die enthaltenen gleich prefixten Attribute werden als Datensätze ausgeliefert
    * Es wird mit Status 200 OK geantwortet

## Funktion 35: Anlegen eines Datensatzes mit JSON Daten

1. Es können JSON-Daten als String oder als JSON-Object oder als JSON-Array übergeben werden und diese werden in einem JSON-Attribut gespeichert.
    * **testCreateSetSimple()**
    * Der Datensatz wird abgespeichert
    * Es wird mit Status 201 CREATED geantwortet

## Funktion 36: Abrufen eines Datensatzes mit JSON Daten

1. Es können JSON-Daten abgerufen werden, diese werden als Unterobjekte oder Array ausgeliefert.
    * **testGetSetWithJson()**
    * Der Datensatz wird korrekt ausgeleifert
    * Es wird mit Status 200 OK geantwortet

## Funktion 37: Anlegen eines Datensatzes mit binären Daten

1. Es können binäre Daten als base64 kodierter String übergeben werden und diese werden in einem bytea-Attribut gespeichert.
    * **testCreateSetBinary()**
    * Die Binärdaten müssen inklusive base64-header geliefert werden (z.B. data:image/jpeg;base64,)
    * Der Datensatz wird abgespeichert
    * Es wird mit Status 201 CREATED geantwortet

## Funktion 38: Abrufen eines Datensatzes mit binären Daten

1. Es können binäre Daten abgerufen werden, diese werden als base64 codierter String ausgeliefert.
    * **testGetSetBinaryData()**
    * Die Binärdaten werden ohne base64-header geliefert, den Typ für die Interpretierbarkeit der Daten zu speichern ist Aufgabe des Verwenders der Schnittstelle (z.B. als extra Text-Spalte)
    * Der Datensatz wird korrekt ausgeleifert
    * Es wird mit Status 200 OK geantwortet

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

## Funktion 45: Abfrage von Datensätzen inkl. des Datensatzes eines verbundenen Tabelle

1. Es können Datensätze aus Tabelle 1 abgefragt werden und dabei wird der jeweils mit einem Datensatz verbundene Datensatz aus Tabelle 2 mit ausgeliefert.
  * /records/tbl_location_join_oo?storage=smartmonitoring&size=20&join=tbl_location
  * Datensätze aus tbl_location_join_oo werden ausgeliefert, jeweils mit dem Zugehörigen Datensatz aus tbl_location
  * Es wird mit Status 200 OK und einer Liste von Datensätzen mit je einem Array das einen Unterdatensatz enthält geantwortet
  * Es werden keine Datensätze ausgeliefert, bei denen kein zugehöriger Datensatz vorhanden ist

Ausnahmen:
1. Eine der angegebenen Tabellen existiert nicht
  * Es wird mit Status 400 NOT FOUND geantwortet

Einschränkungen:
- Die Angabe der Einschränkung der auszuliefernden Attribute schränkt nur auf der Ausgangstabelle ein
- Die Funktionsfähigkeit von Filtern ist nur auf der Ausgangstabelle garantiert

Ergebnis z.B.
```
{
  "records": [
    {
      "oo_id": 1,
      "id": 1,
      "loc_id": 3,
      "tbl_location": [
        {
          "city": "",
          "postcode": "",
          "description": "null",
          "housenumber": "",
          "street": "",
          "name": "DC:A6:32:35:80:3E",
          "id": 3
        }
      ]
    },...
```

## Funktion 46: Abfrage von Datensätzen inkl. aller referenzierten Datensätze

1. Es können Datensätze aus Tabelle 1 abgerufen werden und alle verbundenen Datensätze aus Tabelle 2 werden mit ausgeliefert
   * /records/tbl_observedobject?storage=smartmonitoring&size=20&join=tbl_location_join_oo
   * Datensätze werden aus tbl_observedobject ausgeliefert, mit allen referenzierten Datensätzen aus tbl_locaction_join_oo in einem Array
   * Es wird mit Status 200 OK und einer Liste von Datensätzen inkl. einem Array von Unterdatensätzen genantwortet

Ausnahmen:
1. Eine der angegebenen Tabellen existiert nicht
  * Es wird mit Status 400 NOT FOUND geantwortet

Einschränkungen:
- Die Angabe der Einschränkung der auszuliefernden Attribute schränkt nur auf der Ausgangstabelle ein
- Die Funktionsfähigkeit von Filtern ist nur auf der Ausgangstabelle garantiert

Ergebnis z.B.:
```
{
  "records": [
    {
      "parent_id": 80,
      "type_id": 1,
      "name": "Environwohnung 001",
      "id": 1,
      "manualcapture": false,
      "tbl_location_join_oo": [
        {
          "oo_id": 1,
          "id": 1,
          "loc_id": 3
        },
        {
          "oo_id": 1,
          "id": 2,
          "loc_id": 4
        }
      ]
    }
  ]
}
```

## Funktion 47: Abfrage von Datensätzen aus Tabelle 1 mit Auflistung aller über eine Verbindungstabelle verknüpften Tabelle 3

1. Es können die Datensätze aus Tabelle 1 inkl. einer Auflisung aller verbundenen Datensätze aus Tabelle 3 abgefragt werden.
    * /records/tbl_observedobject?storage=smartmonitoring&size=20&join=tbl_location_join_oo%2Ctbl_location
    * Datensätze werden aus tbl_observedobject ausgeliefert, mit allen referenzierten Datensätzen aus tbl_locaction in einem Array. Die Verbindungstabelle ist tbl_location_join_oo
   * Es wird mit Status 200 OK und einer Liste von Datensätzen inkl. einem Array von Unterdatensätzen genantwortet

Ausnahmen:
1. Eine der angegebenen Tabellen existiert nicht
  * Es wird mit Status 400 NOT FOUND geantwortet

Einschränkungen:
- Die Angabe der Einschränkung der auszuliefernden Attribute schränkt nur auf der Ausgangstabelle ein
- Die Funktionsfähigkeit von Filtern ist nur auf der Ausgangstabelle garantiert

Ergebnis z.B.:
```
{
  "records": [
    {
      "parent_id": 80,
      "type_id": 1,
      "name": "Environwohnung 001",
      "id": 1,
      "manualcapture": false,
      "tbl_location": [
        {
          "city": "",
          "postcode": "",
          "description": "null",
          "housenumber": "",
          "street": "",
          "name": "DC:A6:32:35:80:3E",
          "id": 3
        },
        {
          "city": "",
          "postcode": "",
          "description": "null",
          "housenumber": "",
          "street": "",
          "name": "DC:A6:32:35:80:11",
          "id": 4
        }
      ]
    }
  ]
}
```

## Funktion 48: BoundingBox Filter für Geodaten

1. Mit dem BoundingBox Filter werden Datensätze aus einem festgelegten Bereich (BoundingBox) ausgelesen.
2. Es wird das Filterkürzel sib verwendet und die Parameter xmin, ymin, xmax, ymax, srid und table_srid angegeben
3. Es werden Daten nur aus dem angegebenen Bereich ausgeliefert

Beispiel:
`http://epigraf01.ad.fh-bielefeld.de:8080/SmartDataEnvironmental/smartdata/records/germany_leafareaindex?storage=public&size=20&filter=pos,sib,41.0009,12.9880,41.0010,12.9981,4326,4326`

## Funktion 49: Abruf eines einzelnen Datensatzes als CSV

Ein Datensatz kann anstelle als JSON als CSV abgerufen werden. Dazu muss bei der Anfrage der HTTP-Header Accept auf den Wert "text/csv" gesetzt werden.

1. Anfrage wird unter Verwendung des Accept-Headers mit Wert "text/csv" geschickt
2. Daten werden als text/csv geliefert

Beispiel:
```
fetch('localhost:8080/SmartDataAirquality/smartdata/records/airquality_a1/1?storage=smartmonitoring&filter=ts%2Cgt%2C2022-12-06T00%3A00&filter=ts%2Clt%2C2022-12-06T23%3A59&order=ts', {
    method: "GET",
    headers: {
      "Content-Type": "text/csv"
    }
  });
```
Erklärung: airquality_a1 ist der Tabellenname. Die nachfolgende 1 ist die ID des Datensatzes.

## Funktion 50: Abruf von mehreren Datensätzen als CSV

Datensätze können anstelle als JSON als CSV abgerufen werden. Dazu muss bei der Anfrage der HTTP-Header Accept auf den Wert "text/csv" gesetzt werden.

1. Anfrage wird unter Verwendung des Accept-Headers mit Wert "text/csv" geschickt
2. Daten werden als text/csv geliefert

Beispiel:
```
fetch('localhost:8080/SmartDataAirquality/smartdata/records/airquality_a1?storage=smartmonitoring&filter=ts%2Cgt%2C2022-12-06T00%3A00&filter=ts%2Clt%2C2022-12-06T23%3A59&order=ts', {
    method: "GET",
    headers: {
      "Content-Type": "text/csv"
    }
  });
```

## Funktion 51: Werte auf Gleichheit prüfen, wenn das Attribut vorhanden ist

Es werden Datensätze abgefragt und ein Attribut auf die Gleichheit zum angegebenen Wert geprüft. Falls das Attribut jedoch nicht in dem Datensatz vorhanden sein sollte, wird die Bedingung ignoriert.

1. Anfrage unter Angabe des neoeq-Filters
2. Antwort mit den Datensätzen, bei denen der Wert entsprechend gesetzt ist, oder falls das Attribut in der Tabelle nicht vorkommt, ohne Berücksichtigung des Filters.

Beispiel:
```
fetch('localhost:8080/SmartDataGewaesser/smartdata/records/faehrkanal_meta?storage=smartmonitoring&filter=oo_id,neoeq,2821', {
    method: "GET",
    headers: {
      "Content-Type": "text/csv"
    }
  });
```

## Funktion 52: Geometrie: Radius-Filter

Es werden Datensätze abgefragt, die ein geometrisches Datum beinhalten und bei denen dieses geometrische Datum innerhalb eines angegebenen Radius um einen angegebenen Punkt befindet.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | sir                |
|Longitude         |Longitude des zentralen Punktes            | 8.90445113182068   |
|Latitude          |Latitude des zentralen Punktes             | 52.296275868437334 |
|Radius            |Radius in dem gesucht werden soll in Meter | 1000               |

1. Anfrage unter Angabe des sir-Filters
2. Antwort mit den Datensätzen, bei denen sich der Wert der angegebenen geometrischen Spalte innerhalb des angegebenen Radius um den angegebenen Punkt befindet.

Beispiel:
```
fetch('localhost:8080/SmartData/smartdata/records/tbl_location?storage=smartmonitoring&filter=coordinates,sir,8.90445113182068,52.296275868437334,4326,1000', {
    method: "GET",
    headers: {
      "Content-Type": "text/csv"
    }
  });
```

## Funktion 53: Geometrie: Beinhaltet-Filter

Es werden Datensätze abgefragt, bei denen das angegebene geometrische Datum innerhalb des geometrischen Wertes liegt.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | sco                |
|Geometrie         |Ein geometrisches Objekt (als WKT)         |                    |

1. Anfrage unter Angabe des sco-Filters
2. Antwort mit den Datensätzen, bei denen sich die angegebene Geometrie innerhalb der Geometrie des Datensatzes befindet.


## Funktion 54: Geometrie: Kreuzt-Filter

Es werden Datensätze abgefragt, bei denen die angegebene Geometrie die Geometrie im Datensatz kreuzt.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | scr                |
|Geometrie         |Ein geometrisches Objekt (als WKT)         |                    |

1. Anfrage unter Angabe des scr-Filters
2. Antwort mit den Datensätzen, bei denen sich die angegebene Geometrie die Geometrie im Attribut kreuzt.

## Funktion 55: Geometrie: Disjoint-Filter

Es werden Datensätze abgefragt, bei denen die Geometrien im Datensatz nicht in der angegeben Geometrie befinden.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | sdi                |
|Geometrie         |Ein geometrisches Objekt (als WKT)         |                    |

1. Anfrage unter Angabe des sdi-Filters
2. Antwort mit den Datensätzen, deren Geometrie sich nicht innerhalb der angegebenen Geometrie befinden.

## Funktion 56: Geometrie: Gleiche-Geometrie-Filter

Es werden Datensätze abgefragt, bei denen die Geometrie im Datensatz identisch ist, mit der gegebenen Geometrie.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | seq                |
|Geometrie         |Ein geometrisches Objekt (als WKT)         |                    |

1. Anfrage unter Angabe des seq-Filters
2. Antwort mit den Datensätzen, bei denen die Geometrie identisch ist mit der angegegebenen.

## Funktion 57: Geometrie: Überlappend-Filter

Es werden Datensätze abgefragt, bei denen die Geometrie im Datensatz und die gegebene Geometrie mindestens einen gemeinsamen Punkt haben.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | sin                |
|Geometrie         |Ein geometrisches Objekt (als WKT)         |                    |

1. Anfrage unter Angabe des sin-Filters
2. Antwort mit den Datensätzen, bei denen die Geometrie identisch ist mit der angegegebenen.

## Funktion 58: Geometrie: Geschlossene-Geometrie-Filter

Es werden Datensätze abgefragt, bei denen die Geometrie im Datensatz geschlossen ist.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | sic                |

1. Anfrage unter Angabe des sic-Filters
2. Antwort mit den Datensätzen, bei denen die Geometrie geschlossen ist.

## Funktion 59: Geometrie: Simple-Geometrie-Filter

Es werden Datensätze abgefragt, bei denen die Geometrie im Datensatz simpel ist.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | sis                |

1. Anfrage unter Angabe des sis-Filters
2. Antwort mit den Datensätzen, bei denen die Geometrie simpel ist.

## Funktion 60: Geometrie: Gültige-Geometrie-Filter

Es werden Datensätze abgefragt, bei denen die Geometrie im Datensatz gültig ist.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | siv                |

1. Anfrage unter Angabe des siv-Filters
2. Antwort mit den Datensätzen, bei denen die Geometrie gültig ist.

## Funktion 61: Geometrie: Überlappend-Filter

Es werden Datensätze abgefragt, bei denen die Geometrie im Datensatz und die gegebene Geometrie mindestens einen gemeinsamen Punkt haben.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | sov                |
|Geometrie         |Ein geometrisches Objekt (als WKT)         |                    |

1. Anfrage unter Angabe des sov-Filters
2. Antwort mit den Datensätzen, bei denen die Geometrie sich mit der gegebenen überschneidet.

## Funktion 62: Geometrie: Berührend-Filter

Es werden Datensätze abgefragt, bei denen sich die Geometrie im Datensatz und die gegebene Geometrie berühren.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | sto                |
|Geometrie         |Ein geometrisches Objekt (als WKT)         |                    |

1. Anfrage unter Angabe des sto-Filters
2. Antwort mit den Datensätzen, bei denen sich die Geometrie mit der gegebenen berührt.

## Funktion 63: Geometrie: Beinhaltet-Filter

Es werden Datensätze abgefragt, bei denen die Geometrie im Datensatz innerhalb der gegebenen Geometrie liegt.

Filter-Parameter:
|Bezeichnung|Beschreibung|Wert im Beispiel|
|-----------|------------|----------------|
|Geometrie-Attribut|Attribut in dem gefiltert werden soll      | coordinates        |
|Filter-Name       |Name des Filters                           | swi                |
|Geometrie         |Ein geometrisches Objekt (als WKT)         |                    |

1. Anfrage unter Angabe des swi-Filters
2. Antwort mit den Datensätzen, deren Geometrie sich innerhalb der gegebenen befindet.

## Funktion 64: Zählen der vorhandenen Datensätze

Es wird die Anzahl der vorhandenen Datensätze abgefragt. Dabei werden die Filter berücksichtigt.

1. Anfrage unter Angabe des Attributes "countonly" mit Wert "true"
2. Antwort mit einem Datensatz mit attribut "count" in dem die Anzahl der vorhandenen Datensätze steht.

## Funktion 65: Abrufen der vorkommenden Werte eines Attributs aus einer Collection

Es wird jeder vorkommende Wert eines Attributs genau einmal angezeigt. Dazu wird als "avail_sets" die Anzahl der vorhandenen Datensätze mit diesem Wert angegeben.

**Beispiel:**

http://localhost:8080/SmartData/smartdata/records/mycollection?storage=mystorage&unique=myattribute
Aus der Collection "mycollection" werden alle Werte die im Attribut "myattribute" vorkommen einmalig abgerufen.

## Function 66: Use multiple filters

Multiple filters will be applied to requested data.

* Add multiplte filter parameters into URL
* Datasets will fullfill every filter (all AND-combined)

**Example:**
http://localhost:8080/SmartData/smartdata/records/mycollection?storage=mystorage&filter=my_first_attr,eq,20&filter=my_first_attr,in,1,2,3,4

