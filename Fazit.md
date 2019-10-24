# Fazit

Das Fazit zu dem GP B Prox im Wintersemester 19 lässt sich in mehrere Aspekte unterteilen:

- Ablauf
- Teamdynamik
- Erlangtes Wissen
- Ausblick

## Ablauf

Durch die Gestaltung des Projektes als Blockkurs konnte sich intensiv mit dem Projekt beschäftigt werden. Für jeden Arbeitstag waren keine langen Anlaufzeiten vonnöten, weil sich alle Teammitglieder durchgehend mit dem Projekt beschäftigt haben. Durch die Unterteilung der gesamten Arbeitszeit in drei Sprints konnten drei Produktinkremente erzeugt werden, welche den jeweilis gestellten Anforderungen genügt haben. Wenn es weniger Sprints gegeben hätte, hätte der Product Owner weniger gezielt den Verlauf des Projekts beinflussen können. Bei mehr Sprints wäre es schwierig gewesen, die vielen Produktinkremente funktionsfähig ablzuliefern ohne dabei am Funktionsumfang einzubüßen.

## Teamdynamik

Das entwickelnde Team bestand aus fünf Programmierern, wobei sich davon zwei primär um das Frontend und drei primär um das Backend gekümmert haben. Am Frontend konnten zwei Programmierer dank der Komponentenartigen Architektur parallel arbeiten. Am Backend wurde dies durch die verschiedenen Microservices gewährleistet.

## Erlangtes Wissen

Durch die Aufteilung der Programmierer auf das Frontend und Backend konnten die Frontend Programmierer ihre Fähigkeiten im Bereich der Typescript/ Angular Programmierung und die Backend Programmierer ihre Fähigkeiten im Bereich der Java/ Spring/ Microservice Programmierung ausbauen. Damit jedoch alle Teammitglieder sowohl im Frontend als auch im Backend Bereich neues Wissen erlangen konnten, wurden implementierte Lösungen aus beiden Bereichen öfters vorgestellt und diskutiert.

## Ausblick

An der Architektur des Prox- Systems hat sich im Verlauf des Projekts einiges getan. Zwei neue Microservices wurden implementiert, zum einen der Tag-Service und zum anderen der Search-Service. Aufgrund der Verteilung von Projekten und deren Tags auf zwei Services war der Search-Service vonnöten, um nach Projekten und deren Tags suchen zu können. Ein daraus resultierender Nachteil ist, dass sich der Search-Service nun alle Projekte mit deren zur Suche relevanten Attributen klonen muss, um eine Suchanfrage beantworten zu können. Wenn nun einem Projekt beispielsweise ein neues Attribut hinzugefügt wird, muss infolgedessen auch der Search-Service angepasst werden. In Zukunft könnte dies über einen Message-Broker gelöst werden, sodass der Search-Service auf die Events aller zu suchenden Entities hört und diese in Form von Key-Value Pairs in einer Datenbank speichert. Wenn nun durch das Erweitern einer Entitiy ein weiteres Key-Value Pair hinzugefügt werden muss, kann dies ohne ein Modifizieren des Search-Service geschehen.