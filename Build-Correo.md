## Prerequisites

* Install Java 13 e.g. from here https://www.azul.com/downloads/zulu-community/ (Note: No JavaFX is required, as it is handled via maven)
* Install Jpackage, if you want to build native installers: https://jdk.java.net/jpackage/

## Build app
`mvn clean package`

## Run jars

`java -jar target/shade/correomqtt.jar`
