Für alle unsere Features haben wir User-Story erstellt. Probleme und Schwierigkeiten haben wir zu jeder Story hier Dokumentiert.

# Teilnehmer
Als Benutzer des Finance Manager möchte ich meiner Reise Teilnehmer hinzufügen um eine Übersicht über die Teilnehmer der Reise zu haben.

## Anforderungen

### Erfassen von Teilnehmer über den Benutzernamen
Der Benutzer soll über die Reise-Detail-Seite die Teilnehmen mit dem passenden Benutzernamen erfassen können.
Sobald er einen validen Benutzername eingegeben hat und auf 'Hinzufügen' geklickt hat, wird der Reise der Teilnehmer hinzugefügt.

### Anzeigen
Auf der Reise-Detail-Seite sollen die Teilnehmer unter 'Mitglieder' angezeigt werden, um dem Benutzer eine Übersicht zu verschaffen.

### Validierung
Wenn der Benutzer einen nicht existierenden Benutzer eingibt, soll er darauf aufmerksam gemacht werden.

## Reflexion
Beim Bearbeiten der User Story hat es beim Erstellen der Teilnehmer einige Komplikationen gegeben mit dem Weitergeben der Id von der Reise selbst.

**Issue:** [[FM-03] Teilnehmer](https://github.com/xXTime-OnXx/finance-manager/issues/3)

# Gruppe / Reisen
## Summary
Als Benutzer, möchte ich im Tab Reisen all meine Reisen sehen um einen besseren Überblick über meine Aktivitäten zu erhalten.

## Anforderungen

### Implementierung Cloud-Firestore
Die Daten sollen auf dem Cloud-Firestore von Firebase persistiert werden.

### Reisen/Gruppen auflisten
In der App soll es einen Tab für Reisen/Gruppen geben welche alle zum Benutzer gehörenden Reisen/Gruppen aufgelistet werden.

### Reise/Gruppe erstellen
Eine Reise/Gruppe soll auf dem Reisen/Gruppen Tab über einen gut ersichtlichen Button erstellt werden können.

### Details von Reise/Gruppe anzeigen
Beim Klicken auf eine der aufgelisteten Reisen/Gruppen sollen alle nötigen Informationen angezeigt werden.

### Reise/Gruppe bearbeiten
In der Detailansicht soll über einen Button der Name der Reise/Gruppe angepasst werden können.

## Umsetzung
Bei der Umsetzung dieser Story, gab es gewisse Anfangsschwierigkeiten, da wir uns zuerst wieder mit der Angular-Firebase Bibliothek vertraut machen mussten. Als das abrufen der Gruppen/Reisen funktionierte, konnten wir die restlichen Funktionalitäten der Story ohne weitere Verzögerungen umsetzen.

## Hilfestellung / Quellen

**Issue:** [[FM-02] Gruppe / Reise](https://github.com/xXTime-OnXx/finance-manager/issues/4)

# Manuelle Betragserfassung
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
Diese Story war mit relativ viel Zeitaufwand verbunden da wir uns bereits vor der Implementierung Beschlüsse fällen und Architekturskizzen erstellen mussten. Weiter kam dazu das wir einen möglichst sinnvollen Algorithmus wählen wollten welche möglichst wenige Transaktionen mit der Firebase-Datenbank beinhalte. Als diese vorbereitungsschritte vollbracht waren konnten wir ein sehr sauberes Feature implementieren.

## Hilfestellung / Quellen
https://stackoverflow.com/questions/54874586/using-a-variable-as-a-firebase-reference-in-angular
https://ionicframework.com/docs/api/fab

**Issue:** [[FM-05] Manuelle Betragserfassung](https://github.com/xXTime-OnXx/finance-manager/issues/8)

# Receipt Scanner
## Summary
Als Benutzer, möchte ich im Tab Scanner all meine bereits erfassten Rechnungen sehen sowie neue Rechnungen per Scanfunktion hinzufügen können um meine Finanzen eines Trips bestmöglich verwalten zu können.

## Anforderungen

### Implementierung Cloud-Firestore
Die Daten sollen auf dem Cloud-Firestore von Firebase persistiert werden.

### Rechnungen auflisten
In der App soll es einen Tab für Rechnungen geben welche alle zum Benutzer gehörenden Rechnungen aufgelistet werden.

### Rechnungen per Scanfunktion erstellen
Eine Rechnung soll im Rechnungs/Scan Tab über einen gut ersichtlichen Button gescannt und so hinzugefügt werden können.

### Scanen von Rechnungen
In der Scanansicht soll ein Bild einer Rechnung gescannt werden können. Die erkannten Elemente solle dann einem Teilnehmer zugewiesen werden.

## Umsetzung
Todo!

## Hilfestellung / Quellen
Todo!

**Issue:** [[FM-04] Receipt Scanner](https://github.com/xXTime-OnXx/finance-manager/issues/7)