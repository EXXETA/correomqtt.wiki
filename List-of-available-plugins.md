Plugins are downloaded from their repo releases. A list of plugins for each CorreoMQTT version that are automatically installed and updated is maintained here: https://github.com/EXXETA/correomqtt-pluginrepo

## Plugins bundled with CorreoMQTT

The following plugins will be downloaded / upgraded automatically.

* [advanced-validator-plugin (v0.0.2)](https://github.com/EXXETA/correomqtt-plugin-advanced-validator):
This plugin can combine other validators by using Boolean Algebra. 
So far this is only a proof of concept to show that one plugin can load and make use of other plugins.
The structure to define the Boolean Algebra as well as parsing it is yet to be implemented. 

* [base64-plugin (v0.0.2)](https://github.com/EXXETA/correomqtt-plugin-base64):
Encode or decode the message payload or parts of the payload with base64.

* [contains-string-validator-plugin (v0.0.2)](https://github.com/EXXETA/correomqtt-plugin-contains-string-validator):
Check whether a specific string is contained in the message payload.

* [json-format-plugin (v0.0.2)](https://github.com/EXXETA/correomqtt-plugin-json-format):
Format and highlighting of JSON message payload.

* [save-manipulator-plugin (v0.0.2)](https://github.com/EXXETA/correomqtt-plugin-save):
Save output of payload to a file.

* [xml-xsd-validator-plugin (v0.0.2)](https://github.com/EXXETA/correomqtt-plugin-xml-xsd-validator):
Format and highlighting of XML message payload.

* [xml-format-plugin (v0.0.2)](https://github.com/EXXETA/correomqtt-plugin-xml-format):
Check whether a XML conforms to the provided XSD.

* [zip-manipulator-plugin (v0.0.2)](https://github.com/EXXETA/correomqtt-plugin-zip):
Zip or unzip the message payload or parts of the payload.

* [farion-theme-pack (v0.0.3)](https://github.com/farion/correomqtt-farion-theme-pack):
Adds some favorite themes.

* [systopic-plugin (v0.0.1)](https://github.com/EXXETA/correomqtt-plugin-systopic):
Shows the systopics for a connection.