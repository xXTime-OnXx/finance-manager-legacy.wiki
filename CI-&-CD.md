## Beschreibung
CI/CD bedeutet ausgeschrieben Continuous-Integration/Continuous-Delivery und dient zur automatisierter Auslieferung der Software. Es beinhaltet das Testen (CI), das Bauen und das Ausliefern (CD) der Software.

## Aufbau
Unsere Pipeline wurde mit Github Actions umgesetzt. Da unser Code auf Github liegt, ist Github Actions die einfachste und schnellste Lösung um eine Pipeline für unser Projekt zu implementieren.

### Trigger Conditions
Der erste Teil der Pipeline besteht aus den Trigger Conditions.
```yaml
on:
  push:
  pull_request:
    branches:
      - master
```
Die Bedingungen damit der Workflow ausgeführt wir sind folgende:
  * Bei einem "push" auf jegliche Branches
  * Bei einem "pull request" auf den "master" Branch

### Jobs
Nachdem der Workflow von einem der oben genannten Bedingungen ausgeführt wurde, werden die Jobs ausgeführt. Da Github Actions keine Möglichkeit anbietet eine Abhängigkeit zwischen mehreren Workflows zu erstellen, haben wir die ganze Pipeline in einem Workflow implementiert. Somit sind jobs aus der CI und CD im selben File enthalten.

#### Test
Der "test" Job ist für das testen der Applikation zuständig.
```yaml
test:
  runs-on: ubuntu-latest

  steps:
    - name: checkout repository
      uses: actions/checkout@v2

    - name: install dependencies
      run: npm install

    - name: execute tests
      run: npm run test
```

Zuerst wird das Projekt von Github auf dem Branch, welcher den Workflow angestossen hat "ausgecheckt". Danach werden die "dependencies" also Abhängigkeiten des Projektes installiert. Nach diesen beiden Schritten wird das "test" Skript, welches von Angular mitgeliefert wird, ausgeführt.

#### Build
Der "build" Job ist für das Kompilieren der Applikation zuständig. Es erstellt eine kompilierte Version des Projektes, welche im nächsten Schritt für das Deployment gebraucht wird.
```yaml
build:
  needs: test
  if: github.event_name == 'pull_request' || github.ref == 'refs/heads/master'
  runs-on: ubuntu-latest

  steps:
    - name: checkout repository
      uses: actions/checkout@v2

    - name: install dependencies
      run: npm install

    - name: build project
      run: npm run build

    - name: archive artifact
      uses: actions/upload-artifact@master
      with:
        name: www
        path: www
```
Damit der Job startet, muss zuerst der "test" Job erfolgreich durchgelaufen sein. Ausserdem wird dieser Job nur ausgeführt, falls der Workflow durch einen Pull-Request oder einen Push auf den "master" Branch angestossen wurde. Danach wird das Projekt wie vorher zuerst von Github herunter geladen und die Abhängigkeiten werden installiert. Nachdem diese beiden Schritte gemacht wurden, kann das "build" Skript ausgeführt werden. Zuletzt wird die Kompilierte Version mit einer Action von Github archiviert, um die zuletzt gemachten Schritte in den folgenden Jobs nicht nochmals ausführen zu müssen.

#### Deploy Preview
Der "deploy_preview" Job erstellt ein Deployment für den Pull-Request. Somit kann ein neues Feature getestet werden, bevor es auf den "master" Branch zusammengeführt wird.
```yaml
deploy_preview:
  needs: build
  if: github.event_name == 'pull_request'
  runs-on: ubuntu-latest

  steps:
    - name: checkout repository
      uses: actions/checkout@v2

    - name: download artifact
      uses: actions/download-artifact@master
      with:
        name: www
        path: www

    - name: print pr number
      run: echo "${{ github.event.number }}"

    - name: deploy to firebase
      uses: w9jds/firebase-action@master
      with:
        args: hosting:channel:deploy ${{ github.event.number }}
      env:
        FIREBASE_TOKEN: ${{ secrets.FIREBASE_TOKEN }}
```
Der Job hat eine Abhängigkeit auf den "build" Job und startet somit erst, wenn dieser erfolgreich ist. Ebenso wird geprüft ob der Workflow von einem Pull-Request angestossen wurde. Andernfalls wird dieser Schritt ausgelassen. Falls diese Konditionen zutreffen, wird zuerst das Repository heruntergeladen. Darauf folgt das Herunterladen der Kompilation welche zuvor über eine Github Action archiviert wurde. Um das Preview Deployment zu identifizieren, geben wir die Pull-Request Nummer als name an, welche danach in der Url für das preview Deployment stehen wird. Für das Deployment nach Firebase wird wieder eine Action von Github verwendet.

#### Deploy
Der "deploy" Job ist der letzte Job der Pipeline und wird für das "release" Deployment verwendet.
```yaml
deploy:
  needs: build
  if: github.ref == 'refs/heads/master'
  runs-on: ubuntu-latest

  steps:
    - name: checkout repository
      uses: actions/checkout@v2

    - name: download artifact
      uses: actions/download-artifact@master
      with:
        name: www
        path: www

    - name: deploy to firebase
      uses: w9jds/firebase-action@master
      with:
        args: deploy --only hosting
      env:
        FIREBASE_TOKEN: ${{ secrets.FIREBASE_TOKEN }}
```
Wie auch im vorherigen Job wird hier geprüft ob der "build" Job bereits fehlerfrei durchgeführt worden ist. Falls der Workflow von einem Push auf den "master" Branch gestartet wurde, können folgende Schritte durchgeführt werden. Auch in diesem Job wird wieder zuerst das Repository und die Kompilation vom Archiv heruntergeladen. Danach wird mithilfe der Github Action für Firebase einen Release für die aktuelle version des "master" Branches erstellt.

## Referenz
Der Link zum Github Action Workflow file:

[https://github.com/xXTime-OnXx/finance-manager/blob/master/.github/workflows/continuous-integration-delivery.yml](https://github.com/xXTime-OnXx/finance-manager/blob/master/.github/workflows/continuous-integration-delivery.yml)
