# Fair Projects - Analyse eines MEAN Stacks

# Einführung

*Aufgabenstellung (gab es da nicht mal eine schriftliche Vorgabe?)*

## Definition

*was ist MEAN*

 - ganz grobe Definition
 - Technologien im Detail spaeter
 - wer hat es gepraegt?
 - wer verwendet es? (das evtl. unter [Motivation](#motivation))

## Motivation 

*Warum ist MEAN relevant bzw. warum soll es relevant sein? muss ja nicht stimmen, aber das gilt es zu untersuchen.*

 - alles in einer Sprache
 - rapid development
 - Performanz

## Fallstudie: Fair Projects

 - Mockups
 - Architektur
 - Erklärung der Funktionen
 - etc.

# Technologien im Detail

## MongoDB

 - dokumentbasierte DB
 - schnell umzusetzen für seeehr einfache Use Cases
 - langsam bei grossen Datenmengen
 - Zugriff langsam? (ueber die REST Schnittstelle oder nicht?)
 - JSON/BSON basiert
 - Wie haben wir es verwendet? Grobe Datenstruktur?
 - Mongoose und unser Einsatz davon
 - welche Probleme gab es dabei (active record, schlechte doku)

## ExpressJS

 - minimalistisches Webframework
 - erlaubt keine schoene Kapselung (Controller Problem also z.B. methode kein Zugriff auf this)
 - DI nur ueber Umweg ueber Middleware moeglich
 - quick and dirty
 - sehr viele Plugins

## AngularJS

 - v1
 - viele Plugins, aber häufig ohne Maintainer
 - führt zu relativ großer Codebase
 - langsam bei complexen Apps
 - das neue jQuery?

## NodeJS

 - viele Versionen
 - Pluginunterstützung daher gestreut
 - wenig support
 - single threaded, aber non-blocking

## Testbarkeit

 - möglich, aber im Vergleich zu anderen Sprachen erschwert
 - häufig nicht dokumentiert
 - scheint in der Community nicht sehr verbreitet zu sein

## Build Management, Qualitätssicherung, Entwicklungsumgebung, Debugging, ...

 - viele Tools (Grunt, Gulp, Jake, Broccoli, ...)
 - viele Plugins die sehr viel Arbeit abnehmen, aber leider auch oft nicht lange unterstuetzt werden
 - wenig statische Analyse (teils Sprachbedingt)
 - ID Sprachunterstützung lässt zu wünschen übrig
 - Debugging für Front- und Backend gut

# Fazit und Ausblick

 - MEAN eher nein, Teile davon schon
 - Typescript als Hoffnungsausblick durch besseren Compiler, Typsicherheit, Klassen und definierte Standards z.B. fuer Promises und require
 - Konservative Entscheidung oft besser
 - AngularJS einfacher Einstieg, aber Support und Plugin Probleme, bei erfahrenen Nutzern ist Backbone/Vanilla.js vielleicht geeigneter
 - Angular und MongoDB(?) skalieren nicht sonderlich gut
 - Angular support bei neuer Sprache fuer v1?