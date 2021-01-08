Diese beschreibt unser Vorgehen in den Punkten Testing & Linting

## Linting
Das Projekt beinhaltet TsLint als Linter. Die Einstellungen dazu sind im `tslint.json` ersichtlich. Wir verwendeten hauptsächlich die Standardeinstellungen.

## Unit Tests
Zu beginn hatten wir Schwierigkeiten saubere Unit Tests zu schreiben, da es Kompliziert war alle Services von Firebase nachzubilden, ohne auf das Produktiv System zu zugreifen. Als wir dann eher gegen Ende der Entwicklungsphase eine sehr gute Lösung gefunden hatten, blieb uns nicht mehr viel Zeit alle fehlenden Tests umzusetzen. Die Implementation der ersten tests und die Aufrechterhaltung der CI/CD Pipeline war sehr Zeitaufwändig. Schlussendlich mussten wir uns damit abfinden, dass wir nicht alle Services testen konnten.

## End-To-End Tests
Für e2e Tests besitzt Angular die `protractor` Bibliothek. Wie auch bei den Unit Tests hatten wir nicht genügend Zeit um auch e2e Tests zu implementieren.