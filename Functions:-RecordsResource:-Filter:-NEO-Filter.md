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