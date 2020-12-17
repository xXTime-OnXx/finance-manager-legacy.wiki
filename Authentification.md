# Authentification
Als Benutzer des Finance Manager möchte ich mich Authentifizieren um als Benutzer den Finance Manager nutzen zu können.

## Anforderungen
### Firebase Implementation
Die Authentifizierung soll über den von Firebase bereitgestellten Authentifizierungs-Funktion erfolgen.

### Anmelden
Der Benutzer soll sich mit seiner registrierten Email und dem dazugehörigen Passwort anmelden können.
Sobald er seine Login-Daten eingegeben hat und auf 'Anmelden' geklickt hat, kommt er auf die Startseite mit seinen, wenn schon vorhanden, Reisen.

### Registrieren
Der Besucher soll sich mit seiner Email, einem Benutzernamen und einem Passwort, welches wiederholt eingegeben werden muss, beim Finance Manager registrieren können.
Sobald er mit dem Bestätigen des 'Registrieren' Button und korrekten Eingaben einen Benutzer erstellt hat, kommt er auf die Startseite 'Reisen'.

### Abmelden
Der Benutzer soll sich wieder abmelden können und auf die Login-/Anmelde-Seite gelangen.

### Routing & Guard
Als Startseite des Finance Manager wird die Login-/Anmelde-Seite aufgerufen, bei der sich der Besucher, sofern er bereits einen Benutzer erstellt hat, anmelden kann und somit auf die 'Reisen'-Seite gelangt.
Wenn der Besucher noch keinen Benutzer erstellt hat, kann er mit dem Link 'Jetzt registrieren' auf die Registrieren-Seite gelangen, wo er sich dann mit Email und Password einen Benutzer erstellen kann.

### Validation
Beim Login/Anmelden und beim Registrieren wird eine valide Email verlangt, die aus mindestens 6 Zeichen besteht und das Pattern einer Email einhaltet.
Das Passwort muss mindestens 8 Zeichen beinhalten und bei der Registrierung zur Sicherheit wiederholt werden.

### Dokumentieren
Wie die Authentifizierung über Firebase aufgebaut ist soll dokumentiert werden.

## Reflexion
Beim Bearbeiten der User Story hat es beim Erstellen der Service Tests Probleme gegeben, die mit Absprache im Team schnell gelöst werden konnte.
Die übrigen Aufgaben konnten reibungslos erledigt werden.

## Hilfestellung / Quellen
ÜK Ionic-Modul 335: https://m335.ict-bz.ch/tag-4/route-guards

**Issue:** [[FM-01] Authentification](https://github.com/xXTime-OnXx/finance-manager/issues/1)

