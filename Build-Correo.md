# Prerequisites

- Install Java 17 or later e.g. from here https://www.azul.com/downloads/zulu-community/ (Note: No JavaFX is required, as it is handled via maven)

# Build app

`mvn clean install`

# Run jars

`java -jar target/shade/correomqtt-1.0-SNAPSHOT-runnable.jar`

# Build native installers

## Linux (deb)

```Bash
jpackage \
--type deb \
-d target \
-i target/shade \
-n CorreoMQTT \
--main-jar correomqtt-client-1.0-SNAPSHOT-runnable.jar \
--app-version 99.99.99 \
--icon ./src/main/deploy/package/Icon.png \
--linux-package-deps libpng16-16 \
--resource-dir .github/resources/linux
```

## Linux (rpm)

```Bash
jpackage \
--type rpm \
-d target \
-i target/shade \
-n CorreoMQTT \
--main-jar correomqtt-client-1.0-SNAPSHOT-runnable.jar \
--app-version 99.99.99 \
--icon ./src/main/deploy/package/Icon.png \
--linux-package-deps libpng16-16 \
--resource-dir .github/resources/linux
```

## MacOS X

```Bash
jpackage \
--type app-image \
-d target \
-i target/shade \
-n CorreoMQTT \
--main-jar correomqtt-client-1.0-SNAPSHOT-runnable.jar \
--app-version 99.99.99 \
--icon ./src/main/deploy/package/Icon.icns

openssl req -subj '/CN=correomqtt.org' -config .github/osx.correo.certconfig -x509 -newkey rsa:4096 -keyout correokey.pem -out correocert.pem -days 365 -nodes
openssl pkcs12 -passout pass:1234 -export -out correomqtt.p12 -inkey correokey.pem -in correocert.pem
security create-keychain -p 1234 /tmp/correomqtt-db
security import correomqtt.p12 -k /tmp/correomqtt-db -P 1234 -T /usr/bin/codesign
security default-keychain -d user -s /tmp/correomqtt-db
security unlock-keychain -p 1234 /tmp/correomqtt-db
security list-keychains -s /tmp/correomqtt-db
codesign -h -fs correomqtt.org --keychain /tmp/correomqtt-db --force target/CorreoMQTT.app

jpackage \
--type dmg \
-d target \
-n CorreoMQTT \
--app-version ${{steps.version.outputs.full_without_prefix}} \
--app-image target/CorreoMQTT.app
```

## Windows

```Bash
jpackage \
--type msi \
-d target \
-i target/shade \
-n CorreoMQTT \
--main-jar correomqtt-client-1.0-SNAPSHOT-runnable.jar \
--app-version 99.99.99 \
--icon ./src/main/deploy/package/Icon.ico \
--win-dir-chooser \
--win-menu \
--win-menu-group CorreoMqtt \
--win-shortcut \
--vendor "Exxeta AG" \
--win-upgrade-uuid "146a4ea7-af22-4e1e-a9ea-7945ce0190fd"
```
