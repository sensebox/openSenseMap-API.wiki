Dieses Dokument beschreibt informell die bereitgestellte API und das zugrunde liegende Datenmodell.

Eine automatisch generierte und formellere Dokumentation findet sich [hier](http://sensebox.github.io/openSenseMap-API/).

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
Die aktuelle Adresse des API Endpunkts ist: [https://api.opensensemap.org/](https://api.opensensemap.org/)

## Lesen von Daten
Die folgenden Ressourcen befinden sich relativ zum API Endpunkt.

Boxes
* alle senseBoxen
    * Method: `GET`
    * URL: `/boxes`
* senseBox mit ID
    * Method: `GET`
    * URL: `/boxes/:boxId`
    * param: `boxId=[String]`

Sensors
* angeschlossene Sensoren einer senseBox
    * Method: `GET`
    * URL: `/boxes/:boxId/sensors`
    * param: `boxId=[String]`

Measurements
* alle Messungen eines Sensors einer senseBox
    * Method: `GET`
    * URL: `/boxes/:boxId/data/:sensorId` 
    * params: 
        * `boxId=[String]`
        * `sensorId=[String]`

* alle Messungen eines Sensors einer senseBox in einem Zeitraum
    * Method: `GET`
    * URL: `/boxes/:boxId/data/:sensorId?from-date=:date1&to-date=:date2`
    * params: 
        * `boxId=[String]`
        * `sensorId=[String]`
        * `date1=[Date]`
        * `date2=[Date]`

## Schreiben von Daten
* Messung eines Sensors einer senseBox hinzufügen
    * Method: `POST`
    * URL: `/boxes/:boxId/:sensorId`
    * Data: `{"value":"sensorValue"}` e.g. `{"value":"12.5"}`