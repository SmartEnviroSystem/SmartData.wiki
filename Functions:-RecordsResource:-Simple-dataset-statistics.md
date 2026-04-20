# RecordsResource: Simple dataset statistics

## Funktion 64: Zählen der vorhandenen Datensätze

Es wird die Anzahl der vorhandenen Datensätze abgefragt. Dabei werden die Filter berücksichtigt.

1. Anfrage unter Angabe des Attributes "countonly" mit Wert "true"
2. Antwort mit einem Datensatz mit attribut "count" in dem die Anzahl der vorhandenen Datensätze steht.

## Funktion 65: Abrufen der vorkommenden Werte eines Attributs aus einer Collection

Es wird jeder vorkommende Wert eines Attributs genau einmal angezeigt. Dazu wird als "avail_sets" die Anzahl der vorhandenen Datensätze mit diesem Wert angegeben.

**Beispiel:**

http://localhost:8080/SmartData/smartdata/records/mycollection?storage=mystorage&unique=myattribute
Aus der Collection "mycollection" werden alle Werte die im Attribut "myattribute" vorkommen einmalig abgerufen.
