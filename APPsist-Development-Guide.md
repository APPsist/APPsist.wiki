## Einführung
Dieser Guide soll Entwicklern den Einstieg in die Entwicklung von Diensten für die APPsist-Plattform erleichtern. Es führt Dokumentation aus verschiedenen Quellen zusammen und erklärt die grundlegenden Konzepte der Plattform.

## Die Architektur der APPsist-Plattform
Der APPsist-Plattform liegt eine Dienste-basierte Architektur zugrunde: die Funktionalitäten werden von einzelnen, dedizierten Diensten zur Verfügung gestellt, welche dann zu einem Gesamtsystem komponiert werden.

<Image>

Alle Dienste der Plattform werden von einem Modul innerhalb einer gemeinsamen Laufzeitumgebung (Vert.x) repräsentiert. Die Laufzeitumgebung stellt Wege zur internen und externen Kommunikation bereit, sodass die Dienste sowohl untereinander als auch mit externen Systemem kommunizieren können. Darüber hinaus bietet die Laufzeitumgebung eine Reihe von integrierten Dienste, welche als sog. Systemdienste in eine Domäne eingebunden und verwendet werden können.

<Image>

Komponiert werden die Dienste über das sog. Service-Gateway. Dieser Dienst instanziiert alle Dienste einer Domäne, verwaltet deren Konfiguration und bietet einen Proxy für HTTP-Anfragen an die Dienste.

# Einrichten der Entwicklungsumgebung
Derzeit wird folgender Softwarestack für die Entwicklung verwendet:

 - Java 7 (JDK) als Laufzeitumgebung der Plattform
 - Apache Maven 3.x als Build-Tool
 - Vert.x 2.1.x als Laufzeitumgebung der APPsist-Dienste

