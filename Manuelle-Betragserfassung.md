## Summary
Als Benutzer, möchte ich im Tab Scanner all meine bereits erfassten Rechnungen sehen sowie neue Rechnungen manuell hinzufügen können um meine Finanzen eines Trips bestmöglich verwalten zu können.

## Anforderungen

### Implementierung Cloud-Firestore
Die Daten sollen auf dem Cloud-Firestore von Firebase persistiert werden.

### Rechnungen auflisten
In der App soll es einen Tab für Rechnungen geben welche alle zum Benutzer gehörenden Rechnungen aufgelistet werden.

### Rechnungen manuell erstellen
Eine manuell erfasste Rechnung soll im Rechnungs/Add Tab über einen gut ersichtlichen Button erstellt werden können.

### Details von Rechnungen anzeigen
Beim Klicken auf eine der aufgelisteten Rechnungen sollen alle nötigen Informationen angezeigt werden.

### Hinzufügen von Produkten zu einer Rechnung
In der Detailansicht soll es möglich sein einzelne Produkte mit Anzahl, Preis und Titel der Rechnung hinzuzufügen.

## Umsetzung
Diese Story war mit relativ viel Zeitaufwand verbunden da wir uns bereits vor der Implementierung Beschlüsse fällen und Architekturskizzen erstellen mussten. Weiter kam dazu das wir einen möglichst sinnvollen Algorithmus wählen wollten welche möglichst wenige Transaktionen mit der Firebase-Datenbank beinhalte. Die Implementierung des Features gab grundsätzlich keine Probleme abgesehen vom Anzeigen aller Personen der Reise/Gruppe, da hierfür über mehrere Dokumente Referenziert werden musste und dies anhand der Angular Firebase library sehr kompliziert zu umsetzen ist. Aufgrund zeitlicher Knappheit, haben wir uns beschlossen als Alternative nur der eigene Benutzer anzuzeigen.

## Hilfestellung / Quellen
https://stackoverflow.com/questions/54874586/using-a-variable-as-a-firebase-reference-in-angular
https://ionicframework.com/docs/api/fab

**Issue:** [[FM-05] Manuelle Betragserfassung](https://github.com/xXTime-OnXx/finance-manager/issues/8)