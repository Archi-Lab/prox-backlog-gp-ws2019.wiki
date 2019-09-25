# Sprint 1 - Projekt Usability und Tags

Zeitraum: 02.09.2019 bis 11.09.2019

## Ziel des Sprints 
Das Ziel dieses Sprints bestand nach Abstimmung im Sprint Planning darin, dem Benutzer eine bessere Usability im Umgang mit Projekten zu bieten.    
Dazu sollten beim Anlegen von Projekten nicht mehr alle Studiengänge und Module angezeigt werden, sondern diese einzeln hinzugefügt werden können. Zusätzlich wurde jedem Modul ein Projekttyp (PP, BA, MA, Undefined (für Vorlesungen)) zugeordnet, für eine einheitliche Benennung. Dazu war es notwendig sowohl den Editor als auch die Projektübersicht und Projektansicht anzupassen.   

Zusätzlich wurde während der Vorstellung des Zwischenstandes beschlossen, ein MVP Tag System für Projekte in den Sprint aufzunehmen. Dazu sollen im Projekteditor jedem Projekt Tags zugeordnet werden (wie in Wordpress) können, welche anschließend in der Projektübersicht und Projektansicht dargestellt werden.

## Epics/Issues
Im Folgenden werden alle Epics (User Stories) und Issues (Aufgaben) für Sprint 1 aufgelistet, erläutert und deren Ergebnisse vorgestellt.
Die Umsetzung von kleinen Aufgaben, wie z. B. bei Änderungen der Darstellung der Webseite werden direkt hier beschrieben. Komplexere Aufgaben verweisen immer auf die entsprechenden Wiki Seiten. Inhaltlich zusammenhängende Aufgaben werden meist in einem Text behandelt.   

### **Epic 1:** [Projekt-Typen](https://github.com/Archi-Lab/prox-backlog-ws19/issues/1)

Die Auswahlmöglichkeit des Studiengangs/Moduls beim Bearbeiten von Projekten soll verbessert werden.
____
#### **Issue:** [Im Editor Auswahlmöglichkeit für Projekttyp anpassen](https://github.com/archi-lab/prox-web-client/issues/46)   
#### **Issue:** [Im Editor Auswahlmöglichkeit für Studiengang anpassen](https://github.com/archi-lab/prox-web-client/issues/47)

Im Prox MVP wurden beim Bearbeiten von Projekten alle Studiengänge und Module (Projekttypen) angezeigt. Um diese Auswahl zu vereinfachen, sollte das diese Auswahl neu gestaltet werden.