## Installation von Java
Vert.x läuft auf der Java VM in Version 7.0, wobei sowohl OpenJDK als auch [Oracle JDK](http://www.oracle.com/technetwork/java/javase/downloads/) verwendet werden können. Es sollte sichergestellt werden, dass die JAVA_HOME-Umgebungsvariable gesetzt wurde. Getestet werden kann die Verfügbarkeit mit folgenden Befehlen:

Windows-Kommandozeile
```cmd
$> "%JAVA_HOME%/bin/java" -version
java version "1.7.0_67"
Java(TM) SE Runtime Environment (build 1.7.0_67-b01)
Java HotSpot(TM) 64-Bit Server VM (build 24.65-b04, mixed mode)
```

Linux Shell
```bash
$> "$JAVA_HOME/bin/java" -version
java version …
```

## Installation von Apache Maven
Apache Maven ist ein Build-Tool welches direkt von der Projekt-Webseite heruntergeladen werden kann. Getestet ist der Einsatz von Version 3.2.x. Es sollte sichergestellt sein, dass das Binary (mvn) im Pfad liegt:
```bash
$> mvn –version
Apache Maven 3.2.3 …
```

## Installation von Vert.x
Vert.x bildet die Laufzeitumgebung der APPsist-Dienste. Im Projekt wird derzeit Version 2.1 verwendet, welche ebenfalls direkt von der Webseite heruntergeladen werden kann. Das bin-Verzeichnis der Installation sollte dem Pfad hinzugefügt werden. eine Verfügbarkeit kann mit folgenden Befehl getestet werden:
```bash
$> vertx version
[2016-12-06 08:30:36 INFORMATION org.vertx.java.platform.impl.cli.Starter] 2.1.6 (built 2015-06-30 09:19:56)
```
**Hinweis:** Die Module sind mit der aktuellen Version 3 von Vert.x nicht kompatibel.

## Konventionen für die APPsist-Entwicklung
Um Namespace-Konflikte unter den Diensten zu vermeiden, sollte ein einheitliches Schema für die zu entwickelnden Komponenten und Schnittstellen eingehalten werden:

Vert.x:

- Modul-ID: `de.appsist.service~<serviceId>~<version>`
- Adresse für APPsist-Events: `appsist:event:<eventId>`
- Adresse für direkte Dienstanfragen: `appsist:service:<serviceId>#<method>`

Maven:

- Group-ID: `de.appsist.service`
- Artifact-ID: `<serviceId>`
- Package: `de.appsist.service.<serviceId>`

# Erste Schritte in Vert.x
Vert.x führt sog. "Verticles" aus. Ein Verticle kann in einer beliebigen unterstützten Programmiersprache entwickelt werden, z.B. in JavaScript (hello-world-server.js):
```javascript
var vertx = require('vertx');
vertx.createHttpServer().requestHandler(function(req) {    
  req.response.end("Hello World!");
}).listen(8080, 'localhost');
```
Das Verticle kann mit vertx ausgeführt werden:
```bash
$> vertx run hello-world-server.js
Succeeded in deploying verticle
```
Der gestartete Webserver kann wie erwartet mit einem Browser angesprochen werden.
<image>
Verticles können in einem Modul paketiert werden. Im Folgenden betrachten wir Module, welche in Java implementiert werden. Es ist jedoch möglich Module in anderen Sprachen zu entwicklen bzw. Verticles innerhalb eines Moduls in unterschiedlichen Sprachen zu implementieren. Mehr Details hierzu liefert die [Vert.x-Dokumentation](http://vertx.io/docs.html).

# Handhabung von APPsist-Diensten
Das folgende Kapitel beschreibt die Erstellung und Ausführung von APPsist-Diensten als Module in Vert.x.
## Ausführung von APPsist-Diensten
Ein APPsist-Dienst kann mittels Maven kompiliert werden:
```bash
$ myservice> mvn package
```
Der Dienst wird zusammen mit seinen Abhängigkeiten in das Unterverzeichnis target gebaut. Von hier kann es mit Vert.x gestartet werden.
```bash
$ myservice> cd target
$ target> vertx runMod de.appsist.service~myservice~1.0-SNAPSHOT
```
Der Modulname setzt sich aus groupId, artifactId und version zusammen, welche mittels ~ konkateniert werden. Vert.x sucht dann im Verzeichnis target/mods nach einem gleichnamigen Unterverzeichnis, welches beim Paketieren automatisch erstellt wurde.

**Hinweis**: Vert.x lädt alle Dienste, zu denen es Abhängigkeiten gibt und welcher er nicht im mods-Verzeichnis findet, automatisch aus dem Maven-Repository nach. Dies umfasst auch eventuell ältere Builds des eigenen Dienstes, sollte dieses nicht im Verzeichnis liegen (z.B. weil die Paketierung fehl schlug). Dies tritt auch auf, wenn man sich bei der Ausführung nicht im target-Verzeichnis befindet (das Unterverzeichnis mods wird dann automatisch erstellt).

## Deployment von APPsist-Diensten

Das Deployment von Diensten ist notwendig, damit Vert.x diese dynamisch nachladen kann. Ein Dienst kann mit dem Maven-Kommando install im lokalen Maven-Repository (Cache) installiert werden:
```bash
$ myservice> mvn install
```
Falls noch nicht geschehen, wird der Dienst vorher automatisch paketiert. Nun steht der Dienst zur lokalen Verwendung zur Verfügung und kann auch von der Vert.x-Laufzeitumgebung lokal dynamisch nachgeladen werden.

## Komposition mit anderen APPsist-Diensten
Wie zuvor beschrieben werden alle Dienste vom Service-Gateway instanziiert. Um einen neuen Dienst einer Domäne hinzufügen muss die Konfiguration des Service-Gateway um den Dienst ergänzt werden:
```json
{
  [...]
  "services": {
    [...]
    "myservice": {
      "version": "1.2",
      "config": {
        [...]
      }
    }
    [...]
  }
}
```
Das obige Beispiel referenziert das Modul de.appsist.service~myservice~1.2, welches zur Laufzeit mit der angegebenen Konfiguration geladen wird. Umfasst die Konfiguration ein Objekt  webserver, so baut der Service-Gateway einen Proxy für Anfragen an den dort angegebenen Webserver auf.

## APPsist Commons
APPsist bietet zwei Bibliotheken an, welche die Entwicklung von APPsist-Diensten erleichtern sollen.

`appsist-commons-events` bietet eine High-Level-Schnittstelle für Systemereignisse da, welche von den APPsist-Diensten propagiert werden. `appsist-commons-utils` kapselt Funktionen für den Betrieb eines Dienstes, z.B. für das Lifetime-Management.

# Konfiguration und Ausführung
Um die APPsist-Plattform zu deployen und zu starten sind folgende vier Schritte notwendig:

1. Die Systeme installieren, welche für die Ausführung notwendig sein.
2. Eine Konfiguration für die Umgebung erstellen.
3. Die Inhalte einspielen.
4. Das Service-Gateway starten.

## Installation externer Systeme

- Information Workbench (Community Edition, Version 5.5)
Die [Community Edition der Information Workbench](http://www.fluidops.com/en/company/training/open_source) wird zur Speicherung der Ontologie von APPsist verwendet.
- [MongoDB](https://www.mongodb.org) (Version 2.6 oder neuer)
Die MongoDB-Datenbank Dient zur Speicherung von System- und Laufzeitdaten.
- [Learning Locker](https://learninglocker.net/)
Im Learning Record Store werden Benutzerergnisse hinterlegt auf deren Basis eine Adaption stattfinden kann.

## Laufzeit-Konfiguration erstellen und Dienste deployen
Als nächstes muss die Konfigurationsdatei für die eigene Laufzeitumgebung angepasst. Ein Beispiel für die Konfigurationsdatei (`config.json`) findet sich im Service Gateway (`gateway` Modul). Die Konfigurationsdatei enthält systemspezifische Pfade wie Datenbankkonfigurationen und die Verzeichnisse für die Inhalte, welche für das Zielsystem konfiguriert werden müssen.

Sind die Module in einem lokalen Maven-Repository verfügbar, so werden sie beim ersten Systemstart automatisch bezogen. Andernfalls müssen sie manuell in ein Unterverzeichnis mit dem Namen `mods` kopiert werden, z.B.:

```bash
$ service-gateway/trunk> mvn package
$ service-gateway/trunk> cp -r target/mods/de.appsist.service~gateway~2.4.1 /opt/appsist/mods/
```

## Inhalte einspielen

- Die **Ontologie** muss in die Information Workbench importiert werden
 - http://localhost:8888 aufrufen
 - Admin > Data Management: Data Import
 - Beliebigen Identifier in "Target Context" eintragen (sonst kann man die Daten nicht entfernen oder updaten)
 - [Durchsuchen...]  > Datei auswählen > [Import RDF Data]
- Das Verzeichnis mit den komprimierten **Inhaltspaketen** wird unter 'services.cds.config.contentPath´ eingebunden.
- Das Verzeichnis mit den **statischen Inhalten** wird unter `services.cds.config.staticContentPath` eingebunden.
- Das Verzeichnis mit den **BPMN-Prozessen** wird unter `services.pki.config.processDefinitionPath` eingebunden.

## Demo-Benutzer importieren

TODO

## Plattform starten

Bei korrekter Konfiguration kann das System über den Aufruf des Service-Gateway-Moduls gestartet werden:
```bash
$> vertx runMod de.appsist.service~gateway~2.4.1 -conf config.json
```
