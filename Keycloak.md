
### init
Verbindung einrichten => enviroments.ts
In der Klasse keycloak-init.ts wird die Verbindung zum Keycloak initialisiert.

### AppAuthGuard
Prüft bei jedem Seitenaufruf, ob der aktuelle Benutzer zur benötigten Gruppe gehört. Ansonsten wird der Benutzer zur Loginseite weitergeleitet.

### Routen sichern in app-routing.module.ts
In app-routing.module.ts werden die einzelnen Routen auf Komponenten gemappt. Diese Definition kann um zwei Zeilen erweitert werden. Mit canActivate wird AppAuthGuard zur Überprüfung der Route definiert und in data stehen die Rollen, die für diese Route benötigt werden. Im folgenden Beispiel könnte also nur ein Dozent auf Projekte zugreifen.
```
path: 'projects',  
component: ProjectListComponent,   
canActivate: [AppAuthGuard],   
data: { roles: ['Dozent'] }
```
Nach aktuellen Stand ist es so, dass keine Routen direkt gesichert sind. Vielmehr wird nur eingeloggten Benutzern die Möglichkeit gegeben, z.b. Projekte anzulegen, zu bearbeiten oder zu löschen, indem die Buttons nur mit entsprechender Rolle angezeigt werden. Dies übernehmen die jeweiligen Komponenten und fragen beim KeyCloakUser die benötigte Rolle an.


### bearer.interceptor
Der Bearer Interceptor ist dafür zuständig, dass Access Token in jeden ausgehenden HTTP Header einzufügen.  
Dafür gibts es von keycloak-angular zwar eine Implementierung. Diese hat aber das Problem, dass der Nutzer immer zum Login weitergeleitet wird, wenn kein Token vorhanden ist. Das ist auch der Fall, wenn der Benutzer gerade erst die Startseite aufruft. Die einzige Möglichkeit dies zu verhindern ist es, bestimmte Routen expliziet in der keycloak init auszuschließen. Dadurch ergibt sich eine redundante Konfiguration. In app-routing werden alle Routen angegeben, die gesichert werden sollen und in keycloak-init alle Routen die nicht gesichert sind.  
Ein weiteres Problem der Standardimplementierung bestand darin, dass nur Routen stelbst ausgeschlossen werden konnten. In unserem Projekt ist es aber der Fall, dass ein get für alle Benutzer möglich ist und nur ein put/post die Rolle des Dozenten erfordert.
Wir haben uns deshalb für eine eigene Implementierung des Interceptors entschieden, der ein Token einsetzt, sollte eines vorhanden sein. Ansonsten wird die Anfrage ohne Token abgeschickt. Vor allem bei get Anfragen ist ein Access Token gar nicht notwendig. 

### KeyCloakUser
Die Klasse KeyCloakUser bündelt die für das Frontend wichtigen Benutzerinformationen (Name, ID, UserName) und Methoden (login, logout, hasRole) an einer Stelle und kann von allen Komponenten injected werden.

