## Funktion 36: Abrufen eines Datensatzes mit JSON Daten

1. Es können JSON-Daten abgerufen werden, diese werden als Unterobjekte oder Array ausgeliefert.
    * **testGetSetWithJson()**
    * Der Datensatz wird korrekt ausgeleifert
    * Es wird mit Status 200 OK geantwortet


## Funktion 38: Abrufen eines Datensatzes mit binären Daten

1. Es können binäre Daten abgerufen werden, diese werden als base64 codierter String ausgeliefert.
    * **testGetSetBinaryData()**
    * Die Binärdaten werden ohne base64-header geliefert, den Typ für die Interpretierbarkeit der Daten zu speichern ist Aufgabe des Verwenders der Schnittstelle (z.B. als extra Text-Spalte)
    * Der Datensatz wird korrekt ausgeleifert
    * Es wird mit Status 200 OK geantwortet

## Funktion 36: Deflatten Abruf von Datensätzen

1. Daten eines Datensatzes, können so abgerufen werden, dass die enthaltenen Daten in mehrere Datensätze transformiert werden. Dies funktioniert für beliebig viele Attribute mit identischem Prefix gefolgt von einer laufenden Zahl.
    * **testGetSetDeflatted()**
    * Der Datensatz wird abgerufen und die enthaltenen gleich prefixten Attribute werden als Datensätze ausgeliefert
    * Es wird mit Status 200 OK geantwortet

