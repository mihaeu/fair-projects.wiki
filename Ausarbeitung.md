# Fair Projects - Analyse eines MEAN Stacks

## Begriffsdefinitionen (für uns)

Damit es einheitlich bleibt (offen für Diskussion):

 - *Anwendung*: Applikation, Application, App
 - *Benutzer*: User, Anwender
 - *3rd-Party*: ???
 - *veraltet*: deprecated?
 - *Javascript*: JavaScript, JS?
 - *Erweiterungen*: Plugins, Add-Ons, Extensions
 - *Open-Source*: opensource, open source
 - *Repository*: repo

> Bitte einheitliche Begriffe verwenden und am besten immer die offizielle Schreibweise verwenden (z.B. MEAN.IO). Auch Wörter wie App, Applikation, Application oder Anwendung sollten nicht gleichzeitig verwendet werden.

> Wir schreiben keine extrem wissenschaftliche Arbeit, aber trotzdem sollten Aussagen belegt werden. Installation von Meteor ist z.B. nur einfach, wenn man es selbst in ein paar Minuten hinbekommen hat. Aussagen von den Herstellern über eigene Features sind keine ordentliche Quelle.

Software Architektur - Wintersemester 2015/16

## Einführung (Michi)

*Diesen Teil werde ich ganz am Schluss nochmal neu schreiben, deswegen soweit erstmal ignorieren.*

Im Bereich der Webentwicklung wurde zur Entwicklung der Backends in den letzten zehn Jahren u.a. die Programmiersprachen Java, C, PHP, Ruby und Python verwendet. Auf Grund der Unterstützung der meisten Browser war (von Applets und anderen für bestimmte Browser entwickelte Technologien) JavaScript nur im Frontend im Einsatz. 2009 wurde eine JavaScript Runtime (NodeJS) veröffentlicht. Diese ermöglicht die Ausführung von JavaScript Code außerhalb des Browsers. Seitdem kann JavaScript sowohl im Front- als auch im Backend verwendet werden.

Ziel dieser Arbeit ist es anhand einer Fallstudie die Vor- und Nachteile einer ausschließlich in JavaScript entwickelten Anwendung zu zeigen. Die Fallstudie verwendet dabei den sog. MEAN Stack (**M**ongoDB, **E**xpress, **A**ngular, **N**odeJS), bei dem sämtliche Technologien mit JavaScript verbunden sind.

### Definition (Fabi)

