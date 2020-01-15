# Project Design

## Components
- [Panel](Panel)
- [Alarm System](Alarm-System)

Panel will have a reference to the Alarm system but not own it, to be able to send state transition commands and request state updates.

[Configuration Options](Configuration-Options) will be stored using Python's default .ini interpreter.

TODO
- Have Armed process changed sensors
- have Armed have different states
- Enable beeps for door chime
- Enable beeping for Alert
- Enable siren for Alarm
- Enable configuration retrieval and update
