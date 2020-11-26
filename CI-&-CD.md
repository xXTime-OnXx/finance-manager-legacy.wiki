## Beschreibung
CI/CD bedeutet ausgeschrieben "Continuous Integration" / "Continuous Delivery" und dient zur automatisierter Auslieferung der Software. Es beinhaltet das Testen (CI), das Bauen und das Ausliefern (CD) der Software.

## Aufbau
Unsere Pipeline wurde mit Github Actions umgesetzt. Da unser Code auf Github liegt, ist Github Actions die einfachste und schnellste Lösung um eine Pipeline für unser Projekt zu implementieren.

### Continuous Integration
Die Pipeline ist in zwei Teile unterteilt. Der erste Teil ist die Continuous Integration, diese testet die Applikation mit dem test script welches von Angular bereits mitgeliefert wird.
