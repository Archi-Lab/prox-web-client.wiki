Im Folgenden werden die für den Web Client spezifischen Einstellungen für Keycloak erläutert. Eine allgemeine Erläuterung befindet sich unter [Keycloak](https://github.com/Archi-Lab/prox-documentation/wiki/Keycloak).   
Für die Integration von Keycloak in den Web Client wird [Keycloak-Angular](https://www.npmjs.com/package/keycloak-angular) verwendet. Diese Bibliothek stellt einige Funktionen bereit, um Keycloak einfach in Angular verwenden zu können. Dazu zählen Methoden um auf die Login Seite weiterzuleiten und um Informationen über den Benutzer abzufragen, wie z. B. den Benutzernamen oder die zugehörigen Rollen.   
Rollen werden verwendet, um bestimmte Funktionen (Buttons) auf der Webseite anzuzeigen. So sehen z. B. nur Benutzer, die die Rolle _Dozent_ haben, den Button zum Bearbeiten von Projekten. Bei allen Funktionen wird immer abgefragt, ob der aktuediese lle Benutzer die für Funktion erforderliche Rolle besitzt. Sollte kein Benutzer angemeldet sein, hat dieser auch keine Rolle.

# Verbindung einrichten
In _enviroment.ts_ wird die Verbindung zu Keycloak eingestellt. Dazu sind die URL, der Realm und die ClientID anzugegeben, welche zuvor in Keycloak definiert wurden. (Erklärung der Konfiguration unter [Keycloak Web Client](https://github.com/Archi-Lab/prox-documentation/wiki/Keycloak#21-client-prox-web-client))
```
const keycloakConfig: KeycloakConfig = {
  url: 'https://login.coalbase.io/auth',
  realm: 'prox',
  clientId: 'prox-web-client'
};
```
# AppAuthGuard
Die Klasse _AppAuthGuard_ überprüft bei jedem zugewiesenen Seitenaufruf, ob der Benutzer die für diese Seite hinterlegte Rolle besitzt. Ansonsten wird dieser zur Login-Seite von Keycloak weitergeleitet.

# Routen sichern in app-routing.module.ts
In _app-routing.module.ts_ werden die einzelnen Routen auf Komponenten gemappt. Diese Definition kann um zwei Zeilen erweitert werden. Mit _canActivate_ wird AppAuthGuard zur Überprüfung der Route definiert und in _data_ stehen die Rollen, die für diese Route benötigt werden. Im folgenden Beispiel könnte also nur Dozenten auf Projekte zugreifen.
```
path: 'projects',  
component: ProjectListComponent,   
canActivate: [AppAuthGuard],   
data: { roles: ['Dozent'] }
```
Nach aktuellen Stand ist es so, dass keine Routen direkt gesichert sind. Vielmehr wird nur eingeloggten Benutzern die Möglichkeit gegeben, z. B. Projekte anzulegen, zu bearbeiten oder zu löschen, indem die Buttons nur mit entsprechender Rolle angezeigt werden. Dies übernehmen die jeweiligen Komponenten und fragen beim KeyCloakUser die benötigte Rolle an.


# Bearer Interceptor
Der Bearer Interceptor ist dafür zuständig, dass Access Token in jeden ausgehenden HTTP Header einzufügen.  
Dafür gibts es von keycloak-angular zwar eine Implementierung. Diese hat aber das Problem, dass der Nutzer immer zum Login weitergeleitet wird, wenn kein Token vorhanden ist. Das ist auch der Fall, wenn der Benutzer gerade erst die Startseite aufruft. Die einzige Möglichkeit dies zu verhindern ist es, bestimmte Routen expliziet in der _keycloak init_ auszuschließen. Dadurch ergibt sich eine redundante Konfiguration. In _app-routing_ werden alle Routen angegeben, die gesichert werden sollen und in _keycloak-init_ alle Routen die nicht gesichert sind.  
Ein weiteres Problem der Standardimplementierung bestand darin, dass nur Routen stelbst ausgeschlossen werden konnten. In unserem Projekt ist es aber der Fall, dass ein get für alle Benutzer möglich ist und nur ein put/post die Rolle des Dozenten erfordert.   
Wir haben uns deshalb für eine eigene Implementierung des Interceptors entschieden, der ein Token einsetzt, sollte eines vorhanden sein. Ansonsten wird die Anfrage ohne Token abgeschickt. Vor allem bei get Anfragen ist ein Access Token nie notwendig. 

# KeyCloakUser
Die Klasse KeyCloakUser bündelt die für das Frontend wichtigsten Benutzerinformationen (Name, ID, UserName) und Methoden (login, logout, hasRole) an einer Stelle und kann von allen Komponenten injected werden.

