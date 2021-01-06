Da wir 3 Personen im Team waren, welche zeitgleich an verschiedenen Problemen arbeiteten, versuchten wir zu beginn unseres Projekt möglichst unabhängige Teilsysteme zu skizieren und definieren.

![Grafik_Finance](https://user-images.githubusercontent.com/44633422/103781973-38b8f180-5037-11eb-9aab-ef990d793aea.JPG)

In der Grafik ist die Abgrenzung unseres System zu weiteren eigenen Komponenten zu sehen. Dies ist hier Firebase, die Database welche wir für unser Projekt verwendeten. So hatten wir zwei eigene Komponenten an denen gearbeitet werden konnte.

Weiter hatten wir einzelne Teilsysteme welche unabhängig sind in unserer App definieren können. Hierfür half uns das definieren von [Userstorys](https://github.com/xXTime-OnXx/finance-manager/wiki/User-Stories) sehr. Durch die Unabhängigkeit konnten wir beispielsweise das Login/Register verfahren gleichzeitig mit der Trip-Page und der manuellen receipt Erfassung implementieren. Durch die Pullrequsts und den dazugehörigen Code-Reviews gewannen die restlichen Team-Mitglieder das nötige Know-How des Teilsytems. 

Ein Teilsystem hatte meist auch ein eigene Sammlung in unserer Firebase-Datenbank. So war auch die Unabhängigkeit der Firebase-Abschnitte gewährleistet.
Die einzige abhängikeit wellche wir erkannten war zwischen "Manuelle receipt Erfassung" und "Receipt-Scanner" da sie auf die gleinen Firebase Sammlungen zugreifen. Aus diesem Grund definierten wir vor dem Implementierung folgende Struktur:

![Reference](https://user-images.githubusercontent.com/44633422/103790363-63a84300-5041-11eb-8ccc-83422e64050d.JPG)

So erhielten wir eine "1 zu n" Beziehung. Das heisst eine Rechnung(receipt) kann mehrere Produkte(products) enthalten. Ein Produkt jedoch nur eine Rechnung. 
Unter der Berücksichtigung dieser Architektur konnten die beiden Features "Manuelle receipt Erfassung" und "Receipt-Scanner" unabhängig implementiert werden.
