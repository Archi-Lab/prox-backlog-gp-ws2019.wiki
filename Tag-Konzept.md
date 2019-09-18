## Sprint 1 - Im Project Service integriert

Aufgabe des ersten Sprints war die Implementierung eines Tag Systems als MVP. Dieses Konzept und Implementierungsdetails können im [Wiki des Project Services nachhgelesen werden](https://github.com/Archi-Lab/prox-project-service/wiki/Tag-System).

## Sprint 1 - Konzept: Tag System als eigener Service

Zusätzlich zur Implementierung als MVP im Project Service wurde ein Konzept erarbeitet, um das Tag System als eigenständigen Microservice zu betrieben.   
Für die Auslagerung des Tag Systems sprechen mehrere Gründe:
- Tags sollen auch Dozenten zugeordnet werden können.
- Der Project Service soll nicht mit Funktionen überladen werden, sondern sich auf Projekte fokusieren.
- Eine Administration der Tags ist denkbar.
- Zur Unterbreitung von Vorschlägen beim Hinzufügen von neuen Tags wird Logik benötigt, die keinem der bestehnden Services aufgeladen werden sollte. Bzw. wenn ein weiterer Service Tags verwenden möchte, müsste diese Logik repliziert werden.

### Datenbankarchitektur
Folgende Grafik zeigt die Datenbankansicht des Tag Services. 

![Tag Service](images/Prox_Tag_Service.PNG)

#### Tabelle: Tag_Parent
Tag Parent ist das Objekt (Entity), welchem Tags zugeordnet werden sollen. Dies könnten z.B. Projekte oder Dozenten sein. Die Unterscheidung in Typen (Projekt, Dozent) dient dazu, um anhand dessen bessere Vorschläge zu unterbreiten.

#### Tabelle: Tag
Jeder Tag besteht aus einem Namen, dem nur eine ID zugeordnet wird. 

#### Tabelle: Parent_Tag
In dieser Tabelle wird die Zuordnung zwischen Tag_Parent und Tags gespeichert.

#### Tabelle: Tag_Counter
In dieser Tabelle sollen die Beziehungen der einzelnen Tags untereinander gespeichert werden. Bestimmte Tags werden häufig in der selben Kombination verwendet wie z.B. Usability und UX. Um dem Benutzer für die Eingabe möglichst relevante weitere Tags vorzuschlagen, sollen hier gespeichert werden, wie häufig zwei Tags zusammen verwendet wurden.    
Diese Tabelle kann z.B. täglich durch den Service aktualisiert werden und durch die Speicherung muss nicht immer zur Laufzeit die gesamte Datenbank durchsucht werden.   
Anzumerken ist hier, dass es sich um eine selbst erarbeitete Möglichkeit zum Vorschlagen von Tags handelt. Diese kann im späteren Projekt durch ein verbessertes System ersetzt werden.


## Sprint 2 - Tag System als eigener Microservice

Im zweiten Sprint wurde der Tag Service aus dem Project Service entfernt und als eigenständiger Microservice umgesetzt.
Das zuvor vorgestellte Konzepte wurde nur geringfügig geändert, wie z. B. die Änderung des Namens von Tag_Parent in Tag_Collection.

Alles weitere zum Konzept und der Implementierung des Tags Service befindet sich im [Tag Service Wiki](https://github.com/Archi-Lab/prox-tag-service/wiki/Konzept).



