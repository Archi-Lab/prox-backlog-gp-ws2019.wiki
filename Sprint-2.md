# Sprint 2 - Tag Microservice

Zeitraum: 16.09.2019 bis 25.09.2019

## Ziel des Sprints 
Das Ziel dieses Sprints bestand nach Abstimmung im Sprint Planning darin, den im ersten Sprint entwickelten Tag MVP in einen eigenen Microservice auszulagern ([Begründung](Decision-Log#sprint-2---tag-service-als-eigener-microservice)). Grundlage dafür ist das im Sprint 1 entwickelte [Tag Konzept](tag-konzept). Jedem Tag Parent (Projekt, Profil, ...) sollen Tags zugeordnet werden, welche vom Tag Service verwaltet werden. Dieser soll in der Lage sein für gegeben Tags auf Grundlage seiner Daten Vorschläge für weitere passende Tags anzubieten.

Zusätzlich sollten Projekte in der Projektübersicht kompakter und effizienter dargestellt und auch große Mengen von Projekten angezeigt werden können.

## Epics/Issues
Im Folgenden werden alle Epics (User Stories) und Issues (Aufgaben) für Sprint 2 aufgelistet, erläutert und deren Ergebnisse vorgestellt.
Die Umsetzung von kleinen Aufgaben, wie z. B. bei Änderungen der Darstellung der Webseite werden direkt hier beschrieben. Komplexere Aufgaben verweisen immer auf die entsprechenden Wiki Seiten. Inhaltlich zusammenhängende Aufgaben werden meist in einem Text behandelt.   


### 	Epic 1: [Tag Recommendations](https://github.com/archi-lab/prox-backlog-ws19/issues/8)
Zu einer Menge an Tags soll es möglich sein, weitere Tags im verwandten Kontext empfohlen zu bekommen. So spart der Nutzer Zeit und Energie beim Anlegen von Tags.
____
#### **Issue:** [Tag Service (+repo) anlegen](https://github.com/archi-lab/prox-backlog-ws19/issues/14)
Tags sollen in einen gesonderten Microservice ausgelagert werden, um diese später in verschiedenen Kontexten anwenden zu können. Dazu musste ein neues Github-Repository angelegt werden, damit in diesem ein neuer Tag-Service angelegt werden konnte.


**Ergebnis:**   
[Tag Service](https://github.com/Archi-Lab/prox-tag-service)

____
#### **Issue:** [Tag Konzept (neuer Service?) ausarbeiten](https://github.com/archi-lab/prox-backlog-ws19/issues/15)
#### **Issue:** [Neues Tag Konzept implementieren](https://github.com/archi-lab/prox-tag-service/issues/1)

Vor der Umsetzung des Tag Microservices sollte das Konzept aus Sprint 1 noch einmal überarbeitet werden und anschließend im neuen Tag Service Projekt umgesetzt werden.


**Ergebnis**    
 Das [Tag Konzept](https://github.com/Archi-Lab/prox-backlog-ws19/wiki/Tag-Konzept#sprint-2---tag-system-als-eigener-microservice) wurde überarbeitet und entsprechend im Tag Service umgesetzt.
____


#### **Issue:** [Tag Recommendations berechnen](https://github.com/archi-lab/prox-tag-service/issues/2)
Um dem Benutzer Vorschläge für Tags unterbreiten zu können, muss ermittelt werden, welche Tags häufig gemeinsam verwendet werden.

**Ergebnis**   
[Tag Counter](https://github.com/Archi-Lab/prox-tag-service/wiki/Tag-Counter)
____


#### **Issue:** [Tag Recommendations bereitstellen](https://github.com/archi-lab/prox-tag-service/issues/3)
Um die Tag Empfehlungen von außen abrufbar zu machen, müssen diese über eine API-Schnittstelle verfügbar sein.

**Ergebnis**    
[Tag Recommendations](https://github.com/Archi-Lab/prox-tag-service/wiki/Tag-Recommendation)
____


#### **Issue:** [Tag Tests implementieren](https://github.com/archi-lab/prox-tag-service/issues/4)

Um Tags und die Tag Empfehlungen automatisch testen zu können, sollen geeignete Tests implementiert werden.

**Ergebnis**   
Es wurden Tests zu CRUD Operationen von Tags und zu Tag-Empfehlungen erstellt.
____

#### **Issue:** [Tag Klassen löschen](https://github.com/Archi-Lab/prox-project-service/issues/37)

Das neue Tag Konzept bedarf der Erstellung des Tag Services. Dies hat zur Folge, dass die Tag Klassen aus dem Project Service gelöscht werden müssen. Dies betrifft alle Klassen und Felder, die in Bezug zu Tags stehen.

**Ergebnis**   
Es gibt keine Tag Klassen mehr im Project Service. Der Tag Service besitzt TagCollections die zu einer Entität assoziiert sind per ID.

____
#### **Issue:** [Link zu tag-service setzen in project entity Ressource](https://github.com/Archi-Lab/prox-project-service/issues/38)

Die Projekt Ressourcen müssen einen Link besitzen, der auf den Ort zeigt, wo dei Liste der Tags des Projektes sich befindet.  

**Ergebnis**   
Der Link wird über ein bean (ResourceProcessor) allen Projekt-Ressourcen hinzugefügt. Er besteht aus dem Link zu den tagCollections im Tag Service und der UUID des Projektes. 

____
#### **Issue:** [Migration der Datenbank anpassen](https://github.com/Archi-Lab/prox-project-service/issues/39)
Aufgrund des neuen Konzeptes für das Tag System ist es erforderlich, den Project Service anzupassen und die Klassen und Felder, die sich auf Tags beziehen, zu löschen. Dies erfordert zusätzlich eine Anpassung der Datenbank.

**Ergebnis**    
Die Datenbank wurde über das Migrationsskript V9__remove_tags.sql angepasst. Die Tabellen tag, project_tags und tag_counter wurden gelöscht.

____
#### **Issue:** [Berechtigungen anpassen Keycloack für Tags](https://github.com/Archi-Lab/prox-project-service/issues/40)
Da die Tags aus dem project-service ausgelagert wurden, sind Berechtigungen bezüglich Tags im project-service nicht mehr nötig.

**Ergebnis:**

Die Keycloack Berechtigungen bezüglich Tags wurden gelöscht.

____

### 	Epic 2: [Tag-Editor als MVP](https://github.com/archi-lab/prox-backlog-ws19/issues/6)
Es soll eine erste Version eines Tag-Editors für Projekte angelegt werden. Dieser erlaubt es Tags für Projekte und später für weitere Entities anzulegen. Ausgelagert werden Tags dabei in einen eigenen Service.

____
#### **Issue:** [Tag Collections implizit automatisch anlegen](https://github.com/archi-lab/prox-tag-service/issues/5)
Tag Collections sollen nicht von außen verwaltet werden müssen. Daher, wenn ein Aufruf erfolgt, der auf einer nicht existierenden Tag Collection etwas hinzufügen will, soll diese automatisch angelegt werden.    
    
**Ergebnis**    
Es wurde ein Filter "TagCollectionCreator" erstellt, welche auf REST Anfragen auf die URI "/tagCollections/{id}/tags" hört. Wenn eine angefragte TagCollection nicht existiert, wird diese erstellt.

____
#### **Issue:** [Im Projekteditor Tags einem Projekt zuordnen](https://github.com/archi-lab/prox-web-client/issues/55)
Tags sollen ähnlich wie bei Wordpress zu einem Projekt hinzugefügt werden können. Bei der Auswahl und Eingabe von Tags soll der Nutzer zusätzlich durch eine automatische Vervollständigung und Vorschlägen für passende Tags unterstützt werden.

**Ergebnis**   
Eine Dokumentation der Implementation ist im entsprechenden [Wiki Eintrag](https://github.com/Archi-Lab/prox-web-client/wiki/Tags) des Frontend zu finden.

____

### 	Epic 3: [Kompaktere, "effizientere" Darstellung der Projektübersicht](https://github.com/archi-lab/prox-backlog-ws19/issues/9)
Die Darstellung der einzelnen Projekte in der Projektübersicht soll verbessert werden, indem z. B. Überschriften wie "Titel" nicht mehr angezeigt werden. Zusätzlich sollen alle Projekte angezeigt werden können (auf mehrere Seiten verteilt).
____

#### **Issue:** [Neues Layout für ein Projekt in der Projektübersicht](https://github.com/archi-lab/prox-web-client/issues/62)

Ein Projekt in der Projektübersicht soll ein neues Layout bekommen. Das neue Layout soll deutlich kompakter und übersichtlicher sein. Dabei sollen die wesentlichen Informationen direkt ersichtlich sein.

**Ergebnis**     
Das Layout wurde so überarbeitet, dass unnötige Labels wie "Titel","Status", etc. entfernt wurden. Die Kurzbeschreibung wird gekürzt, sollte diese sehr lang sein. Durch einen Button "Mehr Anzeigen", kann man sich auf Wunsch die ganze Kurzbeschreibung wieder anzeigen lassen. Die Projekte werden jetzt ausschließlich untereinander und nicht nebeneinander angezeigt.
____

#### **Issue:** [Neues Layout für ein Projekt in der Projektdetailansicht](https://github.com/archi-lab/prox-web-client/issues/64)

Das Projektlayout in der Projektdetailansicht wurde an das Projektlayout in der Projektübersicht angepasst.

**Ergebnis**   
Das Layout wurde an das Projektlayout aus der Projektübersicht angepasst. Zusätzlich wurde in das Layout die komplette Projektbeschreibung integriert.
____

#### **Issue:** [Teilnahmevoraussetzungen in der Übersicht darstellen](https://github.com/archi-lab/prox-web-client/issues/60)
Die Teilnahmevoraussetzungen sollen auch in der Projektübersicht dargestellt werden.

**Ergebnis**    
Die Projektübersicht wurde um ein Feld "Teilnahmevoraussetzung" erweitert, wo diese nun dargestellt werden.
____
### 	Epic 4: [Besserer Umgang mit großen Datenmengen](https://github.com/archi-lab/prox-backlog-ws19/issues/11)
Der Umgang des Prox mit viele Projekten soll verbessert werden. Dafür soll Paging eingebaut werden, um nicht nur 20 Projekte anzeigen zu können, und mit den Daten aus dem Live System und einem zu entwickelnden Test Tool getestet werden.

____
#### **Issue:** [Testing-Tool zum Generieren großer Mengen an Test-Projekten](https://github.com/archi-lab/prox-project-service/issues/36)
Im project-service sollen Testdaten erzeugt werden, mit denen das System im Bezug auf große Datenmengen getestet werden kann. Es werden dafür Projekte erzeugt im project-service. Dazu werden auch automatisch Tags im tag-service angelegt.

**Ergebnis**    
Im Project-Service gibt es eine Funktion zur Erzeugung von Testdaten, welche bei Systemstart ausgeführt wird. Sie wird nur ausgeführt, wenn das Profil "local-test-big-data" oder "test-big-data" aktiv ist.
Siehe: [project-service](https://github.com/Archi-Lab/prox-project-service/wiki/Erzeugen-gro%C3%9Fer-Datenmengen)

____
#### **Issue:** [Produktivdaten in in DB des GP-Branch einspielen und dann die Migration damit testen](https://github.com/archi-lab/prox-project-service/issues/23)
Um die Migrationsskripte zu testen, sollte ein Backup der Produktionsumgebung eingespielt und alle Migrationsskripte ausgeführt werden. Dadurch soll sichergestellt werden, dass alle Daten erhalten bleiben und die Skripte fehlerfrei ausgeführt werden.   

**Ergebnis**    
Das Backup wurde lokal wiederhergestellt und die Migrationen beim Start des Project Service automatisch von Flyway ausgeführt. Dabei ist alles fehlerfrei durchgelaufen und die Projekte werden noch immer korrekt dargestellt.
____

#### **Issue:** [Paging bei vielen verfügbaren Projekten in Übersicht und Suche](https://github.com/archi-lab/prox-web-client/issues/61)
Durch das automatische Paging im Backend werden im Frontend ab einer bestimmten Anzahl keine neuen Projekte mehr angezeigt. Das Frontend soll das Paging von Projekten reflektieren und eine Navigation durch mehrer Seiten von Projekten ermöglichen.

**Ergebnis**
Die Liste der Projekte in der Projektübersicht wurde erweitert, sie weißt auf das Vorhandensein von mehreren Seiten hin und ermöglicht dem Nutzer zwischen Seiten zu navigieren. [Frontend Wiki Pagination](https://github.com/Archi-Lab/prox-web-client/wiki/Projekt%C3%BCbersicht#pagination)

____
### 	Epic 5: [Decorator PP/BA/MA für Projekte](https://github.com/archi-lab/prox-backlog-ws19/issues/13)

Es soll sofort ersichtlich sein, welche(n) Projekttyp(en) ein Projekt hat.
___
#### **Issue:** [Typ BA/PP/MA zur Projektübersicht hinzufügen](https://github.com/archi-lab/prox-web-client/issues/63)

Der Projekttyp eines Projekts, soll durch PP/BB/MA in der Projektübersicht angezeigt werden.

**Ergebnis**   
Das Layout eines Projekts in der Projektübersicht wurde um das Feld "Projekttypen" erweitert. Hier werden die dem Projekt zugeordneten Projekttypen wie (BA) Bachelorarbeit, (MA) Masterarbeit und (PP) Praxisprojekt angezeigt.

____

### Sonstiges (ohne Epic)
Alle Issues die keinen Epic zugeordnet werden, wie z. B. Refactoring.

____

#### Bug [Label-Farben für "verfügbar", "laufend" und "abgeschlossen" sollten sich unterscheiden](https://github.com/archi-lab/prox-web-client/issues/43)

Damit die verschiedenen Stadien der Projekte besser unterschieden werden können, sollen die Labels verschiedene Farben zugewiesen bekommen. Durch einen Bug wurden zwei Stadien mit der gleichen Farbe angezeigt.

**Ergebnis**   
Der Bug wurde behoben und Projekte mit dem Status "Verfügbar" werden nun anstatt mit einem blauen Label, jetzt mit einem grünen Label versehen.
____

#### Bug [Einheitlicher Name "Teilnahmevoraussetzungen" in Editor und Detail-Readonly-Darstellung (Project Service)](https://github.com/archi-lab/prox-project-service/issues/35)

#### Bug [Einheitlicher Name "Teilnahmevoraussetzungen" in Editor und Detail-Readonly-Darstellung (Web Client)](https://github.com/archi-lab/prox-web-client/issues/58)

Die Benennung von einem Label/Attribut sollte auf allen Seiten konsistent sein.

**Ergebnis**   
Das Label "Voraussetzung" wurde durch "Teilnahmevoraussetzungen" ersetzt.
____

