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
Die Implementierung dieses Feature begannen wir aufgrund hoher Abhängigkeit durch andere Features erst ganz am Ende unseres Projektes. Somit hielten wir die Funktionalitäten etwas einfacher und beschränkten uns auf vorgegebene Beispiele um die Gesamtfunktionalität vorzeigen zu können. Anstatt der Aufnahme eines Bildes welches später ausgelesen wird, haben wir somit ein Bild ausgewählt welches immer beim scannen angezeigt wird und schlussendlich ausgelesen werden kann. Der Aufwand einen Algorithmus zu entwickeln welcher für jede Kombination von Quittungen hätte umwandeln können, wäre zu gross gewesen.

## Hilfestellung / Quellen

Tesseract: [https://tesseract.projectnaptha.com/](https://tesseract.projectnaptha.com/)

**Issue:** [[FM-04] Receipt Scanner](https://github.com/xXTime-OnXx/finance-manager/issues/7)