*was ist MEAN*

 - ganz grobe Definition
 - Technologien im Detail spaeter
 - wer hat es gepraegt?
 - wer verwendet es? (das evtl. unter [Motivation](#motivation))

### Motivation (Markus)

*Warum ist MEAN relevant bzw. warum soll es relevant sein? muss ja nicht stimmen, aber das gilt es zu untersuchen.*

 - alles in einer Sprache
 - rapid development
 - (Performanz)
 - Code ist isomorph

## Fallstudie: Fair Projects

### Einleitung, Idee, Motivation, bla (Markus)
 - Mockups
 - Architektur
 - Erklärung der Funktionen
 - etc.

### MongoDB (Fabian)

 - dokumentbasierte DB
 - schnell umzusetzen für seeehr einfache Use Cases
 - langsam bei grossen Datenmengen
 - Zugriff langsam? (ueber die REST Schnittstelle oder nicht?)
 - JSON/BSON basiert
 - konzeptionelle Probleme beim Abbilden von Beziehungen
 - Wie haben wir es verwendet? Grobe Datenstruktur?
 - Mongoose und unser Einsatz davon
 - welche Probleme gab es dabei (active record, schlechte doku)

### Express (Michi)

**Grobschrift, da muss noch viel geändert und zitiert werden.**

Express ist der de-facto Standard für NodeJS Webframeworks. Die meisten Anwendungen die Javascript auf Front- und Backend Seite verwenden benutzen Express (mit Ausnahme von [Meteor](#meteorjs)).

Verglichen mit Webframeworks die sich in anderen Sprachen etabliert haben wie z.B.

 - Ruby on Rails in Ruby
 - Spring in Java
 - Symfony in PHP
 - Django in Python

ist Express leichtgewichtig und liefert wenig Funktionalität. Eine Ursache hierfür ist vermutlich, dass es für Express bisher wenig professionelle Unterstützung gibt. Erweiterte Funktionalität muss daher über 3rd-Party Erweiterungen hinzugefügt werden. Die Wartung dieser Erweiterungen wird dabei nicht kontrolliert oder von den Entwicklern von Express beeinflusst.


#### Installation und Versionierung

Die Installation von Express erfolgt über npm (den Node Package Manager) und macht wenig Probleme. Voraussetzung ist jedoch, dass die installierte Version von Node, zu der gewünschten Express Version passt.

Im Umlauf befinden sich die Versionen 2, 3, 4 und 5, wobei 2 und 3 als deprecated markiert wurden und sich 5 noch in aktiver Entwicklung befindet. Problematisch hierbei ist wieder, dass sämtliche Erweiterungen für Express zu den entsprechenden Versionen passen müssen.

Entscheidet man sich für vordefinierte MEAN Stacks wie z.B. MEAN.IO oder MEAN.JS, dann  lassen sich einzelne Komponenten nur austauschen, falls der Ersatz die entsprechenden Versionen von Express und Node unterstützt. Auf Grund der häufig sehr hohen Anzahl an Erweiterungen ist dies oft problematisch.


#### Kernfunktionalität

Die Kernfunktionalität von Express ist, wie bereits erwähnt wurde, sehr beschränkt. Im Prinzip übernimmt Express lediglich das Routing der Requests auf, vom Entwickler definierte, Callbacks. 

Erweiterte Funktionalität wird über Middlewares ermöglicht. Middlewares können das Request und Response Objekt verändern und weiter- bzw. umleiten oder terminieren (z.B. falls keine Zugriffsrechte bestehen).

#### Anwendung

Da Javascript eine Prototyp-basierte Sprache ist, die zumindest vor dem ES6 Standard kein Klassenkonzept kennt und auf Grund der Art wie Express die Routes verarbeitet, ist es nicht möglich Controller als Klassen wie in einer typischen MVC (Model View Controller) Architektur umzusetzen.

Aus Gründen der Übersichtlichkeit und um die Funktionalität zu kapseln und damit ggf. wiederverwendbar zu machen, haben wir die Controller in eine Controller ähnliche Struktur gebracht. Die jeweiligen Funktionen auf den Controllern entsprechen dabei statischen Funktionen anderer Programmiersprachen (wie bereits erwähnt ermöglich Express nicht Methoden auf instaziierten Controllern aufzurufen).

```js
/**
 * Creates a ProjectController
 * @returns {ProjectController}
 */
module.exports = function() {

  'use strict';

  /**
   * Updates an given project and returns the updated object.
   *
   * @param {http.IncomingMessage} req Express Request Object
   * @param {http.OutgoingMessage} res Express Response Object
   * @callback next Callback which calls the next matching route.
   */
  ProjectController.prototype.update = function(req, res, next) {
    // ...
  };

  return new ProjectController();
};
```

#### Dependency Injection

Da die Funktionalität in Express üblicherweise (vgl. [Dokumentation](http://expressjs.com/en/starter/basic-routing.html)) via Callbacks realisiert wird, ist es nicht möglich Abhängigkeiten separat zu verwalten. Die Callbacks von Express kennen lediglich die Parameter `req`, `res` und `next`. Express unterstützt Dependency Injection nicht.

Dies hat zur Folge, dass die Erstellung von Objekten vielfach dupliziert wird und außerdem schlecht testbar ist. Die Abhängigkeiten werden typischerweise im Callback instanziiert und können somit nicht durch Mockobjekte ausgetauscht werden.

Es gibt 3rd-Party Erweiterungen wie z.B. [express-di](https://github.com/luin/express-di) oder [express-dinja](https://github.com/floatdrop/express-dinja), diese waren aber entweder nicht mit unserer Version von Express kompatibel oder konnten nicht mit unserem Controller-Konzept vereinbart werden.

Eine eigene minimale Implementierung (die von den genannten Erweiterungen ähnlich implementiert wird) wurde via Middlewares realisiert. Ein Dependency Injection Container wird dabei an das Request Objekt `req` angehängt. Diese Lösung ist nicht optimal und verletzt u.a. das Single Responsibility Principle [vgl. The Principles of OOD von Uncle Bob](http://www.butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod). Express verhindert jedoch eine andere Implementierungsweise.

```js
var dicMiddleware = function(req, res, next) {
  req.dic = {
    subjectRepository: require('../models/SubjectRepository'),
  };
  next();
};
subjectRouter.use('/', dicMiddleware);
```

Mit dieser Implementierung war es uns möglich die Controller zu testen, da lediglich Mockobjekte für `req` und `res` erzeugt werden müssen.

#### Typische Probleme der Webentwicklung

Express unterstützt die häufigst verwendeten Javascript Template Engines ([Jade](http://github.com/visionmedia/jade), [EJS](http://github.com/visionmedia/ejs), [Haml](http://github.com/visionmedia/haml.js)), liefert jedoch keine eigene Implementierung.

Fair Projects nutzt Express als API und somit finden Templates in der aktuellen Implementierung keinerlei Verwendung. Ein technischer Durchstich hat sowohl mit Jade als auch EJS einwandfrei funktioniert.

Authentifizierung und Authorisierung kommen in den meisten klassischen und modernen Single-Page Anwendungen vor. Express unterstützt weder Sessions (es gibt aber eine offizielle Erweiterung [express-session](https://github.com/expressjs/session)), noch Cookies und damit auch keine Authentifizierung. Die de-facto Erweiterung zur Authentifizierung ist [Passport](http://passportjs.org/).

Fair Projects sollte ursprünglich ein externes Authentifizierungsverfahren von Github, Twitter oder Facebook verwenden. Die Erweiterungen hierzu von Passport (Passport ist ähnlich wie Express modular aufgebaut und unterstützt selbst fast keine Verfahren) waren entweder veraltet und durch neuere ersetzt oder haben sich so weiterentwickelt, dass die Dokumentation nicht mit der Implementierung übereinstimmte.

Wir entschieden uns daher für das sog. `LocalStrategy` Verfahren also eine eigene Implementierung über z.B. eine Datenbank. Die Dokumentation von Passport war auch hier nicht immer hilfreich, da viele externe Plugins (z.B. für Cookies und Session) benötigt werden und die Dokumentation diese nicht ausreichend beschreibt.

Die aktuelle Implementierung legt Benutzer in der MongoDB Datenbank ab, verifiziert diese bei (API) Login und speichert die Session via Node. Benutzer müssen über die API erstellt werden.

> Hierbei handelt es sich um ein minimalistisches und flexibles Webframework für Node.js. Es dient der einfacheren Entwicklung moderner Webanwendungen.

> Vorteile
 - sehr viele Plugins
 - modularer Aufbau

> Nachteile
 - erlaubt keine schoene Kapselung (Controller Problem also z.B. hat eine Methode keinen Zugriff auf this)
 - DI (Dependency Injection) nur ueber Umweg ueber Middleware moeglich
 - quick and dirty

### AngularJS (Markus)

Das Front-end Framework Angular.js wurde 2009 von Google entwickelt und dient der Entwicklung JavaScript-basierter Webanwendungen.

Vorteile
 - two-way data binding
 - extends HTML
 - dependency injection
 - Module
 - MVC Komponenten
 - Testbarkeit

Nachteile
 - langsam bei complexen Apps
 - führt zu relativ großer Codebase
 - Einstieg leicht, aber steile Lernkurve

 - v1
 - viele Plugins, aber häufig ohne Maintainer
 - das neue jQuery?

### NodeJS (Marinus)

Die meisten werden bereits mit Node.js gearbeitet haben oder haben zumindest einmal davon gehört. Denn Node.js ist eine verbreitete serverseitige Plattform zum Betrieb von Netzwerkanwendungen, insbesondere zum Betrieb von Webservern. Node.js basiert auf einer JavaScript-Laufzeitumgebung, mit einer ressourcensparenden, ereignisgesteuerten Architektur. Node.js arbeitet Single-Threaded.

Laut Google Trends ist das Interesse an Node.js bisher kontinuierlich gewachsen und diese Entwicklung wird sich höchstwahrscheinlich fortsetzen.

Node Package Manager (npm)
Dieser bietet Erweiterungspakete für Node.js an. Seit September 2015 sind bereits über 185.000 Pakete verfügbar. Bei der großen Anzahl an Paketen ist jedoch zu beachten, dass es Überschneidungen in den Erweiterungen gibt und diese auch nicht unbedingt sehr umfangreich sind.

Vorteile
 - Performanz
 - Ressourcensparende Architektur, ermöglicht eine große Anzahl von Netzwerkverbindungen gleichzeitig
 - gleicher Code auf Server und Client Seite
 - NPM (viele Pakete)
 - große Community / Verbreitung
 - es ist möglich große Dateien zu streamen

Nachteile
 - viele Versionen, dadurch Kompatibilitätsprobleme
 - Pluginunterstützung gestreut
 - wenig Support
 - Asynchron (rechenintensive Vorgänge können die gesamte Anwendung blockieren)
 - Callback Hell

Wann sollte man Node.js einsetzen?

Use Cases
 - JSON-basierte REST-Dienste
 - Streaming
 - Web-Echtzeit
 - Single-Page-Anwendungen

Misuse Cases
 - Rechenintensive Anwendungen

### Testbarkeit (Michi)

Viele Javascript Projekte und darunter u.a. AngularJS werben damit leicht testbar zu sein [AngularJS Developer Guide - Unit Testing](https://docs.angularjs.org/guide/unit-testing).

Um die Qualität einer Single-Page Anwendung zu sichern, gilt es folgende Ebenen zu testen:

 - Frontend Unit Tests
 - Server Unit Tests
 - Integrations/E2E (End-to-End) Tests

Wir möchten die Testbarkeit eines MEAN Stacks nicht nur mit den in Javascript üblichen Praktiken vergleichen, sondern sprachübergreifende Erwartungen an die Testbarkeit einer verteilten Anwendung stellen.

Während der Vorbereitung auf dieses Projekt fanden wir keine Quellen oder Beispielimplementierungen, welche den gesamten Testprozess des MEAN Stacks beschreiben. Darüber hinaus haben viele häufig verwendete Erweiterungen keine oder nur unzureichende Testabdeckung.

#### Frontend Unit Tests

 - Jasmine vs Mocha
 - Karmin als Browserdriver
 - Mocking sehr aufwändig
 - Dokumentation nicht ausführlich genug

#### Backend Unit Tests

 - Jasmine vs Mocha, viele Plugins

#### E2E Tests

 - protractor
 - viele alternativen, da generisches Problem, aber dann ohne angular integration
 - sehr positiv
 - supertest häufig für Express Anwendungen

#### Testabdeckung

Testabdeckung kann für alle oben genannten Testframeworks (sogar für E2E Tests die mit Protractor geschrieben wurden, dies ist jedoch nur bedingt sinnvoll und kann eine Abdeckung durch Unit Tests nicht ersetzen) via [Istanbul](https://gotwarlost.github.io/istanbul/) erfasst werden.

Istanbul speichert die gesammelten Informationen als `.lcov` Datei (sowie in andere Formate wie z.B. Plaintext oder HTML), welche wiederum kombiniert werden können um eine Aussage über die Testabdeckung von Front- und Backend treffen zu können.

Die Testabdeckung kann von allen üblichen Continuous Integration Servern wie Jenkins oder Travis analysiert werden. Darüber hinaus gibt es Webservices wie [Code Climate](https://codeclimate.com/github/mihaeu/fair-projects/coverage), welche sich auf Trendanalysen von Testabdeckung spezialisiert haben. Diesen Service verwendet auch Fair Projects.

#### Testautomatisierung

Da es sich bei Travis um ein Open-Source Projekt handelt verwenden wir Travis CI als Continuous Integration Server.

Dieser führt sowohl Front- als auch Backend Unit Tests bei Aktivität im Repository aus. Die Backend Unit Tests können dabei fehlerfrei ausgeführt werden, aber Frontend und E2E Tests sind stark abhängig von den unterschiedlichen Browsern.

[PhantomJS](http://phantomjs.org/) kann verwendet werden ohne einen echten Browser zu starten. Frontend Unit Tests werden auf diese Weise von Travis gestartet, allerdings kann dies zu verfälschten Ergebnissen (v.a. false negatives, also fehlschlagende Tests die in echten Browsern funktionieren) führen. PhantomJS hat es uns allerdings nicht ermöglich unsere Protractor Tests auf dem CI Server ausführen zu lassen.

Es ist möglich mit xvfb (X Virtual Framebuffer zur Emulation von Displays an Servern die kein Display haben) ein Display zu emulieren. Auch hier würde sich ein interner CI Server mit Display und echter Browserumgebung anbieten um korrekte Testergebnisse zu bekommen.

### Werkzeuge (Michi)

#### Build Management

 - Grunt, gulp, broccoli
 - viele Plugins, die Teils unersetzlich sind
 - Plugins haeuftig out of date
 - zu viele Alternativen
 - wenig Backendunterstützung (nicht nötig?)
 - viele Plugins die sehr viel Arbeit abnehmen, aber leider auch oft nicht lange unterstuetzt werden

#### Qualitätssicherung

 - sehr wenig vorhanden
 - Memory Leaks 
 - wenig statische Analyse (teils Sprach-bedingt)
 - checkstyle
 - pmd ähnliche tools
 - dependency graphen o.ä. nicht möglich auf Grund von JS

#### Entwicklungsumgebung

 - ID Sprachunterstützung lässt zu wünschen übrig

#### Debugging und Profiling

 - Debugging für Front- und Backend gut
 - Profiling auch

### Auslieferung (Michi)

 - ähnlich wie in vielen anderen Sprachen
 - weniger Unterstützung durch Hosts
 - Sicherheit
 - Docker
 - Ablauf für unser Beispiel

### Security: Das KO-Kriterium für den Produktiveinsatz (Marinus)

 - 'Ruf' von JavaScript
 - Was ist dran
 - Angriffsvektoren
 - Wie schützen / was haben wir dagegen unternommen?

## MEAN Frameworks (Fabian)

### Mean.io

Mean.io ist ein Framework, dass auf die Kombination der verbreiteten Technologien MongoDB, Node.js, Angular.js und Express.js setzt. Es wurde von dem Freelancer Amos Haviv in Kooperation mit dem Unternehmen Linnovate als Open Source veröffentlicht. Weiterhin sollte Amos Haviv dieses für die Community pflegen. Es zeichnet sich dadurch aus, dass es eines der ersten Frameworks ist, die auf dem MEAN Stack basieren. Nicht zuletzt dadurch hat Mean.io eine beachtliche Community.

### Mean.js

Durch einen Interessenskonflikt zwischen Amos Haviv und dem Unternehmen Linnovate entschied sich dieser ein neues Framework namens Mean.js aufzubauen und sich von Linnovate zu trennen. Dieses entstand im Februar 2014 aus einem fork von Mean.io. Da Mean.io Open Source ist war dieses Vorgehen rechtlich möglich. Das Ziel ist die Entwicklung eines produktiv einsetzbaren Frameworks. Obwohl alle Technologien von MEAN einzeln betrachtet produktiv einsetzbar sind, erweist sich die Kombination dieser als problematisch.

Die Entwickler haben aus den Problemen von Mean.io, zum Beispiel dem nicht vorhandenen Versions Schema gelernt.
Was wurde gegenüber Mean.io geändert?

Modularity
- Support von MVC Modulen
- Angular.js, Support vertikaler Module

Legacy Support
- Versions Schema eingeführt

Community
- Besserer Support für MEAN Entwickler
- Twitter, Facebook, Google Gruppe, IRC-Channel (real-time support)

Zukunftsziele
- Mean Kern verbessern und Fehler beheben (Bug fixing)
- Building companion modules to extend MEAN with different web application features
- Building a Yeoman Generator
- Admin panel for managing MEAN application

### Meteor.js

Ein weiteres interessantes Open-Source Framework ist Meteor.js. Die Initiale Veröffentlichung dieses Frameworks war 2012. Es ist für die Entwicklung von Echtzeit Web Anwendungen gedacht. Es handelt sich hierbei um eine client-server Plattform. Meteor.js setzt auf die Technologien MongoDB, Node.js und Angular.js. Die Aktuelle Version ist die 1.2.1. Interessant zu erwähnen ist das bereits 2012 11.2 Millionen $ von Sponsoren zur Verfügung gestellt wurden.

Vorteile
- Schnell & einfach zu lernen / entwickeln
- Gute Dokumentation
- Bietet viel "out of the box"
- Keine callback hell

Nachteile
- frühes Entwicklungsstadium
- Automatisiertes Testen wird nicht unterstützt

Zukunftsaussichten

Es soll nicht nur MongoDB unterstützt werden, sondern noch viele andere Datenbanken. Unter anderem auch SQL-Datenbanken.

Wird von manchen als möglicher Nachfolger für MEAN.io angesehen.

### Ausblick (Marinus)

 - Angular Support bei neuer Sprache fuer v1?
 - Angular 2 nicht mit 1 kompatibel
 - Typescript als Hoffnungsausblick durch besseren Compiler, Typsicherheit, Klassen und definierte Standards z.B. fuer Promises und require

## Fazit (Marinus)

 - MEAN eher nein, Teile davon schon
 - PostgreSQL besser als MongoDB? (2-4mal schneller?)
 - Konservative Entscheidung oft besser
 - AngularJS einfacher Einstieg, aber Support und Plugin Probleme, bei erfahrenen Nutzern ist Backbone/Vanilla.js vielleicht geeigneter
 - Angular und MongoDB(?) skalieren nicht sonderlich gut
 - Die Meinungen über die Zukunftsfähigkeit vom MEAN Stack reichen von super bis ziemlich düster.

## Anhang

### Danksagung?

Angabe wer welchen Teil verfasst hat

### Literaturverzeichnis

