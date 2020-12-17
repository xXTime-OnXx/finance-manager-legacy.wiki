# Firebase-Authentifizierung
Firebase bietet eine Authentifizierung von Benutzern mit Backend-Dienste, benutzerfreundlicher SDKs und vorgefertigten UI-Bibliotheken an.
Die Authentifizierung wird über Email und Passwörtern, Telefonnummern und beliebten Verbundidentitätsanbietern wie Google, Facebook und Twitter erfolgt.

Zuerst erhaltet man die Besucherdaten und dann werden die Anmeldeinformationen anschliessend an das Firebase-Authentifizierungs-SDK gesendet. Deren Firebase Backend-Services überprüfen dann diese Anmeldeinformationen und senden eine Antwort an den Client zurück.
Bei erfolgreicher Anmeldung kann man dann die grundlegenden Informationen über den Benutzer, die in anderen Firebase-Produkten gespeichert sind, steuern.

## Anwendung im Finance-Manager
Im Finance-Manager wird die Email- und passwortbasierte Authentifizierung genutzt. Somit kann sich der Besucher des Finance-Managers mit seiner Email und einem erstellten Passwort registrieren. Danach kann sich der Besucher mit dem erstellten Benutzer wieder über die Email mit dem dazugehörigen Passwort anmelden und den Finance-Manager anwenden.

## Nutzung von Firebase-AuthGuard

Dazu wird im Finance-Manager die Benutzerdaten anschliessend in die Cloud Firestore gespeichert.

# Cloud Firestore

