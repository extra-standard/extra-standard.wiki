# eXTra Client CLI Umstellung auf JAVA 8 und Bugfixes
Version 2.3.0 FINAL #

# Konformität zur eXTra-Spezifikation #
  * Unterstützte Spezifikationsversion: 1.3.1
  * Unterstützte Szenarien: Sende-/Holbetrieb mit drei Phasen

# What's New #

### Umstellung der Java-Komponenten auf Java 8 ###
  * Der Build verwendet nun die aktuelle JAVA-Version. ([issue 113](https://github.com/extra-standard/extra-standard/issues/113))

### Update der eingesetzten Frameworks auf aktuellen Stand ###
  * Die verwendeten Komponenten wurden auf einen ausreichend aktuellen Stand gebracht. ([issue 114](https://github.com/extra-standard/extra-standard/issues/114))
    Dabei sind folgende Komponenten nicht auf dem letzten Stand, da dies Anpassungen an der Codebasis erfordert hätte:
    * Spring Platform - Version 1.1.5.Release (Entspricht Spring-core 4.1.9)
    * Apache CXF -Version 3.1.6
    * AspectJ -Version 1.8.7

### Anhebung des Netzwerk-Timetouts bei der Übertragung auf 50 Minuten ###
  * Hiermit bricht die Übertragung auch bei sehr großen Dateien nicht vorzeitig ab. ([issue 115](https://github.com/extra-standard/extra-standard/issues/115))

### Bugfix: Compiler-Fehler in Exection.java im execution-jpa ###
  * Siehe ([issue 110](https://github.com/extra-standard/extra-standard/issues/110)).

### Bugfix: Bestätigung einer Datei, die mehrmals runtergeladen ist schlägt fehl ###
  * Siehe ([issue 111](https://github.com/extra-standard/extra-standard/issues/111)).

# Bekannte Einschränkungen #
  * Nicht bekannt

# Datenbank-Unterstützung #
  * Oracle XE oder Oracle 11
  * HSQLDB (nicht produktionsgeeignet)

# Installationsanleitung #

Die Auslieferung besteht aus diesen Archiven:

| **Archiv** | **Beschreibung** |
|:-----------|:-----------------|
| extra-cli-2.3.0.zip | Ausführbarer Basisbereich des eXTra-Clients. |
| extra-scenario-sendfetch-2.2.0.zip | Technisches Referenzverfahren 'Send-Fetch'. Dieses dient als exemplarisches Einsatzbeispiel des eXTra-Clients. Aufbauend auf diesem 'Muster' können weitere Fachverfahren entwickelt werden. |
| extra-sterbedaten-ausland-2.2.0.zip | Fachverfahren [Sterbedaten Ausland](eXTraSterbedatenVerfahren). |
| extra-common-conf-2.2.0.zip | Globalkonfiguration und Mandantenkonfiguration für sämtliche Fachverfahren. |

Jedes Fachverfahren wird in einem gesonderten Archiv ausgeliefert.
Auf der Seite [eXTraClientBetriebSzenarioSendFetch](eXTraClientBetriebSzenarioSendFetch) wird beschrieben wie eine Installation des eXTra-Clients und des Technischem Referenzverfahrens 'Send-Fetch' durchgeführt werden kann.

# OSS-Sonatype und Maven-Central #

  * Jede eXTra-SNAPSHOT-Versionen (Zip, Jar, usw.) stehen unter [OSS-Sonatype-Maven-Repository](https://oss.sonatype.org/index.html#nexus-search;quick~extra-standard) zur Verfügung.
  * Ab Final-Release stehen sämtliche eXTra-Dateien (Zip, Jar, usw.) direkt unter [Maven-Central-Repository](http://search.maven.org) zur Verfügung.

# Erledigte Aufgaben für die Version 2.3.0 #
Siehe bitte: https://github.com/extra-standard/extra-standard/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aclosed%20label%3AMilestone-2.3.0%20

# Download #
Download aktuelles Release: https://github.com/extra-standard/extra-standard