# Developer Documentation

## JavaDoc
[[https://exxeta.github.io/correomqtt/javadoc/]]

## Basic architecture

```
+----------+     +----------+       +----------+
| business | <-- |   gui    |       |  plugin  |
+----------+     +----------+       +----------+ 
```

## Concepts

* [[Tasks]]
* [[EventBus]]

## GUI (org.correomqtt.gui)

* The gui lives in the JavaFX application thread
* All work that is not related directly to the ui is outsourced to business
* Main UI Approach [[Main-UI]]
* Contextmenu [[Contextmenu-UI]]
* List/Tables and Cells [[Tables-and-Cells]]
* Uses JavaFX properties for DTOs: [[DTOs-and-Transformer]]
* How to implement a theme? [[Create-Theme]]

## Business (org.correomqtt.business)

* All real mqtt communication lives here
* Multithreading for running background tasks
* NO JavaFX dependency (maybe we will introduce a command line interface without JavaFX but with business)
* Uses Pojos for DTOs: [[DTOs-and-Transformer]]
* How to call MQTT functionality: [[Develop-MQTT-Hive]]

## GUI <-> Business Communication 

* Basically the approach to communicate between GUI and business is based on JavaFX Tasks and business services: [[Communication-between-GUI-and-business]]

## Configuration

* How to implement and persist configuration [[Configuration-Concept]]

## Plugins

* [[What-belongs-in-the-core-what-belongs-in-a-plugin]]
* [[Create-a-Plugin]]
