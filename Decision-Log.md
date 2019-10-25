## Sprint 1 - 04.09.2019

### UI: Alle Module eines Studiengangs auswählen
Es soll eine zusätzliche Möglichkeit geben, alle Studiengänge/Module auszuwählen.

### Unterschiedliche Syntax von H2 und Postgres führt zu Konflikten
Es gibt Probleme bei dem Ausführen von SQL Migration Skripten, da für die Tests H2 und für die Produktions Postgres verwendet wird und diese standardmäßig unterschiedliche Syntax verweden.
Weitere Recherche notwendig und mit Julian besprechen.   
   
**Ergebnis:** [Sprint 1: H2 Syntax](Sprint-1#issue-unterschiedliche-syntax-von-h2-und-postgres-f%C3%BChrt-zu-konflikten--recherche)

### Anzahl der Zeichen für Projektsbeschreibung, etc.
Für alle Strings wird eine Maximallänge von 10.000 Zeichen eingestellt, um jeden "normalen" Inhalt speichern zu können.   
   
**Ergebnis:** [Sprint 1: Projekt Zeichnbegrenzung](Sprint-1#issue-anzahl-der-zeichen-f%C3%BCr-projektsbeschreibung-etc-auf-10000-setzen)

### Eigenes Epic für Refactoring
Für Refactoring wird kein eigenes Epic angehelt, da es sich dabei nicht um eine User Story handelt. Alle Refactoring Issues werden vom Team angelegt und keinem Epic zugeordnet.

### Kleine Änderungen besprechen
Kleine Ändeurngen (Upates, etc.) können vom Teams selbstständig als Issues angelegt und bearbeitet werden.

### Mit dem Tag System anfangen
Da die bisherigen Aufgaben des Sprints relativ schnell abgearbeitet werden konnten, wird mit der Konzeption und Implementierung des Tags Systems begonnen.   
   
**Ergebnis:** [Sprint 1: Tag System](Sprint-1#epic-4-tag-editor)

## Sprint 2 - Tag-Service als eigener Microservice
Für den zweiten Sprint wurde entschieden, das Tag System aus dem Project Service zu extrahieren und daraus einen eigenständigen Microservice zu erstellen. Dies hatte die folgenden Gründe:
 - Tags sollen langfristig nicht nur Projekten sondern auch z. B. Profilen zugeordnet werden.
 - Vorschläge für Tags sollen berechnet werden. Dies ist keine direkte Aufgabe des Project Service.
 - Lerneffekt: Wir konnten selbst einen weiteren Microservice aufsetzen.
 - Parallelisierung der Aufgaben wurde erleichert. Durch mehr Services müssen weniger Teammitglieder am gleichen Service arbeit, was die Konflikte reduziert.

## Sprint 3 - Search-Service als eigener Microservice
Nachdem im zweiten Sprint die Tags in einen eigenen Microservice ausgelagert wurden, musste die Suche auch als eigener Service umgesetzt werden, da nach Informationen aus Project und Tag Service gleichzeitig gesucht werden muss. Dazu muss der Search Service die Projekte und Tags importieren und zusammenführen. [Dies ist keine optimale Lösung](Fazit#ausblick). 