## Darstellung
...

## Suche
### Einfache Suche
#### Überarbeitete Suche
![Überarbeitet Suche](https://nextcloud.samuel-bolle.de/apps/gallery/preview.public/198224?width=2000&height=2000&c=e975d656afb39653965e094e2883445e&requesttoken=jUSsZy3liLwseFQ%2B7b2LYSrVtqjKen82LfMcnx1GrO0%3D%3A3gueBl6Pv9FhLScPt4vEBBLkne2%2BFDh8W4lJ%2FHYf77k%3D&token=j2FMmotaJRPWmzj)

In der überarbeiteten Suche existieren nur noch 2 Felder. Ein Dropdown-Menü zum auswählen des Status von den gesuchten Projekten, sowie ein Textfeld, in dem Stichwörter eingegeben werden können. Nach diesen Stichwörtern werden dann die Projekte durchsucht. Weitere Infos gibt es im [Such-Service-Wiki](https://github.com/Archi-Lab/prox-search-service/wiki).

In dem Beispiel hier werden alle Projekte gesucht, die irgendwo das Stichwort "Informatik" und/oder "MCI" enthalten.

#### Alte einfache Suche
Nachdem das Attribute Betreuer hinzugefügt wurde, sollte es möglich sein, Projekte nach Betreuer zu filtern. Dafür wurde ein neues Suchfeld angelegt, welches eine Kontextsuche anstößt:

![Filter nach Betreuer](resources/project_overview/project_search.png)

### Erweiterte suche
![Erweiterte Suche](https://nextcloud.samuel-bolle.de/apps/gallery/preview/198230?width=2000&height=2000&c=fa1d124b085d6843b70e1809de5480b2&requesttoken=RoQP8ZKApSSTyrWiOO4rsZ2oxDwEdX44mYnqxd%2FUgWE%3D%3ADLx1gsDR4xzEno2QAZlOy9nrjlJxWi9SruuE%2FK6Czhc%3D)

Die erweiterte Suche ermöglicht es, explizit nach bestimmten Schlagworten in einzelnen Bereichen eines Projekts zu suchen. Folgende Bereiche werden hierbei unterstützt:
* Status
* Beschreibung
* Betreuer
* Titel
* Tag
* Voraussetzung 

Dabei muss folgende Syntax eingehalten werden: \<Bereich\>="\<Suchbegriff\>"
Die Suche kann hierbei um beliebig viele Begriffe erweitert werden. 

In dem hier gezeigten Beispiel wird nach allen Projekten gesucht, die in der Beschreibung "Informatik", als Betreuer "Bente" und den Tag "docker" und/oder "prox" haben. Gibt es also mehrere Suchbegriffe innerhalb eines Bereichs muss nur einer Zutreffen. 

Weitere Infos gibt es im [Such-Service-Wiki](https://github.com/Archi-Lab/prox-search-service/wiki).


## Pagination
Um größeren Mengen von Projekten gerecht zu werden existiert ein Paging. Es ist ersichtlich, wie viele Elemente bei Anwendung der aktuellen Filter verfügbar sind, wie viele pro Seite angezeigt werden und auf welcher Seite man sich aktuell befindet:
![Pagination](resources/project_overview/pagination.png)