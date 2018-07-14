Der Spotify Login ist bislang nicht im Reactprojekt integriert.
Es muss ein 2. Server gestartet werden, auf dem die Nodejs Anwendung für den Login läuft.

Anleitung:

1. Zum Ordner 
/njtest/web-api-auth-examples-master/authorization_code/
navigieren.

2. In der app.js Zeile 17 anpassen:
var client_secret = 'ENTER HERE'; <--- Hier das secret benutzen, welches ihr von mir bekommt (soll man nicht online stellen).

3. Im selben Ordner ein Terminal öffnen und node app.js ausführen

4. Im React-Projekt mit npm start ganz normal das Projekt starten. Der Loginbutton ist jetzt da und verlinkt auf den Nodejs server.

5.Login sollte jetzt funktionieren