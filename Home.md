# Project Design

## Components
- [Panel](Panel)
- [Alarm System](Alarm-System)

Panel will have a reference to the Alarm system but not own it, to be able to send state transition commands and request state updates.

[Configuration Options](Configuration-Options) will be stored using Python's default .ini interpreter.

## To Run
`export FLASK_APP=alarmsystem`  
`export FLASK_ENV=development`  
`flask run --host=0.0.0.0`

TODO
- Enable beeps for door chime
- Enable beeping for Alert
- Enable siren for Alarm
- Enable configuration retrieval and update
