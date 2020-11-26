## Beschreibung
CI/CD bedeutet ausgeschrieben "Continuous Integration" / "Continuous Delivery" und dient zur automatisierter Auslieferung der Software. Es beinhaltet das Testen (CI), das Bauen und das Ausliefern (CD) der Software.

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

```
