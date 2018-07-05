# Was wird eingerichtet?
1. Datenbank
2. Wildfly AS

## Datenbank
> Voraussetzung ist ein installierter MySQL-Server und die Möglichkeit Schema und Nutzer anzulegen

Es wird folgender Nutzer benötigt:\
``Nutzer: hearMySong Passwort: hearmysong``\
Es wird folgendes Schema benötigt, auf das der Nutzer vollen Zugriff hat:\
``hear_my_song``

## Wildfly AS
Der Wildfly Applicationserver kann vorkonfiguriert [hier heruntergeladen](https://1drv.ms/u/s!Aqpm-VlD9DNMib98gdPmorQFcZSkvg) werden.\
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