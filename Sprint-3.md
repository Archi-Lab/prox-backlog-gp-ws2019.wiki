# Sprint 3 - Search Microservice

Zeitraum: 30.09.2019 bis 9.10.2019

## Ziel des Sprints 
Das Ziel dieses Sprints bestand nach Abstimmung im Sprint Planning darin, die Suche nach Projekten zu verbessern.
Im letzten Sprint wurden Tags als eigener Microservice hinzugefügt. Um nun nach Projekten (Titel, Beschreibung, etc.) und den zugeordneten Tags suchen zu können, muss die Suche neu gestalltet werden. Da die Informationen über mehrere Services verteilt sind, soll ein neuer Search Service erstellt werden. Dieser soll alle für die Suchkriterien wichtigen Fehler des Project- und Tag-Service importieren und auf Suchanfragen die Verweise auf die jeweiligen Projekte liefern.


## Epics/Issues
Im Folgenden werden alle Epics (User Stories) und Issues (Aufgaben) für Sprint 3 aufgelistet, erläutert und deren Ergebnisse vorgestellt.
Die Umsetzung von kleinen Aufgaben, wie z. B. bei Änderungen der Darstellung der Webseite werden direkt hier beschrieben. Komplexere Aufgaben verweisen immer auf die entsprechenden Wiki Seiten. Inhaltlich zusammenhängende Aufgaben werden meist in einem Text behandelt.   

### 	Epic 1: [Umfassende "Google-Style"-Suche nach Stichworten in Beschreibung und Tags](https://github.com/archi-lab/prox-backlog-ws19/issues/20)
Über eine Textbox sollen Projekte nach Titel, Betreuer, (Kurz-)Beschreibung, Teilnahmevoraussetzungen und Tags gesucht werden können. Dabei ist eine Gewichtung der einzelnen Treffer zu erstellen.
____
#### **Issue:** [Search Service anlegen](https://github.com/Archi-Lab/prox-backlog-ws19/issues/23)

#### **Issue:** [Neues Search service repository aufsetzen und eine pipeline konfigurieren](https://github.com/archi-lab/prox-backlog-ws19/issues/22)

Die Suche nach Projekten soll in einen gesonderten Microservice ausgelagert werden, um diese später in verschiedenen Kontexten anwenden zu können. Dazu musste ein neues Github-Repository angelegt werden, damit in diesem ein neuer Such-Service angelegt werden konnte.

