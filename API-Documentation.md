# API

The advanced serial API provides the method for bi-directional communication with the client and transmission of mixed-format data.

This API could be implemented into other platforms as desired.

# Messages

There are 2 main types of messages assumed in this API, _ascii text messages_, and _advanced serial messages_.  All messages are terminated by windows end-of-line characters (Carriage Return + New Line).

## Ascii Text Messges

Ascii text messages are textual messages no different than those provided by the standard arduino `Serial.print` and `Serial.pringln` methods.  

## Advanced Serial Messages

Advanced serial messages are prefixed by the characters `#ASI:` as the first characters in the message.  This prefix is used to filter Advanced serial messages from ASCII text messages.