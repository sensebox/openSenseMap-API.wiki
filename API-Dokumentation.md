Dieses Dokument beschreibt die bereitgestellte API und das zugrunde liegende Datenmodell.

## Datenmodell
Das aktuelle Datenmodell besteht aus 3 Tabellen:
* Boxes
* Sensors
* Measurements

### Boxes
Dabei handelt es sich um die eigentliche Sensebox.
Folgende Daten können zu einer Box gespeichert werden:
* Name
* Typ
* Sensoren
* Location

### Sensors
Enthält die Sensoren einer Sensebox.
Folgende Daten können zu einem Sensor gespeichert werden:
* Titel
* Einheit
* Messungen

### Measurements
Enthält die Messungen der einzelnen Sensoren.
Folgende Daten können zu einer Messung gespeichert werden:
* Wert
* Sensor
* Datum/Uhrzeit


## API Endpunkt
Die aktuelle Adresse des API Endpunkts ist: [http://opensensemap.org:8000/](http://opensensemap.org:8000/boxes)

## Lesen von Daten
Die folgenden Ressourcen befinden sich relativ zum API Endpunkt.

Boxes
* `/boxes`
* `/boxes/:boxId`

Sensors
* `/boxes/:boxId/sensors`

Measurements
* `/boxes/:boxId/data/:sensorId` für alle Messungen
* `/boxes/:boxId/data/:sensorId?from-date=:date1&to-date=:date2` für Messungen im Zeitraum von *date1* bis *date2*

## Schreiben von Daten
* POST Messwert in JSON z.B.: `{"value":"12.5"}` zu `/boxes/:boxId/:sensorId`