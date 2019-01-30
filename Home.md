# Project Design

## Components
- [Panel](Panel)
- [Alarm System](Alarm-System)

Panel will have a reference to the Alarm system but not own it, to be able to send state transition commands and request state updates.

Config will be stored using Python's default .ini interpreter.