**Ergebnis:**   
[Search Service](https://github.com/Archi-Lab/prox-search-service)

____

#### **Issue:** [Project Model im Search Service erstellen](https://github.com/archi-lab/prox-search-service/issues/1)
Der Search Service soll dem Benutzer die Möglichkeit geben, nach Projekten zu Suchen. Dazu muss der Search Service alle Projekte kennen und benötigt dafür ein einges Datenmodel der Projekte. 

**Ergebnis:**   
Das Projekt Model wurde vom Project Service übernommen und einige Felder, welche nicht für die Suche benötigt werden (CreatorID, CreatorName), wurden entfernt. Auf die TagCollection wurde verzichtet, um nur die wirklich notwendigen Daten zu speichern. Jedes Projekt hat stattdessen eine eigene Liste von Tag Namen.
____

#### **Issue:** [Import der Projekte vom Project Service](https://github.com/archi-lab/prox-search-service/issues/2)
#### **Issue:** [Import der Tags vom Tag Service](https://github.com/archi-lab/prox-search-service/issues/3)
Damit der Search Service nach Projekten und Tags suchen kann, muss er diese zuerst selbst importieren.

**Ergebnis:**   
[Import von Projekten und Tags im Search Service](https://github.com/Archi-Lab/prox-search-service/wiki/Projekt-Import)
____
#### **Issue:** [Umfassende Suche im Frontend anlegen](https://github.com/Archi-Lab/prox-web-client/issues/67)
Als Studierende/r möchte ich vereinfacht (mit nur einem Eingabefeld) nach Projekten suchen können, indem ich Stichworte für Tags, Betreuer und Stichwort in (Kurz-)Beschreibung oder Teilnahmevoraussetzung angebe.

**Ergebnis:**   
[Suche im Frontend](https://github.com/Archi-Lab/prox-web-client/wiki/Projektübersicht)

____

#### **Issue:** [Search Service Suchfunktion schreiben](https://github.com/Archi-Lab/prox-search-service/issues/6)
Damit der Search Service auch nach Projekten suchen kann, muss die entsprechende Logik im Service implementiert werden.

**Ergebnis:**   
[Suchfunktionen](https://github.com/Archi-Lab/prox-search-service/wiki/Projekt-Suche)

____

#### **Issue:** [Routen Security anpassen](https://github.com/Archi-Lab/prox-search-service/issues/7)
Der search-service stellt nur Suchfuntkionen bereit. Daher sind nur die HTTP Funktionen "get", "head" und "options" erlaubt. Alle anderen Funktionen sind verboten.

**Ergebnis:**   
[Berechtigungen](https://github.com/Archi-Lab/prox-search-service/wiki/Berechtigungen)

____

#### **Issue:** [Such Controller erstellen mit Paging](https://github.com/Archi-Lab/prox-search-service/issues/4)
Es soll ein Controller erstellt werden, welcher alle benötigten Suchfuntkionen beinhaltet mit der spezifischen Suchlogik. Dabei soll der Rückgabetype "Json" sein, und darin sollen paging Informationen sowie Links enthalten sein.

**Ergebnis:**   
[Suchfunktionen](https://github.com/Archi-Lab/prox-search-service/wiki/Projekt-Suche)

____

#### **Issue:** [Links discoverable machen für den Controller](https://github.com/Archi-Lab/prox-search-service/issues/5)
Die im Controller definierten Funktionen sollen über die root "/" der search-servies auffindbar sein.  

**Ergebnis:**   
[Links](https://github.com/Archi-Lab/prox-search-service/wiki/Links)

____

#### **Issue:** [Api Gateway Route anpassen](https://github.com/Archi-Lab/prox-api-gateway/issues/4)
Es wurden die Routen "/search/\*\*" und "/profile/search/\*\*" im API gateway eingetragen für den search-service.

**Ergebnis:**   
[API Gateway](https://github.com/Archi-Lab/prox-api-gateway/wiki)

____
### 	Epic 2: [Erweiterte Suche (dedizierte Suche nach Betreuer, Tags, (Kurz-)Beschreibung)](https://github.com/archi-lab/prox-backlog-ws19/issues/19)
Es soll eine Möglichkeit geschaffen werden, um didiziert nach Titel, Betreuer, (Kurz-)Beschreibung, Teilnahmevoraussetzungen und Tags suchen zu können. Nur diese Ergebnisse sollen angezeigt werden.    
____
#### **Issue:** [Erweiterte Suche im Frontend anlegen](https://github.com/Archi-Lab/prox-web-client/issues/66)
Als Studierende/r möchte ich gezielt nach Projekten suchen können, indem ich dedizierte Stichworte für Tags, Betreuer und Stichwort in (Kurz-)Beschreibung oder Teilnahmevoraussetzung angebe. Wenn nur einem der Kategorien Stichworte angegeben sind, werden die woanders nicht gesucht.


**Ergebnis:**   
[Suche im Frontend](https://github.com/Archi-Lab/prox-web-client/wiki/Projektübersicht)

____

### 	Epic 3: [Decorator PP/BA/MA für Projekte)](https://github.com/Archi-Lab/prox-backlog-ws19/issues/13)
In der Projektübersicht sollen die Projekttypen (PP/BA/MA) für jedes Projekt angezeigt werden. 
    
**Ergebnis:**   
[Darstellung der Projekttypen](https://github.com/Archi-Lab/prox-web-client/wiki/Projekt%C3%BCbersicht#darstellung)

____

### Epic 3: [Warnung des Nutzers vor ungewolltem Session-Timeout)](https://github.com/Archi-Lab/prox-backlog-ws19/issues/18)


#### **Issue:** [Timer für Logout](https://github.com/Archi-Lab/prox-backlog-ws19/issues/26)
Der Nutzer soll über den Status seiner aktuellen Session informiert sein.

**Ergebnis:**
[Frontend Wiki Logout-Timer](https://github.com/Archi-Lab/prox-web-client/wiki/Logout-Timer)
____

### Sonstiges (ohne Epic)

Alle Issues die keinen Epic zugeordnet werden, wie z. B. Refactoring.
____
#### **Issue:** [Angular Update](https://github.com/Archi-Lab/prox-backlog-ws19/issues/4)
Angular 9 steht vor der Tür, das Frontend hängt allerdings noch immer bei 7 fest. Angular Updates sollten zeitnah integriert werden um Kompatibilitätsprobleme zu verhindern und neue Features und Verbesserungen einsetzen zu können.

**Ergebnis:**  
Die benutzte HAL Komponente blockiert ein Update auf Angular 8. Eventuell sollte die aktuell benutzte Komponente in einer zukünftigen Version ersetzt werden, da sie anscheinend nicht (mehr) gut gepflegt wird.

____

#### **Issue:** [Auto-Save](https://github.com/Archi-Lab/prox-backlog-ws19/issues/18)
Eingegebene Daten können aus verschiedenen Gründen verloren gehen, das wäre bei größeren Änderungen sehr ärgerlich.

**Ergebnis:**  
Die im Projekteditor eingegeben Daten werden bei neuen Projekten periodisch im Local-Storage des Browsers gespeichert. Wird die Eingabemaske unerwartet geschlossen, werden die Daten beim erneuten aufrufen der Maske wiederhergestellt.