# Firebase-Authentifizierung
Firebase bietet eine Authentifizierung von Benutzern mit Backend-Dienste, benutzerfreundlicher SDKs und vorgefertigten UI-Bibliotheken an.
Die Authentifizierung wird über Email und Passwörtern, Telefonnummern und beliebten Verbundidentitätsanbietern wie Google, Facebook und Twitter erfolgt.

Zuerst erhaltet man die Besucherdaten und dann werden die Anmeldeinformationen anschliessend an das Firebase-Authentifizierungs-SDK gesendet. Deren Firebase Backend-Services überprüfen dann diese Anmeldeinformationen und senden eine Antwort an den Client zurück.
Bei erfolgreicher Anmeldung kann man dann die grundlegenden Informationen über den Benutzer, die in anderen Firebase-Produkten gespeichert sind, steuern.

## Anwendung im Finance-Manager
Im Finance-Manager wird die Email- und passwortbasierte Authentifizierung genutzt. Somit kann sich der Besucher des Finance-Managers mit seiner Email und einem erstellten Passwort registrieren. Danach kann sich der Besucher mit dem erstellten Benutzer wieder über die Email mit dem dazugehörigen Passwort anmelden und den Finance-Manager anwenden.

Die Registration wird über die bereitgestellte "createUserWithEmailAndPassword" gemacht:
```yaml
  async register(email: string, password: string) {
    await this.afAuth.createUserWithEmailAndPassword(email, password).then(() => {
      console.log('You have successfully registered a user!');
    });
    await this.route.navigate(['tabs']);
  }
```
* Die Email und das Passwort werden über das Registration-Formular mitgegeben.

... Für das Login wird dann die bereitgestellte "signInWithEmailAndPassword"
```yaml
  await this.afAuth.signInWithEmailAndPassword(email, password);
```
* Die Email und das Passwort werden über das Login-Formular mitgegeben.

## Nutzung von Firebase-AuthGuard
Der Benutzer muss sich über das Login autorisieren, um auf die Hauptseite vom Finance-Manager zu gelangen.
```yaml
   path: 'login',
   loadChildren: () => import('./page/auth/login/login.module').then(m => m.LoginPageModule),
   canActivate: [AngularFireAuthGuard],
   data: { authGuardPipe: redirectLoggedInToRoot }
```
* Die Bedingungen ist, dass "canActivate" über den angewendeten AngularFireAuthGuard "true" sein.
* Wenn die Bedingung erfüllt ist, wird der Benutzer auf den Root geleitet.

Der Benutzer muss eingeloggt sein, um auf eigentliche Seiten vom Finance-Manager zu gelangen.
```yaml
   path: '',
   loadChildren: () => import('./page/tabs/tabs.module').then(m => m.TabsPageModule),
   canActivate: [AngularFireAuthGuard],
   data: { authGuardPipe: redirectUnauthorizedToLogin }
```
* Die Bedingungen ist, dass "canActivate" über den angewendeten AngularFireAuthGuard "true" sein, was nur zutreffen kann, wenn der Benutzer eingeloggt ist.
* Wenn die Bedingung erfüllt ist, wird der Benutzer auf den Root geleitet und ansonsten auf die Login-Seite umgeleitet.

Dazu wird im Finance-Manager die Benutzerdaten anschliessend in die Cloud Firestore gespeichert.

# Cloud Firestore