**Ergebnis**    
[Redesign der Modulauswahl](https://github.com/Archi-Lab/prox-web-client/wiki/Verkn%C3%BCpfung-von-Projekten-und-Modulen#redesign-der-modulauswahl-zur-verbesserung-der-usability)
____

#### **Issue:** [Neue Filtermethode nach Modultyp](https://github.com/archi-lab/prox-module-service/issues/7)   

Module sollen nach Projekttyp gefiltert werden können. Es gibt dabei die Typen PP, BA und MA.

**Ergebnis**    
[Filter nach Projekttyp](https://github.com/Archi-Lab/prox-module-service/wiki/Projekttypen-in-Modulen)   
____

#### **Issue:** [Beziehung Studiengang - Projekttyp abbilden](https://github.com/archi-lab/prox-module-service/issues/6)   
#### **Issue:** [Abbildung von Projekttypen (unterstützt: PP, BA, MA)](https://github.com/archi-lab/prox-module-service/issues/4)   

Jedem Modul soll ein Projekttyp zugeordnet werden. Unterschieden wird zwischen PP, BA, MA und Modulen ohne Projekttyp (Undefined).

**Ergebnis:**    
[Projekttypen in Modulen](https://github.com/Archi-Lab/prox-module-service/wiki/Projekttypen-in-Modulen)   
____

#### **Issue:** [API des Module Service anpassen](https://github.com/archi-lab/prox-module-service/issues/5)    

Die API des Module Service sollte an die neuen Projekttypen angepasst werden.

**Ergebnis**    
Die API wird von spring automatisch angepasst.
____

#### **Issue:** [Zuordnung Projekttyp / Studiengang zu Projekt anpassen](https://github.com/archi-lab/prox-project-service/issues/19)  

Die Datenstrukturen im Project Service müssen an die neuen Datenstrukturen im Module Service angepasst werden. Es soll der Projekttype unterstützt werden. Dieser soll in Beziehung zum Studiengang stehen.

**Ergebnis:**    
Es wurde das Enum _Projecttype_ angelegt, welches die Werte PP, BA und MA besitzt. Die Modulklasse hat dieses Enum als Feld bekommen, indem der Projekttyp des Moduls festgehalten ist. Der Type wird beim Import der Daten aus dem Module Service gesetzt. 
____

#### **Issue:** [Import an neue API/Daten-Strukturen anpassen](https://github.com/archi-lab/prox-project-service/issues/24)   

Die Datenstrukturen wurden im Module Service geändert. Der Project Service muss diese Daten korrekt importieren und in die eigenen Strukturen überführen.

**Ergebnis:**    
Der Project Service filtert die importierten Daten des Module Services nach den Projekttypen PP BA MA und speichert nur diese ab, welche die relevanten Typen besitzt.
____

#### **Issue:** [Anzahl der Zeichen für Projektsbeschreibung, etc. auf 10.000 setzen](https://github.com/Archi-Lab/prox-project-service/issues/26)   
Die Zeichenbegrenzung für Description, Short Description und Requirements soll auf 10.000 Zeichen gesetzt werden.

**Ergebnis:**    
Das statische Feld MAX_LENGTH wurde in den drei Klassen auf 10.000 gesetzt, um die Validierung im Code auszuführen. Zusätzlich wurden mittels eines Migration Skripts (V5__maxLength) die Spalten der Datenbank erweitert.
____


### **Epic 2:** [Erweiterter Projekteditor](https://github.com/Archi-Lab/prox-backlog-ws19/issues/2)
Der Projekteditor soll erweitert werden, um mehr Informationen (Kurzbeschreibung, Teilnahmevoraussetzungen) zum Projekt eingeben zu können.
____
#### **Issue:** [Project Model anpassen](https://github.com/archi-lab/prox-web-client/issues/52)   
#### **Issue:** [Layout um neue Felder erweitern](https://github.com/archi-lab/prox-web-client/issues/48)   
Dozenten sollen die Möglichkeit haben, beim Bearbeiten des Projektes Kurzbeschreibung und Teilnahmevoraussetzungen eingeben zu können. Dazu muss das Model angepasst und die entsprechende Eingabemöglichkeiten geschaffen werden.

**Ergebnis**    
Projekt Model erweitert und Textboxen für Kurzbeschreibung und Teilnahmevoraussetzungen hinzugefügt.

____

#### **Issue:** [Alle Module eines Studiengangs auswählen](https://github.com/Archi-Lab/prox-web-client/issues/53)  
Um beim Bearbeiten von Projekten die Auswahl der Studiengänge zu vereinfachen, soll es eine Möglichkeit geben, alle Module eines Studienganges auszuwählen.

**Ergebnis:**    
Wurde im Sprint Meeting auf einen späteren Sprint verschoben.
____

#### **Issue:** [Beschreibung => Kurzbeschreibung, ohne Längenbeschränkung, höchstens im Layout](https://github.com/archi-lab/prox-project-service/issues/21)   
#### **Issue:** [Neue Felder Voraussetzung und Projektbeschreibung](https://github.com/archi-lab/prox-project-service/issues/22)   
#### **Issue:** [Alte Daten migrieren](https://github.com/archi-lab/prox-project-service/issues/23)  

Das Projekt sollte erweitert werden. Aus der bisherigen Beschreibung wurde die Kurzbeschreibung und zusätzlich sollten eine Projektbeschreibung und optionale Voraussetzungen hinzugefügt werden. Zusätzlich dazu sollten die bisherigen Daten erhalten bleiben und mittels Datenbankmigration auf das neue Schema übertragen werden.    
     
**Ergebnis:**    
_ProjectDescription_ wurde in _ProjectShortDescription_ unbenannt und die beiden Klassen _ProjectDescription_ und _ProjectRequirement_ wurden erstellt und dem Projekt hinzugefügt. Zusätzlich wurden mittels eines SQL Update Skriptes (V1 und V2) die Tabellen der Datenbank aktualisiert und die Daten migriert. 
____

#### **Issue:** [bi direktionale verlinkung  modules study course  ](https://github.com/Archi-Lab/prox-project-service/issues/33)    
Beim Bearbeiten eines Projektes werden die verknüpften Module nach Studiengängen sortiert angezeigt. Da im Projekt aber nur die Module und nicht die Studiengänge vorhanden sind, musst eine Beziehung von Modulen zu ihren Studiengängen hergestellt werden. Ansonsten müssten für die Anzeige erst alle Studiengänge durchsucht werden.

**Ergebnis:**    
Es wurde eine bidirektionale  Beziehung zwischen Modulen und StudyCourses erzeugt (One to Many). Die Verlinkung existiert in beiden Entitäten, damit über die Rest API ein Direktzugriff von Modulen auf StudyCourses möglich ist.
Hierzu wurde auch eine Datenbankmigration durchgeführt. Migrationsskript: V8.
____




### **Epic 3:** [Angepasste Projektübersicht](https://github.com/Archi-Lab/prox-backlog-ws19/issues/3)
In der Projektübersicht sollen die neuen Informationen (Kurzbeschreibung, Teilnahmevoraussetzungen) angezeigt werden.
____
#### **Issue:** [Darstellung der neuen Felder in der Übersicht](https://github.com/archi-lab/prox-web-client/issues/50)   
#### **Issue:** [Darstellung der neuen Felder in den Projektdetails](https://github.com/archi-lab/prox-web-client/issues/51)   
 

Die Projektinformationen in der Projektliste und in den Projektdetails sollten um zusätzliche Felder erweitert und überarbeitet werden. In der Projektliste sollte anstelle der Beschreibung nur eine kurze Beschreibung angezeigt werden. In den Projektdetails sollte anschließend die lange Beschreibung sowie die Voraussetzungen zur Teilnahme an dem Projekt, angezeigt werden.

**Ergebnis:**    
Das Feld _description_ wurde in der _project list_ durch _shortDescription_ ersetzt. Die _project details_ wurden um die Felder _shortDescription_ und _requirement_ erweitert.
____

#### **Issue:** [Anpassung der Suche (URL)](https://github.com/archi-lab/prox-web-client/issues/49)  
   
Die Suche sollte verbessert werden. Dabei soll in einer Textbox nach Dozenten, Titel und Tags gesucht werden.

**Ergebnis:**    
Im Web Client gibt es nur noch eine TextBox. Für die Suche wird der Suchtext in einzelne Wörter zerlegt und jedes Projekt nach Relevanz für diese Suche bewertet. Wenn z. B. eines der Wörter dem Namen des Dozenten entspricht, werden zehn Punkte vergeben, für jeden Tag drei und für jedes Wort im Titel ein Punkt. Am Ende werden alle Projekte mit mehr als 0 Punkten nach absteigender Relevanz sortiert ausgegeben.
____

### Epic 4: [Tag-Editor als MVP](https://github.com/archi-lab/prox-backlog-ws19/issues/6)
Den Projekten sollen Tags zugeorndet werden können, um das Themengebiet des Projektes einfach darzustellen.
____
#### **Issue:** [Tag Konzept ausarbeiten und dokumentieren](https://github.com/archi-lab/prox-project-service/issues/28)

Zur Einführung des Tag Systems sollte ein Konzept entwickelt werden.   

**Ergebnis:**   
[Tag Konzept](Tag-Konzept)
____

#### **Issue:** [Tag Entity anlegen, in Datenbank hinzufügen und mit Projekt verknüpfen](https://github.com/archi-lab/prox-project-service/issues/29)

Die Entity Tag soll angelegt werden. Diese besitzt eine ID und einen Namen. Der Name hat eine Längenbegrenzung von 40 Zeichen. Tags sind immer kleingeschrieben.
In der Entity _Project_ soll eine Liste aller zugehörigen Tags erstellt werden.  
Die Datenbank muss an das neue Model angepasst werden.

**Ergebnis:**    
[Ressourcen](https://github.com/Archi-Lab/prox-project-service/wiki/Ressourcen#ressource-tag)
____

#### **Issue:** [Tag Repository und Suchfunktionen anlegen](https://github.com/archi-lab/prox-project-service/issues/32)

Es muss ein Repository angelegt werden für die Tag Entity. Dieses soll mit Suchfunktionen bezüglich Tagnamen angereichert werden.

**Ergebnis:**    
[Ressourcen](https://github.com/Archi-Lab/prox-project-service/wiki/Ressourcen#ressource-tag)
____

#### **Issue:** [Keycloack Permissions anpassen](https://github.com/archi-lab/prox-project-service/issues/31)

Es muss geregelt werden, welche Permissions für Tags gelten sollen. Jeder darf ein "Get" ausführen. Professoren dürfen alles.

**Ergebnis:**    
[Berechtigungen](https://github.com/Archi-Lab/prox-project-service/wiki/Berechtigungen)
____

#### **Issue:** [Tag-Häufigkeitsverteilung anlegen und automatisch aktualisieren](https://github.com/archi-lab/prox-project-service/issues/30)

Die Tags sollen dem Project Service hinzugefügt werden.

**Ergebnis:**     
[Tag System im Project Service](https://github.com/Archi-Lab/prox-project-service/wiki/Tag-System).
____

#### **Issue:** [Im Projekteditor Tags einem Projekt zuordnen](https://github.com/archi-lab/prox-web-client/issues/55)
Jedem Projekt sollen Tags zugeordnet werden können.

**Ergebnis:**    
In Sprint 2 übernommen: [Sprint 2 - Issue](https://github.com/Archi-Lab/prox-backlog-ws19/wiki/Sprint-2#issue-im-projekteditor-tags-einem-projekt-zuordnen)
____

#### **Issue:** [Projekt-Tag in der Übersicht und Detailseite anzeigen](https://github.com/archi-lab/prox-web-client/issues/54)

Die Projektübersicht, sowie die Projektdetailseite sollte um einen Bereich erweitert werden, in dem die Tags angezeigt werden.

**Ergebniss:**    
Die Tags werden jetzt im unteren Bereich eines Projekts in Chips ([Siehe "Chips | Angular Material"](https://material.angular.io/components/chips/overview)) dargestellt.
____

#### **Issue:** [Tag Routen und Weiterleitung konfigurieren](https://github.com/archi-lab/prox-api-gateway/issues/3)

Es müssen neue Routen definiert werden für das Tag Repository im Project Service.
Diese lauten: /tags/  und /profiles/tags/
Die Routen werden zum Project Service weitergeleitet.

**Ergebnis:**    
[Routen](https://github.com/Archi-Lab/prox-api-gateway/blob/master/src/main/resources/application.yml).
____



### Sonstiges (ohne Epic)
Alle Issues die keinen Epic zugeordnet werden, wie z. B. Refactoring.
____

#### **Issue:** [Import der Module optimieren](https://github.com/Archi-Lab/prox-module-service/issues/8)   

Das Importieren der Module aus dem HOPS dauert in der Regel circa 2 Minuten. Dies ist eindeutig zu lange für die Menge an Daten.

**Ergebnis:**    
Durch das Nutzen einer HashMap als Cache konnte der Importiervorgang auf 10 Sekunden reduziert werden.
____

#### **Issue:** [Regelmäßig Module von Hops laden](https://github.com/archi-lab/prox-module-service/issues/9)   

Der Module Service soll nicht nur beim Start Module vom Hops laden, sondern in regelmäßigen Abständen, um später im Produktionsbetrieb neue Studiengänge und Module zu erhalten, ohne neu gestartet werden zu müssen.      

**Ergebnis:**     
Die Klasse ImportConfig wurde von SchedulingConfigurer abgeleitet. Dadurch kann der Import der Module aus dem Hops in regelmäßigen Abständen durchgeführt werden. Dabei werden zwei Fälle unterschieden. Wenn noch keine Daten im Module Service sind, wird in kleinen Zeitabständen (10 sec) nach neuen Daten gesucht. Wenn dagegen bereits Daten vorhanden sind, wird diese Abfrage nur noch täglich ausgeführt. Beide Zeiten können in den Application Properties eingestellt werden. 
____

#### **Issue:** [Regelmäßig Module updaten](https://github.com/Archi-Lab/prox-project-service/issues/25)   

Der Project Service soll nicht nur beim Start Module vom Mode Service laden, sondern in regelmäßigen Abständen, um später im Produktionsbetrieb neue Studiengänge und Module zu erhalten, ohne neu gestartet werden zu müssen. Zusätzlich soll die Abhängigkeit zum Modul Service aufgelöst werden, dass dieser immer zuerst gestartet werden muss.     

**Ergebnis:**     
Die Klasse ImportConfig wurde von SchedulingConfigurer abgeleitet. Dadurch kann der Import der Module vom Module Service in regelmäßigen Abständen durchgeführt werden. Dabei werden zwei Fälle unterschieden. Wenn noch keine Daten im Project Service sind, wird in kleinen Zeitabständen (10 sec) nach neuen Daten gesucht. Wenn dagegen bereits Daten vorhanden sind, wird diese Abfrage nur noch täglich ausgeführt. Zusätzlich gibt es eine Zeit (inital delay), um die erste Abfrage zu verzögern. Alle Zeiten können in den Application Properties eingestellt werden. 
____

#### **Issue:** [Dokumentationsstruktur anpassen in den Service Wikis für Ressourcen und Berechtigungen](https://github.com/Archi-Lab/prox-backlog-ws19/issues/7)

Überarbeitung der Wiki Struktur von den Service Wikis. Das Konzept wurde leicht geändert. Informationen zu Constraints der Felder wurden hinzugefügt. Neue Ressource Tag wurde hinzugefügt, sowie weitere allgemeine Aufbereitungen der Präsentation. Zusätzlich wurden die Zugriffsberechtigungen der Routen angepasst.

**Ergebnis:**    
 [Ressourcen Project Service](https://github.com/Archi-Lab/prox-project-service/wiki/Ressourcen), [Berechtigungen Project Service](https://github.com/Archi-Lab/prox-project-service/wiki/Berechtigungen),    [Ressourcen Module Service](https://github.com/Archi-Lab/prox-module-service/wiki/Ressourcen)
____

#### **Issue:** [Unterschiedliche Syntax von H2 und Postgres führt zu Konflikten => Recherche](https://github.com/Archi-Lab/prox-project-service/issues/27)
Die Syntax von H2 und Postgres unterscheidet sich. Zum Beispiel erwartet H2 die Syntax "rename col_1 to col_2", während die Syntax für Postgres "rename column col_1 to col_2" lautet.   
Dieses Problem tritt bei der Ausführung von Migration Skripten mittels Flyway auf, da für die Tests H2 verwendet wird und für die Produktion Postgres.

**Ergebnis:**   
H2 bietet zwar die Möglichkeit mittels Definition eines Modes die Postgres Syntax zu übernehmen. H2 akzeptiert dabei aber nur die Syntax und verwaltet nicht die Meta Tabellen (z. B. PG_Class) und kann daher nicht in Verbindung mit Flyway verwendet werden.   
Abschließend wurde beschlossen, Flyway für die Tests zu deaktivieren und die H2 Datenbank mittels create-drop immer neu zu erstellen.
 ____
