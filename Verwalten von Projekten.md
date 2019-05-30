# Verwalten von Projekten

## Projekt-Hinzufügen-Komponente kann Editieren und Speichern
Die Projekt-Hinzufügen-Komponente wurde in soweit angepasst, dass dieser nun ein Projekt mitgegeben werden kann. Fall eines mitgegeben wurde, gilt die Komponente nicht mehr als Projekt-Hinzufügen-Komponente, 
sondern als Projekt-Bearbeiten-Komponente. Wird der Speicher- oder Bearbeitungsvorgang abgeschlossen, so wird entweder ein *create* oder *update* des Projekts ausgeführt.

Die Projekt-Hinzufügen-Komponente wird durch folgendes Formular verkörpert:

![Projekt-Hinzufügen-Komponente](resources/project_dialog/project_editor_create.png)

Die Projekt-Bearbeiten-Komponente wird durch folgendes Formular verkörpert:

![Projekt-Bearbeiten-Komponente](resources/project_dialog/project_editor_update.png)

(ISSUE)[prox-web-client #10]

## Löschen von Projekten im Frontend
In der Projektübersicht können einzelne Projekte gelöscht werden. Nach einem Klick auf den Löschen-Knopf wird der Nutzer aufgefordert, den Löschvorgang zu bestätigen. Der Löschen-Knopf ist dabei jedem Projekt einzeln angehangen:

![Projekt-Löschen-Knopf](resources/project_overview/project_delete.png)
(ISSUE)[prox-web-client #7, #12]

