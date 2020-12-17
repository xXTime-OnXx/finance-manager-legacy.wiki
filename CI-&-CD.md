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

Zuerst wird das Projekt von Github auf dem Branch welcher den Workflow angestossen hat "ausgecheckt". Danach werden die "dependencies" also Abhängigkeiten des Projektes installiert. Nach diesen beiden Schritten wird das "test" Skript, welches von Angular mitgeliefert wird, ausgeführt.

#### Build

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

#### Deploy Preview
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

#### Deploy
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

## Referenz
[Finance Manager CI / CD Workflow](https://github.com/xXTime-OnXx/finance-manager/blob/master/.github/workflows/continuous-integration-delivery.yml)