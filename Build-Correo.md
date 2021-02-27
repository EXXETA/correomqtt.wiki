# Using the Travis-Script

For Linux, make sure that you installed dpkg and rpm before.

`export TRAVIS_BUILD_DIR=/opt/correomqtt # or wherever you checked out correo`
`./travis/build.bash linux # or windows or osx`

# Manually
## Prerequisites

* Install Java 13 e.g. from here https://www.azul.com/downloads/zulu-community/ (Note: No JavaFX is required, as it is handled via maven)

## Build app
`mvn clean package`

## Run jars

`java -jar target/shade/correomqtt-1.0-SNAPSHOT-runnable.jar`

## Build native installers

* Install Jpackage from Java 14 (yes, 14): https://jdk.java.net/jpackage/

### Linux
```
$JDK_14_HOME/bin/jpackage \
    --type deb \
    -d target \
    -i target/shade \
    -n CorreoMQTT \
    --main-jar correomqtt-1.0-SNAPSHOT-runnable.jar \
    --app-version 99.99.99 \
    --icon ./src/main/deploy/package/Icon.png \
    --resource-dir .travis/resources/linux
```
For rpm just replace ``--type deb`` with ``--type rpm``.

### MacOS X
```
$JDK_14_HOME/bin/jpackage \
    --type dmg \
    -d target \
    -i target/shade \
    -n CorreoMQTT \
    --main-jar correomqtt-1.0-SNAPSHOT-runnable.jar \
    --app-version 99.99.99 \
    --icon ./src/main/deploy/package/Icon.icns
```

### Windows
```
$JDK_14_HOME/bin/jpackage \
    --type msi \
    -d target \
    -i target/shade \
    -n CorreoMQTT \
    --main-jar correomqtt-1.0-SNAPSHOT-runnable.jar \
    --app-version 99.99.99 \
    --icon ./src/main/deploy/package/Icon.ico \
    --win-dir-chooser \
    --win-menu \
    --win-menu-group CorreoMqtt \
    --win-shortcut \
    --vendor "EXXETA AG" \
    --win-upgrade-uuid "146a4ea7-af22-4e1e-a9ea-7945ce0190fd"
```