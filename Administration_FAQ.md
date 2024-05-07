Auf dieser Seite finden Sie Informationen und Lösungen zu häufig auftretenden Problemen.

## Eine in der Datenbank angelegte Tabelle ist über SmartData nicht erreichbar

Gegeben: Es wurde eine Tabelle in der Datenbank angelegt und sie ist über ein Datenbanktool sichtbar
Beobachtung: Beim Versuch Daten aus der Tabelle mittels REST-API-Call zu erhalten, wird der Status 404 zurückgegeben.

Mögliche Ursachen:
1. Die Tabelle hat einen anderen Besitzer, als den des Connection-Pools, der auf die Datenbank zugreift.
2. Es fehlen Zugriffsrechte auf die Tabelle