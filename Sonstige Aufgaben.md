# Sonstige Aufgaben

## Attribute "verfügbar, laufend, abgeschlossen" in PP, BA, MA-Projekten
Diese Einsteigeraufgabe hat sich damit beschäftigt, die Status anzupassen, welche ein Projekt durchlaufen kann. Dies war eine einfache Umbenennungsaufgabe.
(ISSUE)[prox-web-client #5]

## TH-Köln Branding
Um ein TH-Köln Branding zu erreichen, wurde das TH-Köln Logo eingefügt und die Farben denen des TH-Köln Logos angepasst.

(ISSUE)[prox-web-client #4, #17]

## Neuladen von Projekten in der Projektübersicht
Bislang wird nach einem *POST, UPDATE, DELETE* eines Projekts immer die ganze Anwendung neu geladen, damit die Änderungen an einem Projekt in der Projektübersicht sichtbar werden. 
Damit dies nicht mehr nötig ist, wird das *AfterClose-Event* des Projekt-Erstell-Dialogs von der Projectübersicht-Komponente abgefangen, falls ein *POST* oder *UPDATE* eines Projekts ausgeführt wurde. 
Allerdings führt dies zu einem schwerwiegenden Problem, denn die Methode *getModules* eines Projekts gibt nicht die aktuellen Module zurück, obwohl diese im Backend korrekt hinterlegt wurden. 
Das Neuladen der Seite umgeht dieses Problem ist aber keine dauerhafte Lösung. Später hat sich herausgestellt, dass das Angular4-hal Framework die *getRelation* Anfragen in einem Cache zwischenspeichert. Nachdem das Caching global ausgestellt wurde, war das Problem behoben.

```typescript
CacheHelper.isActive = false;
```
