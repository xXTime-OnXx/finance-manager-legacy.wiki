## Umgebung
Unsere Applikation besteht aus einer Mobile App und besitzt in unserem Fall kein selbst programmiertes Backend. Der Backend Teil (Authentifizierung, Datensicherung) wird hierbei von Firebase übernommen. Dadurch fällt bereits ein grosser Teil des Testings weg. Da Ionic ein Hybrides System ist, ähnelt das Testing zu einer Web-Applikation.

## Testmethoden
Um den Entwicklungsaufwand nicht zu sehr zu belasten haben wir uns dafür entschlossen hauptsächlich Unit-Testing zu betreiben. Dies ist für uns auch Wichtig um eine brauchbare CI/CD Pipeline zu führen.
Wir waren uns jedoch einig auf e2e Tests zu verzichten, da wir nicht sehr viel Entwicklungszeit zur Verfügung hatten.

Eine ebenso wichtige Testmethode war das Pull-Request Review. Durch die CI/CD Pipeline hatten wir die Möglichkeit bei jedem Pull-Request ein Code- und UI-Review durchzuführen bevor der Pull-Request Merge ausgeführt wird.

Da eines unser Team-Mitglieder im laufe seiner Lehre ein Testing-Zertifikat erlangen konnte, nutzen wir bewusst dies Wissen und Erfahrungen. Mit explorativ testen, für welches wir bewusste Zeit Fenster setzten, konnten wir einige Fehler entdecken. Um diese dann reproduzieren zu konnten verwendeten wir die Applikation "Steps Recorder". In diesem ist sehr gut ersichtlich was, zu welchem Zeitpunkt, geklickt wurde.

![Testing Capture](https://user-images.githubusercontent.com/44633422/103810135-002b0f00-505b-11eb-8600-72b1fa725d47.JPG)

## Testmittel
Für die Unit Tests verwendeten wir das Testing Framework Jasmine, welches als Standard beim verwenden von Angular mit installiert wird.
