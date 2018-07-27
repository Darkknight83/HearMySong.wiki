# Was wird gemacht?
1. Datenbank einrichten
2. Wildfly AS einrichten
3. Funktion testen

# Einrichten
Folgend werden die Datenbank und der Wildlfy AS eingerichtet.
## Datenbank
> Voraussetzung ist ein installierter MySQL-Server und die Möglichkeit Schema und Nutzer anzulegen

Es wird folgender Nutzer benötigt:\
``Nutzer: hearMySong Passwort: hearmysong``\
Es wird folgendes Schema benötigt, auf das der Nutzer vollen Zugriff hat:\
``hear_my_song``

## Wildfly AS
Der Wildfly Applicationserver kann vorkonfiguriert <a href="https://nofile.io/f/MQTnXTDsM47/wildfly-12.0.0.Final.7z" target="_blank">hier heruntergeladen</a> werden.\
Folgende Dinge sind bereits eingerichtet:
1. Datenbanktreiber
2. Datasource zur oben eingerichteten MySQL-Datenbank
3. Backend des Projekts

### Installation
Zur Installation reicht es aus die heruntergeladene ZIP zu entpacken

### Starten des Servers
Zum Starten des Servers muss in das ``{WILDFLY_HOME}/bin``-Verzeichnis navigiert werden.\
Dort ist die ``standalone.bat`` bzw. ``standalone.sh`` zu starten.

### Updaten des Backends
Zum Updatend es Backends muss das entsprechende ear-File im Wildfly aktuallisiert werden.\
Dazu auf [http://localhost:9990](http://localhost:9990) navigieren. Und mit Benutzer ``admin`` und Passwort ``admin1234`` anmelden.\
Dort sind folgende Schritte durchzuführen:
1. Deployments wählen
2. Die ``hear-my-song.ear`` wählen
3. Auf den Pfeil neben ``View`` klicken
4. ``Replace`` wählen
5. Dort das neue ear-File wählen
6. ``Finish`` klicken

![Aktualisierung des Backends](https://i.imgur.com/tWPmFGa.png)

# Funktionstest
Zum Testen der Funktion stehen zwei Webservices bereit:
1. Hinzufügen einer Ressource zur Datenbank\
`curl -X PUT localhost:8080/hear-my-song-web/rest/test/add/Max/Mustermann`
2. Abrufen der hinzugefügten Ressource\
`curl -X GET localhost:8080/hear-my-song-web/rest/test/Mustermann`