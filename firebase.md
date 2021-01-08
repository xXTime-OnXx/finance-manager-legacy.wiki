# Firebase-Authentifizierung
Firebase bietet eine Authentifizierung von Benutzern mit Backend-Dienste, benutzerfreundlicher SDKs und vorgefertigten UI-Bibliotheken an.
Die Authentifizierung wird über Email und Passwörtern, Telefonnummern und beliebten Verbundidentitätsanbietern wie Google, Facebook und Twitter erfolgt.

<img src="https://user-images.githubusercontent.com/34132938/102495835-eb201900-4076-11eb-93ba-8c6875657732.png" />

Zuerst erhaltet man die Besucherdaten und dann werden die Anmeldeinformationen anschliessend an das Firebase-Authentifizierungs-SDK gesendet. Deren Firebase Backend-Services überprüfen dann diese Anmeldeinformationen und senden eine Antwort an den Client zurück.
Bei erfolgreicher Anmeldung kann man dann die grundlegenden Informationen über den Benutzer, die in anderen Firebase-Produkten gespeichert sind, steuern.

## Anwendung im Finance-Manager
Im Finance-Manager wird die Email- und passwortbasierte Authentifizierung genutzt. Somit kann sich der Besucher des Finance-Managers mit seiner Email und einem erstellten Passwort registrieren. Danach kann sich der Besucher mit dem erstellten Benutzer wieder über die Email mit dem dazugehörigen Passwort anmelden und den Finance-Manager anwenden.

Die Registration wird über die bereitgestellte "createUserWithEmailAndPassword" von dem AngularFireAuth gebraucht.
```javascript
  async register(email: string, password: string) {
    await this.afAuth.createUserWithEmailAndPassword(email, password).then(() => {
      console.log('You have successfully registered a user!');
    });
    await this.route.navigate(['tabs']);
  }
```
* Die Email und das Passwort werden über das Registration-Formular mitgegeben.

Für das Login wird dann die bereitgestellte "signInWithEmailAndPassword" von dem AngularFireAuth gebraucht.
```javascript
  await this.afAuth.signInWithEmailAndPassword(email, password);
```
* Die Email und das Passwort werden über das Login-Formular mitgegeben.

Das Logout Verfahren wird über die bereitgestellte "signOut" von dem AngularFireAuth gebraucht.
```javascript
  await this.afAuth.signOut();
```

## Nutzung von Firebase-AuthGuard

Der Benutzer muss eingeloggt sein, um auf eigentliche Seiten vom Finance-Manager zu gelangen.
```javascript
   path: '',
   loadChildren: () => import('./page/tabs/tabs.module').then(m => m.TabsPageModule),
   canActivate: [AngularFireAuthGuard],
   data: { authGuardPipe: redirectUnauthorizedToLogin }
```
* Die Bedingungen ist, dass "canActivate" über den angewendeten AngularFireAuthGuard "true" sein, was nur zutreffen kann, wenn der Benutzer eingeloggt ist.
* Wenn die Bedingung erfüllt ist, wird der Benutzer auf den Root geleitet und ansonsten auf die Login-Seite umgeleitet.

Dazu wird im Finance-Manager die Benutzerdaten anschliessend in die Cloud Firestore gespeichert.

# Cloud Firestore
Um die Daten der App zu sichern, verwenden wir die NoSql Datenbank (Cloud Firestore) von Firebase. Der Cloud Firestore verwendet eine Daten Synchronisation um die Daten auf allen verbunden Geräten in Echtzeit anzeigen zu können.

Wie auch bei der Authentifizierung verwenden wir hier die `@angular/fire` Bibliothek. Es bietet alle nötigen Funktionalitäten welche wir für das Lesen und Schreiben der Daten verwenden.

## Aufbau
Der Firestore ist eine Dokumenten Basierende Datenbank und ist somit in Collections & Documents unterteilt.

<img src="https://user-images.githubusercontent.com/40767324/103899437-b132b780-50f6-11eb-820d-767c2eed020f.png" width="800px" />

## Collection
Der AngularFirestore Service bietet die Funktion `collection()` an, welche es ermöglicht eine "Collection" aus dem Firestore auszulesen. Auf dem Rückgabewert können dann weitere Methoden aufgerufen werden um z.B. ein neues Dokument in der Collection abzuspeichern.

Beispiel:
```javascript
this.afs.collection('receipt');
```

## Document
Wie bei der Collection gibt es auch eine Möglichkeit um direkt auf die Referenz eines Dokumentes zugreifen zu können. Dafür wir die `doc()` Funktion verwendet.

Beispiel:
```javascript
this.afs.collection('receipt').doc(receiptId);
```

# Firebase Emulators
Das neue Feature `Firebase Emulators` ermöglicht die Applikation im Entwicklungs- oder Testverfahren zu nutzen, ohne dabei auf das Produktive System von Firebase zu zugreifen. Um dies zu erreichen, werden sogenannte Emulatoren erstellt welche das Produktive Firebase System abbilden.

In unserem Fall war dies ein sehr wichtiges Feature für unsere Unit Tests. Da wir beinahe für jedes Feature eine Anbindung an den Cloud Firestore verwendeten, brauchten wir eine Möglichkeit die Bibliothek zu gebrauchen ohne auf das Produktiv System zugreifen zu müssen. Dies konnte uns Firebase Emulators liefern.

## Gebrauch
Um die Emulatoren zu starten kann das `firebase-tools` cli package verwendet werden.
```bash
firebase emulators:start
```
<img width="555" alt="Screenshot 2021-01-08 at 17 47 16" src="https://user-images.githubusercontent.com/40767324/104041765-cf251880-51d9-11eb-8ff1-aefa8185e1c9.png">

## Konfiguration
Um auf das lokal gestartete System zugreifen zu können, müssen beim Instanziieren der Firebase Services die Grundeinstellungen überschrieben werden.

Beispiel aus den TripService Tests:

<img width="392" alt="Screenshot 2021-01-08 at 17 48 40" src="https://user-images.githubusercontent.com/40767324/104041780-d3513600-51d9-11eb-93a5-6139a7bd98fc.png">




