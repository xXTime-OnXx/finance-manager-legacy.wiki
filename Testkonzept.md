## Umgebung
Unsere Applikation besteht aus einer Mobile App und besitzt in unserem Fall kein selbstprogrammiertes Backend. Der Backend Teil (Authentifizierung, Datensicherung) wird hierbei von Firebase übernommen. Dadurch fällt bereits ein grosser Teil des Testings weg. Da Ionic ein Hybrides System ist, ähnelt das Testing zu einer Web-Applikation.

## Testverfahren
Um den Entwicklungsaufwand nicht zu sehr zu belasten haben wir uns dafür entschlossen hauptsächlich Unit-Testing zu betreiben. Dies ist für uns auch Wichtig um eine brauchbare CI/CD Pipeline zu führen.
Wir waren uns jedoch einig auf e2e Tests zu verzichten, da wir nicht sehr viel Entwicklungszeit zur Verfügung hatten.

## Testmittel
Für die Unit Tests verwendeten wir das Testing Framework Jasmine, welches als Standard beim verwenden von Angular mit installiert wird.
